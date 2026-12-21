El código está en un solo repositorio, en cuatro partes principales: el **núcleo compartido** (`pianocore/`), la
**aplicación del PC** (`fog/`), el **firmware de la placa** (`esp32/`) y la **web** (`web/`). Las funciones de Vercel
(`api/`) usan el mismo núcleo con Atlas en lugar de la placa. Cada módulo empieza con un comentario o *docstring*
que explica qué hace y por qué.

![Módulos del software y cómo se comunican (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/2-modulos.png)

## `pianocore/`: el núcleo compartido

Las reglas que aplican igual el PC y Vercel, para que una cuenta o una melodía se comporten igual en el aula y por
internet. Python 3.12, sin estado global: cada servidor crea su `Service` con su repositorio.

| Módulo | Qué hace |
| --- | --- |
| `crypto.py` | La clave del sistema y lo que se deriva de ella con HKDF-SHA256: la clave AES-256-GCM de los registros (`seal` / `open`, con la clave del registro como dato asociado), el hash con clave de los nombres de usuario (`user_id`), el secreto de Better Auth y el token de la API interna de cuentas. `new_system_key()` crea una clave nueva. |
| `models.py` | Los registros `User`, `Melody` y `AuthSession` (*dataclasses*) y la validación de lo que envían los clientes: nombres de usuario (3-32 letras, dígitos, `_`, `.` o `-`), papeles (`teacher` / `student`), melodías (nombre de 1 a 80 caracteres, tempo de 20 a 400 BPM, unas 1000 notas como máximo). Ver [Modelo de datos](Modelo-de-datos). |
| `repo.py` | La interfaz `Repo` que implementa cada almacén (usuarios, melodías, alias, sesiones, metadatos), y `MemoryRepo` para los tests. |
| `kv_repo.py` | `KVRepo`: los registros en un almacén clave-valor de bytes, la *flash* de la placa a la que el PC llega por MQTT. Define la disposición de las claves (`u/…`, `m/…`, índices…). |
| `mongo_repo.py` | `MongoRepo`: los registros en MongoDB Atlas, con un `TypedDict` por colección (`users`, `melodies`, `aliases`, `meta`, `sessions`) y los índices que necesitan las consultas. |
| `service.py` | `Service`: las reglas de las melodías (el dueño ve y edita las suyas; todos ven y editan las públicas; solo el dueño borra o cambia la visibilidad; borrar deja una lápida) y el acceso a las cuentas. Comprueba que la placa tenga sitio (507 si está llena). |
| `accounts.py` | `Accounts`: las reglas de las cuentas detrás de Better Auth. Nombres únicos en todo el sistema (comprobados contra Atlas si hay internet; si no, la cuenta queda *pendiente*), gente de otras clases que entra en este PC (su cuenta se copia a la placa), cuentas renombradas que siguen entrando con su nombre antiguo y sesiones. |
| `accounts_api.py` | La API interna de cuentas que llama el almacén de Better Auth (`/internal/accounts` en el PC, `/api/internal/accounts` en Vercel), protegida con el token interno. Ver [API REST](API-REST#api-interna-de-cuentas). |
| `auth.py` | `SessionReader`: comprueba el token de sesión firmado de Better Auth (firma HMAC-SHA256, que la sesión exista y no haya caducado, que la cuenta siga existiendo). `session_id()` da la clave bajo la que se guarda una sesión. |
| `api.py` | El *router* de FastAPI de la API REST (`/api/me`, `/api/melodies…`) y la traducción de errores a `{"error": …}`. |
| `sync.py` | La sincronización entre una placa y Atlas: usuarios (gana el más reciente; las cuentas pendientes se confirman o se renombran), melodías en los dos sentidos, lápidas y limpieza. Ver [Seguridad y sincronización](Seguridad-y-sincronización#sincronización-entre-una-placa-y-atlas). |
| `ably.py` | Ably por su API REST: el nombre de los canales (`class:<profesor>`), las peticiones de token firmadas con permisos según el papel, publicar, la presencia y la lista de lecciones en directo. |
| `errors.py` | `ServiceError`: un error con su código HTTP y un mensaje para el usuario. |

## `fog/`: la aplicación del PC de la profesora

Una aplicación FastAPI (`uv run python -m fog`) que corre como el servicio `piano-fog` de systemd detrás de nginx.
`create_app()` une las piezas y arranca las tareas de fondo (MQTT, internet, sincronización, actualizaciones,
DuckDNS y Ably).

| Módulo | Qué hace |
| --- | --- |
| `__main__.py` | La línea de órdenes: `serve` (el servidor, por defecto), `demo` (con una placa simulada; `--cloud`, `--port N`, `--fresh`), `keygen` (una clave del sistema nueva) y `check` (comprueba `.env` y lo que se alcanza: broker, Atlas, Ably, DuckDNS). |
| `app.py` | Las rutas: la API REST compartida (con los datos en la placa), `/api/config`, `/api/status` y `/api/update` (solo profesores), el WebSocket `/ws`, el reenvío a Better Auth, la API interna de cuentas, los ficheros de la placa (`/board/<sha>/…`) y la web. |
| `settings.py` | La configuración, desde las variables de entorno o el fichero `.env` (ver [Instalar un aula](Instalar-un-aula#env)). |
| `classroom.py` | La clase en directo: quién está y qué hace cada uno, la lección (piano o Studio), las notas y el Studio de la profesora, la cola del buzzer y los avisos a cada móvil. Ver [Protocolos](Protocolos#websocket-de-la-clase). |
| `buzzer_queue.py` | Quién toca el buzzer, sin E/S: la profesora en directo (o el alumno al que se lo da) o, sin lección, una cola por orden de llegada que administran los profesores. |
| `board.py` | `BoardLink`: el enlace MQTT con la placa (aiomqtt). Notas, peticiones binarias al almacén (con reintentos y una petición a la vez), estado, log y avisos de actualización. Si la placa no responde, `BoardOffline` (503). |
| `simboard.py` | Una placa simulada dentro del proceso: el código real del almacén de la placa (`esp32/kv.py`) ejecutado en CPython, conectado directamente a `BoardLink`, sin broker. La usan los tests y `fog demo`. |
| `auth_server.py` | Better Auth en el PC: arranca su servidor (`web/out/_server/auth.mjs`) con el Node.js de uv en un puerto libre de 127.0.0.1, lo reinicia si se para y le reenvía `/api/auth/*` con la dirección real de cada móvil. |
| `security.py` | Las cabeceras de seguridad de cada respuesta, leídas de `web/out/_server/headers.json` (y releídas tras una actualización). |
| `website.py` | La web estática: compilarla (`npm ci`, `npm run build`) aparte e instalarla de golpe, para que los móviles nunca vean una web a medio compilar. |
| `sync_service.py` | Ejecuta la sincronización con Atlas cada 5 minutos (`PIANO_SYNC_EVERY_S`) y 10 s después de cada cambio, siempre que haya internet y la placa responda. |
| `updater.py` | Actualiza el PC desde GitHub cada hora (`PIANO_UPDATE_EVERY_S`): prueba el commit nuevo en un *worktree* aparte con todos los tests, avanza solo si pasan, instala la web nueva y reinicia el servicio; después pide a la placa que se actualice si su firmware ha cambiado. |
| `internet.py` | Comprueba cada 30 s si hay internet y mantiene el nombre DuckDNS del aula apuntando a la IP del PC en la red del aula. |
| `ably_bridge.py` | Retransmite la lección del aula a Ably (sin frenar la clase: guarda solo el último mensaje de cada tipo mientras espera) y consulta cada 5 s quién la sigue desde casa. |

## `esp32/`: el firmware de la placa

MicroPython 1.29 en una ESP32. Pequeño a propósito (ver [La placa](La-placa#memoria)).

| Módulo | Qué hace |
| --- | --- |
| `main.py` | El arranque: deshace una actualización cortada o una versión nueva que se cuelga (`updater.boot_check()`), entra en modo actualización si el PC lo pidió y, si no, lanza `app.py`. Si la aplicación falla, guarda el error y reinicia a los 5 s. |
| `app.py` | Se conecta a la WiFi del aula (y explica por qué falla, si falla), pone la hora (NTP, o la cabecera `Date` del puerto 80 del PC sin internet), conecta con el broker por TLS y atiende los temas MQTT. Reintenta indefinidamente. |
| `mqtt.py` | Un cliente MQTT 3.1.1 propio sobre TLS (MicroPython no trae ninguno), con *last will*, *keep-alive* y suscripciones. |
| `kv.py` | El almacén clave-valor sobre una base de datos btree en la *flash* (`/piano.db`) y su protocolo binario. Solo guarda bytes opacos. |
| `tone.py` | El PWM del buzzer (50 % de ciclo de trabajo) y los pitidos de estado. |
| `config.py` | Lee `/config.json` (identificador de la placa, WiFi, servidor e IP opcional, puerto y usuario MQTT, pines del buzzer y del LED), que escribe `tools/board.py setup` a partir de `.env`. |
| `updater.py` | La versión instalada y la contabilidad de las actualizaciones: pedirlas, darlas por buenas al conectar con el PC (`mark_good()`) y la vuelta atrás. |
| `ota.py` | El modo actualización: descarga del PC el manifiesto y los ficheros que cambian con una petición HTTPS propia que comprueba el certificado, verifica sus hashes de git, ejecuta los tests de la placa y la instala. |
| `ca.pem` | Las raíces de Let's Encrypt con las que la placa comprueba el certificado del broker y del PC. |

## `api/`: las funciones de Vercel

| Fichero | Qué hace |
| --- | --- |
| `index.py` | FastAPI en Python: la misma API REST sobre Atlas, la API interna de cuentas (`/api/internal/accounts`), `/api/config`, `/api/ably/token` y `/api/live`. Variables: `PIANO_DATA_KEY`, `MONGODB_URI`, `ABLY_API_KEY` (y opcionalmente `MONGODB_DB`). |
| `auth.ts` | Better Auth como función de Node.js en `/api/auth/*`; su almacén llama a la API interna de cuentas del mismo dominio. |

## `web/`: la web

Next.js 16 (App Router) en TypeScript 6, con Tailwind CSS 4, compilado como exportación estática (`web/out`). La
estructura y las convenciones están en [La web](La-web) y en [`web/README.md`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web/README.md).

| Carpeta | Qué contiene |
| --- | --- |
| `src/app` | el layout raíz, la única página, la ruta del *service worker* y `globals.css` (solo configuración de Tailwind) |
| `src/components` | los componentes de React: la aplicación, el piano, el teclado, el Studio, el panel de la clase y los diálogos |
| `src/lib` | lógica pura: notas y frecuencia resultante, formato de las melodías, línea de tiempo, deshacer, teclado, stores, tema, zod, cabeceras de seguridad |
| `src/services` | el cliente REST y la sesión, las cuentas (cliente de Better Auth), el enlace con la clase (`link/`: WebSocket o Ably) y el sonido |
| `src/state` | la clase tal como la ve la página, los avisos y los diálogos |
| `src/studio` | el motor del *piano roll* (fuera de React) |
| `src/sw` | el *service worker* (Serwist) |
| `src/worker` | el Web Worker en segundo plano (Comlink): la clave PBKDF2 y la línea de tiempo de la reproducción |
| `server/auth` | el servidor de Better Auth: configuración, adaptador, almacén, claves, hash de contraseñas y puntos de entrada para el PC y Vercel |
| `scripts` | empaquetar Better Auth para el PC y escribir las cabeceras de seguridad |
| `tests`, `e2e` | Vitest (unitarios y de componentes) y Playwright (extremo a extremo) |

## `tools/`: herramientas

| Fichero | Qué hace |
| --- | --- |
| `board.py` | Instalar la placa por USB con mpremote (`setup`: firmware, tests y `/config.json`; `test`: los tests en la placa; `log`: lo que imprime). |
| `configure.py` | Las preguntas que rellenan `.env` (las hace `install.sh`). |
| `fake_board.py` | Una placa de mentira para una instalación real: el firmware en el PC, conectado a Mosquitto, que toca el buzzer por el altavoz. |
| `sim/` | Sustitutos de los módulos de MicroPython (`btree`, `machine`, `network`; `upy.py` los instala) para ejecutar el código de la placa en CPython. |

## `deploy/`: la instalación del PC

| Fichero | Qué hace |
| --- | --- |
| `setup.sh` | La configuración única del PC (se puede repetir): DuckDNS, el certificado, Mosquitto, nginx y el servicio. La ejecuta `install.sh`. |
| `uninstall.sh` | Deshace `setup.sh`. |
| `nginx.conf` | HTTPS en el puerto 443 delante de la aplicación (127.0.0.1:8080), incluido el WebSocket. |
| `mosquitto.conf`, `mosquitto.acl` | El broker: el puerto 1883 solo en local para la aplicación, el 8883 con TLS para las placas, sin conexiones anónimas y con un usuario y unos temas por placa. |
| `piano-fog.service` | El servicio de systemd de la aplicación (se reinicia si falla y tras una actualización). |
| `certbot-duckdns-auth.sh`, `certbot-duckdns-cleanup.sh` | El reto DNS-01 de Let's Encrypt a través del registro TXT de DuckDNS. |
| `certbot-deploy.sh` | Tras cada renovación: copia el certificado para Mosquitto y recarga nginx y Mosquitto. |

## `tests/`

| Carpeta | Qué prueba |
| --- | --- |
| `tests/core/` | el núcleo: cifrado, modelos, cuentas, sesiones, servicio, repositorios, sincronización, la API y la función de Vercel; `test_mongo.py` contra un MongoDB real |
| `tests/fog/` | la aplicación del PC de extremo a extremo, la clase, la cola, el enlace con la placa, Better Auth, la web y las actualizaciones contra repositorios de git temporales |
| `tests/board/` | el firmware, compatible con MicroPython: pytest lo ejecuta en el PC y la placa sobre sí misma (`testrunner.py`) |
| `tests/tools/` | las herramientas de instalación |
| `tests/test_integration.py` | el firmware y el enlace del PC a través de un broker MQTT real (amqtt) |
| `tests/test_scripts.py` | que los scripts de shell son bash válido y que se rellenan todos los `@MARCADORES@` de las plantillas de `deploy/` |
