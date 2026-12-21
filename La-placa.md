![Hardware (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/3-hardware.png)

## Hardware

- **Placa**: una placa de desarrollo ESP32 (módulo ESP32-WROOM) con **MicroPython 1.29** (versión `ESP32_GENERIC`),
  4 MB de *flash* (unos 2 MB libres) y WiFi de 2,4 GHz. Se conecta al PC por USB (convertidor CP2102,
  `/dev/ttyUSB0`) solo para instalar el firmware la primera vez y para ver lo que imprime; después todo va por WiFi.
  El instalador no graba MicroPython: hay que hacerlo antes (micropython.org/download/ESP32_GENERIC).
- **Buzzer**: un módulo de buzzer **pasivo** de tres pines (bobina magnética de unos 20-40 Ω). La placa lo hace sonar
  con PWM a la frecuencia de la nota y un ciclo de trabajo del **50 %**, que es lo más alto que suena (al 100 % solo
  hace clic).
- **LED**: el integrado, en el GPIO 2, se queda encendido mientras la placa está conectada al PC.

## Conexiones

| Pin del buzzer | ESP32 |
| --- | --- |
| **S** (señal) | **D33** (GPIO 33) |
| **−** | **GND** |
| central | **3V3** |

> [!WARNING]
> En las pruebas, la placa iba suelta en la protoboard y el buzzer se callaba tras una o dos notas: D33 y GND perdían
> el contacto con cualquier vibración. Hay que encajarla bien o soldar los cables a sus pines.

## Firmware (`esp32/`)

| Módulo | Papel |
| --- | --- |
| `main.py` | el arranque, la vuelta atrás de una versión mala y el modo actualización |
| `app.py` | WiFi, hora, conexión con el broker y los temas MQTT: notas, peticiones al almacén, avisos de actualización |
| `mqtt.py` | **un cliente MQTT 3.1.1 propio sobre TLS** (MicroPython no trae ninguno), con *last will* y pings |
| `kv.py` | el almacén clave-valor sobre una base btree en la *flash*, con bytes **cifrados** opacos |
| `tone.py` | el buzzer y los pitidos |
| `ota.py` · `updater.py` | las actualizaciones por WiFi, con una petición HTTPS propia que comprueba el certificado (el `requests` de MicroPython no lo hace) |
| `config.py` | `/config.json`, que escribe `tools/board.py setup` a partir de `.env` |

El detalle de cada módulo está en [Módulos](Módulos#esp32-el-firmware-de-la-placa); los temas MQTT y el protocolo del
almacén, en [Protocolos](Protocolos#mqtt-entre-el-pc-y-la-placa).

## Cómo arranca

1. Al recibir corriente, MicroPython ejecuta `main.py`, que primero comprueba si debe deshacer una actualización.
2. `app.py` se conecta a la WiFi del aula. Si no puede, su log dice por qué: contraseña incorrecta, red fuera de
   alcance (también lo parece una red de 5 GHz) o red llena (las zonas WiFi de los móviles admiten pocos
   dispositivos).
3. Pone la hora, porque TLS comprueba las fechas de los certificados: por NTP o, si el aula no tiene internet, con la
   cabecera `Date` del puerto 80 del PC.
4. Se conecta al broker del PC por TLS, comprobando el certificado con las raíces de Let's Encrypt de `esp32/ca.pem`.
   Si se pierde la WiFi o el PC, reintenta cada pocos segundos, indefinidamente.

## Pitidos de estado

| Sonido | Significado |
| --- | --- |
| Do6-Mi6-Sol6 | ha arrancado |
| Sol6-Do7 | se ha conectado con el PC |
| Do7-Sol6 | ha perdido la conexión |

## Actualizaciones por WiFi

Cuando una versión nueva cambia los ficheros de la placa, el PC le envía `piano/<id>/ota`. La placa reinicia en modo
actualización (solo corre `ota.py`, para que el TLS tenga memoria), descarga del PC los ficheros que cambian,
comprueba el hash de git de cada uno, **ejecuta sus propios tests** sobre el código nuevo y solo lo instala si pasan
todos. Una versión nueva que se cuelga 3 veces antes de conectar con el PC, o una instalación cortada por un apagón,
se deshace (`esp32/main.py`). El diagrama completo está en [Protocolos](Protocolos#actualizaciones).

## Memoria

La memoria de Python de MicroPython 1.29 empieza en **56 KB** y solo puede crecer duplicándose, a costa de la memoria
de C que necesitan la WiFi y el TLS; además, compilar ficheros `.py` grandes en la placa la fragmenta. Por eso el
firmware es pequeño: sin Bluetooth ni servidor web (eso lo hace el PC), y solo guarda bytes cifrados. El almacén
responde como mucho 12 KB por mensaje y usa páginas de btree de 1 KB para que su caché ocupe poco.

## Órdenes

```sh
./install.sh board              # lo mismo que la siguiente, tras comprobar el acceso al puerto USB
uv run tools/board.py setup     # USB: firmware + sus tests + /config.json desde .env; pasa los tests y reinicia
uv run tools/board.py test      # los tests de la placa, en la placa
uv run tools/board.py log       # lo que imprime (Ctrl-] para salir)
```

Los ficheros `boot.py` y `blink.py` que traía la placa se conservan.
