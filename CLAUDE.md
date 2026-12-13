# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado del proyecto

Bite Me! (nombre visible y logo; el proyecto y el repo se llaman VampFest): juego de fiesta donde los jugadores se succionan HP por cercanía (ver `README.md`).

Fase actual: prueba jugable para hasta 8 jugadores. Es una sola página estática (`index.html`, HTML + JS sin build) que se publica con GitHub Pages desde `main` (raíz): https://pabloforconi.github.io/vampfest/

- Proximidad: Web Audio API. Cada canal (1–8) emite un tono fijo (bandas de 17, 18 o 19 kHz, 300 Hz entre canales) y se detectan los demás con FFT del micrófono.
- Red: MQTT sobre WebSocket contra el broker público `wss://broker.hivemq.com:8884/mqtt`, con `mqtt.js` desde unpkg (versión fijada). Tópicos `vampfest-v1/<sala>/p/<canal>` (presencia retenida + LWT para "ataúd"), `bite/<canal>` → `drain/<canal>` (mordida y respuesta) y `card/<canal>` → `hit/<canal>` (carta y respuesta). `pact/<canal>` lleva el pacto de sangre (`offer`, `accept`, `no`, `seal`/`sealed`, `share`, `betray` → `stolen`/`both`, `bye`); cada celular guarda su mitad en `saved.pact`. `game/0` (retenido) guarda el código de la última partida nueva: el que llega con un código viejo se reinicia. Un `p/<canal>` vacío retenido borra al jugador de la sala. El canal es automático: `scanRoom` mira los `p/+` retenidos con una conexión aparte y `chooseChannel` toma uno libre; si dos eligen el mismo a la vez, `solveClash` muda al de id mayor. Todo lo que llega se valida en `onMessage` (tipos, topes, frecuencia por atacante, y respuestas solo si hay un ataque pendiente): mantenerlo al sumar mensajes. Cada celular es dueño de su HP (guardado en `localStorage`); no hay servidor propio.
- Todos los números del juego (HP, mordida, espera, hambre, ataúd, eventos con hora, detección, red) están en el objeto `CONFIG` al principio del script. `CONFIG.VERSION` se muestra en pantalla: subirla en cada publicación.
- Instalable: `manifest.webmanifest` + `icons/` (PNG generados por código; arte provisorio). Sin service worker a propósito, para que nunca se quede una versión vieja en caché.
- Arte: los originales van en `material/` (solo en la PC, ignorado por git porque el repo es público y pesan ~2 MB cada uno). Lo que usa el juego se exporta liviano (WebP) a `img/`. Cada carta es `img/cards/<id>.webp` (todas de 352x392; las 6 de la segunda lámina tienen los carteles un poco más abajo: `tall: true` en `CONFIG.CARDS`) más una sola `img/cards/plate.webp` compartida; los textos de las cartas son HTML encima. El estilo sigue el mockup `Interfaz gótica de VampFest.png` (el sobrio, elegido por el usuario; no `Entrada gótica al VampFest.png`): tonos en `:root`, y fondo fijo en dos piezas (`img/bg-top.webp` y `img/bg-bottom.webp`) recortadas de `Castillo gótico bajo la luna llena.png`.
- No hay build, lint ni tests. El micrófono exige HTTPS (o `localhost`). El juego es solo para celular en vertical: acostado pide girarlo y en PC muestra un aviso (se saltea con `?pc` en la dirección). Para probar en una PC sin dos celulares: servir la carpeta con `python -m http.server`, abrir `127.0.0.1` y `localhost` (orígenes distintos = `localStorage` distinto) y reemplazar `navigator.mediaDevices.getUserMedia` por un oscilador en la frecuencia del otro canal.

## Git / GitHub

- Remote: `git@github.com:PabloForconi/vampfest.git` (público), rama principal `main`. La carpeta local sigue llamándose `proyecto_01`.
- El push por SSH depende de `core.sshCommand` configurado **localmente** en este repo (`ssh -i ~/.ssh/DesktopPablo -o IdentitiesOnly=yes`). En un clon nuevo hay que volver a configurarlo; no tocar la config global ni `~/.ssh/config`.
