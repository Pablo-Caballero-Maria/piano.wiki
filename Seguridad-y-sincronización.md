![Datos y cifrado (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/6-datos.png)

## Claves

Todo parte de una **clave del sistema** (`PIANO_DATA_KEY`: 32 bytes aleatorios en base64), que solo tienen los PC de
los profesores y Vercel. Se crea una vez (`uv run python -m fog keygen`, o el instalador si se deja vacía) y debe ser
la misma en todas partes, o no podrán leer los datos de los demás. Si se pierde, los datos cifrados con ella se
pierden también.

```mermaid
flowchart LR
    K["PIANO_DATA_KEY<br/>clave del sistema<br/>(solo PC de profesores + Vercel)"] -- HKDF-SHA256 --> R["clave de registros<br/>AES-256-GCM"]
    K -- HKDF-SHA256 --> I["clave de identificadores<br/>hash con clave de los nombres"]
    K -- HKDF-SHA256 --> S["secreto de Better Auth<br/>firma los tokens de sesión"]
    K -- HKDF-SHA256 --> N["token interno<br/>la API de cuentas"]
```

Better Auth, en TypeScript (`web/server/auth/keys.ts`), deriva las tres últimas igual que Python
(`pianocore/crypto.py`); hay tests en los dos lados que comprueban los mismos valores.

## Capas

| Dónde | Protección |
| --- | --- |
| Móvil ⇄ PC | HTTPS y WSS con un certificado de Let's Encrypt para el nombre DuckDNS del aula |
| PC ⇄ placa | MQTT con TLS (certificado comprobado con las raíces de Let's Encrypt), un usuario de Mosquitto y una ACL de temas por placa, sin conexiones anónimas |
| PC / Vercel ⇄ nube | TLS hacia Atlas, Ably, GitHub y DuckDNS |
| Registros guardados | **AES-256-GCM**, con la clave del registro como dato asociado, así que un registro copiado bajo otra clave no se abre; la placa y Atlas solo ven texto cifrado |
| Nombres de usuario | se guardan como hash con clave: las claves guardadas no revelan nombres |
| Contraseñas | nunca salen del navegador: este envía una clave **PBKDF2-SHA256** (100 000 rondas, en un Web Worker), que Better Auth vuelve a pasar por un hash con sal (`sha256(sal + clave)`) |
| Sesiones | las de **Better Auth**: 30 días, renovadas cada día, guardadas cifradas por el servidor que las creó (la placa para un PC, Atlas para Vercel) bajo un hash del token. La página envía el token firmado y la API de Python comprueba su firma con el mismo secreto antes de buscar la sesión |
| API de cuentas | interna (`/internal/accounts`, `/api/internal/accounts`): cada llamada necesita el token interno derivado de la clave del sistema |
| Intentos de entrada | el límite por dirección de Better Auth; el PC le pasa la dirección real del móvil (la última que añadió nginx), así que un cliente no puede hacerse pasar por otro |
| Actualizaciones de la placa | TLS + hashes de git + tests en la placa antes de instalar |
| Secretos | solo en `.env` en el PC (permisos 600, fuera de git) y en la configuración de Vercel |

En claro solo quedan los identificadores, el dueño (como hash), si es pública, la fecha del último cambio y si está
borrada, porque las consultas los necesitan.

> [!NOTE]
> Cualquiera puede registrarse como profesor: fue una decisión de diseño. Se podría añadir un código de profesor.

## Cuentas con Better Auth

El registro, la entrada y la salida son de [Better Auth](https://www.better-auth.com) en los dos servidores: un
proceso de Node.js junto a la aplicación del PC (que lo arranca con el Node de uv, lo reinicia si se para y le
reenvía `/api/auth/*`) y la función de Vercel `api/auth.ts`.

```mermaid
flowchart LR
    P["📱 Página<br/>cliente de Better Auth"] -- "/api/auth/*" --> BA["Better Auth<br/>PC: proceso de Node (fog/auth_server.py)<br/>Vercel: api/auth.ts"]
    P -- "token Bearer<br/>/api/melodies, /ws…" --> PY["API de Python<br/>comprueba el token firmado"]
    BA -- "su adaptador → /internal/accounts<br/>(token interno)" --> PY
    PY --> ST[("placa (PC) o Atlas (Vercel)<br/>cuentas y sesiones cifradas")]
```

Su adaptador propio (`web/server/auth/adapter.ts`) guarda usuarios, credenciales y sesiones a través de la API de
cuentas de la parte de Python, así que son los mismos registros cifrados, en la placa y en Atlas, con las mismas
reglas:

- los nombres de usuario son únicos en todo el sistema: un registro en un PC también se comprueba contra Atlas; sin
  internet, la cuenta queda *pendiente* hasta que la siguiente sincronización la confirma o la renombra;
- alguien de otra clase entra en este PC: su cuenta se copia a la placa y pasa a formar parte de esta clase;
- una cuenta renombrada al sincronizar sigue entrando con su nombre antiguo; si ahora otra persona tiene ese nombre,
  la contraseña decide la cuenta (un *hook* antes de la entrada de Better Auth).

Las sesiones no se sincronizan: un móvil entra una vez en el PC del aula y otra, en casa, en la web de Vercel. En el
PC, la sesión consultada se guarda un minuto en memoria para que una caída de la placa no corte la clase.

## Sincronización entre una placa y Atlas

`fog/sync_service.py` ejecuta `pianocore/sync.py` cada 5 minutos y 10 s después de cada cambio, siempre que el PC
tenga internet **y** la placa responda. Cada vez, para los registros que han cambiado desde la anterior:

1. **Usuarios de la clase**: gana la copia más reciente. Una cuenta *pendiente* cuyo nombre se ocupó en Atlas mientras
   tanto se renombra (`ana` → `ana-2`); su nombre antiguo sigue sirviendo a través de un alias, y se le avisa una vez.
2. **Melodías cambiadas en el aula** (de la clase y públicas): suben si son más recientes que la copia de Atlas.
3. **Melodías cambiadas en Atlas**: bajan si son más recientes; las públicas de otros, solo si la placa tiene sitio.
   Una melodía pública que pasa a privada o se borra sale de la placa.
4. **Lápidas**: los borrados viajan como lápidas, y las de más de 30 días que Atlas ya tiene se borran de la placa.

Los conflictos entre ediciones se resuelven por fecha (gana la más reciente) y cada melodía guarda quién la editó por
última vez.

```mermaid
flowchart LR
    B[("Placa<br/>la clase + melodías públicas")] <-- "gana la más reciente<br/>lápidas" --> PC["PC de la profesora<br/>sync_service"]
    PC <-- "TLS" --> A[("MongoDB Atlas<br/>todo")]
    A <-- "la misma API" --> V["Vercel"]
```

## Cabeceras de seguridad y Vercel Firewall

Cada respuesta lleva una **Content Security Policy** y las cabeceras de seguridad habituales (HSTS por internet,
`nosniff`, sin marcos, `Referrer-Policy`, `Cross-Origin-Opener-Policy` y una `Permissions-Policy` que no concede
nada), desde una sola definición en
[`web/src/lib/site-security.ts`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web/src/lib/site-security.ts):

| Dónde | Cómo las recibe | Qué permite la CSP además de la propia web |
| --- | --- | --- |
| Por internet (Vercel) | `vercel.json`, escrito por `npm run headers:vercel` y comprobado por un test; las *previews* también dejan pasar la barra de herramientas de Vercel | el SDK de Ably (`cdn.ably.com`) y sus servidores (`*.ably.net`, `*.ably-realtime.com`) |
| En el aula (el PC) | la compilación escribe `web/out/_server/headers.json`; `fog/security.py` las añade a cada respuesta y las vuelve a leer tras una actualización | el WebSocket de la clase al PC (`ws:`) y HTTP sin cifrar (sin `upgrade-insecure-requests` en la red del centro) |

Los scripts todavía permiten `'unsafe-inline'`: la web es una exportación estática y Next.js pone datos en etiquetas
`<script>` en línea que solo un *nonce* por petición podría autorizar. **zod** valida lo que recibe la página (las
respuestas de la API, lo que devuelve `localStorage`, el formulario de entrada) sin usar `eval`, que la política
prohíbe.

Por internet, **Vercel Firewall** añade su mitigación de DDoS, una regla que registra los sondeos de los escáneres
(WordPress, `.env`, `.git`…) y los conjuntos de reglas *Bot Protection* y *AI Bots* (en modo registro). Los intentos de
entrada los limita Better Auth por móvil.

## Herramientas del repositorio

- **CodeQL** analiza el código Python, TypeScript y los workflows en cada *push*, cada *pull request* y cada semana.
- **Dependabot** propone actualizaciones de uv, npm y las GitHub Actions.
- El **escaneo de secretos** con protección al hacer *push* bloquea los commits con tokens conocidos.

## Comunicar una vulnerabilidad

En privado, en [Security → Report a vulnerability](https://github.com/Pablo-Caballero-Maria/piano/security/advisories/new).
Ver [SECURITY.md](https://github.com/Pablo-Caballero-Maria/piano/blob/main/SECURITY.md).
