A **Next.js + TypeScript** project in [`web/`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web), styled with **Tailwind CSS v4** and
**lucide-react** icons, built as a **static export** (`web/out`), so the same files are served by Vercel online and by
the teacher's PC in the classroom, with no internet needed.

![The Studio](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/studio.webp)

## Two ways to the same page

```mermaid
flowchart LR
    P["Page loads"] --> C{"GET /api/config"}
    C -- "teacher's PC" --> WS["Class link over the PC's WebSocket"]
    C -- "Vercel" --> AB["Class link over Ably"]
```

## Modes

| Mode | What you can do |
| --- | --- |
| **Piano** | on-screen keyboard with glissando when you slide a finger, computer keys <kbd>A</kbd> <kbd>W</kbd> <kbd>S</kbd> <kbd>E</kbd> <kbd>D</kbd> <kbd>F</kbd> <kbd>T</kbd> <kbd>G</kbd> <kbd>Y</kbd> <kbd>H</kbd> <kbd>U</kbd> <kbd>J</kbd> <kbd>K</kbd> <kbd>O</kbd> <kbd>L</kbd> <kbd>P</kbd>, octave with <kbd>Z</kbd> / <kbd>X</kbd> |
| **Studio** | draw and erase notes with snapping, tempo, zoom, undo and redo, looping, a metronome and recording from the keyboard |
| **Class** | the teacher starts and ends the lesson, sees what each student is doing and manages the buzzer queue |
| **Melodies** | *Mine* and *Public* tabs; private (lock) or public (globe) melodies that anyone can see and edit, while only the owner deletes them or makes them private |

## How the code is organised

| Folder | Contents |
| --- | --- |
| `src/app` | the root layout, the one page, the service worker's route and `globals.css`, which only configures Tailwind (both themes' colours, fonts and animation; screen sizes and the dark variant): there is no CSS of the site's own, every style is a utility class on its element |
| `src/components` | React: the app shell, piano, keyboard, Studio toolbar and view, class panel, dialogs |
| `src/lib` | plain logic, no DOM: notes and the resultant frequency, melody text format, playback timeline, undo, keyboard layout, stores (zustand), zod without eval, TanStack Query's client, the security headers, the animations |
| `src/services` | the REST client and session, accounts through Better Auth's client (`auth.ts`), the class link (`link/`: WebSocket or Ably), the sound output |
| `src/sw` | the service worker (Serwist): the page opens offline; the API, Better Auth and the board's files are never cached; worker scripts keep the URL they were asked for (Turbopack's `#params`) |
| `src/worker` | the background Web Worker, called through Comlink: the password's PBKDF2 key (100 000 rounds) and the Studio's playback timeline, off the page's main thread; without workers (the tests) the same functions run on the page |
| `server/auth` | Better Auth's server (not part of the page): configuration, the adapter onto piano's accounts, keys, password hashing, and its entry points for the PC and Vercel |
| `src/state` | the class as the page sees it, toasts, dialog requests |
| `src/studio` | the piano-roll engine, drawn outside React (hundreds of notes and a playhead every frame); its elements carry Tailwind classes too, grid lines included (`roll-view.ts`) |

Logic lives in plain TypeScript classes that keep their state in small stores (zustand underneath); components
read them with `useStore()` / `useSelect()`. What a dialog asks the server for (melody lists, the server's config,
the classroom PC's status) goes through **TanStack Query**; the login dialog is a **react-hook-form** form checked
by a **zod** schema, and zod also checks every answer from the server and what `localStorage` gives back. A few
subtle **motion** animations (toasts, form errors), none with reduced motion. Details in [`web/README.md`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web/README.md).

## Themes, offline and loading

- **Two themes**: light (the default) and dark, from the header's button; the choice is remembered and applied before
  the first paint. Every colour is a role (`bg-panel`, `text-muted`…) with a light and a dark value in `globals.css`;
  the piano keys look the same in both.
- **Offline**: a service worker keeps the page, so a phone that drops off the classroom WiFi still opens it and plays
  the piano and the Studio on its own sound; the class, accounts and melodies need the PC (or the internet) again.
- **Skeletons** while the melodies list and the classroom PC's status load.

## Telemetry

The copy Vercel builds includes Vercel Web Analytics (page views, cookieless) and Speed Insights (Core Web Vitals of
real visits). The teacher's PC builds the site without them (they depend on `VERCEL=1` at build time), so in the
classroom the page talks to nobody but the PC; the end-to-end test `privacy.spec.ts` checks it.

## Performance

Measured in Chrome as a mid-range phone (CPU 4× slower, slow 4G) when the site moved to Next.js: the first visit
downloads about 170 KB gzipped and the keyboard is usable after about 1.3 s; a key press costs about the same as
before, because the note leaves before React redraws.
