# 🧛 Bite Me!

![Bite Me!](img/logo-white.webp)

(Nombre del proyecto y del repositorio: VampFest.)

Juego de fiesta: cada jugador tiene una barra de HP y puede succionar el HP de las personas que tiene cerca. Gana quien sobreviva a la noche con más HP o quede último con vida.

**Link:** https://pabloforconi.github.io/vampfest/

## Estado actual: prueba jugable (hasta 8 jugadores)

Los celulares se detectan entre sí por **ultrasonido** desde el navegador, sin instalar nada, y se comunican por internet para pasarse el HP.

### Cómo jugar la prueba

1. Abrí el link en 2 o más celulares (Chrome en Android, Safari en iPhone).
2. Antes de la fiesta, el que organiza crea la sala (ver **Pantalla técnica**). Los demás solo ponen su nombre (letras y números, hasta 16) y eligen su vampiro, que es de adorno: todos caen en la misma sala. El juego le da solo a cada celular un canal (tono) libre; si ya hay 8 jugadores, avisa que la sala está llena.
3. Subí el volumen al máximo, sin auriculares, y tocá **Entrar a la sala** (aceptá el permiso de micrófono).
4. Arriba ves tu barra de HP (al bajar por la página queda fija arriba). Cuando alguien está cerca aparece justo debajo, con su vida y un cartel orientativo (**lejos**, **cerca** o **muy cerca**) que cambia despacio a propósito: el botón **🩸 Succionar** le saca HP al más cercano y te lo suma a vos.

### Sonidos y efectos

- Suenan la mordida que das (mordisco y, si entra, sorbo), el golpe que recibís, los bloqueos (ajo, crucifijo y espejo, cada uno distinto), la campana al empezar una luna y la de tu muerte. También en modo bolsillo.
- El parlante de **Mi ficha** (a la derecha de «Conectado…») los apaga y queda guardado en ese celular. Solo calla esos sonidos: tu tono sigue, así que te detectan igual.
- Al morder, el botón se hunde, quedan dos marcas de colmillos y la sangre viaja hasta tu barra, que sube contando. Cuando te muerden, la pantalla se sacude, se mancha de sangre y lo que perdiste queda un instante en blanco; con luna o con Colmillo, más fuerte. Con «reducir movimiento» activado en el celular, queda solo lo que no se mueve.

### Reglas actuales

| Regla | Valor |
|---|---|
| HP inicial | 100 |
| Mordida | succiona 5 HP al más cercano |
| Espera entre mordidas | 5 s |
| **Hambre** (pantalla prendida) | −1 HP cada 30 s: hay que morder para sobrevivir |
| **Ataúd** (pantalla apagada, app en segundo plano o fuera de la sala) | −1 HP cada 5 s; los demás te ven "en el ataúd" y no te pueden morder |
| **🌕 Luna llena** | a la hora en punto (xx:00), 5 min: mordidas ×2 (10 HP) y las cartas se recargan el doble de rápido; aviso 1 min antes |
| **🩸 Luna de sangre** | a la media hora (xx:30), 3 min: mordidas ×3 (15 HP) y el ajo no protege; aviso 1 min antes |
| Muerto (0 HP) | no puede morder y deja de emitir su tono |

Todos estos números están juntos en el objeto `CONFIG`, al principio del código de `index.html`.

Las lunas usan la hora de cada celular, así que todos las ven al mismo tiempo. El daño de una mordida lo calcula el celular de la víctima.

### Cartas

Se pagan con HP propio y cada una tiene su propia recarga, más una pausa de 5 s entre dos cartas cualesquiera. Tocás la carta, se agranda con su explicación y confirmás. No podés usar una carta que te mataría.

Todos tienen las mismas 12 cartas, que aparecen de a poco, de las más simples a las más fuertes (por ahora, para probar): **6 al empezar, 3 más a los 30 s y las últimas 3 al minuto**. El reloj es de cada jugador: arranca al entrar a la sala y en cada partida nueva. Se cambia en `CONFIG.STAGES_MS` y en el `stage` de cada carta.

| Carta | Aparece | Grupo | Costo | Recarga | Efecto |
|---|---|---|---|---|---|
| Estaca | Inicio | Ataque | 15 | 0:45 | 25 de daño al más cercano, solo si está "muy cerca" |
| Agua bendita | Inicio | Ataque | 15 | 1:00 | salpica: 10 de daño a los 3 más cercanos |
| Ajo | Inicio | Defensa | 10 | 1:00 * | por 1 min nadie te puede morder, salvo con colmillo (no funciona con luna de sangre) |
| Crucifijo | Inicio | Defensa | 10 | 1:00 * | por 1 min las cartas de ataque y la maldición no te afectan, salvo la bala de plata |
| Veneno | Inicio | Especial | 15 | 1:00 * | te lo tomás vos: por 2 min, quien te muerda queda envenenado (−5 HP cada 10 s, 5 veces). Nadie se entera hasta que muerde |
| Antídoto | Inicio | Especial | 5 | 0:45 | te cura el veneno |
| Colmillo | 30 s | Ataque | 5 | 1:00 * | tu próxima mordida (en 1 min) saca el doble, hasta 30 HP, y atraviesa el ajo |
| Murciélago | 30 s | Defensa | 10 | 1:15 * | por 45 s nadie te detecta (se apaga tu tono), pero no podés morder ni usar cartas sobre otros |
| Cáliz | 30 s | Especial | 10 | 0:45 | le das 10 HP al más cercano (no revive muertos) |
| Bala de plata | 1 min | Ataque | 20 | 1:30 | 25 de daño al más cercano a cualquier distancia; atraviesa el crucifijo y el espejo |
| Espejo | 1 min | Defensa | 15 | 1:00 * | por 1 min, la próxima carta de ataque o maldición le vuelve al que la tiró (una sola vez) |
| Maldición | 1 min | Especial | 10 | 1:00 | el más cercano no puede usar cartas por 30 s |

\* Empieza cuando termina el efecto.

Cómo se ven: **a pleno color**, lista. **Blanco y negro con el color subiendo**, recargando. **Color que baja con línea dorada**, efecto activo. **Apagada y con una banda roja**, cargada pero no se puede usar ahora: la banda dice por qué («Nadie cerca», «Falta HP», «Sin veneno»…).

- El envenenado igual se queda con el HP que succionó. El veneno no se acumula: volver a morder sangre envenenada reinicia la cuenta. Puede matar.
- El crucifijo no evita ni cura el veneno.
- El daño de las cartas no se suma a tu HP (a diferencia de la mordida) y las lunas no lo multiplican.

### Pacto de sangre

Banner debajo de la lista de jugadores. Al tocarlo se abre la explicación y se elige con quién.

1. Se lo proponés a cualquiera de la sala, aunque esté lejos. Tiene 1 min para responder.
2. Si acepta, tienen **2 min para acercarse**: se sella solo cuando los celulares se detectan. Hasta entonces se pueden morder igual.
3. Dura **10 min**. No se pueden morder ni tirar cartas de ataque entre ellos (el cáliz sí), y el daño de mordidas y cartas ajenas se reparte entre los dos. El hambre, el veneno y el costo de las cartas no se reparten.
4. Si llegan al final, **+20 HP cada uno**.
5. **Traición:** estando cerca, uno le roba hasta 30 HP al otro y se corta el pacto. Tarda 10 s, en secreto; si en ese rato el otro también traiciona, los dos pierden 30. En los últimos 15 s ya no se puede.

Un solo pacto a la vez. Nadie más lo ve: si le proponés a alguien que ya tiene uno, solo te llega que no aceptó. Si uno muere o sale de la sala, se corta y nadie gana nada. Los números están en `CONFIG.PACT`.

### Fin de la partida

Gana **el último vivo**. A los 3 s de quedar solo aparece la pantalla de victoria en su celular, y en el de los muertos quién ganó. Muestra también el segundo y el tercer puesto (y el tuyo, si quedaste más abajo) con cuánto aguantó cada uno. Si mueren todos, dice que nadie sobrevivió y muestra a los que más aguantaron.

**Highlights** reparte premios con lo que hizo cada uno (a quién mordió más, si traicionó, cuánto estuvo en el ataúd…): al menos uno por jugador. Después de cerrar, se vuelve a abrir con **Ver quién ganó**, cerca del final de la pantalla de juego.

- Tiene que haber muerto al menos un rival: si los demás solo se van de la sala, no hay ganador.
- El que está en el ataúd cuenta como vivo hasta que seguro se le acabó el HP.
- El ganador ya no pierde HP por hambre. Si entra alguien más, la partida sigue.
- Dos con un pacto no ganan juntos: tiene que quedar uno.

### Lista de jugadores y sala

- **Salir** te borra de la lista de todos al instante.
- El que apagó la pantalla o perdió la conexión queda "en el ataúd" hasta 10 min y después se lo quita solo. El que organiza también lo puede quitar a mano, con la **✕** de la pestaña Sala de la pantalla técnica. Si vuelve, reaparece con su HP.
- **Empezar de cero** lo maneja solo el que organiza, con **Crear sala nueva** en la pantalla técnica: todos vuelven a 100 HP, sin efectos ni recargas, y se quita a los que están en el ataúd. El que no estaba se reinicia al volver. **Entrar a la sala** sigue con el HP que tenías.

### Instalar en el celular

En Android aparece un botón **📲 Agregar a la pantalla de inicio** en la pantalla de entrada. En iPhone: **Compartir → Agregar a inicio**. Se abre a pantalla completa, con ícono propio.

### Versión

Abajo de todo se ve la versión (por ejemplo `Bite Me! v0.8`). Si no coincide con la última publicada, recargá la página.

### Modo bolsillo

El botón **🌑 Modo bolsillo** pone la pantalla totalmente negra sin bloquear el celular, para poder guardarlo en el bolsillo sin caer en el ataúd. Los toques no hacen nada; para salir hay que **mantener apretado 1,5 s**. Si te muerden, suena el golpe y el celular vibra (en Android).

### Pantalla técnica (oculta)

Se abre **tocando el número de versión** en la pantalla de entrada, abajo de todo (o con `?debug` en la dirección). Dentro del juego no aparece nada técnico. Tiene tres pestañas:

- **Sala:** quién está adentro, la **✕** para quitar a los que están en el ataúd, y **Crear sala nueva**: la vacía y todos arrancan de cero. Conviene hacerlo antes de cada fiesta. Hay una sola sala (`CONFIG.ROOM`); para probar aparte, agregar `?sala=otra` a la dirección en todos los celulares.
- **Detalles:** el volumen del tono y la banda de frecuencia (por defecto 18–20 kHz; tiene que ser la misma en todos; los dos valen para jugar hasta recargar la página), una prueba de micrófono con las barras de cada canal y el espectro, y un botón para reiniciar tu HP.
- **Tonos** (`tonos.html`, que también se puede abrir sola, por ejemplo en una PC): un aparato emite hasta 24 tonos y otro muestra cuáles reconoce. Es para saber si entran más de 8 jugadores; el juego sigue usando 8.

### Cómo funciona

- **Proximidad:** cada celular emite un tono puro en la frecuencia de su canal (por ejemplo 18.0, 18.3, 18.6 … 20.1 kHz) y analiza el micrófono con una FFT. Si encuentra un pico en la frecuencia de otro canal, por encima del ruido de fondo, lo marca como cercano.
- **Red:** los celulares intercambian presencia, mordidas y HP por un broker MQTT público (HiveMQ, sin cuenta). Es suficiente para probar, pero cualquiera que conozca el nombre de la sala puede ver los mensajes.
- **HP:** cada celular guarda su propio HP en el navegador. Si salís y volvés a entrar, seguís con tu HP (menos el tiempo que estuviste en el ataúd).
