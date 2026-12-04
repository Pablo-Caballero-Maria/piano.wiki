## Set-up

```sh
git clone https://github.com/Pablo-Caballero-Maria/piano.git && cd piano
uv sync                               # Python 3.12+, dev tools included
uv run python -m fog demo             # the PC app with a simulated board, http://localhost:8080
cd web && npm ci && npm run dev       # the website with hot reload on :3000
```

## The test suites

| Suite | Tests | Where | What it covers |
| --- | ---: | --- | --- |
| pytest | 124 | `tests/` | shared core, accounts and sessions behind Better Auth and the accounts API (`tests/better_auth.py` emulates Better Auth's side), the PC app end to end, running and forwarding to Better Auth, updates against throwaway git repositories, MQTT integration through a real broker (amqtt), the typed Atlas repository against MongoDB, the security headers the PC adds to every response |
| …on the board | 18 of the 124 | `tests/board/` | MicroPython-compatible: pytest runs them on the PC, the board runs them before installing an update |
| Vitest | 155 | `web/tests/` | website logic, services (with the zod checks of the server's answers), the Studio engine and its timeline source, the background Web Worker (through Comlink over a `MessageChannel`), components, the theme, the service worker's routing, the security headers (and that `vercel.json` has them); Better Auth's server in Node (`web/tests/server`): its flows, the adapter, the store, its environment, and keys checked against the Python side's values |
| Playwright | 9 | `web/e2e/` | piano lesson, buzzer queue, Studio save and reload, Studio lesson, that the classroom page only talks to the teacher's PC (no Vercel telemetry), opening and playing offline (the background worker from the service worker's cache) and the theme, the PC's security headers and that the CSP blocks a foreign script, in Chrome against `fog demo` with the real Better Auth (its per-address rate limit off: every phone is 127.0.0.1). Every test fails on a Content Security Policy violation |

```sh
uv run pytest --cov                                   # Python, with coverage
uv run ty check                                       # Python types (ty 1.1; without the MicroPython code)
PIANO_TEST_MONGODB_URI=mongodb://localhost:27017 uv run pytest tests/core/test_mongo.py
cd web
npm run check                                         # TypeScript, ESLint, Prettier, Vitest
npm run test:coverage                                 # Vitest with coverage
npm run build && npm run test:e2e                     # static site, then Playwright
```

## Continuous integration

```mermaid
flowchart LR
    P(["push / PR"]) --> PY["Python<br/>Ruff · ty · pytest + coverage<br/>MongoDB 8 service"]
    P --> W["Website<br/>tsc · ESLint · Prettier<br/>Vitest + coverage · build"]
    W -- "web/out artifact" --> E["Playwright<br/>fog demo + Chrome"]
    P --> C["CodeQL<br/>Python · TS · Actions"]
    PY & W & E --> B["Coverage badges<br/>badges branch"]
```

- [`ci.yml`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/.github/workflows/ci.yml): every run publishes a coverage summary on its page and the reports as
  artifacts; on `main` it updates the README's two coverage badges on the `badges` branch (which Vercel doesn't deploy).
- [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/.github/workflows/codeql.yml): security analysis of Python, TypeScript and the workflows.
- [Dependabot](https://github.com/Pablo-Caballero-Maria/piano/blob/main/.github/dependabot.yml): weekly updates for uv, npm (`web/`) and the Actions.
- Secret scanning with push protection.

> [!IMPORTANT]
> CI is a second line of defence. The teacher's PCs run the newest commit's tests themselves (pytest, `npm ci`, Vitest
> and the build, about 50 s with a warm npm cache) before switching to it, and the board runs its own suite before
> installing an update.

## Releases

[Semantic Versioning](https://semver.org/) and a [changelog](https://github.com/Pablo-Caballero-Maria/piano/blob/main/CHANGELOG.md):

1. move *Unreleased* into a new version section with its date and update the links at the bottom;
2. bump the version in `pyproject.toml`, `web/package.json` and `CITATION.cff` (then `uv lock`);
3. `git tag -a vX.Y.Z -m "vX.Y.Z" && git push --tags` and publish the GitHub release with the changelog notes.

## Gotchas

- FastAPI modules with dependencies defined inside functions must not use `from __future__ import annotations`
  (FastAPI then can't resolve them: 422 errors).
- `tests/board/` must stay MicroPython-compatible: no f-string or typing modernisations (Ruff's `UP`, `SIM`,
  `B`, `RUF` and `ANN` rules are off there).
- Types: ty 1.1 (in CI) with the profile shared by every project with Python: the default rules plus
  `missing-type-argument`, `possibly-missing-attribute`, `possibly-missing-import`, `possibly-unresolved-reference`
  and `disjoint-cast`, warnings as errors. Ruff's `ANN` asks for every signature to be annotated, tests included;
  the MicroPython code (`esp32/`, `tests/board/`, `buzzer.py`) is left out of both.
