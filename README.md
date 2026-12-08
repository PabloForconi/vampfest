# 🧛 VampFest

Juego de fiesta: cada jugador tiene una barra de HP y puede succionar el HP de las personas que tiene cerca. Gana quien sobreviva a la noche con más HP o quede último con vida.

## Estado actual: prueba de proximidad por ultrasonido

Antes de construir el juego, esta página prueba si los celulares pueden detectarse entre sí por **ultrasonido** desde el navegador (sin instalar nada).

**Link:** https://pabloforconi.github.io/vampfest/

### Cómo probar

1. Abrí el link en 2 o más celulares (Chrome en Android, Safari en iPhone).
2. Elegí un **canal distinto** en cada uno y la **misma banda** en todos.
3. Subí el volumen al máximo, sin auriculares, y tocá **Empezar** (aceptá el permiso de micrófono).
4. Mirá "Más cercanos" y las barras de cada canal mientras acercás y alejás los celulares.

### Qué conviene probar

- Si cada celular capta **su propio tono** (aparece un ✅ arriba).
- A qué distancia deja de detectar a los otros.
- Si la intensidad (dB) sube al acercarse y sirve para ordenar quién está más cerca.
- Con el celular en el bolsillo.
- **Con música fuerte** de fondo.
- Repetir todo en las tres bandas: 17 kHz (más compatible, algo audible), 18 kHz (recomendada) y 19 kHz (más inaudible, puede que algunos celulares no la emitan o no la capten).
- Preguntar a la persona más joven del grupo si oye algún pitido en cada banda.

### Cómo funciona

Cada celular emite un tono puro en la frecuencia de su canal (18.0, 18.3, 18.6 … 20.1 kHz) y analiza el micrófono con una FFT. Si encuentra un pico en la frecuencia de otro canal, por encima del ruido de fondo, lo marca como detectado.
