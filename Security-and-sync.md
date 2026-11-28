![Data and encryption (report, Spanish)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/6-datos.png)

## Keys

```mermaid
flowchart LR
    K["PIANO_DATA_KEY<br/>system key<br/>(teacher PCs + Vercel only)"] -- HKDF-SHA256 --> R["records key<br/>AES-256-GCM"]
    K -- HKDF-SHA256 --> I["identifier key<br/>keyed hash of usernames"]
    K -- HKDF-SHA256 --> S["Better Auth's secret<br/>signs session tokens"]
    K -- HKDF-SHA256 --> N["internal token<br/>the accounts API"]
```

## Layers

| Where | Protection |
| --- | --- |
| Phone ⇄ PC | HTTPS and WSS with a Let's Encrypt certificate for the classroom's DuckDNS name |
| PC ⇄ board | MQTT over TLS (certificate checked against Let's Encrypt's roots), a Mosquitto user and topic ACL per board |
| PC / Vercel ⇄ cloud | TLS to Atlas, Ably, GitHub and DuckDNS |
| Stored records | **AES-256-GCM**, with the record's key as associated data, so a record copied under another key won't open; the board and Atlas only see ciphertext |
| Usernames | stored as keyed hashes: stored keys reveal no names |
| Passwords | never leave the browser: it sends a **PBKDF2-SHA256** key (derived in a background Web Worker), which Better Auth hashes again with a salt (`sha256(salt + key)`, the same scheme as before it) |
| Sessions | **Better Auth's**: 30 days, renewed daily, stored sealed by the server that made them (the board for a PC, Atlas for Vercel) under a hash of the token; the page sends Better Auth's signed token and the Python API checks its signature with the same secret before looking it up |
| Accounts API | internal (`/internal/accounts`, `/api/internal/accounts`): every call needs the internal token derived from the system key |
| Sign-in attempts | Better Auth's per-address rate limit; the PC passes on the phone's real address (the last one nginx added), so a client can't claim another |
| Board updates | TLS + git hashes + on-board tests before installing |

Only ids, the owner's hashed id, the public flag and update times are in the clear, because queries need them.

## Accounts with Better Auth

Signing up, in and out is [Better Auth](https://www.better-auth.com)'s, on both servers: a Node.js process next to the
PC app (it starts it with uv's Node, restarts it if it stops and forwards `/api/auth/*` to it) and the Vercel function
`api/auth.ts`. Its custom adapter keeps users, credentials and sessions through the Python side's accounts API, so
they are the same sealed records, on the board and in Atlas, with the same rules:

- usernames are unique system-wide: a sign-up on a PC is checked against Atlas too; offline it is *pending* until the
  next sync confirms or renames it;
- someone from another class signs in on this PC: their account is copied to the board;
- an account renamed by a sync keeps signing in with its old name; if someone else has that name now, the password
  picks the account (a hook before Better Auth's sign-in).

Sessions aren't synced: a phone signs in on the classroom PC and, at home, on the Vercel site.

## Sync between a board and Atlas

Sync runs whenever the PC has internet **and** the board at the same time:

- the **newest** copy of each record wins (the editor is recorded);
- deletions travel as **tombstones**;
- usernames are unique system-wide: an account created offline whose name was taken online is **renamed**
  (`ana` → `ana-2`), and its old name keeps working.

```mermaid
flowchart LR
    B[("Board<br/>class + public melodies")] <-- "newest wins<br/>tombstones" --> PC["Teacher's PC<br/>sync_service"]
    PC <-- "TLS" --> A[("MongoDB Atlas<br/>everything")]
    A <-- "same API" --> V["Vercel"]
```

## Security headers and the Vercel Firewall

Every response carries a **Content Security Policy** and the usual security headers (HSTS online, `nosniff`,
no framing, `Referrer-Policy`, `Cross-Origin-Opener-Policy`, `Permissions-Policy`), from one definition in
[`web/src/lib/site-security.ts`](https://github.com/Pablo-Caballero-Maria/piano/blob/main/web/src/lib/site-security.ts):

| Where | How it gets them | What the CSP allows besides the site itself |
| --- | --- | --- |
| Online (Vercel) | `vercel.json`, written by `npm run headers:vercel` and checked by a test; previews also let Vercel's toolbar in | Ably's SDK (`cdn.ably.com`) and its hosts (`*.ably.net`, `*.ably-realtime.com`) |
| Classroom (the PC) | the build writes `web/out/_server/headers.json`; `fog/security.py` adds them to every response and re-reads them after an update | the class's WebSocket to the PC (`ws:`), and plain HTTP |

zod runs without `eval` (the policy forbids it). Online, the **Vercel Firewall** adds its DDoS mitigation, a rule
that logs scanners' probes and the Bot Protection and AI Bots rulesets (log mode); sign-in attempts are limited
per phone by Better Auth.

## Reporting a vulnerability

Privately, through [Security → Report a vulnerability](https://github.com/Pablo-Caballero-Maria/piano/security/advisories/new).
See [SECURITY.md](https://github.com/Pablo-Caballero-Maria/piano/blob/main/SECURITY.md).
