> [!TIP]
> Esta página es el camino corto y lo que pasa detrás de cada paso. Las órdenes están también en el
> [README](https://github.com/Pablo-Caballero-Maria/piano#puesta-en-marcha).

## Qué hace falta

- [ ] Un PC con Linux y systemd (Arch, Debian/Ubuntu o Fedora) para la profesora
- [ ] Un router WiFi de **2,4 GHz** en el aula, a ser posible con internet, que solo pida contraseña (WPA2)
- [ ] Una ESP32 con **MicroPython 1.29** y un buzzer pasivo en el GPIO 33 (ver [La placa](La-placa))
- [ ] Un nombre y un token de **DuckDNS** para esta aula (cada aula el suyo): en duckdns.org, se entra, se añade un nombre y se copia el token
- [ ] Para unirse a un sistema que ya existe: `PIANO_DATA_KEY`, `MONGODB_URI` y `ABLY_API_KEY` de quien lo administra

> [!IMPORTANT]
> La red de la universidad (eduroam) no sirve: pide usuario y contraseña, que la ESP32 no maneja, y aísla a los
> dispositivos entre sí, así que la placa no vería el PC. Para las pruebas se usó la zona WiFi de un móvil Android
> puesta en 2,4 GHz.

## Instalar

En el PC, como usuario normal (no con sudo):

```sh
git clone https://github.com/Pablo-Caballero-Maria/piano.git && cd piano
./install.sh            # todo; se puede repetir sin problema
./install.sh board      # después, cuando la placa esté conectada por USB
./install.sh config     # cambiar una respuesta (.env) y luego ./install.sh otra vez
```

```mermaid
flowchart TD
    A["./install.sh"] --> B["instala lo que falte<br/>nginx · mosquitto · certbot · curl · uv<br/>(preguntando antes)"]
    B --> C["el Python de la aplicación y la web<br/>(Node.js del grupo web de uv)"]
    C --> D["tools/configure.py<br/>rellena .env (permisos 600)"]
    D --> E["sudo deploy/setup.sh"]
    E --> E1["DuckDNS → la dirección del PC en el aula"]
    E --> E2["certificado de Let's Encrypt<br/>(reto DNS a través de DuckDNS)"]
    E --> E3["Mosquitto: 1883 en local, 8883 con TLS<br/>un usuario y una ACL por placa"]
    E --> E4["nginx: HTTPS en el 443"]
    E --> E5["el servicio piano-fog de systemd"]
    E --> F["opcional: entrar en la WiFi del aula al arrancar<br/>y seguir funcionando con la tapa cerrada"]
    F --> G["instala la placa si está conectada"]
    G --> H["uv run python -m fog check"]
```

Detalles de cada paso:

1. **Paquetes**: nginx, Mosquitto, certbot, curl y uv, preguntando antes de instalar nada.
2. **Aplicación y web**: el Python de la aplicación (`uv sync`) y la compilación de la web con el Node.js que instala
   uv (el grupo `web` de `pyproject.toml`), para que todos los PC usen la misma versión.
3. **`.env`**: `tools/configure.py` pregunta lo necesario (la tabla de abajo).
4. **`sudo deploy/setup.sh`** apunta el nombre DuckDNS a la dirección del PC **en el aula** (los móviles lo alcanzan en
   el router); obtiene un certificado de Let's Encrypt con un reto DNS a través de DuckDNS (funciona aunque la
   dirección sea privada) y activa su renovación (el temporizador de certbot de la distribución, o uno propio);
   configura Mosquitto (el puerto 1883 en local para la aplicación, el 8883 con TLS para las placas, un usuario por
   placa que solo puede usar sus temas) y nginx (HTTPS en el 443 delante de la aplicación, que lo sirve todo: el
   repositorio está en una carpeta personal que nginx no puede leer); e instala la aplicación como el servicio
   `piano-fog` (se reinicia si falla y tras las actualizaciones). Genera las contraseñas de MQTT.
5. **Opciones**: que el PC entre en la WiFi del aula al arrancar (una vez que el PC se ha conectado a ella de la forma
   habitual: conserva esa conexión, cuya contraseña funciona, y avisa si la de `.env` es distinta) y que siga
   funcionando con la tapa cerrada mientras esté enchufado.
6. **La placa**, si está conectada por USB: copia el firmware, sus tests y `/config.json`, pasa los tests en la placa
   y la reinicia.
7. **Comprobación**: `uv run python -m fog check` revisa `.env` y lo que se alcanza (broker, Atlas, Ably, DuckDNS).

Los logs del servicio: `journalctl -u piano-fog -f`.

## `.env`

| Variable | Qué es |
| --- | --- |
| `PIANO_DATA_KEY` | la **clave del sistema**: la misma en todos los PC de profesores y en Vercel. Hay que conservarla: los datos cifrados con una clave perdida se pierden. Si se deja vacía, el instalador crea un sistema nuevo |
| `PIANO_BOARD_ID` · `PIANO_PUBLIC_URL` | la placa de esta clase (`piano1`) y su nombre público (por defecto `https://<DUCKDNS_DOMAIN>.duckdns.org`) |
| `DUCKDNS_DOMAIN` · `DUCKDNS_TOKEN` | el nombre y el token de esta aula |
| `WIFI_SSID` · `WIFI_PASSWORD` | el router del aula (la placa y el PC se conectan a él) |
| `MQTT_FOG_PASSWORD` · `MQTT_BOARD_PASSWORD` | las genera `setup.sh` si están vacías |
| `MONGODB_URI` · `ABLY_API_KEY` | opcionales: sin ellas la clase funciona solo sin conexión con la nube |
| `PIANO_SERVER_IP` | opcional: la placa se conecta a esta IP sin resolver el nombre, cuando el router no puede |
| `PIANO_AUTO_UPDATE` · `PIANO_UPDATE_EVERY_S` · `PIANO_SYNC_EVERY_S` | opcionales: `0` desactiva las actualizaciones; los intervalos de actualización (3600 s) y de sincronización (300 s) |

> [!CAUTION]
> `.env` **nunca** debe subirse al repositorio: es público. El escaneo de secretos con protección al hacer *push* está
> activado como red de seguridad.

## Otro profesor

Los mismos pasos, en su propio PC. Lo que necesita antes (el instalador lo pregunta):

- **su propio nombre DuckDNS**: cada aula necesita uno distinto;
- para unirse a este sistema (las mismas cuentas, melodías públicas y web): `PIANO_DATA_KEY`, `MONGODB_URI` y
  `ABLY_API_KEY` de quien lo administra. Para empezar un sistema aparte: dejar la clave vacía (se crea una nueva) y
  usar su propio clúster de Atlas, su aplicación de Ably y su proyecto de Vercel;
- un router en el aula (con internet, a ser posible) y su nombre y contraseña de WiFi;
- una ESP32 con MicroPython 1.29 y un buzzer pasivo en el GPIO 33;
- después, crear su cuenta de profesor en la web.

## Vercel y Ably (el sistema por internet)

- **Vercel** compila la web (`npm ci` y `npm run build` en `web/`, ver `vercel.json`) y sirve `web/out` junto a dos
  funciones: `api/index.py` (la API sobre Atlas, la API de cuentas, `/api/ably/token` y `/api/live`) y `api/auth.ts`
  (Better Auth). Se despliega desde GitHub con cada *push* a `main`. Configuración: el directorio raíz es la raíz del
  repositorio, y las variables de entorno son `PIANO_DATA_KEY` (la misma que en los PC), `MONGODB_URI` y
  `ABLY_API_KEY`. El secreto de Better Auth se deriva de la clave del sistema. En las *previews*, que Vercel protege,
  Better Auth reenvía en sus llamadas internas el pase de la propia petición (la cookie `_vercel_jwt` o la cabecera de
  *bypass*).
- **Ably**: una aplicación (`piano-esp32`) con una clave de servidor con permisos de publicar, suscribirse, presencia
  y metadatos de canal; está en `ABLY_API_KEY`. La aplicación exige clientes identificados en los canales de lección.

## Funcionamiento autónomo

Después de instalarlo, el PC y la placa no necesitan nada más, tampoco tras un reinicio o tras llevarse el PC a casa y
volver:

| Cuándo | Qué pasa |
| --- | --- |
| al arrancar el PC | nginx, Mosquitto y `piano-fog` se ponen en marcha sin que nadie inicie sesión; systemd reinicia el que falle |
| al dar corriente a la placa | se conecta a la WiFi del aula y reintenta hasta alcanzar el PC (si el aula no tiene internet, toma la hora del PC) |
| en cualquier red | el nombre DuckDNS sigue a la dirección del PC en menos de 30 s |
| cada hora, con internet | el PC prueba el commit más reciente en un *worktree* aparte y solo cambia a él si todo pasa; renueva el certificado cuando toca |
| en la siguiente clase | la placa se actualiza por WiFi |
| PC con internet **y** placa | se sincroniza con Atlas |
| en casa | el PC no tiene la placa (*board offline*): se usa la web de Vercel |

![Actualizaciones (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/5-actualizaciones.png)

**Condiciones**: el PC debe entrar en la red del aula al arrancar (la opción de WiFi del instalador, o un cable
Ethernet) y no debe suspenderse (la opción de la tapa; la suspensión automática de un sobremesa, si la tiene, debe
estar desactivada). Los móviles encuentran el nombre a través del DNS público, así que el router del aula necesita
internet. Si no lo tiene, o si bloquea los nombres públicos que apuntan a direcciones privadas (*protección contra DNS
rebinding*), hay que reservar la dirección del PC en el router (DHCP), añadir allí una entrada DNS local para el
nombre y poner `PIANO_SERVER_IP` en `.env` antes de `./install.sh board`, para que la placa no use DNS.

## Sin el hardware

| Orden | Qué se obtiene |
| --- | --- |
| `uv run python -m fog demo` | la aplicación del PC entera con una **placa simulada** en http://localhost:8080 (`--port N`, `--fresh` para una placa vacía que se borra al terminar) |
| `uv run python -m fog demo --cloud` | lo mismo, sincronizado con el Atlas y el Ably reales de `.env` |
| `uv run tools/fake_board.py` | una placa de mentira en una instalación real, conectada a Mosquitto (127.0.0.1:1883, o `--tls` en el 8883 como la real), que toca el buzzer por el altavoz del portátil |

## Deshacerlo

```sh
sudo deploy/uninstall.sh   # servicios, certificado y configuración (conserva los paquetes, el repositorio, .env, el nombre DuckDNS y la placa)
```
