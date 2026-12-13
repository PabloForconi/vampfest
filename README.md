# 🧛 Bite Me!

![Bite Me!](img/logo.webp)

(Nombre del proyecto y del repositorio: VampFest.)

Juego de fiesta: cada jugador tiene una barra de HP y puede succionar el HP de las personas que tiene cerca. Gana quien sobreviva a la noche con más HP o quede último con vida.

**Link:** https://pabloforconi.github.io/vampfest/

## Estado actual: prueba jugable (hasta 8 jugadores)

Los celulares se detectan entre sí por **ultrasonido** desde el navegador, sin instalar nada, y se comunican por internet para pasarse el HP.

### Cómo jugar la prueba

1. Abrí el link en 2 o más celulares (Chrome en Android, Safari en iPhone).
2. Poné tu nombre, la **misma sala** en todos, un **canal distinto** en cada uno y la **misma banda** en todos.
3. Subí el volumen al máximo, sin auriculares, y tocá **Entrar a la sala** (aceptá el permiso de micrófono).
4. Arriba ves tu barra de HP. Cuando alguien está cerca aparece en **Más cercanos**: el botón **🩸 Succionar** le saca HP al más cercano y te lo suma a vos.

### Reglas actuales

| Regla | Valor |
|---|---|
| HP inicial | 100 |
| Mordida | succiona 10 HP al más cercano |
| Espera entre mordidas | 5 s |
| **Hambre** (pantalla prendida) | −1 HP cada 30 s: hay que morder para sobrevivir |
| **Ataúd** (pantalla apagada, app en segundo plano o fuera de la sala) | −1 HP cada 5 s; los demás te ven "en el ataúd" y no te pueden morder |
| **🌕 Luna llena** | a la hora en punto (xx:00), 5 min: mordidas ×2 (20 HP) y las cartas se recargan el doble de rápido; aviso 1 min antes |
| **🩸 Luna de sangre** | a la media hora (xx:30), 3 min: mordidas ×3 (30 HP) y el ajo no protege; aviso 1 min antes |
| Muerto (0 HP) | no puede morder y deja de emitir su tono |

Todos estos números están juntos en el objeto `CONFIG`, al principio del código de `index.html`.

Las lunas usan la hora de cada celular, así que todos las ven al mismo tiempo. El daño de una mordida lo calcula el celular de la víctima.

### Cartas

Se pagan con HP propio y cada una tiene su propia recarga, más una pausa de 5 s entre dos cartas cualesquiera. Tocás la carta, se agranda con su explicación y confirmás. No podés usar una carta que te mataría.

Hay 12 cartas y a cada jugador le tocan **6 al azar** (2 de ataque, 2 de defensa y 2 especiales). Se reparten al entrar a la sala y en cada partida nueva.

| Carta | Grupo | Costo | Recarga | Efecto |
|---|---|---|---|---|
| Estaca | Ataque | 15 | 0:45 | 25 de daño al más cercano, solo si está "muy cerca" |
| Agua bendita | Ataque | 15 | 1:00 | salpica: 10 de daño a los 3 más cercanos |
| Bala de plata | Ataque | 20 | 1:30 | 25 de daño al más cercano a cualquier distancia; atraviesa el crucifijo y el espejo |
| Colmillo | Ataque | 10 | 1:00 * | tu próxima mordida (en 1 min) saca el doble, hasta 40 HP; se gasta aunque la frenen |
| Ajo | Defensa | 10 | 1:00 * | por 1 min nadie te puede morder (no funciona con luna de sangre) |
| Crucifijo | Defensa | 10 | 1:00 * | por 1 min las cartas de ataque y la maldición no te afectan, salvo la bala de plata |
| Espejo | Defensa | 15 | 1:00 * | por 1 min, la próxima carta de ataque o maldición le vuelve al que la tiró (una sola vez) |
| Murciélago | Defensa | 10 | 1:15 * | por 45 s nadie te detecta (se apaga tu tono), pero no podés morder ni usar cartas sobre otros |
| Veneno | Especial | 15 | 1:00 * | te lo tomás vos: por 2 min, quien te muerda queda envenenado (−5 HP cada 10 s, 5 veces). Nadie se entera hasta que muerde |
| Cáliz | Especial | 10 | 0:45 | le das 10 HP al más cercano (no revive muertos) |
| Maldición | Especial | 10 | 1:00 | el más cercano no puede usar cartas por 30 s |
| Antídoto | Especial | 5 | 0:45 | te cura el veneno |

\* Empieza cuando termina el efecto.

Cómo se ven: **a pleno color**, lista. **Blanco y negro con el color subiendo**, recargando. **Color que baja con línea dorada**, efecto activo. **En color pero oscura**, cargada pero no se puede usar ahora (falta HP o no hay nadie cerca).

- El envenenado igual se queda con el HP que succionó. El veneno no se acumula: volver a morder sangre envenenada reinicia la cuenta. Puede matar.
- El crucifijo no evita ni cura el veneno.
- El daño de las cartas no se suma a tu HP (a diferencia de la mordida) y las lunas no lo multiplican.

### Lista de jugadores y partida nueva

- **Salir** te borra de la lista de todos al instante.
- El que apagó la pantalla o perdió la conexión queda "en el ataúd" hasta 10 min y después se lo quita solo. También se lo puede quitar a mano con la **✕**. Si vuelve, reaparece con su HP.
- **Partida nueva** (abajo de todo, la puede tocar cualquiera) pone a todos los de la sala en 100 HP, sin efectos ni recargas, y quita a los que están en el ataúd. El que no estaba se reinicia al volver.

### Instalar en el celular

En Android aparece un botón **📲 Agregar a la pantalla de inicio** en la pantalla de entrada. En iPhone: **Compartir → Agregar a inicio**. Se abre a pantalla completa, con ícono propio.

### Versión

Abajo de todo se ve la versión (por ejemplo `Bite Me! v0.8`). Si no coincide con la última publicada, recargá la página.

### Modo bolsillo

El botón **🌑 Modo bolsillo** pone la pantalla totalmente negra sin bloquear el celular, para poder guardarlo en el bolsillo sin caer en el ataúd. Los toques no hacen nada; para salir hay que **mantener apretado 1,5 s**. Si te muerden, el celular vibra (en Android).

### Detalles técnicos

Están ocultos. Para mostrarlos u ocultarlos, **tocá el número de versión** abajo de todo (o abrí el link con `?debug`). La elección queda guardada en el celular. Ahí están las barras de cada canal, el espectro de audio, el control y el volumen del tono, y un botón para reiniciar tu HP.

### Cómo funciona

- **Proximidad:** cada celular emite un tono puro en la frecuencia de su canal (por ejemplo 18.0, 18.3, 18.6 … 20.1 kHz) y analiza el micrófono con una FFT. Si encuentra un pico en la frecuencia de otro canal, por encima del ruido de fondo, lo marca como cercano.
- **Red:** los celulares intercambian presencia, mordidas y HP por un broker MQTT público (HiveMQ, sin cuenta). Es suficiente para probar, pero cualquiera que conozca el nombre de la sala puede ver los mensajes.
- **HP:** cada celular guarda su propio HP en el navegador. Si volvés a entrar con la misma sala y canal, seguís con tu HP (menos el tiempo que estuviste en el ataúd).
