There are three zones. In the **classroom**, the phones, the teacher's PC and the board share one WiFi router. On the
**internet** are the services the PC uses when it is online, and the public site on Vercel. At **home**, students use
that site and follow the lesson through Ably.

![Architecture diagram from the project report (Spanish)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/1-arquitectura.png)

## Who does what

| Part | Runs | Responsibilities | Keeps data? |
| --- | --- | --- | :---: |
| Teacher's PC (fog node) | nginx, the FastAPI app (`fog/`), Better Auth (Node.js, started by the app), Mosquitto | serves the website, signs people in, runs the live class and the buzzer queue, drives the board, syncs, updates, relays to Ably | ❌ |
| ESP32 board | MicroPython firmware (`esp32/`) | plays the buzzer, stores the class's accounts, sessions and melodies as encrypted blobs it can't read | ✅ (encrypted) |
| Vercel | the static website + `api/index.py` + `api/auth.ts` (Better Auth) | the same site, accounts and REST API for everyone online, Ably tokens, live lessons list | ❌ |
| MongoDB Atlas | — | every record of every classroom, encrypted | ✅ (encrypted) |
| Ably | — | lessons for students at home | ❌ |
| GitHub | — | the code the PCs update from | — |

## Why a fog node

> [!NOTE]
> Earlier versions asked more of the board: first phones sent notes over Bluetooth, then the board served the website
> itself. Adding TLS and updates left it out of memory: MicroPython's heap starts at 56 KB, only grows by doubling and
> takes the memory WiFi and TLS need. Moving the website, the class logic and the security to the PC leaves a small
> firmware on the board, and the class keeps working with no internet at all.

![Modules of the system (report, Spanish)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/2-modulos.png)

## The life of a note

```mermaid
sequenceDiagram
    autonumber
    participant T as Teacher's phone
    participant PC as Fog app
    participant M as Mosquitto
    participant B as ESP32
    participant S as Students
    participant A as Ably
    T->>T: C5 sounds locally first
    T->>PC: {"t": "note", "freq": 523, "midi": [72]} (WSS)
    PC->>PC: who holds the buzzer? (lesson → teacher, or the queue)
    PC->>M: 0B 02 → piano/piano1/tone
    M->>B: MQTT over TLS
    B->>B: PWM 523 Hz, 50 % duty
    PC->>S: note marked in amber
    PC->>A: relayed for students at home
```

A chord becomes its **resultant frequency** (the mean of the notes), because the buzzer has one voice:
sin a + sin b = 2·cos((a−b)/2)·sin((a+b)/2).

![The journey of one note (report, Spanish)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/4-una-nota.png)

## The life of a lesson

```mermaid
stateDiagram-v2
    [*] --> Free: class = everyone connected to the PC
    Free --> Queue: a student asks for the buzzer
    Queue --> Free: teacher presses Next / queue empty
    Free --> Lesson: teacher starts the lesson (piano or studio)
    Lesson --> Lesson: teacher gives the buzzer to a student and takes it back
    Lesson --> Free: teacher ends the lesson
```

- **Piano lesson**: every student sees the teacher's notes on their keyboard (amber marks) and in the bar.
- **Studio lesson**: students see the teacher's piano roll, read-only and in step with the playback; their own melody
  comes back when the lesson ends.
- **Online**: the Class panel lists live lessons (online ones, and classroom lessons relayed by their PC); there is no
  buzzer online.

## Where the protocols are defined

| Protocol | Files |
| --- | --- |
| REST API | `pianocore/api.py` (+ `fog/app.py`, `api/index.py`) |
| Live class WebSocket | `fog/classroom.py`; browser side `web/src/services/link/` |
| MQTT PC ⇄ board | `fog/board.py`, `esp32/app.py`; binary storage requests `esp32/kv.py` |
| Stored records and keys | `pianocore/kv_repo.py`, `pianocore/mongo_repo.py`; sync `pianocore/sync.py` |
| Ably | `pianocore/ably.py` |
| Board updates | `fog/updater.py`, `esp32/ota.py` |
