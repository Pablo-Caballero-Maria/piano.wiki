Cómo hablan entre sí las partes del sistema. Las conexiones y sus puertos están resumidos en
[Arquitectura](Arquitectura#comunicación-entre-componentes); la API REST, en [API REST](API-REST).

## WebSocket de la clase

Cada móvil del aula mantiene abierto un WebSocket seguro con el PC (`wss://<aula>/ws`) mientras está en la clase
(`fog/app.py`, `fog/classroom.py`; en el navegador, `web/src/services/link/`). Los mensajes son JSON de la forma
`{"t": tipo, …}`.

**Conexión.** El primer mensaje del móvil, antes de 10 s, es `{"token": "<token de sesión>", "mode": "piano" |
"studio"}`. Si no llega, el PC cierra con el código **4400**; si el token no es válido, envía `{"t": "error",
"message": "Log in to join the class"}` y cierra con **4401**. Si es válido, el móvil entra en la clase y recibe
`welcome`. La clase es simplemente todos los que están conectados al PC en ese momento.

### Del móvil al PC

| Tipo | Quién | Campos | Qué hace |
| --- | --- | --- | --- |
| `activity` | cualquiera | `{mode, notes, detail}` | qué está haciendo: modo (`piano` / `studio`), notas que suenan (MIDI) y un detalle (por ejemplo, la melodía que edita); los profesores lo ven en su panel |
| `note` | cualquiera | `{freq, midi}` | lo que está tocando: la frecuencia en Hz y las notas MIDI (hasta 16). Llega al buzzer solo si quien la envía lo tiene; las de una profesora en directo van además a todos los alumnos |
| `live` | profesor | `{on, mode}` | empezar (`on: true`) o terminar la lección, en modo `piano` o `studio` |
| `studio` | profesor | `{melody, playhead, playing}` | el *piano roll* de la lección: la melodía (`{name, bpm, notes}`), la posición del cursor y si está sonando |
| `queue.join` / `queue.leave` | cualquiera | — | pedir el buzzer / dejarlo o salir de la cola |
| `queue.grant` | profesor | `{user}` | dar el buzzer a un alumno durante la lección |
| `queue.revoke` | profesor | — | recuperarlo |
| `queue.move` | profesor | `{user, to}` | mover a alguien en la cola |
| `queue.remove` | profesor | `{user}` | quitar a alguien de la cola |
| `queue.next` | profesor | — | pasar el turno al siguiente |

### Del PC al móvil

| Tipo | A quién | Campos |
| --- | --- | --- |
| `welcome` | al entrar | `{you, lesson, buzzer, board, studio}`, y `people` si es profesor: todo el estado de la clase |
| `people` | profesores | `{people: [{id, name, role, mode, notes, detail, since, remote}]}`: quién está y qué hace; `remote: true` para los que siguen la lección desde casa por Ably |
| `lesson` | todos | `{live, mode}`: la profesora que está dando la lección (o `null`) y en qué modo |
| `teacher.note` | alumnos | `{freq, midi}`: lo que toca la profesora en directo |
| `teacher.studio` | alumnos | `{melody, playhead, playing}`: el *piano roll* de la profesora |
| `buzzer` | todos | `{holder, live, granted, queue}`: quién toca el buzzer, la profesora en directo, el alumno al que se lo ha dado y la cola en orden |
| `board` | todos | `{online, version, free}`: si la placa está conectada |
| `error` | quien lo provocó | `{message}`: por ejemplo, un alumno que intenta una orden de profesor |

Las reglas del buzzer están en `fog/buzzer_queue.py`: mientras una profesora está en directo, el buzzer toca lo
suyo salvo que se lo dé a un alumno; sin lección, toca el primero de la cola. Cuando cambia quien lo tiene, el PC
manda primero un silencio, para que no quede sonando la última nota del anterior.

Por internet llegan los mismos mensajes (`ServerMessage` en `web/src/services/link/messages.ts`), pero desde Ably
(ver más abajo), más `lessons` (`{teachers: […]}`, las lecciones en directo).

## MQTT entre el PC y la placa

El broker es **Mosquitto** en el PC. La aplicación se conecta en local (127.0.0.1:1883) con el usuario `fog`, que
puede usar todos los temas `piano/#`. Cada placa se conecta por **TLS en el puerto 8883** con su propio usuario
(`board-<id>`), que solo puede leer y escribir sus temas; no se admiten conexiones anónimas (`deploy/mosquitto.conf`,
`deploy/mosquitto.acl`). La placa comprueba el certificado del broker con las raíces de Let's Encrypt que lleva
(`esp32/ca.pem`). El cliente MQTT 3.1.1 de la placa es propio (`esp32/mqtt.py`) y el del PC es aiomqtt
(`fog/board.py`).

`<id>` es el identificador de la placa (`PIANO_BOARD_ID`, `piano1` en la primera aula).

| Tema | Sentido | Contenido |
| --- | --- | --- |
| `piano/<id>/tone` | PC → placa | la frecuencia que tocar: **2 bytes, *little-endian*, en Hz** (0 = silencio). Por ejemplo, `0B 02` = 523 Hz (Do5) |
| `piano/<id>/chirp` | PC → placa | un pitido de aviso, por su nombre (`ready`, `online`, `offline`) |
| `piano/<id>/kv/req` | PC → placa | una petición al almacén (binaria, ver abajo) |
| `piano/<id>/kv/res` | placa → PC | la respuesta del almacén |
| `piano/<id>/ota` | PC → placa | `{"sha", "url"}`: actualizarse a esa versión, descargándola de esa URL |
| `piano/<id>/status` | placa → PC | `{"online", "sha", "free", "heap", "rssi"}` (versión instalada, bytes libres en el almacén, memoria libre y señal WiFi), **retenido** y enviado cada minuto. Si la placa desaparece, el broker publica `{"online": false}` (su *last will*) |
| `piano/<id>/log` | placa → PC | resultados de las actualizaciones, el último error y otras novedades (texto) |

Los pitidos de la placa: **Do6-Mi6-Sol6** (`ready`) al arrancar, **Sol6-Do7** (`online`) al conectarse con el PC y
**Do7-Sol6** (`offline`) al perder la conexión. El LED integrado (GPIO 2) se queda encendido mientras está conectada.

### El protocolo binario del almacén

Las cuentas, sesiones y melodías de la clase se guardan en la placa (`esp32/kv.py`), que solo ve bytes cifrados. El
PC le hace peticiones por `kv/req` y recibe las respuestas por `kv/res`. Es binario para que los registros cifrados
ocupen poco:

```
petición:  operación (1 byte) | identificador (2 bytes) | argumentos
respuesta: identificador (2 bytes) | estado (1 byte: 0 bien, 1 no existe, 2 error) | resultado
```

| Op | Nombre | Argumentos | Resultado |
| :---: | --- | --- | --- |
| 1 | `GET` | clave | el valor |
| 2 | `PUT` | longitud de la clave (1) \| clave \| valor | — |
| 3 | `DEL` | clave | — |
| 4 | `KEYS` | longitud de `after` (1) \| `after` \| prefijo | hay más (1) \| [longitud (1) \| clave]… |
| 5 | `MANY` | [longitud (1) \| clave]… | atendidas (1) \| [longitud (1) \| clave \| longitud del valor (4) \| valor]… |
| 6 | `INFO` | — | bytes libres (4) \| número de claves (4) |

`KEYS` lista las claves que empiezan por el prefijo y van después de `after`, tantas como quepan en una respuesta
(12 KB, lo que cabe en un mensaje MQTT en la RAM de la placa); si hay más, se vuelve a pedir desde la última. `MANY`
devuelve los valores de las primeras claves pedidas que caben. Las claves son ASCII. El PC hace una petición cada
vez (la placa responde en orden), espera 4 s y reintenta dos veces antes de dar la placa por desconectada. La
disposición de las claves está en [Modelo de datos](Modelo-de-datos#en-la-placa).

## Ably: clases por internet

Las lecciones por internet usan [Ably](https://ably.com), un servicio de mensajería *pub/sub* en tiempo real
(`pianocore/ably.py`).

- **Una lección es un canal**: `class:<profesor>` (el nombre de usuario en minúsculas).
- La profesora publica los mensajes `lesson` (`{live, mode}`), `note` (`{freq, midi}`) y `studio`
  (`{melody, playhead, playing}`).
- Los alumnos se suscriben y entran en la **presencia** del canal con lo que están haciendo (`{mode, notes,
  detail}`), que la profesora ve en su panel.
- Una lección dada desde casa en la web de Vercel y una del aula retransmitida por su PC (`fog/ably_bridge.py`) usan
  el mismo canal, así que para el alumno son iguales. El puente del aula guarda solo el último mensaje de cada tipo
  mientras espera para enviarlo (una ráfaga de notas se queda en la última) y consulta la presencia cada 5 s para
  que la profesora del aula vea a los que la siguen desde casa.

El navegador **nunca ve la clave de Ably**. Vercel firma una *token request* (`POST /api/ably/token`) para el usuario
que ha iniciado sesión, con su nombre como `clientId` y estos permisos:

| Papel | `class:*` | `class:<su nombre>` |
| --- | --- | --- |
| alumno | `subscribe`, `presence` | — |
| profesor | `subscribe`, `presence` | `publish`, `subscribe`, `presence` |

El PC publica con la clave del servidor por la API REST de Ably, identificándose como la profesora de la lección
(cabecera `X-Ably-ClientId`), porque la aplicación de Ably exige clientes identificados. El navegador usa el SDK v3
de Ably, el único que acepta el plan de precios por usuario activo.

## Actualizaciones

![Actualización automática del PC y de la placa (memoria)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/5-actualizaciones.png)

**El PC** (`fog/updater.py`), cada hora si tiene internet (y cuando lo pide una profesora con `POST /api/update`):

1. `git fetch`; si `origin/main` ha avanzado (y la copia local no tiene cambios),
2. saca el commit nuevo en un *worktree* de git aparte y ejecuta allí todos los tests: pytest y, para la web,
   `npm ci`, Vitest y `npm run build`. Si algo falla, no cambia nada;
3. avanza la copia, sincroniza las dependencias, pone en su sitio la web compilada en el paso 2 y reinicia el
   servicio (systemd lo vuelve a arrancar);
4. si el firmware de la placa es distinto en el commit nuevo, le publica `piano/<id>/ota`.

**La placa** (`esp32/ota.py`, `esp32/updater.py`):

```mermaid
sequenceDiagram
    participant PC as PC de la profesora
    participant B as Placa
    PC->>B: piano/<id>/ota {"sha", "url"}
    B->>B: guarda la petición y reinicia en modo actualización (solo corre ota.py: memoria para el TLS)
    B->>PC: GET https://<PC>/board/<sha>/manifest.json
    PC-->>B: {"sha", "files": {ruta: [hash git, tamaño]}}
    B->>PC: GET https://<PC>/board/<sha>/<ruta> (solo los ficheros que cambian)
    B->>B: comprueba el hash de git de cada fichero (en /next)
    B->>B: ejecuta sus tests sobre el código nuevo (/next/tests)
    alt pasan todos
        B->>B: instala (la versión anterior pasa a /prev) y reinicia
        B->>PC: conecta: la versión se da por buena (mark_good)
    else falla alguno
        B->>B: se queda como estaba y lo anota en /update.json
    end
    Note over B: si la versión nueva se cuelga 3 veces antes de conectar con el PC,<br/>o un corte de luz interrumpe la instalación, main.py vuelve a /prev
```

Los ficheros de la placa son `esp32/*.py` y `esp32/ca.pem` (en la raíz de la placa) y `tests/board/…` (en `/tests`).
El PC los sirve desde su copia de git del commit que pasó sus propios tests. La descarga es una petición HTTPS propia
que sí comprueba el certificado, porque el módulo `requests` de MicroPython no lo hace.
