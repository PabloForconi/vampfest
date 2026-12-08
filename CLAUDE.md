# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado del proyecto

VampFest: juego de fiesta donde los jugadores se succionan HP por cercanía (ver `README.md`).

Fase actual: prueba de proximidad por ultrasonido. Es una sola página estática (`index.html`, HTML + JS sin dependencias ni build) que usa Web Audio API: emite un tono por canal (18–20 kHz) y detecta los de otros celulares con FFT del micrófono. Se publica con GitHub Pages desde `main` (raíz): https://pabloforconi.github.io/vampfest/

- No hay build, lint ni tests. El micrófono exige HTTPS (o `localhost`), así que en el celular se prueba desde GitHub Pages.

## Git / GitHub

- Remote: `git@github.com:PabloForconi/vampfest.git` (público), rama principal `main`. La carpeta local sigue llamándose `proyecto_01`.
- El push por SSH depende de `core.sshCommand` configurado **localmente** en este repo (`ssh -i ~/.ssh/DesktopPablo -o IdentitiesOnly=yes`). En un clon nuevo hay que volver a configurarlo; no tocar la config global ni `~/.ssh/config`.
