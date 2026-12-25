---
layout: page
title: Datos ocultos en los píxeles transparentes y en el canal alfa
subtitle: "Imágenes PNG con transparencia"
noindex: false
meta-title: "Datos ocultos en los píxeles transparentes y en el canal alfa con Aletheia"
meta-description: "Artículo sobre cómo detectar y extraer mensajes ocultos en el color de los píxeles transparentes y en el canal alfa de imágenes PNG, usando la herramienta Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes, PNG, transparencia, canal alfa"
lang-suffix: "-es"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master).

> En este artículo vamos a ver cómo detectar mensajes ocultos en las
> **imágenes con transparencia**: en el color de los píxeles transparentes,
> que no se ve, y en el canal alfa. Para ello, usaremos la herramienta de
> estegoanálisis [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Dónde se puede ocultar un mensaje](#dónde-se-puede-ocultar-un-mensaje)
2. [Los ataques LSB y los píxeles transparentes](#los-ataques-lsb-y-los-píxeles-transparentes)
3. [Detección](#detección)
4. [Extracción](#extracción)
5. [Resultados](#resultados)
6. [Limitaciones](#limitaciones)


<br>
## Dónde se puede ocultar un mensaje

Una imagen PNG con transparencia guarda, para cada píxel, su color (R, G y
B, o un nivel de gris) y su opacidad: el canal alfa, que va de 0
(totalmente transparente) a 255 (opaco). Esto abre tres sitios para ocultar
un mensaje:

- **El color de los píxeles transparentes.** Un píxel con alfa 0 no se ve,
  sea cual sea su color. Se puede sustituir su color por el mensaje, byte a
  byte, sin ningún cambio visible: en un logotipo con fondo transparente
  caben decenas o cientos de KB. También se puede ocultar solo en sus LSB.
- **Los LSB del canal alfa.** El canal alfa es un canal más, y se le puede
  aplicar LSB *replacement* o LSB *matching*. Un cambio de opacidad de 255
  a 254 tampoco se ve.
- **Los LSB del color de los píxeles opacos o semitransparentes.** Es la
  esteganografía LSB de siempre, que detectan los
  [ataques estructurales](/stego/aletheia/current/intro-es/#ataques-estructurales).

La mayoría de los programas escriben un color constante en los píxeles
transparentes (negro, blanco o el color de la imagen). Algunos editores
conservan allí la imagen original (GIMP tiene la opción de guardar el color
de los píxeles transparentes) o extienden hacia fuera los colores del borde.
En cambio, el canal alfa casi siempre tiene grandes zonas planas: 255 donde
la imagen es opaca y 0 donde es transparente.

En `sample_images/transparency` hay ejemplos de cada caso: dos imágenes
*cover* recortadas en círculo (una con el fondo transparente en negro y
otra que conserva la foto debajo) y seis imágenes con mensaje.


<br>
## Los ataques LSB y los píxeles transparentes

Los ataques estructurales (**spa**, **rs**, **ws**, **aump**, la columna
LSBR de **auto** y la búsqueda de mensajes secuenciales con WS) dejan fuera
los píxeles totalmente transparentes y lo indican:

```bash
$ ./aletheia.py ws sample_images/transparency/07900_rgb-lsbr.png
Transparent pixels left out: 94500 (36.0%); use transparency-check to analyze them
Estimated payload: R 0.39, G 0.387, B 0.344
Hidden data found
```

El color de esos píxeles suele ser constante, lo que sesga las
estimaciones, y cuando no lo es lo analiza **transparency-check**, que
vemos a continuación.

Si el mensaje está escrito de forma secuencial en los LSB del canal alfa,
también lo encuentra **lsb-check**, que prueba las disposiciones con A:

```bash
$ ./aletheia.py lsb-check sample_images/transparency/07900_alpha-text.png
Hidden data found in the LSBs: text of 113 characters (bit 0 of A, rows from the top, MSB first; layout b1,A,rows,msb): "The meeting is moved to Thursday at 18:30, same place as las..."
```


<br>
## Detección

El comando **transparency-check** acepta una imagen o un directorio, y
también lo ejecuta **auto**. Con las dos imágenes *cover*:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_cover.png
94500 transparent pixels, all with the color (0, 0, 0)
Alpha channel: no LSB noise found

$ ./aletheia.py transparency-check sample_images/transparency/22203_cover.png
94500 transparent pixels with several colors (some editors keep the image there), without noise or random data
Alpha channel: no LSB noise found
```

Busca cuatro cosas:

**Bytes aleatorios en el color de los píxeles transparentes.** Un mensaje
cifrado parece ruido. Para cada píxel transparente se calcula la mediana de
los 5 píxeles transparentes que lo rodean en su fila y se mira cuánto se
aleja de ella. En una imagen limpia el color de los píxeles transparentes
es constante o suave, y los saltos de 16 niveles o más son raros; con
bytes aleatorios, casi todos los píxeles los tienen:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/22203_transparent-random.png
Hidden data found: random bytes in the color of the transparent pixels (first 282 transparent pixels (rows from the top), statistic 0.986)
Alpha channel: no LSB noise found
```

**Ruido en los LSB del color de los píxeles transparentes.** Si solo se
cambian los LSB, los saltos son de ±1. En una zona plana, un píxel que se
aparta de la mediana de sus vecinos tanto en la fila como en la columna es
un cambio aislado, que ni un borde ni una línea producen:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_transparent-lsbr.png
Hidden data found: LSB noise in the color of the transparent pixels (first 650 transparent pixels (rows from the top), statistic 0.483)
Alpha channel: no LSB noise found
```

**Ruido en los LSB del canal alfa.** La misma medida, sobre las zonas
planas del canal alfa: LSB *replacement* o *matching* convierte el 255 de
las zonas opacas en 254/255, y el 0 de las transparentes en 0/1:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/22203_alpha-lsbr.png
75635 transparent pixels with several colors (some editors keep the image there), without noise or random data
Hidden data found: LSB noise in the flat areas of the alpha channel (first 464 pixels (rows from the bottom), statistic 0.166)
```

**Un texto o un fichero.** Como **lsb-check**, busca al principio de los
bytes o de los LSB de los píxeles transparentes una firma de fichero o un
texto:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_transparent-text.png
94500 transparent pixels with several colors (some editors keep the image there), without noise or random data
Alpha channel: no LSB noise found
Hidden data found in the transparent pixels: text of 113 characters (bytes of R,G,B of the transparent pixels, rows from the top; layout bytes,RGB,rows): "The meeting is moved to Thursday at 18:30, same place as las..."
```

Las herramientas escriben el mensaje desde el primer píxel, así que las
proporciones se calculan para cada prefijo en tres órdenes de lectura
(filas desde arriba, filas desde abajo como en los ficheros BMP, y
columnas), y se queda la más alta. Así un mensaje corto no se diluye en el
resto de la imagen: la salida dice en qué orden y cuántos píxeles ocupa.
Los umbrales son el 20% de saltos grandes para los bytes aleatorios, el 5%
de píxeles con ruido en el color de los píxeles transparentes y el 3% en el
canal alfa, con al menos 64 píxeles con ruido.


<br>
## Extracción

El comando **transparency-extract** guarda el mensaje encontrado o, si no
hay ninguno reconocible (por ejemplo, porque está cifrado), los bytes del
color de los píxeles transparentes, para analizarlos aparte:

```bash
$ ./aletheia.py transparency-extract sample_images/transparency/07900_transparent-text.png message.txt
Saved to message.txt: text of 113 characters (bytes of R,G,B of the transparent pixels, rows from the top; layout bytes,RGB,rows): "The meeting is moved to Thursday at 18:30, same place as las..."

$ ./aletheia.py transparency-extract sample_images/transparency/22203_transparent-random.png data.bin
Saved to data.bin: no message found; the bytes of R,G,B of the transparent pixels, rows from the top (283500 bytes)
```

Un último parámetro opcional elige otra disposición: `bytes`, `b1` o `b2`
(bit 0, o bits 1-0), `RGB` o `BGR`, el orden de lectura y, para los LSB, el
orden de los bits en el byte; por ejemplo, `b1,RGB,rows,msb`.


<br>
## Resultados

Se ha medido con dos conjuntos públicos de emojis con transparencia,
OpenMoji 17.0.0 (en color y en negro) y Noto Emoji v2.051, 10007 imágenes
en total, y con las mismas imágenes con distintos mensajes. Los umbrales se
eligieron antes con otras imágenes (iconos, logotipos y capturas de
pantalla) y no se cambiaron para estos conjuntos.

| Imágenes | OpenMoji | Noto Emoji |
|----------|----------|------------|
| Sin mensaje (falsos positivos) | 0 % | 0 % |
| Bytes aleatorios en los píxeles transparentes (todos, o 256 bytes) | 100 % | 100 % |
| Texto en los bytes de los píxeles transparentes | 100 % | 100 % |
| LSB *replacement* o *matching* en los píxeles transparentes (todos, o 256 bytes) | 100 % | 100 % |
| LSB *replacement* o *matching* en el canal alfa (*payload* 0.10 y 0.40, o 256 bytes desde el primer píxel) | 100 % | 100 % |
| LSB *replacement* 0.40 en R, G y B, ignorando el canal alfa | 100 % | 100 % |

En OpenMoji el color de los píxeles transparentes, (71, 112, 76), son los
bytes de los caracteres `GpL`, así que un texto escrito ahí seguiría con
`GpLGpLGpL...`. Por eso un texto termina donde hay 8 píxeles seguidos con
el color más frecuente de los píxeles transparentes.

El detalle está en las
[medidas de Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#transparent-pixels-and-alpha-channel).


<br>
## Limitaciones

- **Pocos píxeles transparentes**: con menos de 256 no se analiza el color.
- **Canal alfa con degradados**: solo se busca ruido en las zonas planas.
  Un mensaje en un degradado (la sombra de una captura de pantalla, bordes
  suaves) no se detecta.
- **Ruido real en el alfa**: un canal alfa con tramado o textura de ruido
  da falsos positivos o no se puede analizar.
- **Contenido con ruido bajo la transparencia**: si el editor conserva bajo
  la transparencia una foto con ruido, un mensaje en sus LSB puede
  confundirse con ese ruido (no se ha medido aparte).
- **Mensajes en posiciones aleatorias** en el color de los píxeles
  transparentes, sin una firma ni un texto, se detectan por el ruido, pero
  no se extraen ordenados.
