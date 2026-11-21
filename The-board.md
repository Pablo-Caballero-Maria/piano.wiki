![Hardware (report, Spanish)](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/memoria/3-hardware.png)

## Wiring

| Buzzer pin | ESP32 |
| --- | --- |
| **S** | **D33** (GPIO 33) |
| **−** | **GND** |
| middle | **3V3** |

> [!WARNING]
> The board sits loosely in the breadboard: press it in (or wire straight to its pins), or the buzzer goes silent after
> a note or two.

The buzzer is passive: the board drives it with PWM at the note's frequency and **50 % duty**, the loudest setting
(100 % only clicks).

## Firmware (`esp32/`)

| Module | Role |
| --- | --- |
| `main.py` | boot, rollback of a bad version, update mode |
| `app.py` | MQTT topics: tones, storage requests, update orders |
| `mqtt.py` | **its own MQTT 3.1.1 client over TLS** (MicroPython ships none), with last will and pings |
| `kv.py` | key–value store on a btree in flash, holding opaque **encrypted** blobs |
| `tone.py` | the buzzer |
| `ota.py` · `updater.py` | over-the-air updates with a verified HTTPS GET (MicroPython's `requests` doesn't verify certificates) |
| `config.py` | `/config.json` written by `tools/board.py setup` from `.env` |

## Start-up chirps

| Sound | Meaning |
| --- | --- |
| C6-E6-G6 | started |
| G6-C7 | connected to the PC |
| C7-G6 | connection lost |

## Over-the-air updates

```mermaid
sequenceDiagram
    participant PC as Teacher's PC
    participant B as Board
    PC->>B: piano/<id>/ota (a new version changes board files)
    B->>B: reboot into update mode (only ota.py runs: memory for TLS)
    B->>PC: GET https://<PC>/board/<sha>/… (changed files)
    B->>B: check each file's git hash
    B->>B: run its own test suite on the new code
    alt every test passes
        B->>B: install and restart
    else a test fails
        B->>B: keep the old version
    end
    Note over B: a version that crashes 3 times before reaching the PC,<br/>or an install cut by a power loss, is rolled back
```

## Memory

MicroPython 1.29's Python heap starts at **56 KB** and can only grow by doubling, taking C memory WiFi and TLS need;
compiling big `.py` files on the board fragments it. So the firmware stays small: no Bluetooth and no web server (the PC
does that), and it only stores encrypted blobs.

## Commands

```sh
uv run tools/board.py setup     # USB: firmware + its tests + /config.json from .env, runs the tests, restarts
uv run tools/board.py test      # the board's test suite, on the board
uv run tools/board.py log       # what it prints (Ctrl-] to quit)
```
