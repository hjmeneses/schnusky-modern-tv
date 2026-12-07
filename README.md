# Schnusky Modern TV for OBS

*Modern TV effects for OBS: digital glitches, a light trace, a black hole, a spreading fungus and digital rain.*

Shaders para **OBS Studio** con efectos de la televisión y el streaming de hoy: señal digital que se rompe, un trazo de luz para títulos, un agujero negro de película, un hongo que invade la pantalla y lluvia digital.

Es la colección hermana de [Schnusky Retro TV](https://github.com/hjmeneses/schnusky-retro-tv), que va de los efectos de los 60.

*[English below](#english)*

## Requisitos

- OBS Studio
- Plugin [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter)

## Shaders

| Archivo | Qué hace |
|---|---|
| `glitch.shader` | La escena se rompe sola, como si hackearan el stream: glitches pequeños cada 10–30 s y uno completo cada 30–60 s, en momentos al azar. |
| `trazo-de-luz.shader` | Una línea de luz con núcleo blanco y resplandor recorre el contorno de un texto o logo, al estilo de los plugins de "sable de luz". |
| `gargantua.shader` | Un agujero negro con disco de acreción en tiempo real, inspirado en el de *Interstellar*: el rayo de cada píxel se dobla de verdad alrededor del agujero. |
| `hongo.shader` | Un hongo (micelio) que crece sobre la escena con hebras que se ramifican, inspirado en las intros donde el hongo invade la pantalla (*The Last of Us*). |
| `hongo-transicion.shader` | El mismo hongo como **transición de escena**: cubre la escena actual, cambia a la nueva y se retira hacia su origen. |
| `lluvia-digital.shader` | Columnas de caracteres que caen: la lluvia de código verde clásica, o una lluvia que revela la imagen que hay debajo. |

## Instalación

1. Descarga los archivos `.shader` (o clona el repo).
2. En OBS, clic derecho sobre la escena o fuente → **Filtros** → **+** → **User-defined shader**.
3. Activa **Load shader text from file** y elige el archivo `.shader`.
4. Ajusta los parámetros.

Con [Shader Dock](https://github.com/hjmeneses/shader-dock) (plugin) u [Schnusky Shader Dock](https://github.com/hjmeneses/schnusky-shader-dock) (de navegador) los controlas desde un dock: encender y apagar el glitch y Gargantúa, o disparar el trazo de luz con ▶.

## Glitch digital (`glitch.shader`)

![Escena limpia, glitch pequeño, limpia otra vez y glitch completo](images/glitch.gif)

<sub>Simulación aproximada del shader en una escena de ejemplo: un glitch pequeño y luego uno completo. En vivo salen al azar cada 10–30 s y cada 30–60 s. / Approximate simulation: a small glitch, then a full one.</sub>

Aplícalo a la **escena** completa (o a una fuente, si solo quieres que falle esa).

| Tipo | Cada cuánto | Qué pasa |
|---|---|---|
| Pequeño | 10–30 s, al azar | Dos o tres tirones: franjas horizontales corridas, separación RGB, algún bloque fuera de lugar |
| Completo | 30–60 s, al azar | Toda la escena se desarma: saltos verticales, pixelado, bloques con colores dañados, líneas de ruido, apagones y destellos. Luego se recupera |

La separación entre dos glitches seguidos siempre queda dentro del rango, aunque lleves horas en vivo. El primero de cada tipo puede llegar antes, porque se cuenta desde que se activa el filtro. Si un pequeño cae durante el completo, manda el completo. Fuera de los glitches la imagen pasa tal cual.

| Parámetro | Efecto |
|---|---|
| Modo | *Normal (al azar)*, o *Probar glitch pequeño / completo* en bucle para ajustarlo sin esperar |
| Glitches pequeños / Glitch completo | Enciende o apaga cada tipo |
| Mínimo / Máximo entre glitches | El rango de segundos entre un glitch y el siguiente |
| Duración / Intensidad | Cuánto dura cada glitch y qué tan fuerte es |
| Separación RGB | Qué tanto se separan los canales de color |
| Tamaño de los bloques | Tamaño de los bloques de compresión dañada |
| Cambios por segundo del glitch | Qué tan "a saltos" se mueve el glitch |
| Semilla | Cambia el patrón de tiempos. Usa una distinta en cada escena para que no fallen todas a la vez |

El conteo empieza cuando se activa el filtro: al recargar el shader o reiniciar OBS empieza de cero.

## Trazo de luz (`trazo-de-luz.shader`)

![Trazo de luz: el contorno se enciende con la fuente oculta, la fuente aparece detrás de la luz, y modo eléctrico](images/trazo-de-luz.png)

<sub>Capturas del shader en OBS: barrido con la fuente oculta, barrido con la fuente apareciendo detrás de la luz, y modo eléctrico. / Captures from OBS: sweep with the source hidden, sweep revealing the source, electric mode.</sub>

Aplícalo a una **fuente de texto, logo o imagen con transparencia**. Como el resplandor sale de la fuente, dale margen con *Expand Left/Right/Top/Bottom* en las opciones del filtro.

Es una secuencia (Progreso de 0 a 100, o en bucle). La luz recorre el contorno durante el 0–70, el contorno queda encendido hasta el 80 y luego se apaga.

| Parámetro | Efecto |
|---|---|
| Modo | *Barrido*: la luz cruza en línea recta. *Giro*: la luz le da la vuelta al título por fuera, como en una pista (por arriba, baja por un extremo, regresa por abajo), con el contorno ya encendido tenue. *Eléctrico*: tramos que se encienden y apagan al azar. *Radar*: una vuelta con velocidad angular constante (en un título ancho se demora en el centro y vuela en los extremos) |
| Dirección | Ángulo del barrido (0 = de izquierda a derecha, 90 = de arriba abajo) o punto de arranque del giro o del radar |
| Fuente | Aparece detrás del trazo, siempre visible u oculta (solo el trazo) |
| Contorno de | Transparencia, o brillo para logos sobre fondo negro |
| Color del núcleo / del resplandor | El centro de la línea y el halo |
| Grosor, alcance e intensidad | Ancho del núcleo, hasta dónde llega el resplandor y qué tan fuerte es |
| Largo de la estela / Brillo que queda | Cuánto dura la cola de luz y cuánto brilla el contorno después |
| Temblor, velocidad de la energía, parpadeo | El temblor del trazo, como de electricidad o fuego |

> Este shader barre la imagen. Si quieres que la luz siga cada contorno en orden, letra por letra y con sus huecos, usa el plugin [Light Trace](https://github.com/hjmeneses/light-trace).

## Gargantúa — agujero negro (`gargantua.shader`)

![Gargantúa: agujero negro con disco de acreción, el lado izquierdo más brillante por Doppler](images/gargantua.jpg)

<sub>Captura del shader en OBS a 1080p. / Capture from OBS at 1080p.</sub>

Tiene dos modos:

- **Fondo: Estrellas.** Aplícalo a una **fuente de color negro** (o a una escena vacía); no usa la imagen de entrada.
- **Fondo: Escena.** Aplícalo a una **escena o grupo** y el lente la deforma: se estira alrededor del agujero, junto a la sombra aparece invertida (la imagen del otro lado) y lo que queda detrás del agujero forma el anillo de Einstein. Donde el lente no llega, la escena sale idéntica. Con *Mostrar disco* apagado queda solo la distorsión; con *Posición X/Y* lo pones donde quieras, o lo animas para que cruce la escena.

Cada píxel lanza un rayo que se dobla alrededor del agujero con la aceleración de un fotón en Schwarzschild, así que el lado lejano del disco aparece arriba y abajo de la sombra. El lado que viene hacia ti brilla más y es más blanco (Doppler), y el anillo de fotones hereda ese mismo color y las vetas del disco. El centro queda negro puro.

| Parámetro | Efecto |
|---|---|
| Fondo | *Estrellas*, o *Escena*: el lente deforma la imagen a la que aplicas el filtro |
| Posición X / Y | Dónde va el agujero (0 = centro) |
| Mostrar disco | Apagado: sin disco, anillo ni glow, solo la sombra y el lente |
| Radio del agujero | Tamaño de la sombra en pantalla |
| Disco: radio interior / exterior | Dónde empieza y termina el disco, en radios del agujero |
| Disco: grosor | Qué tan opaco es el disco |
| Inclinación de la cámara | Grados sobre el plano del disco: bajo = el arco de arriba casi vertical |
| Velocidad de giro | Qué tan rápido gira el disco |
| Doppler | Diferencia de brillo y color entre el lado que se acerca y el que se aleja |
| Lente gravitacional | 0 = sin curvar la luz, 1 = física completa |
| Alcance del lente | Hasta dónde llega la deformación del fondo: bajo = solo junto al agujero |
| Brillo del disco / Glow / Exposición | Brillo del disco, resplandor alrededor y exposición final |
| Densidad de estrellas | Estrellas de fondo (0 = sin estrellas) |
| Calidad (pasos del rayo) | 32, 64 o 128 pasos. 64 tarda unos 2.7 ms de GPU a 1080p en una GTX 1650 Ti de laptop |

La spec completa y sus criterios de aceptación están en [`docs/gargantua-spec.md`](docs/gargantua-spec.md); [`tools/gargantua_tests.py`](tools/gargantua_tests.py) los verifica contra OBS por obs-websocket.

## Hongo (`hongo.shader`, `hongo-transicion.shader`)

![Hongo: hebras ocre que nacen detrás de un título de prueba y se extienden sobre fondo negro](images/hongo.jpg)

<sub>Captura del shader en OBS a mitad del crecimiento, con *Detrás de la imagen* sobre un título de prueba. / Capture from OBS halfway through the growth, with *Behind the image* on a test title.</sub>

El hongo nace en un punto (por defecto el centro) o en el origen que elijas y se extiende con hebras que serpentean y se abren. Las gruesas van adelante y las finas rellenan detrás, así que parece ramificarse; las puntas brillan donde todavía avanza. Detrás del frente se cierra un cuerpo oscuro con textura, y lo que está a punto de cubrirse se oscurece un poco. No guarda estado: todo sale del ruido fractal cada cuadro, así que puedes mover el *Progreso* hacia atrás y adelante.

Es un filtro de secuencia como los títulos: en bucle crece, se queda y se retira; con el bucle apagado lo mueves con *Progreso* (o desde el dock). En una **fuente de color negra** se ve solo el hongo.

**Como intro, detrás de un título:** pon el logo o el texto solo en una escena (sin fondo), aplícale el filtro a esa escena con *Detrás de la imagen* y coloca *Posición X/Y* en el centro del logo. El hongo nace escondido detrás del título y se abre hacia afuera; el título queda encima. Pon esa escena sobre un fondo negro, o deja *Relleno entre venas* alto para que el hongo mismo oscurezca todo.

**Como transición:** **Transiciones de escena** → **+** → **User-defined shader** → **Load shader text from file** → `hongo-transicion.shader`. Crece hasta cubrir todo, cambia de escena mientras está cubierto y se retira hacia su origen. *Tiempo cubierta* es cuánto se queda cubierto a la mitad.

| Parámetro | Efecto |
|---|---|
| Reproducir en bucle / Duración / Progreso | Igual que los otros filtros de secuencia (solo en el filtro) |
| Retirarse al final del bucle | En bucle: después de cubrir, se retira hacia el origen (solo en el filtro) |
| Origen | *Punto* (con Posición X/Y), *Puntos al azar*, *Desde los bordes* o *Desde abajo* |
| Posición X / Y | Dónde nace el hongo con *Punto* (0 = centro) |
| Detrás de la imagen | La fuente queda encima del hongo, como un logo (solo en el filtro) |
| Cantidad de puntos | Cuántas colonias con *Puntos al azar* (1–8); donde se juntan, sus hebras se cruzan |
| Tamaño de las venas | Escala de las hebras, en % del alto |
| Ramas finas | Cuántas octavas de hebras finas se dibujan |
| Relleno entre venas | Qué tan opaco es el cuerpo entre las hebras (solo en el filtro; la transición siempre cubre todo) |
| Color del cuerpo / de las venas / de las puntas | Por defecto, ocres sobre café oscuro |
| Brillo de las puntas | Resplandor donde el hongo todavía crece |
| Mancha delante del frente | Cuánto se oscurece la escena justo antes de que llegue el hongo |
| Tiempo cubierta | Solo en la transición: cuánto tiempo se queda cubierta la pantalla a la mitad |
| Movimiento | Las hebras respiran y el hongo se desliza despacio (0 = quieto) |
| Variación (semilla) | Otro dibujo y otras posiciones de los puntos |

## Lluvia digital (`lluvia-digital.shader`)

![Lluvia digital: lluvia clásica (estilo 1999) sobre una fuente de color negra, y Revela la imagen sobre la foto de Gargantúa](images/lluvia-digital.jpg)

Tiene dos estilos **Película**, *1999 (títulos de apertura)* y *2003 (Reloaded / Revolutions)*, que reproducen el efecto siguiendo el análisis de [Rezmason/matrix](https://github.com/Rezmason/matrix) (MIT), el mismo que tomaron sus versiones `operator` y `classic`:

- **Los caracteres no se mueven.** Lo que cae es una onda de luz con forma de diente de sierra, que se estira y se encoge (*wobble*) en cada columna. Por eso las estelas tienen largos distintos y nunca dejan columnas vacías al azar.
- **El color sale de una paleta:** el brillo, con el bloom ya sumado, pasa por la paleta de la película (negro, verde y blanco). No es un verde multiplicado. En 1999 todos los caracteres tienen el mismo brillo y solo la cabeza destaca; en 2003 hay degradado.
- **La cabeza** es la celda donde la onda salta, y tiene su propio color: menta en 1999, casi blanca en 2003.
- **Los caracteres cambian al azar** cada ~1.7 s a saltos (1999) o cada ~0.56 s (2003), sin acelerar en la cabeza.
- **La rejilla** es de 108 columnas con celdas 1.35 veces más altas y glifos ampliados con la orilla recortada (1999), o de 80 columnas cuadradas (2003).
- **Ondas en caja (1999):** un marco de luz que se abre desde un punto al azar cada ~10 s.

El bloom no necesita pasadas extra: las escalas chicas salen del borde suave de cada glifo y las grandes de sumar las celdas vecinas con gaussianas.

El estilo **Libre** usa los ajustes de abajo: columnas de caracteres que caen de celda en celda. La cabeza baja casi blanca, como fósforo recién encendido, y la estela se vuelve verde y se apaga. Los caracteres son katakana de medio ancho (algunos en espejo) y números, y cambian solos de vez en cuando; en la cabeza, más rápido. Cada columna tiene dos gotas con su propia velocidad, y hasta tres capas de profundidad: las de atrás son más chicas, lentas, tenues y desenfocadas.

Por defecto usa los glifos clásicos de la película (1999, *Reloaded*, *Revolutions*), tal como los reconstruyó Jeremy Sachs en [Rezmason/matrix](https://github.com/Rezmason/matrix) (MIT) a partir de material promocional de la época. También trae katakana y números de [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP) (licencia OFL) y un juego de *Trazos al azar*: símbolos inventados que no son de ningún alfabeto. Todos van dentro del shader como mapas de bits (12×12 los de la película, 8×12 los de Noto), así que no necesita archivos aparte. [`tools/rain_glyphs.py`](tools/rain_glyphs.py) los genera a partir de `Matrix-Code.ttf` (en `assets/` de Rezmason/matrix) y de Noto Sans JP.

- **Lluvia clásica:** caracteres verdes sobre negro. En una **fuente de color negra** se ve solo la lluvia; con *Fondo transparente* la puedes poner encima de otra cosa, y con *Imagen de fondo* dejas ver la fuente atenuada detrás.
- **Revela la imagen:** la imagen queda armada con caracteres. Cada carácter toma el color y el brillo de la imagen en su celda, y la lluvia los enciende al pasar. Con *Revela* en 0 la imagen se ve solo dentro de los caracteres; en 1 la estela muestra la imagen completa. En una fuente con transparencia (un logo, un texto) la lluvia cae solo sobre la fuente.

| Parámetro | Efecto |
|---|---|
| Modo | *Lluvia clásica* o *Revela la imagen* |
| Estilo | *Película 1999*, *Película 2003* o *Libre* |
| Película: tamaño / velocidad / resplandor | Solo en los estilos de película: 1 = como en la película |
| Película 1999: ondas en caja | Enciende o apaga las ondas en caja |
| Caracteres | *Película* (por defecto), *Katakana y números*, *Solo katakana*, *Solo números* o *Trazos al azar* |
| Katakana en espejo | Voltea algunos katakana de Noto al azar (los de la película ya vienen en espejo) |
| Capas de profundidad | 1 a 3; las de atrás son más chicas, lentas, tenues y desenfocadas |
| Tamaño de los caracteres | Alto de cada celda de la capa de enfrente, en % del alto de la fuente |
| Velocidad / Largo de la estela | Celdas por segundo (cada columna varía alrededor de ese valor) y cuántas celdas dura la estela |
| Densidad de la lluvia | Qué tan seguido vuelve a caer cada columna |
| Cambio de caracteres | Cuántas veces por segundo cambia cada carácter (0 = fijos) |
| Grosor del trazo / Resplandor | Grosor de los caracteres y el brillo alrededor |
| Color de la lluvia / de la cabeza | Verde y casi blanco por defecto |
| Brillo de fósforo de la cabeza | En cuántas celdas pasa la cabeza de blanco a verde |
| Revela / Teñir | Solo en *Revela la imagen*: cuánto de la celda muestra la imagen, y cuánto se tiñe con el color de la lluvia |
| Caracteres siempre visibles | Solo en *Revela la imagen*: brillo mínimo de todas las celdas. Así la imagen completa queda armada con caracteres (las zonas claras con caracteres brillantes) y la lluvia la enciende al pasar. En 0, la imagen solo aparece donde pasa la lluvia |
| Imagen de fondo | La fuente atenuada detrás de la lluvia (0 = negro) |
| Fondo transparente | Sin el negro: solo la lluvia (y la imagen de fondo, si la subes) |
| Variación (semilla) | Otras velocidades, otros caracteres |

## macOS y Linux

En macOS y Linux, OBS dibuja con OpenGL en lugar de Direct3D, y obs-shaderfilter traduce cada shader a GLSL al cargarlo. Algunas cosas que Direct3D acepta fallan en esa traducción, por ejemplo conversiones al estilo de C como `(float)x` o `pow` de un vector con un exponente que no es vector.

Por eso cada shader de este repo se revisó sin abrir OBS por los dos caminos: con el mismo analizador de efectos de libobs y la misma traducción a GLSL que hace OBS, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D de Microsoft. Todos compilan en los dos. La revisión encontró `pow` de vectores en Gargantúa, que impedían cargarlo en OpenGL, y ya están corregidos. Además se cargaron en OBS 33 real, sin abrir su ventana: un programa pequeño usa la misma libobs que OBS, carga obs-shaderfilter y crea el filtro con cada shader. Se probó en OpenGL y en Direct3D en Windows (tarjeta NVIDIA) y en OpenGL con Mesa en Ubuntu 26.04 (WSL). Todos cargan sin errores en los tres. Como control, versiones con los errores de arriba (`(float)x`, `pow` de vector) fallan en los tres, así que la revisión sin OBS da el mismo resultado que OBS.

Falta probarlos en una Mac; si algo se ve distinto ahí, abre un issue.

---

## English

Shaders for **OBS Studio** with today's TV and streaming effects: a digital signal that breaks up, a light trace for titles, a movie black hole, a fungus that takes over the screen and digital rain.

It is the sister collection of [Schnusky Retro TV](https://github.com/hjmeneses/schnusky-retro-tv), which covers 1960s effects.

### Requirements

- OBS Studio
- [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) plugin

### Shaders

English versions, with English labels and comments, are in the [`en/`](en) folder; the Spanish originals are in the root, with the same code.

| File (English / Spanish) | What it does |
|---|---|
| `en/glitch.shader` / `glitch.shader` | The scene breaks up on its own, as if the stream were being hacked: small glitches every 10–30 s and a full one every 30–60 s, at random times. |
| `en/light-trace.shader` / `trazo-de-luz.shader` | A line of light with a white core and a glow runs along the outline of a text or logo, in the style of "light saber" plugins. |
| `en/gargantua.shader` / `gargantua.shader` | A real-time black hole with an accretion disk, inspired by the one in *Interstellar*: each pixel's ray really bends around the black hole. |
| `en/fungus.shader` / `hongo.shader` | A fungus (mycelium) that grows over the scene with branching threads, inspired by the intros where the fungus takes over the screen (*The Last of Us*). |
| `en/fungus-transition.shader` / `hongo-transicion.shader` | The same fungus as a **scene transition**: it covers the current scene, switches to the new one and pulls back to its origin. |
| `en/digital-rain.shader` / `lluvia-digital.shader` | Columns of falling characters: the classic green code rain, or a rain that reveals the image underneath. |

### Installation

1. Download the `.shader` files (or clone the repo).
2. In OBS, right-click the scene or source → **Filters** → **+** → **User-defined shader**.
3. Turn on **Load shader text from file** and pick the `.shader` file.
4. Adjust the parameters.

With [Shader Dock](https://github.com/hjmeneses/shader-dock) (plugin) or [Schnusky Shader Dock](https://github.com/hjmeneses/schnusky-shader-dock) (browser) you control them from a dock: switch the glitch and Gargantua on and off, or fire the light trace with ▶.

### Digital glitch (`en/glitch.shader`)

![Clean scene, small glitch, clean again and full glitch](images/glitch.gif)

<sub>Approximate simulation of the shader on a sample scene: a small glitch and then a full one. Live, they come at random every 10–30 s and every 30–60 s.</sub>

Apply it to the whole **scene** (or to one source, if you only want that one to break).

| Type | How often | What happens |
|---|---|---|
| Small | 10–30 s, at random | Two or three jolts: shifted horizontal stripes, RGB split, a block out of place |
| Full | 30–60 s, at random | The whole scene falls apart: vertical jumps, pixelation, blocks with damaged colours, noise lines, blackouts and flashes. Then it recovers |

The gap between two glitches in a row always stays within the range, even after hours live. The first one of each type can come sooner, because it is counted from when the filter turns on. If a small one lands during the full one, the full one wins. Outside the glitches the image passes through unchanged.

| Parameter | Effect |
|---|---|
| Mode | *Normal (random)*, or *Test small / full glitch* in a loop to tune it without waiting |
| Small glitches / Full glitch | Turns each type on or off |
| Minimum / maximum between glitches | The range of seconds between one glitch and the next |
| Duration / Strength | How long each glitch lasts and how strong it is |
| RGB split | How far the colour channels separate |
| Block size | Size of the damaged-compression blocks |
| Glitch changes per second | How "jumpy" the glitch moves |
| Seed | Changes the timing pattern. Use a different one on each scene so they do not all break at once |

The count starts when the filter turns on: reloading the shader or restarting OBS starts it from zero.

### Light trace (`en/light-trace.shader`)

![Light trace: the outline lights up with the source hidden, the source appears behind the light, and electric mode](images/trazo-de-luz.png)

<sub>Captures of the shader in OBS: sweep with the source hidden, sweep with the source appearing behind the light, and electric mode.</sub>

Apply it to a **text, logo or image source with transparency**. Since the glow spills out of the source, give it room with *Expand Left/Right/Top/Bottom* in the filter options.

It is a sequence (Progress from 0 to 100, or looping). The light runs along the outline during 0–70, the outline stays lit until 80 and then it fades.

| Parameter | Effect |
|---|---|
| Mode | *Sweep*: the light crosses in a straight line. *Spin*: the light goes around the outside of the title, like on a track (along the top, down one end, back along the bottom), with the outline already dimly lit. *Electric*: stretches that switch on and off at random. *Radar*: one turn at a constant angular speed (on a wide title it lingers in the middle and flies at the ends) |
| Direction | Angle of the sweep (0 = left to right, 90 = top to bottom) or starting point of the spin or the radar |
| Source | Appears behind the trace, always visible, or hidden (trace only) |
| Outline from | Transparency, or brightness for logos on black |
| Core colour / Glow colour | The centre of the line and the halo |
| Core width, glow reach and strength | Width of the core, how far the glow reaches and how strong it is |
| Trail length / Glow left behind | How long the tail of light lasts and how much the outline glows afterwards |
| Trace jitter, energy speed, flicker | The trembling of the trace, like electricity or fire |

> This shader sweeps the image. If you want the light to follow each outline in order, letter by letter and with its holes, use the [Light Trace](https://github.com/hjmeneses/light-trace) plugin.

### Gargantua — black hole (`en/gargantua.shader`)

![Gargantua: black hole with accretion disk, the left side brighter from Doppler](images/gargantua.jpg)

<sub>Capture of the shader in OBS at 1080p.</sub>

It has two modes:

- **Background: Stars.** Apply it to a **black colour source** (or an empty scene); it does not use the input image.
- **Background: Scene.** Apply it to a **scene or group** and the lens warps it: it stretches around the black hole, an inverted copy appears next to the shadow (the image from the other side), and whatever is behind the black hole forms the Einstein ring. Where the lens does not reach, the scene comes out identical. With *Show disk* off only the distortion remains; with *Position X/Y* you put it wherever you want, or animate it across the scene.

Each pixel casts a ray that bends around the black hole with the acceleration of a photon in Schwarzschild spacetime, so the far side of the disk appears above and below the shadow. The side coming toward you is brighter and whiter (Doppler), and the photon ring takes that same colour and the streaks of the disk. The centre stays pure black.

| Parameter | Effect |
|---|---|
| Background | *Stars*, or *Scene*: the lens warps the image you apply the filter to |
| Position X / Y | Where the black hole goes (0 = centre) |
| Show disk | Off: no disk, ring or glow, only the shadow and the lens |
| Black hole radius | Size of the shadow on screen |
| Disk: inner / outer radius | Where the disk starts and ends, in black hole radii |
| Disk: thickness | How opaque the disk is |
| Camera inclination | Degrees above the disk plane: low = the top arc almost vertical |
| Rotation speed | How fast the disk turns |
| Doppler | Difference in brightness and colour between the approaching side and the receding one |
| Gravitational lensing | 0 = no bending of light, 1 = full physics |
| Lensing reach | How far the warping of the background reaches: low = only next to the black hole |
| Disk brightness / Glow / Exposure | Brightness of the disk, glow around it and final exposure |
| Star density | Background stars (0 = no stars) |
| Quality (ray steps) | 32, 64 or 128 steps. 64 takes about 2.7 ms of GPU at 1080p on a laptop GTX 1650 Ti |

The full spec and its acceptance criteria are in [`docs/gargantua-spec.md`](docs/gargantua-spec.md); [`tools/gargantua_tests.py`](tools/gargantua_tests.py) checks them against OBS over obs-websocket.

### Fungus (`en/fungus.shader`, `en/fungus-transition.shader`)

![Fungus: ochre threads born behind a test title, spreading over a black background](images/hongo.jpg)

<sub>Capture of the shader in OBS halfway through the growth, with *Behind the image* on a test title.</sub>

The fungus is born at a point (the centre by default) or at the origin you pick and spreads with threads that wind and branch out. The thick ones lead and the thin ones fill in behind, so it looks like it is branching; the tips glow where it is still advancing. Behind the front a dark, textured body closes in, and whatever is about to be covered darkens a little. It keeps no state: everything comes from fractal noise every frame, so you can move the *Progress* back and forth.

It is a sequence filter like the titles: in a loop it grows, stays and pulls back; with the loop off you drive it with *Progress* (or from the dock). On a **black colour source** you see only the fungus.

**As an intro, behind a title:** put the logo or the text alone in a scene (with no background), apply the filter to that scene with *Behind the image* and set *Position X/Y* at the centre of the logo. The fungus is born hidden behind the title and opens outward; the title stays on top. Put that scene over a black background, or leave *Fill between veins* high so the fungus itself darkens everything.

**As a transition:** **Scene Transitions** → **+** → **User-defined shader** → **Load shader text from file** → `en/fungus-transition.shader`. It grows until it covers everything, switches scenes while covered and pulls back to its origin. *Covered time in the middle* is how long it stays covered halfway.

| Parameter | Effect |
|---|---|
| Play in a loop / Duration / Progress | Same as the other sequence filters (filter only) |
| Pull back at the end of the loop | In a loop: after covering, it pulls back to the origin (filter only) |
| Origin | *Point* (with Position X/Y), *Random points*, *From the edges* or *From the bottom* |
| Position X / Y | Where the fungus is born with *Point* (0 = centre) |
| Behind the image | The source stays on top of the fungus, like a logo (filter only) |
| Number of points | How many colonies with *Random points* (1–8); where they meet, their threads cross |
| Vein size | Scale of the threads, in % of the height |
| Fine branches | How many octaves of fine threads are drawn |
| Fill between veins | How opaque the body between the threads is (filter only; the transition always covers everything) |
| Body color / Vein color / Tip color | Ochres on dark brown by default |
| Tip glow | Glow where the fungus is still growing |
| Stain ahead of the front | How much the scene darkens just before the fungus arrives |
| Covered time in the middle | Transition only: how long the screen stays covered halfway |
| Motion | The threads breathe and the fungus drifts slowly (0 = still) |
| Variation (seed) | A different pattern and different point positions |

### Digital rain (`en/digital-rain.shader`)

![Digital rain: classic rain (1999 style) on a black color source, and Reveal the image over the Gargantua picture](images/lluvia-digital.jpg)

It has two **Film** styles, *1999 (opening titles)* and *2003 (Reloaded / Revolutions)*, which reproduce the effect following the analysis in [Rezmason/matrix](https://github.com/Rezmason/matrix) (MIT), the same one its `operator` and `classic` versions are built on:

- **The characters do not move.** What falls is a sawtooth-shaped wave of light, which stretches and shrinks (*wobble*) in each column. That is why the trails have different lengths and never leave columns empty at random.
- **The colour comes from a palette:** the brightness, with the bloom already added, goes through the film's palette (black, green and white). It is not a multiplied green. In 1999 all characters have the same brightness and only the head stands out; in 2003 there is a gradient.
- **The head** is the cell where the wave jumps, and it has its own colour: mint in 1999, almost white in 2003.
- **The characters change at random** every ~1.7 s in jumps (1999) or every ~0.56 s (2003), without speeding up at the head.
- **The grid** has 108 columns with cells 1.35 times taller and enlarged glyphs with cropped edges (1999), or 80 square columns (2003).
- **Box ripples (1999):** a frame of light that opens from a random point every ~10 s.

The bloom needs no extra passes: the small scales come from the soft edge of each glyph and the large ones from adding up the neighbouring cells with gaussians.

The **Free** style uses the settings below: columns of characters falling from cell to cell. The head comes down almost white, like freshly lit phosphor, and the trail turns green and fades. The characters are half-width katakana (some mirrored) and digits, and they change on their own now and then; faster at the head. Each column has two drops with their own speed, and up to three depth layers: the ones at the back are smaller, slower, dimmer and blurred.

By default it uses the classic glyphs from the film (1999, *Reloaded*, *Revolutions*), as reconstructed by Jeremy Sachs in [Rezmason/matrix](https://github.com/Rezmason/matrix) (MIT) from promotional material of the time. It also has katakana and digits from [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP) (OFL licence) and a *Random strokes* set: made-up symbols from no alphabet. They are all stored inside the shader as bitmaps (12×12 for the film ones, 8×12 for Noto), so no separate files are needed. [`tools/rain_glyphs.py`](tools/rain_glyphs.py) generates them from `Matrix-Code.ttf` (in Rezmason/matrix's `assets/`) and from Noto Sans JP.

- **Classic rain:** green characters on black. On a **black colour source** you see only the rain; with *Transparent background* you can put it over something else, and with *Background image* the source shows dimmed behind.
- **Reveal the image:** the image is built out of characters. Each character takes the colour and brightness of the image in its cell, and the rain lights them up as it passes. With *Reveal* at 0 the image shows only inside the characters; at 1 the trail shows the whole image. On a source with transparency (a logo, a text) the rain falls only on the source.

| Parameter | Effect |
|---|---|
| Mode | *Classic rain* or *Reveal the image* |
| Style | *Film 1999*, *Film 2003* or *Free* |
| Film: character size / speed / glow | Film styles only: 1 = as in the film |
| Film 1999: box ripples | Turns the box ripples on or off |
| Characters | *Film* (default), *Katakana and digits*, *Katakana only*, *Digits only* or *Random strokes* |
| Mirrored katakana | Flips some Noto katakana at random (the film ones already come mirrored) |
| Depth layers | 1 to 3; the ones at the back are smaller, slower, dimmer and blurred |
| Character size | Height of each cell of the front layer, in % of the source height |
| Speed / Trail length | Cells per second (each column varies around that value) and how many cells the trail lasts |
| Rain density | How often each column falls again |
| Character changes | How many times per second each character changes (0 = fixed) |
| Stroke width / Glow | Thickness of the characters and the glow around them |
| Rain color / Head color | Green and almost white by default |
| Head phosphor glow | Over how many cells the head goes from white to green |
| Reveal / Tint | *Reveal the image* only: how much of the cell shows the image, and how much it is tinted with the rain colour |
| Characters always visible | *Reveal the image* only: minimum brightness of every cell. That way the whole image stays built out of characters (light areas with bright characters) and the rain lights it up as it passes. At 0, the image only appears where the rain passes |
| Background image | The source dimmed behind the rain (0 = black) |
| Transparent background | Without the black: only the rain (and the background image, if you raise it) |
| Variation (seed) | Other speeds, other characters |

### macOS and Linux

On macOS and Linux, OBS draws with OpenGL instead of Direct3D, and obs-shaderfilter translates each shader to GLSL when it loads it. Some things Direct3D accepts fail in that translation, such as C-style casts like `(float)x` or `pow` of a vector with a non-vector exponent.

So every shader in this repo was checked without opening OBS, both ways: with the same libobs effect parser and the same GLSL translation OBS performs, compiling the result with glslang (the OpenGL reference compiler), and with Microsoft's Direct3D compiler. They all compile on both. The check found vector `pow` calls in Gargantua that kept it from loading on OpenGL; they are fixed. They were also loaded in real OBS 33 without opening its window: a small program uses the same libobs as OBS, loads obs-shaderfilter and creates the filter with each shader. This ran on OpenGL and Direct3D on Windows (NVIDIA card) and on OpenGL with Mesa on Ubuntu 26.04 (WSL). All of them load without errors on all three. As a control, versions with the mistakes above (`(float)x`, vector `pow`) fail on all three, so the check without OBS gives the same result as OBS.

They still need a try on a Mac; if something looks different there, please open an issue.

## License

MIT
