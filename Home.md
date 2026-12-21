<p align="center">
  <a href="https://esp32-piano.vercel.app"><img src="https://img.shields.io/badge/abrir-la_web-17784e?logo=vercel" alt="Abrir la web"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/piano/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/piano?label=versi%C3%B3n" alt="Versión"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/blob/main/docs/demo/demo.mp4"><img src="https://img.shields.io/badge/v%C3%ADdeo-demo-e5533d" alt="Vídeo de la demo"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/piano/blob/main/docs/memoria/memoria.pdf"><img src="https://img.shields.io/badge/memoria-PDF-blue" alt="Memoria del proyecto"></a>
</p>

Bienvenido a la wiki de **Piano ESP32**. 🎹 Es la **documentación técnica** del proyecto: cómo funciona, por qué está
hecho así y cómo se instala. El [README](https://github.com/Pablo-Caballero-Maria/piano#readme) es la portada, con la
introducción, la puesta en marcha y el resumen.

**Autores:** Pablo Caballero María y Cristian Camilo Narváez Useche. Proyecto de la asignatura **Internet de las Cosas** del
**Máster en Inteligencia Computacional e Internet de las Cosas** de la **Universidad de Córdoba**.

![Demo de una clase: el PC de la profesora, el móvil de una alumna y lo que toca el buzzer](https://raw.githubusercontent.com/Pablo-Caballero-Maria/piano/main/docs/demo/demo.webp)

## Páginas

| | Página | Qué contiene |
| :---: | --- | --- |
| 🏗️ | [Arquitectura](Arquitectura) | las tres zonas, por qué un nodo fog, quién hace qué, la vida de una nota y de una lección |
| 🧩 | [Módulos](Módulos) | cada módulo del núcleo, del PC, del firmware, de Vercel, de la web, de las herramientas y del despliegue |
| 🔌 | [API REST](API-REST) | las rutas del PC y de Vercel, la autenticación, la API interna de cuentas y los errores |
| 📡 | [Protocolos](Protocolos) | el WebSocket de la clase, los temas MQTT, el protocolo binario del almacén, Ably y las actualizaciones |
| 🗃️ | [Modelo de datos](Modelo-de-datos) | usuarios, melodías y sesiones; claves de la placa; colecciones de Atlas; formato de las notas |
| 🎛️ | [La placa](La-placa) | hardware, conexiones, firmware, pitidos, actualizaciones OTA y memoria |
| 🔐 | [Seguridad y sincronización](Seguridad-y-sincronización) | claves, cifrado, cuentas y sesiones de Better Auth, ACL de MQTT, cabeceras, sincronización placa ⇄ Atlas |
| 🌐 | [La web](La-web) | piano, Studio, panel de la clase, organización del código, sin conexión y por internet |
| 🏫 | [Instalar un aula](Instalar-un-aula) | `install.sh`, `.env`, DuckDNS y el certificado, otro profesor, funcionamiento sin internet |
| 🧪 | [Desarrollo y pruebas](Desarrollo-y-pruebas) | entorno local, los tests, la cobertura, la integración continua y las versiones |
| 🎬 | [Demostración](Demostración) | el vídeo y las capturas, escena a escena, y lo comprobado con el hardware real |
| 📜 | [Historia del proyecto](Historia-del-proyecto) | cómo evolucionó, los problemas encontrados y lo que falta por verificar |
| ❓ | [Preguntas frecuentes](Preguntas-frecuentes) | dudas habituales y solución de problemas |

## De un vistazo

| | |
| --- | --- |
| Tests automáticos | **288**: 124 de pytest (18 de ellos también se ejecutan en la placa), 155 de Vitest y 9 de Playwright |
| Internet necesario para una clase en el aula | **ninguno** |
| Cifrado en reposo | **AES-256-GCM**, con claves derivadas con HKDF-SHA256 |
| Placa | ESP32-WROOM, **MicroPython 1.29**, buzzer pasivo en el GPIO 33 |
| Actualizaciones | el PC de la profesora prueba cada commit nuevo antes de cambiar a él y luego actualiza la placa por WiFi |
| Comprobado con el hardware real | 18 de noviembre de 2026: dos móviles, la placa y la zona WiFi de un móvil como router del aula |

```mermaid
timeline
    title Cómo evolucionó el proyecto
    28 oct 2026 : Primer buzzer : escalas y canciones en la placa, sin red
    30 oct 2026 : Piano por Bluetooth : la web escribe las notas en una característica BLE
    4 nov 2026 : Studio y cuentas : piano roll, melodías guardadas en la placa
    17 nov 2026 : Arquitectura fog : PC de la profesora, MQTT con TLS, sincronización con Atlas, Ably
    18 nov 2026 : Web en Next.js : primera instalación real y una clase con el hardware real
    21 nov 2026 : v1.0.0 : integración continua, cobertura, CodeQL y wiki
    22 nov 2026 : v1.2.0 : cuentas con Better Auth, tema claro, página sin conexión
    26 nov 2026 : v1.3.0 : cabeceras de seguridad, zod, Vercel Firewall
```
