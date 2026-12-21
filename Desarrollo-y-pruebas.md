## Entorno local

```sh
git clone https://github.com/Pablo-Caballero-Maria/piano.git && cd piano
uv sync                               # Python 3.12+, con las herramientas de desarrollo
uv run python -m fog demo             # la aplicación del PC con una placa simulada, http://localhost:8080
cd web && npm ci && npm run dev       # la web con recarga en caliente en :3000
```

Si el PC no tiene Node.js ≥ 22.12, se antepone `uv run --group web` a cada orden de npm (usa el Node.js que instala
uv, el mismo que en los PC de las aulas).

## Las pilas de tests

| Conjunto | Tests | Dónde | Qué cubre |
| --- | ---: | --- | --- |
| pytest | 124 | `tests/` | el núcleo compartido; las cuentas y sesiones detrás de Better Auth y la API de cuentas (`tests/better_auth.py` hace de Better Auth); la aplicación del PC de extremo a extremo; el arranque de Better Auth y el reenvío a él; las actualizaciones contra repositorios de git temporales; la integración MQTT con un broker real (amqtt); el repositorio de Atlas contra MongoDB; las cabeceras de seguridad que el PC añade a cada respuesta |
| …en la placa | 18 de los 124 | `tests/board/` | compatibles con MicroPython: pytest los ejecuta en el PC y la placa antes de instalar una actualización |
| Vitest | 155 | `web/tests/` | la lógica de la web, los servicios (con la validación zod de las respuestas del servidor), el motor del Studio y su fuente de línea de tiempo, el Web Worker (a través de Comlink sobre un `MessageChannel`), los componentes, el tema, el enrutado del *service worker* y las cabeceras de seguridad (y que `vercel.json` las tenga); el servidor de Better Auth en Node (`web/tests/server`): sus flujos, el adaptador, el almacén, su entorno y unas claves comprobadas contra los valores de Python |
| Playwright | 9 | `web/e2e/` | lección de piano, cola del buzzer, guardar y recargar en el Studio, lección en el Studio, que la página del aula solo hable con el PC (sin la telemetría de Vercel), abrir y tocar sin conexión (el worker desde la caché del *service worker*), el tema, las cabeceras de seguridad del PC y que la CSP bloquee un script ajeno; en Chrome, contra `fog demo` con Better Auth real (con su límite por dirección desactivado: todos los «móviles» son 127.0.0.1). Cada test falla ante una infracción de la CSP |

```sh
uv run pytest --cov                                   # Python, con cobertura
uv run ty check                                       # tipos de Python (ty 1.1; sin el código MicroPython)
PIANO_TEST_MONGODB_URI=mongodb://localhost:27017 uv run pytest tests/core/test_mongo.py
uv run tools/board.py test                            # los tests de la placa, en la placa
cd web
npm run check                                         # TypeScript, ESLint, Prettier y Vitest
npm run test:coverage                                 # Vitest con cobertura
npm run build && npm run test:e2e                     # la web estática y luego Playwright
```

Algunos tests destacados:

- `tests/test_integration.py` pasa el firmware de la placa (con su propio cliente MQTT) y el enlace del PC (aiomqtt)
  por un broker real (amqtt): almacén, buzzer, *last will* y conservar una versión nueva.
- `tests/fog/test_app.py` prueba la aplicación del PC de extremo a extremo (REST y WebSocket) con el código real del
  almacén de la placa; `tests/fog/test_updater.py` hace actualizaciones contra repositorios de git temporales.
- `web/e2e/lesson.spec.ts` abre varios contextos del navegador, que hacen de varios móviles en la misma clase.

## Integración continua

```mermaid
flowchart LR
    P(["push / PR"]) --> PY["Python<br/>Ruff · ty · pytest + cobertura<br/>servicio MongoDB 8"]
    P --> W["Web<br/>tsc · ESLint · Prettier<br/>Vitest + cobertura · build"]
    W -- "artefacto web/out" --> E["Playwright<br/>fog demo + Chrome"]
    P --> C["CodeQL<br/>Python · TS · Actions"]
    PY & W & E --> B["Insignias de cobertura<br/>rama badges"]
```

- [`ci.yml`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/.github/workflows/ci.yml): cada ejecución publica
  un resumen de cobertura en su página y los informes como artefactos; en `main` actualiza las dos insignias de
  cobertura del README en la rama `badges` (que Vercel no despliega).
- [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/.github/workflows/codeql.yml): análisis de
  seguridad de Python, TypeScript y los workflows.
- [Dependabot](https://github.com/Pablo-Caballero-Maria/piano/blob/main/.github/dependabot.yml): actualizaciones
  semanales de uv, npm (`web/`) y las Actions.
- Escaneo de secretos con protección al hacer *push*.

> [!IMPORTANT]
> La integración continua es una segunda línea de defensa. Los PC de los profesores ejecutan ellos mismos los tests
> del commit más reciente (pytest, `npm ci`, Vitest y la compilación: unos 50 s con la caché de npm caliente) antes de
> cambiar a él, y la placa ejecuta los suyos antes de instalar una actualización.

## Convenciones

- **Python**: Ruff (lint y formato) y **ty 1.1** con el perfil que comparten todos los proyectos con Python: las
  reglas por defecto más `missing-type-argument`, `possibly-missing-attribute`, `possibly-missing-import`,
  `possibly-unresolved-reference` y `disjoint-cast`, con los avisos como errores (`[tool.ty]` en `pyproject.toml`). La
  regla `ANN` de Ruff pide anotar todas las firmas, tests incluidos. El código MicroPython (`esp32/`, `tests/board/`,
  `buzzer.py`) queda fuera de los dos: el *typeshed* de CPython no describe sus módulos.
- **TypeScript**: modo `strict`, ESLint y Prettier a 110 columnas (ver
  [`web/README.md`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web/README.md#convenciones)).
- **Comentarios**: cada módulo empieza explicando qué hace y por qué; los protocolos se describen en la cabecera del
  módulo que los implementa.

## Versiones

[Versionado semántico](https://semver.org/lang/es/) y un
[historial de cambios](https://github.com/Pablo-Caballero-Maria/piano/blob/main/CHANGELOG.md):

1. pasar *Sin publicar* a una sección nueva con su versión y su fecha, y actualizar los enlaces del final;
2. subir la versión en `pyproject.toml`, `web/package.json` y `CITATION.cff` (y luego `uv lock`);
3. `git tag -a vX.Y.Z -m "vX.Y.Z" && git push --tags` y publicar la *release* de GitHub con las notas del historial.

## Trampas conocidas

- Los módulos de FastAPI con dependencias definidas dentro de funciones no deben usar
  `from __future__ import annotations` (FastAPI no puede resolverlas: errores 422).
- `tests/board/` debe seguir siendo compatible con MicroPython: nada de modernizaciones de f-strings o de tipos (las
  reglas `UP`, `SIM`, `B`, `RUF` y `ANN` de Ruff están desactivadas ahí).
- Vercel compila `api/auth.ts` a CommonJS y `web/server` como módulos ES, así que los *imports* llevan su extensión
  `.js` y el *handler* se carga con `import()`.
