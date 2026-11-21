![Data and encryption (report, Spanish)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/6-datos.png)

## Keys

```mermaid
flowchart LR
    K["PIANO_DATA_KEY<br/>system key<br/>(teacher PCs + Vercel only)"] -- HKDF-SHA256 --> R["records key<br/>AES-256-GCM"]
    K -- HKDF-SHA256 --> I["identifier key<br/>keyed hash of usernames"]
    K -- HKDF-SHA256 --> S["session key<br/>HMAC-signed tokens"]
```

## Layers

| Where | Protection |
| --- | --- |
| Phone ⇄ PC | HTTPS and WSS with a Let's Encrypt certificate for the classroom's DuckDNS name |
| PC ⇄ board | MQTT over TLS (certificate checked against Let's Encrypt's roots), a Mosquitto user and topic ACL per board |
| PC / Vercel ⇄ cloud | TLS to Atlas, Ably, GitHub and DuckDNS |
| Stored records | **AES-256-GCM**, with the record's key as associated data, so a record copied under another key won't open; the board and Atlas only see ciphertext |
| Usernames | stored as keyed hashes: stored keys reveal no names |
| Passwords | never leave the browser: it sends a **PBKDF2-SHA256** key, salted and hashed again on the server |
| Sessions | **HMAC-signed 30-day tokens** that any server holding the key can check, with no session table |
| Board updates | TLS + git hashes + on-board tests before installing |

Only ids, the owner's hashed id, the public flag and update times are in the clear, because queries need them.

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

## Reporting a vulnerability

Privately, through [Security → Report a vulnerability](https://github.com/Pablo-Caballero-Maria/piano/security/advisories/new).
See [SECURITY.md](https://github.com/Pablo-Caballero-Maria/piano/blob/main/SECURITY.md).
