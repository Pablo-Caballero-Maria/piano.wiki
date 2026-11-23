<details>
<summary><b>Does a lesson need internet?</b></summary>

No. In the classroom the phones talk to the teacher's PC and the PC to the board, all on the classroom router. Internet
is only needed for updates, syncing with Atlas and students following from home.

</details>

<details>
<summary><b>Can students join from home?</b></summary>

Yes, on the [website](https://piano-web-virid.vercel.app): the Class panel lists live lessons, including classroom
lessons relayed by their PC through Ably. There is no buzzer online.

</details>

<details>
<summary><b>Why does a chord sound like one note?</b></summary>

The buzzer has a single voice, so a chord is played as its **resultant frequency**, the mean of its notes:
sin a + sin b = 2·cos((a−b)/2)·sin((a+b)/2).

</details>

<details>
<summary><b>The page doesn't load on a phone</b></summary>

Is the phone on the classroom router? Does the classroom's DuckDNS name resolve to the PC there
(`uv run python -m fog check` prints the LAN IP)? Is nginx running (`systemctl status nginx`)? If the router blocks
public names that point at private addresses, see the README's notes on `PIANO_SERVER_IP` and local DNS.

</details>

<details>
<summary><b>The board can't join the WiFi</b></summary>

It needs a **2.4 GHz** network that asks only for a password (WPA2: not eduroam). Phone hotspots often use 5 GHz or
accept only a few devices. `uv run tools/board.py log` says why a join fails.

</details>

<details>
<summary><b>"board offline"</b></summary>

Listen for the G6-C7 chirp. `uv run tools/board.py log` shows what the board does (WiFi, clock, MQTT errors);
`journalctl -u mosquitto` shows the broker's side. At home, without the board, use the Vercel site.

</details>

<details>
<summary><b>Can another school use it?</b></summary>

Yes (MIT). To start a separate system, leave `PIANO_DATA_KEY` empty when installing (a new key is created) and use your
own Atlas cluster, Ably app and Vercel project.

</details>

<details>
<summary><b>After the update to 1.2.0 everyone had to log in again. Why?</b></summary>

Accounts moved to Better Auth. Usernames, passwords and melodies are the same, but the old sessions couldn't become
Better Auth's: each phone logs in once more. Nothing else changes for the teacher's PC (no new setting).

</details>

<details>
<summary><b>Does the page work without a connection?</b></summary>

Once a phone has opened it, yes: it opens and plays the piano and the Studio on the phone's own sound. The class, the
buzzer, accounts and melodies need the teacher's PC (or, at home, the internet).

</details>

<details>
<summary><b>Where's the dark theme?</b></summary>

The button with the moon in the header. The light theme is the default; the choice is remembered on each device.

</details>
