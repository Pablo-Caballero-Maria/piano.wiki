## El vídeo

▶️ **[Vídeo de la demo (83 s, MP4, con subtítulos)](https://github.com/Pablo-Caballero-Maria/piano/blob/main/docs/demo/demo.mp4)**
([descarga directa](https://github.com/Pablo-Caballero-Maria/piano/raw/main/docs/demo/demo.mp4))

![Clip de la demo: una lección de piano y una lección en el Studio](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/demo/demo.webp)

La pantalla tiene tres partes:

- **a la izquierda**, el PC de la profesora (un navegador de escritorio);
- **en el centro**, el móvil de una alumna;
- **a la derecha**, la placa ESP32 y su buzzer: la frecuencia que suena, la nota más cercana, el último mensaje MQTT
  que la llevó (`piano/piano1/tone` y sus dos bytes) y las últimas notas.

Se grabó en la web, con la aplicación del PC y una **placa simulada** (`uv run python -m fog demo --fresh`). La placa
simulada ejecuta el código real del almacén de la placa (`esp32/kv.py`) y recibe del PC exactamente lo que recibiría
la placa por MQTT; el panel de la derecha dibuja las frecuencias que el PC le publica. Profesora y alumna son dos
navegadores independientes (Chrome, dirigido con Playwright).

## Escena a escena

| Segundo | Qué pasa |
| ---: | --- |
| 0 | El PC de la profesora y el móvil de la alumna abren la web del aula; la placa está en línea y en silencio. |
| 6 | La profesora crea su cuenta de **profesora**. La contraseña no sale del navegador: se envía una clave PBKDF2. |
| 11 | La alumna crea la suya desde el móvil. Las dos ven *In class · board online*. |
| 16 | La profesora abre el panel de la clase, ve a la alumna y pulsa **Start the lesson** (lección de piano). |
| 20 | La profesora toca el *Himno de la alegría* con el teclado del ordenador. Cada nota llega al buzzer (el panel enseña su frecuencia y los bytes MQTT, por ejemplo `4A 01` para 330 Hz) y se marca **en ámbar** en el teclado de la alumna. |
| 30 | Termina la lección de piano. En el Studio, la profesora escribe la melodía en el *piano roll*, terminada en un acorde Do-Mi-Sol, y le pone nombre. |
| 42 | Empieza la lección en el Studio: el móvil de la alumna pasa solo al Studio y muestra el *piano roll* de la profesora **en solo lectura**, siguiendo su reproducción al mismo compás. |
| 52 | El acorde: el buzzer tiene una sola voz, así que el Studio le envía la **frecuencia resultante**, la media de las tres notas: **328 Hz**. |
| 57 | La profesora guarda la melodía como **pública**. |
| 60 | Termina la lección y la alumna recupera su propia melodía. |
| 64 | Sin lección, la alumna **pide el buzzer** (*Ask for the buzzer*) y toca desde su móvil: ahora el buzzer suena con lo que toca ella. |
| 70 | La profesora ve en su panel quién tiene el buzzer, la cola y qué está tocando cada alumno (*Piano · playing E4*). |

## Capturas

| | |
| :---: | :---: |
| ![Una lección de piano](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/leccion-piano.webp) | ![Una lección en el Studio, con el acorde](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/leccion-studio.webp) |
| **Lección de piano**: la profesora toca Mi4, la alumna lo ve en ámbar y el buzzer suena a 330 Hz | **Lección en el Studio**: la alumna sigue el *piano roll* en solo lectura; el acorde suena a 328 Hz |
| ![La cola del buzzer](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/cola-buzzer.webp) | ![Crear una cuenta](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/registro.webp) |
| **La cola del buzzer**: la alumna lo tiene; la profesora ve la cola y lo que toca | **Registro**: profesor o alumno, usuario y contraseña |

## Con el hardware real

El sistema se comprobó con el hardware real el **18 de noviembre de 2026**, con la zona WiFi de un móvil Android
(puesta en 2,4 GHz) haciendo de router del aula:

- la instalación completa en el portátil de pruebas (Arch Linux): paquetes, web, `.env`, `deploy/setup.sh` (DuckDNS,
  certificado de Let's Encrypt con reto DNS, Mosquitto con TLS en el 8883, usuarios y ACL, nginx con HTTPS y el
  servicio `piano-fog`) y la placa por USB;
- la placa con el firmware nuevo: sus 18 tests pasan en la propia placa; se conecta a la WiFi y al Mosquitto del PC
  por TLS (comprobando el certificado de Let's Encrypt) y se sincroniza con Atlas a través del PC;
- tres actualizaciones de la placa por WiFi hechas por el PC (descarga, hashes de git, tests en la placa y reinicio);
- una clase con dos móviles (una cuenta de profesora y otra de alumno) en `https://piano-esp32.duckdns.org`, con el
  buzzer sonando y una melodía guardada en un móvil y abierta en el otro.

Antes se habían comprobado de extremo a extremo la web de Vercel con Atlas y Ably (dos navegadores: registro y
entrada, lección en directo listada y seguida, notas en tiempo real, presencia, lección en el Studio y melodía pública)
y una clase del aula seguida desde casa (`fog demo --cloud`).

## Reproducir la demo

Con la web compilada (`./install.sh`, o `npm ci` y `npm run build` en `web/`):

```sh
uv run python -m fog demo     # http://localhost:8080
```

Se abre en dos perfiles del navegador del mismo PC (la demo solo escucha en 127.0.0.1): uno crea una cuenta de
profesora y otro de alumno. Las notas del buzzer aparecen en el log de la demo (`Buzzer: 523 Hz`).
