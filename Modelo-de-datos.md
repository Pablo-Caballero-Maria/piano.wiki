Qué datos guarda el sistema, dónde y en qué forma. Los registros están definidos en
[`pianocore/models.py`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/pianocore/models.py); cómo se guardan,
en `pianocore/kv_repo.py` (la placa) y `pianocore/mongo_repo.py` (Atlas).

![Dónde están los datos y quién tiene la clave del sistema (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/6-datos.png)

## Entidades

```mermaid
erDiagram
    USER ||--o{ MELODY : "es dueño de"
    USER ||--o{ AUTH_SESSION : "abre"
    USER ||--o| ALIAS : "renombrado desde"
    USER {
        string uid PK "hash con clave del nombre en minúsculas"
        string username
        string role "teacher | student"
        string salt
        string hash "sha256(salt + clave PBKDF2)"
        int created
        int updated
        bool pending
        string notice
        bool deleted
    }
    MELODY {
        string id PK "32 dígitos hexadecimales"
        string owner FK "uid del dueño"
        string owner_name
        string name
        float bpm
        string notes "p:s:d p:s:d …"
        float length "pulsos"
        bool public
        int created
        int updated
        string edited_by
        bool deleted
    }
    AUTH_SESSION {
        string sid PK "hash del token"
        string id "id de Better Auth"
        string token
        string uid FK
        int expires
        int created
        int updated
        string ip
        string agent
    }
    ALIAS {
        string old_uid PK
        string uid "la cuenta nueva"
    }
```

### Usuario (`User`)

Una profesora o un alumno.

| Campo | Qué es |
| --- | --- |
| `uid` | el identificador: un hash con clave (HMAC-SHA256, 32 dígitos hexadecimales) del nombre de usuario en minúsculas. Así las claves guardadas no revelan nombres, y los nombres no distinguen mayúsculas |
| `username` | el nombre tal como se escribió al registrarse: de 3 a 32 letras, dígitos, `_`, `.` o `-`, **único en todo el sistema** |
| `role` | `teacher` o `student`, elegido al registrarse |
| `salt`, `hash` | la sal (16 bytes, 32 dígitos hexadecimales) y `sha256(sal + clave PBKDF2)` (64 dígitos), calculados por Better Auth (`web/server/auth/password.ts`). La contraseña y su clave PBKDF2 nunca se guardan |
| `created`, `updated` | milisegundos desde 1970; `updated` decide qué copia gana al sincronizar |
| `pending` | registrado mientras el PC no tenía internet: aún no se ha comprobado contra Atlas |
| `notice` | un aviso para la próxima vez que entre (por ejemplo, que su nombre estaba ocupado y ahora es otro) |
| `deleted` | lápida |

### Melodía (`Melody`)

| Campo | Qué es |
| --- | --- |
| `id` | 32 dígitos hexadecimales aleatorios |
| `owner`, `owner_name` | el `uid` y el nombre de su dueño |
| `name` | de 1 a 80 caracteres |
| `bpm` | el tempo, de 20 a 400 |
| `notes` | las notas, en texto (ver abajo) |
| `length` | la duración en pulsos |
| `public` | `false`: solo la ve su dueño; `true`: todos la ven y la editan (solo el dueño la borra o la hace privada) |
| `created`, `updated` | milisegundos; gana la edición más reciente |
| `edited_by` | el nombre de quien la guardó por última vez |
| `deleted` | lápida: una melodía borrada queda así para que el borrado llegue a las demás copias al sincronizar |

### Formato de las notas

Las notas viajan y se guardan como texto, `p:s:d` separados por espacios: la nota MIDI (0-127; 60 = Do4), el inicio y
la duración en pulsos (hasta 4 decimales). Por ejemplo, el principio del *Himno de la alegría*:

```
64:0:1 64:1:1 65:2:1 67:3:1 67:4:1 65:5:1 64:6:1 62:7:1
```

Como máximo 14 000 caracteres (unas 1000 notas), lo que cabe en un solo valor del almacén de la placa una vez
cifrado. La frecuencia de una nota MIDI `m` es `440 · 2^((m − 69) / 12)` Hz.

### Sesión (`AuthSession`)

Una sesión de Better Auth. Dura **30 días** y se renueva cada día. La guarda solo el servidor que la creó (la placa
del PC del aula, o Atlas para Vercel): **no se sincroniza**, así que un móvil entra una vez en el PC del aula y otra
en la web de Vercel.

| Campo | Qué es |
| --- | --- |
| `sid` | dónde se guarda: un hash del token (el token solo está dentro del registro cifrado) |
| `id`, `token` | el identificador y el token de Better Auth |
| `uid` | la cuenta |
| `expires`, `created`, `updated` | milisegundos |
| `ip`, `agent` | la dirección y el navegador del móvil |

### Alias

Una cuenta creada sin internet cuyo nombre ya estaba ocupado en Atlas se renombra al sincronizar (`ana` → `ana-2`).
El alias apunta del `uid` antiguo al nuevo, así que el nombre antiguo sigue sirviendo para entrar; si ahora otra
persona tiene ese nombre, la contraseña decide cuál de las dos cuentas entra.

## Cómo se guardan

Cada registro se **sella** con AES-256-GCM antes de guardarlo (`pianocore/crypto.py`): 12 bytes de *nonce* aleatorio,
el texto cifrado del JSON del registro y su etiqueta de 16 bytes, con la clave del registro (por ejemplo `u/<uid>`)
como dato asociado. Un registro copiado bajo otra clave no se abre. La placa y Atlas solo ven texto cifrado.

### En la placa

Un almacén clave-valor de bytes sobre una base de datos btree en la *flash* (`/piano.db`, `esp32/kv.py`), al que el
PC llega por MQTT (ver [Protocolos](Protocolos#el-protocolo-binario-del-almacén)):

| Clave | Valor |
| --- | --- |
| `u/<uid>` | un usuario (cifrado) |
| `m/<id>` | una melodía (cifrada) |
| `o/<uid del dueño>/<id>` | índice: las melodías de cada dueño (valor vacío) |
| `p/<id>` | índice: las melodías públicas (valor vacío) |
| `a/<uid antiguo>` | una cuenta renombrada: el `uid` nuevo (cifrado) |
| `s/<sid>` | una sesión (cifrada; `sid` = hash del token) |
| `z/<uid>/<sid>` | índice: las sesiones de cada cuenta (valor vacío) |
| `x/<nombre>` | datos internos, como la fecha de la última sincronización (cifrados) |

Los índices se quedan aunque la melodía sea una lápida, para que la sincronización encuentre los borrados. Cada placa
guarda las cuentas de su clase (todos los que han usado ese PC), sus melodías y tantas melodías públicas de otros como
le quepan, dejando siempre 64 KB libres; si se llena, crear una melodía responde 507.

### En MongoDB Atlas

La base de datos `piano` (o `MONGODB_DB`) tiene una colección por tipo de registro. Cada documento lleva su registro
cifrado en `data`; en claro solo queda lo que necesitan las consultas:

| Colección | Documento | Índices |
| --- | --- | --- |
| `users` | `{_id: uid, updated, deleted, data}` | — |
| `melodies` | `{_id: id, owner: uid, public, updated, deleted, data}` | `(owner, updated)`, `(public, updated)` |
| `aliases` | `{_id: uid antiguo, data}` (cifrado: `{"uid": nuevo}`) | — |
| `meta` | `{_id: nombre, data}` | — |
| `sessions` | `{_id: sid, user: uid, expires, data}`: las sesiones de Vercel | `user`; `expires` con TTL, que borra las caducadas |

Cada colección está tipada en el código con su `TypedDict` (`UserDoc`, `MelodyDoc`, `AliasDoc`, `MetaDoc`,
`SessionDoc`), así que el comprobador de tipos revisa cada consulta y cada escritura.

### En el navegador

La web guarda en `localStorage` (`web/src/lib/storage.ts`, validado con zod al leerlo) el token de sesión firmado
(`piano-session`), si suena en el propio dispositivo (`piano-sound`), el último modo (`piano-mode`), el borrador del
Studio (`piano-studio-draft`), si se ve su teclado (`piano-studio-kb`) y el tema (`piano-theme`). El *service worker* guarda en caché la propia web (nunca la API, Better Auth ni los ficheros de la placa).

## Sincronización

Los registros de la placa y de Atlas se sincronizan cuando el PC tiene internet y la placa responde; las reglas
(gana el más reciente, lápidas, cuentas pendientes y renombradas) están en
[Seguridad y sincronización](Seguridad-y-sincronización#sincronización-entre-una-placa-y-atlas). Las lápidas de más
de 30 días que Atlas ya tiene se borran de la placa.
