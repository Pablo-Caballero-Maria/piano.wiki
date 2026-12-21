Un proyecto **Next.js + TypeScript** en [`web/`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web), con
**Tailwind CSS v4** y los iconos de **lucide-react**, compilado como **exportación estática** (`web/out`). Así los
mismos ficheros los sirve Vercel por internet y el PC de la profesora en el aula, sin necesidad de internet. La
interfaz está en inglés.

![El Studio](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/studio.webp)

## Dos caminos hacia la misma página

```mermaid
flowchart LR
    P["La página carga"] --> C{"GET /api/config"}
    C -- "PC de la profesora" --> WS["la clase por el WebSocket del PC"]
    C -- "Vercel" --> AB["la clase por Ably"]
```

## Modos

| Modo | Qué se puede hacer |
| --- | --- |
| **Piano** | teclado en pantalla con *glissando* al deslizar el dedo y teclas del ordenador <kbd>A</kbd> <kbd>W</kbd> <kbd>S</kbd> <kbd>E</kbd> <kbd>D</kbd> <kbd>F</kbd> <kbd>T</kbd> <kbd>G</kbd> <kbd>Y</kbd> <kbd>H</kbd> <kbd>U</kbd> <kbd>J</kbd> <kbd>K</kbd> <kbd>O</kbd> <kbd>L</kbd> <kbd>P</kbd>, con la octava en <kbd>Z</kbd> / <kbd>X</kbd>. Suena la última tecla pulsada |
| **Studio** | dibujar y borrar notas con ajuste a la rejilla, tempo, zoom, deshacer y rehacer, bucle, metrónomo y grabación desde el teclado. Donde se solapan notas, el buzzer toca su frecuencia resultante |
| **Clase** | la profesora empieza y termina la lección, ve qué hace cada alumno y administra la cola del buzzer |
| **Melodías** | pestañas *Mine* y *Public*; melodías privadas (candado) o públicas (globo) que cualquiera puede ver y editar, aunque solo el dueño las borra o las hace privadas |

## Cómo está organizado el código

| Carpeta | Contenido |
| --- | --- |
| `src/app` | el layout raíz, la única página, la ruta del *service worker* y `globals.css`, que solo configura Tailwind (los colores, fuentes y animaciones de los dos temas; tamaños de pantalla y la variante oscura): la web no tiene CSS propio, cada estilo es una clase de utilidad en su elemento |
| `src/components` | React: la aplicación, el piano, el teclado, la barra y la vista del Studio, el panel de la clase y los diálogos |
| `src/lib` | lógica pura, sin DOM: notas y frecuencia resultante, formato de las melodías, línea de tiempo de la reproducción, deshacer, disposición del teclado, stores (zustand), zod sin `eval`, el cliente de TanStack Query, las cabeceras de seguridad y las animaciones |
| `src/services` | el cliente REST y la sesión, las cuentas con el cliente de Better Auth (`auth.ts`), el enlace con la clase (`link/`: WebSocket o Ably) y el sonido |
| `src/sw` | el *service worker* (Serwist): la página se abre sin conexión; la API, Better Auth y los ficheros de la placa nunca se guardan en caché; los scripts de los workers conservan la URL con la que se pidieron (el `#params` de Turbopack) |
| `src/worker` | el Web Worker en segundo plano, al que se llama con Comlink: la clave PBKDF2 de la contraseña (100 000 rondas) y la línea de tiempo de la reproducción del Studio, fuera del hilo principal; sin workers (en los tests) las mismas funciones se ejecutan en la página |
| `server/auth` | el servidor de Better Auth (no forma parte de la página): configuración, el adaptador a las cuentas del piano, claves, hash de contraseñas y sus puntos de entrada para el PC y para Vercel |
| `src/state` | la clase tal como la ve la página, los avisos y las peticiones de diálogos |
| `src/studio` | el motor del *piano roll*, dibujado fuera de React (cientos de notas y un cursor que se mueve en cada fotograma); sus elementos también llevan clases de Tailwind, incluidas las líneas de la rejilla (`roll-view.ts`) |

La lógica está en clases de TypeScript que guardan su estado en pequeños stores (zustand por debajo); los componentes
los leen con `useStore()` / `useSelect()`. Lo que un diálogo pide al servidor (las listas de melodías, la
configuración, el estado del PC del aula) pasa por **TanStack Query**; el diálogo de entrada es un formulario de
**react-hook-form** validado con un esquema de **zod**, y zod valida también cada respuesta del servidor y lo que
devuelve `localStorage`. Unas pocas animaciones discretas con **motion** (avisos y errores de formulario), ninguna con
movimiento reducido. Más detalles en [`web/README.md`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web/README.md).

## Temas, sin conexión y carga

- **Dos temas**: claro (el predeterminado) y oscuro, con el botón de la cabecera; la elección se recuerda y se aplica
  antes del primer pintado. Cada color es un papel (`bg-panel`, `text-muted`…) con un valor claro y otro oscuro en
  `globals.css`; las teclas del piano se ven igual en los dos.
- **Sin conexión**: un *service worker* guarda la página, así que un móvil que pierde la WiFi del aula todavía la abre
  y toca el piano y el Studio con su propio sonido; la clase, las cuentas y las melodías necesitan otra vez el PC (o
  internet).
- **Esqueletos de carga** mientras cargan la lista de melodías y el estado del PC del aula.

## Telemetría

La copia que compila Vercel incluye Vercel Web Analytics (visitas, sin cookies) y Speed Insights (las Core Web Vitals
de visitas reales). El PC de la profesora compila la web sin ellas (dependen de `VERCEL=1` al compilar), así que en el
aula la página no habla con nadie más que con el PC; lo comprueba el test de extremo a extremo `privacy.spec.ts`.

## Rendimiento

Medido en Chrome simulando un móvil de gama media (CPU 4 veces más lenta, 4G lento) al pasar la web a Next.js: la
primera visita descarga unos 170 KB comprimidos y el teclado se puede usar tras aproximadamente 1,3 s; pulsar una
tecla cuesta lo mismo que antes (alrededor de 1 ms más), porque la nota sale antes de que React vuelva a dibujar.
