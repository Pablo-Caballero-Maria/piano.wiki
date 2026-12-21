El sistema tiene tres zonas. En el **aula**, los móviles, el PC de la profesora y la placa comparten un mismo router
WiFi. En **internet** están los servicios que el PC usa cuando tiene conexión y la web pública en Vercel. Desde
**casa**, los alumnos usan esa web y siguen la lección por Ably.

![Diagrama de arquitectura de la memoria](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/1-arquitectura.png)

## Quién hace qué

| Parte | Qué ejecuta | Responsabilidades | ¿Guarda datos? |
| --- | --- | --- | :---: |
| PC de la profesora (nodo fog) | nginx, la aplicación FastAPI (`fog/`), Better Auth (Node.js, lo arranca la aplicación) y Mosquitto | sirve la web, gestiona las entradas, lleva la clase en directo y la cola del buzzer, gobierna la placa, sincroniza, se actualiza y retransmite a Ably | ❌ |
| Placa ESP32 | el firmware MicroPython (`esp32/`) | toca el buzzer y guarda las cuentas, sesiones y melodías de la clase como bytes cifrados que no puede leer | ✅ (cifrados) |
| Vercel | la web estática + `api/index.py` + `api/auth.ts` (Better Auth) | la misma web, las mismas cuentas y la misma API REST para todos por internet, los tokens de Ably y la lista de lecciones en directo | ❌ |
| MongoDB Atlas | — | todos los registros de todas las aulas, cifrados | ✅ (cifrados) |
| Ably | — | las lecciones para los alumnos que están en casa | ❌ |
| GitHub | — | el código del que se actualizan los PC | — |
| DuckDNS y Let's Encrypt | — | el nombre público de cada aula y su certificado | — |

## Por qué un nodo fog

> [!NOTE]
> Las primeras versiones dejaban más trabajo a la placa. Primero los móviles le mandaban las notas por Bluetooth;
> después, la propia placa llegó a servir la web por su WiFi. Al añadir TLS y actualizaciones se quedaba sin
> memoria: la memoria de Python de MicroPython empieza en 56 KB, solo crece duplicándose y le quita a la WiFi y al
> TLS la que necesitan. Llevar la web, la lógica de la clase y la seguridad al PC deja en la placa un firmware
> pequeño, y el PC de la profesora ya está en el aula.

El nodo fog también hace que **la clase funcione sin internet**: los móviles, el PC y la placa solo necesitan el
router. Lo que depende de internet (sincronizar con Atlas, actualizar desde GitHub y retransmitir a Ably) se hace
cuando hay conexión.

![Módulos del sistema (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/2-modulos.png)

## Comunicación entre componentes

| Conexión | Protocolo | Qué viaja |
| --- | --- | --- |
| Móvil → PC | HTTPS, puerto 443 (nginx) | la web, Better Auth y la API REST (JSON, con el token de sesión) |
| Móvil ↔ PC | WebSocket seguro, `/ws` | la clase en directo |
| PC ↔ placa | MQTT con TLS, puerto 8883 | notas, almacén, estado y avisos de actualización |
| Placa → PC | HTTPS, puerto 443 | los ficheros de una actualización |
| Placa → PC | HTTP, puerto 80 | solo la cabecera `Date`, para la hora si el aula no tiene internet |
| PC → Atlas | MongoDB con TLS | la sincronización de registros cifrados |
| PC → Ably | HTTPS (API REST de Ably) | la clase del aula para los alumnos que están en casa |
| PC → GitHub | HTTPS (git) | las versiones nuevas del código |
| PC → DuckDNS | HTTPS | la IP del PC y el registro TXT del reto DNS |
| Casa → Vercel | HTTPS | la web y la API sobre Atlas |
| Casa ↔ Ably | WebSocket seguro | la clase en directo |

Sin cifrar solo quedan las conexiones internas del PC: de nginx a la aplicación (127.0.0.1:8080) y de la
aplicación a Mosquitto (127.0.0.1:1883). El formato de cada mensaje está en [Protocolos](Protocolos).

## La vida de una nota

```mermaid
sequenceDiagram
    autonumber
    participant T as Móvil de la profesora
    participant PC as Aplicación fog
    participant M as Mosquitto
    participant B as ESP32
    participant S as Alumnos
    participant A as Ably
    T->>T: Do5 suena primero en el propio móvil
    T->>PC: {"t": "note", "freq": 523, "midi": [72]} (WSS)
    PC->>PC: ¿quién tiene el buzzer? (lección → la profesora, o la cola)
    PC->>M: 0B 02 → piano/piano1/tone
    M->>B: MQTT con TLS
    B->>B: PWM a 523 Hz, ciclo de trabajo del 50 %
    PC->>S: teacher.note: la nota, marcada en ámbar
    PC->>A: retransmitida para los alumnos en casa
```

1. La profesora pulsa Do5 y la nota suena primero en su propio móvil.
2. El móvil envía `{"t": "note", "freq": 523, "midi": [72]}` por el WebSocket: `freq` es la frecuencia que debe
   sonar y `midi`, las notas que suenan.
3. La aplicación consulta la cola del buzzer: durante la lección lo tiene la profesora, salvo que se lo haya dado a
   un alumno.
4. Publica en `piano/piano1/tone` los bytes `0B 02`, que son 523 en *little-endian*.
5. Mosquitto los entrega a la placa por la conexión TLS.
6. La placa pone el PWM a 523 Hz con un ciclo de trabajo del 50 % y suena el buzzer.
7. La aplicación reenvía la nota a los alumnos del aula como `teacher.note`.
8. Cada alumno ve la tecla marcada en ámbar en su teclado.
9. Al mismo tiempo, el puente de Ably publica la nota en el canal de la lección para los alumnos que están en casa.

El buzzer tiene **una sola voz**. En el piano suena la última tecla pulsada. En el Studio, cuando se solapan varias
notas, la web envía su **frecuencia resultante**, la media de sus frecuencias: por la identidad
sen a + sen b = 2·cos((a−b)/2)·sen((a+b)/2), dos notas juntas suenan como una onda a la frecuencia media cuyo volumen
late a la diferencia (`web/src/lib/notes.ts`). Do4 + Mi4 + Sol4 suenan a 328 Hz.

![El viaje de una nota (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/4-una-nota.png)

## La vida de una lección

```mermaid
stateDiagram-v2
    [*] --> Libre: la clase = todos los conectados al PC
    Libre --> Cola: un alumno pide el buzzer
    Cola --> Libre: la profesora pulsa Next / la cola se vacía
    Libre --> Lección: la profesora empieza la lección (piano o Studio)
    Lección --> Lección: la profesora da el buzzer a un alumno y lo recupera
    Lección --> Libre: la profesora termina la lección
```

- **Lección de piano**: cada alumno ve las notas de la profesora en su teclado (marcas en ámbar) y en la barra de
  la clase.
- **Lección en el Studio**: los alumnos ven el *piano roll* de la profesora, en solo lectura y al compás de su
  reproducción; al terminar la lección recuperan su propia melodía.
- **Sin lección**: cualquiera pide el buzzer y espera en una cola por orden de llegada; toca el primero. Los
  profesores administran la cola (mover, quitar, *Next*).
- **Por internet**: el panel de la clase lista las lecciones en directo (las de internet y las del aula que
  retransmite su PC); por internet no hay buzzer.

## Dónde está definido cada protocolo

| Protocolo | Ficheros | Documentación |
| --- | --- | --- |
| API REST | `pianocore/api.py` (+ `fog/app.py`, `api/index.py`) | [API REST](API-REST) |
| API interna de cuentas | `pianocore/accounts_api.py` | [API REST](API-REST#api-interna-de-cuentas) |
| WebSocket de la clase | `fog/classroom.py`; en el navegador, `web/src/services/link/` | [Protocolos](Protocolos#websocket-de-la-clase) |
| MQTT PC ⇄ placa | `fog/board.py`, `esp32/app.py`; el almacén binario, `esp32/kv.py` | [Protocolos](Protocolos#mqtt-entre-el-pc-y-la-placa) |
| Registros guardados y claves | `pianocore/kv_repo.py`, `pianocore/mongo_repo.py`; sincronización, `pianocore/sync.py` | [Modelo de datos](Modelo-de-datos) |
| Ably | `pianocore/ably.py`, `fog/ably_bridge.py` | [Protocolos](Protocolos#ably-clases-por-internet) |
| Actualizaciones de la placa | `fog/updater.py`, `esp32/ota.py` | [Protocolos](Protocolos#actualizaciones) |
