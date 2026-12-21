<details>
<summary><b>¿Una clase necesita internet?</b></summary>

No. En el aula, los móviles hablan con el PC de la profesora y el PC con la placa, todos en el router del aula.
Internet solo hace falta para las actualizaciones, para sincronizar con Atlas y para los alumnos que siguen la clase
desde casa.

</details>

<details>
<summary><b>¿Los alumnos pueden seguir la clase desde casa?</b></summary>

Sí, en la [web](https://esp32-piano.vercel.app): el panel de la clase lista las lecciones en directo, incluidas las del
aula que retransmite su PC a través de Ably. Por internet no hay buzzer.

</details>

<details>
<summary><b>¿Por qué un acorde suena como una sola nota?</b></summary>

El buzzer tiene una sola voz. En el piano suena la última tecla pulsada; en el Studio, donde se solapan notas, se envía
su **frecuencia resultante**, la media de sus frecuencias: sen a + sen b = 2·cos((a−b)/2)·sen((a+b)/2). Por ejemplo,
Do4 + Mi4 + Sol4 suenan a 328 Hz.

</details>

<details>
<summary><b>La página no carga en un móvil</b></summary>

¿Está el móvil en el router del aula? ¿El nombre DuckDNS del aula apunta allí al PC (`uv run python -m fog check`
muestra la IP local)? ¿Está nginx en marcha (`systemctl status nginx`)? Si el router bloquea los nombres públicos que
apuntan a direcciones privadas, ver `PIANO_SERVER_IP` y el DNS local en [Instalar un aula](Instalar-un-aula#funcionamiento-autónomo).

</details>

<details>
<summary><b>La placa no entra en la WiFi</b></summary>

Necesita una red de **2,4 GHz** que solo pida contraseña (WPA2: no eduroam). Su log (`uv run tools/board.py log`) dice
por qué falla:

- *wrong password*: se corrige con `./install.sh config` y luego `./install.sh board`;
- *not in range*: también es lo que parece una red de 5 GHz (en la zona WiFi de un móvil, hay que poner la banda en
  2,4 GHz);
- *the network is full*: la zona WiFi de un móvil admite pocos dispositivos (la de un iPhone, sobre todo), y la placa y
  el PC necesitan un hueco cada uno.

El PC tiene que estar en la misma red que la placa.

</details>

<details>
<summary><b>"board offline"</b></summary>

Hay que escuchar el pitido Sol6-Do7 de la placa. `uv run tools/board.py log` muestra lo que hace (WiFi, hora, errores de
MQTT) y `journalctl -u mosquitto`, lo que ve el broker. En casa, sin la placa, se usa la web de Vercel.

</details>

<details>
<summary><b>El buzzer se calla tras una o dos notas</b></summary>

Casi siempre es un mal contacto: la placa suelta en la protoboard pierde D33 o GND con cualquier vibración. Hay que
encajarla bien o soldar los cables a sus pines.

</details>

<details>
<summary><b>No aparece /dev/ttyUSB0, pero `journalctl -k` muestra el CP2102 (`10c4:ea60`)</b></summary>

Se actualizó el núcleo de Linux sin reiniciar (su módulo `cp210x` ya no está): hay que reiniciar.

</details>

<details>
<summary><b>`mpremote` no puede abrir /dev/ttyUSB0</b></summary>

El usuario tiene que estar en el grupo del puerto (`uucp` en Arch, `dialout` en Debian; `./install.sh board` lo añade) y
nada más puede tenerlo abierto. Si dice *could not enter raw repl* justo después de un reinicio, la placa todavía estaba
arrancando: basta con repetirlo.

</details>

<details>
<summary><b>¿Puede usarlo otro centro?</b></summary>

Sí (licencia MIT). Para empezar un sistema aparte, se deja `PIANO_DATA_KEY` vacía al instalar (se crea una clave nueva)
y se usan un clúster de Atlas, una aplicación de Ably y un proyecto de Vercel propios.

</details>

<details>
<summary><b>Tras la actualización a la 1.2.0 todos tuvieron que volver a entrar. ¿Por qué?</b></summary>

Las cuentas pasaron a Better Auth. Los nombres, las contraseñas y las melodías son los mismos, pero las sesiones
antiguas no podían convertirse en sesiones de Better Auth: cada móvil entra una vez más. Para el PC de la profesora no
cambia nada más (no hay ninguna variable nueva).

</details>

<details>
<summary><b>¿La página funciona sin conexión?</b></summary>

Una vez que un móvil la ha abierto, sí: se abre y toca el piano y el Studio con el sonido del propio móvil. La clase,
el buzzer, las cuentas y las melodías necesitan el PC de la profesora (o, en casa, internet).

</details>

<details>
<summary><b>¿Dónde está el tema oscuro?</b></summary>

En el botón de la luna de la cabecera. El tema claro es el predeterminado; la elección se recuerda en cada dispositivo.

</details>

<details>
<summary><b>¿Por qué la interfaz está en inglés?</b></summary>

La web se escribió en inglés desde la primera versión; la documentación del proyecto está en español.

</details>
