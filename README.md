# IPTV Mazate — Cliente de PC

[![License: MIT](https://img.shields.io/badge/Licencia-MIT%20(c%C3%B3digo)-yellow.svg)](./LICENSE)

Cliente de escritorio de **IPTV Mazate Live Stream** para **Windows**, **Linux** y **macOS** (sin emuladores ni celular), basado en Electron con reproductor VOD **Google Shaka Player**, soporte **Multi-Servidores** (Xtream, M3U, API/JSON y **Plugins / Addons `manifest.json`**), transmisión **DLNA**, modo **Ver en mi TV (LAN)** y control parental.

- Sitio oficial: https://mazatelivestream.netlify.app
- Soporte por WhatsApp: +1 931 655 6912

## Características

- **Multi-servidores y plugins:** agrega varios servidores Xtream, listas M3U, APIs / JSON o plugins compatibles con `manifest.json` (enlaces `stremio://`), cada uno en su propia página, sin borrar los anteriores. Los plugins de TV en vivo aparecen directo en la pestaña **TV en vivo**.
- **Reproductor VOD con Google Shaka Player:** duración exacta, selector de calidad (`Auto / 1080p / 720p / 480p / 360p`), amplificador de audio hasta 200% con 4 perfiles (`Normal / Voces / Cine / Nocturno`), subtítulos, transmisión DLNA y avance automático de episodios (`1 → 2 → 3`).
- **Míralo en tu televisor:** envía el video actual a tu Smart TV por DLNA con el botón **Transmitir**, o abre la app completa en el navegador de tu TV con **Ver en mi TV** y manéjala con el control remoto.
- **Control parental:** la sección de adultos (+18) viene oculta por defecto y se puede activar o desactivar en Ajustes.
- **Multiplataforma:** paquetes para **Windows 64-bit**, **Linux x64**, **macOS Apple Silicon (M1–M4)** y **macOS Intel (x64)**, con Electron y FFmpeg incluidos.

## Descargas (Releases)

Los paquetes listos para usar se publicarán en la sección **Releases** de este repositorio. Nombres previstos:

- **Windows (64-bit):** `IPTV-Mazate-PC-win64.zip` → descomprimir y ejecutar `INICIAR IPTV MAZATE.bat`.
- **Windows Bajos Recursos / Sin Tarjeta de Video (si escuchas audio pero el video se ve negro):** `IPTV-Mazate-PC-win64-SinGPU-BajoRecursos.zip` → descomprimir y ejecutar el lanzador sin GPU incluido en el paquete.
- **Linux (x64):** `IPTV-Mazate-PC-linux-x64.zip` → descomprimir y ejecutar el lanzador incluido en el paquete.
- **macOS Apple Silicon (M1/M2/M3/M4):** `IPTV-Mazate-PC-macos-arm64.zip` → descomprimir y abrir el lanzador incluido en el paquete.
- **macOS Intel (x64):** `IPTV-Mazate-PC-macos-x64.zip` → descomprimir y abrir el lanzador incluido en el paquete.

## Nota sobre el contenido

IPTV Mazate para PC es un cliente: el contenido que ves depende de tu cuenta de IPTV Mazate Live Stream y de los servidores o listas que agregues en la app. Para contratar o pedir tu demo de 3 horas, visita https://mazatelivestream.netlify.app o escribe al WhatsApp +1 931 655 6912.

## Atribución y licencias

Este proyecto está basado en el proyecto de código abierto [XuperTV-webOS-Desktop](https://github.com/Jeremy200045/XuperTV-webOS-Desktop) de Jeremy200045, publicado bajo licencia MIT, adaptado con la marca IPTV Mazate.

- **Licencia del código original:** [MIT License](./LICENSE) (ver sección de alcance y exclusiones).
- **Componentes de terceros y marcas registradas:** [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).
- **Cumplimiento de FFmpeg (GPLv3):** [FFMPEG-COMPLIANCE.md](./FFMPEG-COMPLIANCE.md) y `data/resources/app/service/ffmpeg-LICENSE.txt`.
- **Política de fuentes de contenido:** [CONTENT-SOURCES-POLICY.md](./CONTENT-SOURCES-POLICY.md).
