<p align="center">
  <a href="https://piano-web-virid.vercel.app"><img src="https://img.shields.io/badge/open-the_website-17784e?logo=vercel" alt="Open the website"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/piano/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/piano" alt="Release"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/blob/main/docs/memoria/memoria.pdf"><img src="https://img.shields.io/badge/report-PDF_(Spanish)-blue" alt="Project report"></a>
</p>

Welcome to the **ESP32 Piano** wiki. 🎹 The [README](https://github.com/Pablo-Caballero-Maria/piano#readme) is the
reference for installing and running it; these pages explain **how it works and why it's built this way**.

![The Studio](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/img/studio.webp)

## Pages

| | Page | What's there |
| :---: | --- | --- |
| 🏗️ | [Architecture](Architecture) | the three zones, the fog node, the life of a note and of a lesson |
| 🏫 | [Setting up a classroom](Setting-up-a-classroom) | `install.sh`, DuckDNS and the certificate, another teacher, running without internet |
| 🎛️ | [The board](The-board) | wiring, firmware, MQTT, the encrypted store, over-the-air updates and rollback |
| 🔐 | [Security and sync](Security-and-sync) | keys, encryption, Better Auth's accounts and sessions, MQTT ACLs, board ⇄ Atlas sync |
| 🌐 | [The website](The-website) | piano, Studio, class panel, offline and online links |
| 🧪 | [Development and testing](Development-and-testing) | local set-up, the test suites, coverage, CI and releases |
| ❓ | [FAQ](FAQ) | common questions |

## At a glance

| | |
| --- | --- |
| Automated tests | **260**: 121 pytest (18 of them also run on the board), 132 Vitest, 7 Playwright |
| Internet needed for a lesson in the classroom | **none** |
| Encryption at rest | **AES-256-GCM**, keys derived with HKDF-SHA256 |
| Board | ESP32-WROOM, **MicroPython 1.29**, passive buzzer on GPIO 33 |
| Updates | the teacher's PC tests every new commit before switching to it, then updates the board over WiFi |
| Verified on real hardware | 18 November 2026: two phones, the board and a phone's hotspot as the classroom router |

```mermaid
timeline
    title How the project evolved
    30 Oct 2026 : Bluetooth piano : the page writes notes to a BLE characteristic
    4 Nov 2026 : Studio and accounts : piano roll, melodies stored on the board
    17 Nov 2026 : Fog architecture : teacher's PC, MQTT over TLS, Atlas sync, Ably
    18 Nov 2026 : Next.js website : first real install and a class with real hardware
    21 Nov 2026 : v1.0.0 : CI, coverage, CodeQL, wiki
```

Write-up on my [portfolio](https://pablo-portfolio-woad.vercel.app/projects/piano).
