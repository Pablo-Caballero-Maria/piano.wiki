El PC de la profesora y Vercel exponen **la misma API REST**, definida una sola vez en
[`pianocore/api.py`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/pianocore/api.py). En el PC, los datos
están en la placa; en Vercel, en MongoDB Atlas. Cada servidor añade sus propias rutas: el PC para la clase y la placa,
Vercel para Ably.

- **PC del aula**: `https://<nombre>.duckdns.org` (nginx → `fog/app.py`).
- **Internet**: `https://esp32-piano.vercel.app` (`api/index.py` y `api/auth.ts`).

Todo es JSON. Las horas son milisegundos desde 1970 (*epoch*).

## Autenticación

El registro, la entrada y la salida son de [Better Auth](https://www.better-auth.com), en `/api/auth/*`. La contraseña
nunca sale del navegador: este envía en su lugar `PBKDF2-SHA256(contraseña, "esp32-piano|" + usuario en minúsculas)`,
con 100 000 rondas y 256 bits, en hexadecimal (`web/src/lib/credentials.ts`).

| Ruta | Cuerpo | Respuesta |
| --- | --- | --- |
| `POST /api/auth/sign-up/email` | `{username, name, email, password, role}`: `name` es el propio usuario, `email` es `<usuario>@piano.invalid` (Better Auth lo exige; no se usa) y `role` es `teacher` o `student` | la cuenta y la sesión; el token, en la cabecera `set-auth-token` |
| `POST /api/auth/sign-in/username` | `{username, password}` | la sesión; el token, en la cabecera `set-auth-token` |
| `POST /api/auth/sign-out` | — (con `Authorization: Bearer <token>`) | cierra la sesión |
| `GET /api/auth/ok` | — | `{"ok": true}` si Better Auth está en marcha |

Las demás rutas llevan la cabecera **`Authorization: Bearer <token>`** con el token de sesión firmado de Better Auth
(`<token>.<firma>`, codificado para URL). La API de Python comprueba la firma (HMAC-SHA256 con el secreto que deriva
de la clave del sistema), que la sesión exista en su almacén y no haya caducado, y que la cuenta siga existiendo
(`pianocore/auth.py`). Sin sesión válida responde **401**.

Errores de entrada que Better Auth traduce en la web: *Wrong username or password*, *That username is already taken*
y *The username must be 3-32 letters, digits, _ . or -*.

## Rutas comunes (PC y Vercel)

### `GET /api/me`

El usuario de la sesión y un aviso que se muestra una sola vez (por ejemplo, si su nombre se cambió al sincronizar).

```json
{"user": {"username": "ana", "role": "student"}, "notice": ""}
```

### `GET /api/melodies?scope=mine|public`

Las melodías propias (`mine`, por defecto) o las públicas de todos (`public`), de la más reciente a la más antigua.
Cualquier otro `scope` da 400.

```json
{"melodies": [
  {"id": "3f2a…", "name": "Himno de la alegría", "bpm": 120, "noteCount": 15, "length": 15,
   "public": true, "owner": "profesora", "editedBy": "profesora",
   "createdAt": 1766323200000, "updatedAt": 1766323260000}
]}
```

### `GET /api/melodies/{id}`

Una melodía con sus notas: `{"melody": {…el resumen…, "notes": "64:0:1 64:1:1 65:2:1 …"}}`. Solo si es propia o
pública (si no, 404).

### `POST /api/melodies`

Crea una melodía.

```json
{"name": "Himno de la alegría", "bpm": 120, "notes": "64:0:1 64:1:1 65:2:1", "length": 15, "public": false}
```

| Campo | Reglas |
| --- | --- |
| `name` | de 1 a 80 caracteres (se compactan los espacios) |
| `bpm` | número entre 20 y 400 |
| `notes` | texto `nota:inicio:duración` separado por espacios (ver [Modelo de datos](Modelo-de-datos#formato-de-las-notas)); como máximo 14 000 caracteres (unas 1000 notas) |
| `length` | duración en pulsos (≥ 0; si no es válida, 0) |
| `public` | `true`: todos la ven y la editan; `false`: solo su dueño |

Responde `{"melody": {…}}` con la melodía completa.

### `PUT /api/melodies/{id}`

Guarda una melodía con el mismo cuerpo. El dueño puede cambiarlo todo; cualquiera puede editar una melodía pública,
pero solo el dueño cambia su visibilidad (si lo envía otro, `public` se ignora). Queda registrado quién la editó por última vez (`editedBy`).

### `DELETE /api/melodies/{id}`

Borra una melodía (solo su dueño; si no, 403): responde `{}` y deja una lápida para que el borrado llegue a las demás copias.

## Rutas del PC del aula

| Ruta | Quién | Respuesta |
| --- | --- | --- |
| `GET /api/config` | cualquiera | `{"mode": "classroom", "realtime": "ws", "board": {"online", "version", "free"}}`: la página sabe así que está en el aula y que la clase va por WebSocket |
| `GET /api/status` | profesores | el estado del PC para el panel: `board` (con sus últimas líneas de log), `internet`, `sync` (la última sincronización) y `update` (la versión y el resultado de la última actualización) |
| `POST /api/update` | profesores | busca ahora una versión nueva en GitHub: **202** `{"ok": true}`; **409** si el PC no tiene internet |
| `WS /ws` | con sesión | la clase en directo; el primer mensaje es `{"token", "mode"}` (ver [Protocolos](Protocolos#websocket-de-la-clase)) |
| `GET /board/<sha>/manifest.json` | la placa | los ficheros de la placa en ese commit: `{"sha", "files": {ruta: [hash git, tamaño]}}` |
| `GET /board/<sha>/<ruta>` | la placa | uno de esos ficheros, servido desde git |
| `/` | cualquiera | la web estática |

## Rutas de Vercel

| Ruta | Quién | Respuesta |
| --- | --- | --- |
| `GET /api/config` | cualquiera | `{"mode": "online", "realtime": "ably"}` (`null` si falta `ABLY_API_KEY`) |
| `POST /api/ably/token` | con sesión | una petición de token de Ably firmada (`keyName`, `clientId` = el usuario, `capability`, `timestamp`, `nonce`, `ttl` de 1 h y `mac`) que el navegador cambia por un token. Ver [Protocolos](Protocolos#ably-clases-por-internet) |
| `GET /api/live` | con sesión | `{"teachers": ["profesora", …]}`: las lecciones en directo ahora mismo, por internet o desde un aula |

## API interna de cuentas

Es el almacén de Better Auth (`web/server/auth/store.ts`): Better Auth gestiona los flujos de registro, entrada y
salida, y guarda las cuentas y sesiones a través de esta API, con las reglas de `pianocore/accounts.py`. Está en
`/internal/accounts` en el PC y en `/api/internal/accounts` en Vercel. Cada petición debe llevar la cabecera
**`X-Piano-Internal`** con el token interno, derivado de la clave del sistema, que solo conocen los servidores.

Todas son `POST` con JSON:

| Ruta | Cuerpo | Respuesta |
| --- | --- | --- |
| `/find` | `{username}` | `{account}`: la cuenta que entra con ese nombre, o `null` |
| `/candidates` | `{username}` | `{accounts: […]}`: todas las que pueden entrar con ese nombre (la contraseña las distingue) |
| `/get` | `{uid}` | `{account}` o `null` |
| `/taken` | `{username}` | `{taken}`: si un registro nuevo puede usarlo |
| `/register` | `{username, role, salt, hash}` | `{account}`; **409** si el nombre está ocupado |
| `/sessions/put` | `{session}` | `{}` |
| `/sessions/get` | `{token}` | `{session}` o `null` |
| `/sessions/delete` | `{token}` | `{}` |
| `/sessions/of` | `{uid}` | `{sessions: […]}` |
| `/sessions/delete-of` | `{uid}` | `{deleted: n}` |

`Account` = `{uid, username, role, salt, hash, created, updated}`; `Session` = `{id, token, uid, expires, created,
updated, ip, agent}`.

## Errores

Todos los errores son `{"error": "mensaje"}` con su código HTTP. El mensaje se puede mostrar al usuario.

| Código | Cuándo |
| --- | --- |
| 400 | datos no válidos (nombre, tempo, notas, `scope`…) |
| 401 | sin sesión o con una sesión caducada (*Log in first*) |
| 403 | no está permitido (por ejemplo, una ruta de profesores) |
| 404 | no existe o no es visible para este usuario |
| 409 | nombre de usuario ocupado; actualizar sin internet |
| 500 | error inesperado (en Vercel, con el tipo de error; los detalles van al log) |
| 503 | **solo en el PC**: la placa no responde (*The classroom board is offline*) o Better Auth no está listo |
| 507 | **solo en el PC**: la memoria de la placa está llena (hay que borrar melodías) |
