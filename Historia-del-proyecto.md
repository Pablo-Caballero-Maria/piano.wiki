Cómo llegó el proyecto a su forma actual, qué problemas aparecieron por el camino y qué falta por comprobar. Los
cambios de cada versión están en el
[historial de cambios](https://github.com/Pablo-Caballero-Maria/piano/blob/main/CHANGELOG.md).

## Decisiones de diseño

En el rediseño del 17 de noviembre de 2026 se tomaron estas decisiones:

- **PC ⇄ placa por MQTT**, y móviles, PC y placa en **un router del aula** (eduroam aísla a los clientes).
- **Un nombre DuckDNS por aula** (`piano-esp32.duckdns.org` en la primera) con un certificado de **Let's Encrypt**
  obtenido por reto DNS; el registro apunta a la IP del PC en la red del aula.
- **nginx y Mosquitto** en el PC, configurados por un script con sudo.
- **La clase es quien está conectado al PC** en ese momento: no hay grupos guardados. Al registrarse se elige
  **alumno o profesor**, y la profesora ve a los alumnos y lo que hace cada uno en directo.
- **El buzzer**: en la lección toca la profesora, que puede dárselo a un alumno; sin lección, una **cola por orden de
  llegada** que administra la profesora.
- **Melodías privadas o públicas** (las públicas las ven y editan todos).
- Cada placa guarda **su clase y las melodías públicas**, y Atlas todo; **gana la edición más reciente** (queda
  registrado quién editó) y los nombres de usuario son únicos en todo el sistema (una cuenta creada sin internet cuyo
  nombre se ocupó mientras tanto se renombra, y su nombre antiguo sigue sirviendo para entrar).
- **Vercel y Ably** para las clases por internet y para retransmitir las del aula.
- **Una sola clave del sistema** en los PC de los profesores y en Vercel para cifrar en reposo.

## Cronología

1. **28 de octubre de 2026**: `buzzer.py` toca canciones en la placa (PWM, volumen al 50 %), sin red.
2. **Piano por Bluetooth**: la web escribía las frecuencias en una característica BLE de la ESP32 (el módulo
   `bluetooth` de MicroPython, una escritura en vuelo y gana la nota más reciente), con *glissando*, teclas del
   ordenador por posición física y sonido en el propio dispositivo. Desplegado en Vercel. La latencia de BLE en
   Android rondaba los 50 ms por nota.
3. **3 de noviembre** (la placa en clase): el firmware funcionó sin cambios; el «no suena» eran malos contactos (un
   cable de GND suelto y luego la placa suelta en la protoboard), diagnosticados con el truco de la resistencia de
   *pull-up* en D33.
4. **4 de noviembre**: el Studio (*piano roll*, reproducción, grabación y frecuencia resultante) y las cuentas y
   melodías, primero en Atlas (funciones de Vercel) y después en la propia placa (btree por BLE). Probado desde el
   móvil.
5. **17 de noviembre**: la placa llegó a servir la web ella misma por su propia WiFi (funcionaba desde el móvil, con
   la opción de origen inseguro de Chrome para Web Bluetooth). Al añadir la configuración de la WiFi y la
   autoactualización en la placa, se quedó sin RAM (la memoria de Python crece duplicándose, ver
   [La placa](La-placa#memoria)), y `mpy-cross` estaba bloqueado. Se descartó ese trabajo y el proyecto se rediseñó
   con la **arquitectura fog** actual: el núcleo compartido, la aplicación del PC, el firmware nuevo (MQTT, almacén
   cifrado, actualizaciones verificadas con tests en la placa y vuelta atrás), la función de Vercel, la interfaz de la
   clase, los scripts de instalación y tests en todos los niveles. Encontrado y corregido al probar: un `mark_good()`
   al que nunca se llamaba (las actualizaciones buenas se habrían deshecho), un desbordamiento de 32 bits en la
   respuesta de espacio libre del almacén con un disco grande y un aviso de «te toca» que le salía a la profesora en
   directo.
6. **17 de noviembre, después**: Vercel desplegado (directorio raíz = raíz del repositorio) y probado de extremo a
   extremo con dos navegadores, por internet y aula ⇄ nube (`fog demo --cloud`). Encontrado y corregido: la
   dependencia del servicio de la API de Vercel se ejecutaba en un hilo sin bucle de eventos (error 500 en todas las
   rutas; ahora es asíncrona y explica los errores de configuración); el plan de precios por usuario activo de Ably
   rechaza el SDK v2 del navegador (ahora v3); las llamadas REST del PC a Ably tienen que ir identificadas; el panel de
   la clase dibujaba sus listas estando cerrado; la profesora del aula no veía a los alumnos de casa hasta que cambiaba
   otra cosa. Las actualizaciones se descargan por HTTPS (el servicio no tiene clave SSH) y DuckDNS se comprueba cada
   30 s. Se añadieron `install.sh` (un script para el PC de una profesora nueva y su placa) y `tools/configure.py`.
7. **18 de noviembre**: la web, que era un `index.html` con módulos de JavaScript, pasa a un proyecto **Next.js en
   TypeScript**: componentes de React para la página, clases de TypeScript para la lógica (el enlace con la clase, el
   estado de la clase, el sonido, el motor del Studio) leídas a través de pequeños stores, y una exportación estática
   que sirven Vercel y el PC (el PC tiene que funcionar sin internet y nada de la página necesita servidor). El PC la
   compila con el Node.js de uv al instalarse, y cada actualización la compila y la prueba antes de cambiarla.
   Encontrado al probar: recargar el Studio justo después de un cambio lo perdía (el borrador se guardaba 400 ms
   después); ahora se guarda al salir de la página. Rendimiento, medido frente a la página antigua en Chrome simulando
   un móvil de gama media (CPU 4 veces más lenta, 4G lento): la primera visita descarga unos 170 KB comprimidos en
   lugar de unos 40 KB (React y el *runtime* de Next.js; el código propio son unos 23 KB) y el teclado se puede usar
   tras unos 1,3 s en lugar de 0,8 s; tocar cuesta lo mismo (alrededor de 1 ms más por tecla, porque la nota sale
   antes de que React redibuje). Encontrado al medir: seguir un enlace `#studio` mientras la página arrancaba podía
   dejarla en modo piano (corregido).
8. **18 de noviembre, después**: la **primera instalación real**, en el portátil, con la placa conectada. El portátil
   está en eduroam, donde la placa no puede entrar, así que la zona WiFi de un móvil hizo de router del aula.
   Encontrado y corregido: `tools/board.py setup` llamaba a una función que no existía; tras un intento de conexión
   fallido, los reintentos de la WiFi de la placa fallaban con *Wifi Internal State Error* (el driver seguía
   reintentando por su cuenta: ahora se para antes) y su log ahora dice por qué falla (contraseña, alcance o 5 GHz, red
   llena); la opción «entrar al arrancar» de `install.sh` creaba una conexión del sistema con la contraseña de `.env`,
   que era incorrecta (ahora solo convierte una red a la que el PC ya se ha conectado, y avisa si la de `.env` es
   distinta); httpx escribía el token de DuckDNS en el *journal*; Mosquitto 2.1 avisaba de que sus ficheros de
   contraseñas y ACL deben ser suyos; systemd marcaba como fallida cada parada de `piano-fog`. Observado: la zona WiFi
   de un iPhone (WPA2/WPA3 en 2,4 GHz) rechazaba la placa por estar llena (código 5 del ESP32); la de un Redmi en 5 GHz
   era invisible para ella; con la de un Redmi en 2,4 GHz todo funcionó, incluida una clase con dos móviles y el buzzer.
9. **22 de noviembre**: las cuentas pasan a **Better Auth**, manteniendo el diseño del piano. De tres opciones (Better
   Auth en los dos servidores con sus datos a través de `pianocore`, Better Auth solo por internet, o no cambiar), se
   eligió la primera. Better Auth (Node.js) corre junto a la aplicación del PC, que lo arranca y lo vigila con el Node
   de uv (su paquete se compila con la web, así que el actualizador lo trae con ella), y como función de Node en
   Vercel; un adaptador propio guarda su usuario, su credencial y su sesión en los registros cifrados del piano a
   través de una API interna de cuentas con las reglas de antes. Las cuentas existentes conservaron su contraseña (el
   mismo hash); las sesiones antiguas se cerraron una vez. También: documentos de MongoDB tipados, un tema claro, un
   *service worker* para abrir la página sin conexión y esqueletos de carga. Encontrado al probar: Vercel compila
   `api/auth.ts` a CommonJS y `web/server` como módulos ES (los *imports* necesitan la extensión `.js` y el *handler*
   se carga con `import()`); Better Auth busca una fila con `findMany` antes de borrarla, a lo que el adaptador ahora
   responde. Comprobado en una *preview* de Vercel: registro, `/api/me`, contraseña incorrecta (401), entrada con otras
   mayúsculas, melodías, un token de Ably y salida.
10. **26 de noviembre (1.3.0)**: cabeceras de seguridad desde una sola definición, Vercel Firewall, validación con zod
    sin `eval`, zustand, TanStack Query, react-hook-form y motion. La web se muda a `esp32-piano.vercel.app`.
11. **Después de la 1.3.0**: tipos de Python con ty 1.1 en la integración continua, y un Web Worker en segundo plano
    (Comlink) para la clave PBKDF2 de la contraseña y la línea de tiempo de la reproducción del Studio.

## Estado

| Parte | Estado |
| --- | --- |
| Núcleo, aplicación del PC, firmware y funciones de Vercel | ✅ Escritos y probados (124 tests de pytest); el repositorio de Atlas, comprobado contra el clúster real |
| Web (Next.js + TypeScript) | ✅ 155 tests de Vitest y 9 de Playwright en Chrome contra `fog demo` |
| Por internet, de extremo a extremo (Vercel + Atlas + Ably) | ✅ Dos navegadores en la web de Vercel: registro y entrada, lección en directo listada y seguida, notas en tiempo real, presencia, lección en el Studio y melodía pública vista por otro usuario |
| Aula ⇄ nube, de extremo a extremo | ✅ `fog demo --cloud`: una cuenta y una melodía creadas en clase llegan a Atlas y entran en Vercel; una lección del aula, con el buzzer sonando, seguida desde la web de Vercel |
| `install.sh` y `deploy/setup.sh` | ✅ Ejecutados de verdad en el portátil (Arch Linux) el 18 de noviembre de 2026 |
| La placa real con el firmware nuevo | ✅ Instalada por USB; sus 18 tests pasan en la placa; WiFi, Mosquitto con TLS, sincronización con Atlas y actualizaciones por WiFi |
| Una clase con el hardware real | ✅ 18 de noviembre de 2026, con la zona WiFi de un móvil: dos móviles, el buzzer sonando y una melodía compartida |
| Better Auth | ✅ Registro, entrada, sesión, melodías y salida comprobados a mano con `fog demo`; la función de Vercel, en una *preview* |

## Lo que falta por verificar

- `./install.sh` en Debian/Ubuntu o Fedora, y sus opciones «entrar en la WiFi al arrancar» y «tapa cerrada» (no se
  usaron: la red era la zona WiFi de un móvil).
- Un router de aula de verdad (¿tiene protección contra *DNS rebinding*?): de momento, solo la zona WiFi de un móvil.
- La hora de la placa a partir de la cabecera `Date` del PC (un aula sin internet).
- Una actualización real de un PC de profesor a una versión nueva a través del servicio (sus órdenes se ejecutaron a
  mano en un *worktree* limpio).
- Better Auth en un PC de profesor real bajo systemd.
