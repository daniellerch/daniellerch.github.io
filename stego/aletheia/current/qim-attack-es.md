---
layout: page
title: Detección de esteganografía robusta (QIM)
subtitle: "QIM, dither modulation, DC-QIM y STDM"
noindex: false
meta-title: "Detección de esteganografía robusta (QIM) con Aletheia"
meta-description: "Artículo sobre cómo detectar esteganografía robusta basada en quantization index modulation (QIM) y sus variantes en imágenes sin comprimir y en JPEG, usando la herramienta Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes, QIM, marcas de agua"
lang-suffix: "-es"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master).

> En este artículo vamos a ver cómo detectar **esteganografía robusta**
> basada en *quantization index modulation* (QIM), la técnica de las marcas
> de agua que permite que un mensaje sobreviva a una recompresión o a otros
> cambios pequeños de la imagen. Para ello, usaremos la herramienta de
> estegoanálisis [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Cómo funciona QIM](#cómo-funciona-qim)
2. [Variantes con dither: DM, DC-QIM y STDM](#variantes-con-dither-dm-dc-qim-y-stdm)
3. [Simuladores](#simuladores)
4. [Detección en imágenes sin comprimir](#detección-en-imágenes-sin-comprimir)
5. [Imágenes que vienen de una JPEG](#imágenes-que-vienen-de-una-jpeg)
6. [Detección en ficheros JPEG](#detección-en-ficheros-jpeg)
7. [Resultados](#resultados)
8. [Limitaciones](#limitaciones)
9. [Referencias](#referencias)


<br>
## Cómo funciona QIM

La mayoría de los métodos de esteganografía (LSB, HILL, J-UNIWARD...)
hacen cambios de ±1, tan pequeños que una recompresión o un pequeño
filtrado los borra. Cuando el mensaje tiene que sobrevivir a esos cambios,
como en las marcas de agua, se usa **esteganografía robusta**. La técnica
más conocida es la *quantization index modulation* (QIM) de Chen y Wornell
[[1](#referencias)].

QIM usa dos retículas intercaladas con un paso Δ. Para ocultar un bit en un
coeficiente de una transformada (la DCT 8x8 o la *wavelet*), se redondea el
coeficiente al punto más cercano de la retícula de ese bit:

- bit 0: múltiplos de Δ (…, −Δ, 0, Δ, 2Δ, …)
- bit 1: múltiplos de Δ desplazados Δ/2 (…, −Δ/2, Δ/2, 3Δ/2, …)

Para leer el bit basta con ver de qué retícula está más cerca el
coeficiente, así que el mensaje sobrevive a cualquier cambio menor que
Δ/4. Cuanto mayor es Δ, más robusto es el mensaje, y también más visible.

El precio de esa robustez es que los coeficientes usados quedan todos en
la retícula de paso Δ/2. Y eso es lo que busca el estegoanálisis.


<br>
## Variantes con dither: DM, DC-QIM y STDM

En la **dither modulation** (DM) [[1](#referencias)], antes de redondear,
la retícula de cada coeficiente se desplaza una cantidad secreta d (el
*dither*), que se genera con la clave. Por ejemplo, con Δ = 4 y d entre 0
y 3:

- un coeficiente con d = 1 va a 1, 5, 9… (bit 0) o a 3, 7, 11… (bit 1),
- otro con d = 2 va a 2, 6, 10… o a 0, 4, 8…,
- otro con d = 3 va a 3, 7, 11… o a 1, 5, 9…

Quien tiene la clave conoce cada d y lee el mensaje sin problemas. Pero,
sin la clave, cada coeficiente está en una retícula distinta y, vistos
todos juntos, los valores se reparten por todos los enteros: no hay ninguna
retícula a la vista.

Hay dos variantes más que también usan dither:

- **DC-QIM** (*distortion-compensated QIM*, o *scalar Costa scheme*
  [[2](#referencias)]): solo mueve el coeficiente una fracción α del camino
  hasta la retícula. Distorsiona menos y la retícula queda aún más
  difuminada.
- **STDM** (*spread-transform dither modulation* [[1](#referencias)]): no
  cuantiza cada coeficiente, sino la proyección de un vector de
  coeficientes (un bloque) sobre una dirección secreta, y reparte el
  cambio entre todos ellos.


<br>
## Simuladores

Aletheia incluye simuladores de todos estos esquemas, que permiten
preparar imágenes de prueba y entrenar modelos:

| Simulador | Dominio | Esquema | Δ por defecto |
|-----------|---------|---------|---------------|
| `qim-dct-sim` | DCT 8x8 de la luminancia, 15 coeficientes con 3 ≤ u+v ≤ 5 | QIM sin dither | 16 |
| `qim-dct-dither-sim` | Igual | Dither modulation | 16 |
| `dc-qim-dct-sim` | Igual | DC-QIM (α = 0.7) | 16 |
| `stdm-dct-sim` | Igual | STDM, un bit por bloque | 40 |
| `qim-dwt-sim` | *Wavelet* de Haar de la luminancia, nivel 2, HL y LH | QIM sin dither | 16 |
| `qim-jpeg-sim`, `qim-jpeg-dither-sim`, `dc-qim-jpeg-sim`, `stdm-jpeg-sim` | Coeficientes cuantizados de luminancia de un JPEG, las mismas 15 frecuencias | Los mismos cuatro esquemas | 4 pasos de cuantización (8 en DC-QIM y STDM) |

El *payload* es la fracción de coeficientes de la banda que llevan un bit
(en STDM, la fracción de bloques). En imágenes en color el cambio de la
luminancia se suma a R, G y B, así que el croma no cambia. Con el Δ por
defecto, el mensaje de los simuladores espaciales sobrevive a una
compresión JPEG de calidad 90 (STDM a calidad 75), y el de los simuladores
JPEG a recompresiones de la misma calidad o mayor.

Se usan como el resto de simuladores de Aletheia, con un parámetro
opcional para Δ:

```bash
./aletheia.py qim-dct-sim sample_images/qim/spatial/07900_cover.png 0.40 qim-stego
./aletheia.py qim-dct-dither-sim sample_images/qim/spatial/07900_cover.png 0.40 dm-stego
./aletheia.py qim-dct-sim sample_images/qim/spatial/07900_cover.png 0.40 qim-stego-d24 24
```

En `sample_images/qim/spatial` y `sample_images/qim/jpeg` hay ejemplos ya
preparados de cada simulador, junto a su imagen *cover*.


<br>
## Detección en imágenes sin comprimir

El comando para detectar QIM es **qim-check**, que acepta una imagen o un
directorio. También lo ejecuta **auto** (línea «Robust steganography (QIM)»):

```bash
./aletheia.py qim-check sample_images/qim/spatial/07900_cover.png
No hidden data found (score 2.5)

./aletheia.py qim-check sample_images/qim/spatial/07900_qim-dct.png
Hidden data found: lattice of QIM without dither, delta about 16, in the 8x8 DCT: 15 positions (DCT (0,3), DCT (0,4), DCT (0,5), DCT (1,2), ...; score 26.7)
```

El ataque no necesita entrenamiento. Mide, para cada una de las 64
posiciones de la DCT 8x8 y para cada periodo T, cuánto se concentran los
valores de los coeficientes alrededor de los múltiplos de T. Para ello
calcula el módulo R de la media de exp(2πi·x/T): en una retícula R es
cercano a 1, y en una imagen normal es cercano a 0. Pero algunas imágenes
tienen estructuras propias que también dan valores de R altos, así que hace
falta una referencia. Como la retícula de QIM solo existe en la rejilla de
bloques en la que se insertó el mensaje, Aletheia mide lo mismo en una
rejilla desplazada medio bloque, y usa la diferencia entre las dos. La
puntuación es la mayor de esas diferencias multiplicada por la raíz del
número de coeficientes, y por encima de 6 el veredicto es que hay datos
ocultos. Se buscan periodos T de 3 a 32 (Δ de 6 a 64).

Lo mismo se hace en la *wavelet* de Haar (niveles 2 y 3), en cada subbanda
y en HL y LH juntas:

```bash
./aletheia.py qim-check sample_images/qim/spatial/49744_qim-dwt.png
Hidden data found: lattice of QIM without dither, delta about 16, in the Haar wavelet (level 2): 3 positions (Haar level 2 HL, Haar level 2 LH, Haar level 2 HL+LH; score 42.1)
```

Además del veredicto, Aletheia estima Δ y dice en qué posiciones está la
retícula, que suelen ser las que usa la herramienta de esteganografía.

Las variantes con dither no dejan retícula, pero sí dejan rastro: su ruido,
de hasta ±Δ/2 por coeficiente, cae en la rejilla alineada, mientras que en
la desplazada aparece mezclado entre bloques vecinos. Eso también hace
subir la puntuación, aunque menos. Para distinguir los dos casos, Aletheia
repite la medida solo con los coeficientes alejados de 0 (|x| ≥ 0.75T):
QIM sin dither los lleva a ±T, ±2T…, y las variantes con dither no. Cuando
la retícula no aparece lejos de 0, el mensaje habla de "cambios alineados
con la rejilla":

```bash
./aletheia.py qim-check sample_images/qim/spatial/36088_qim-dct-dither.png
Hidden data found: changes aligned with the grid of the 8x8 DCT (score 25.4), as dither modulation, DC-QIM or STDM leave

./aletheia.py qim-check sample_images/qim/spatial/36088_stdm-dct.png
Hidden data found: changes aligned with the grid of the 8x8 DCT (score 13.1), as dither modulation, DC-QIM or STDM leave
```

Con un directorio, se analiza cada imagen:

```bash
./aletheia.py qim-check sample_images/qim/spatial/
```


<br>
## Imágenes que vienen de una JPEG

Una imagen descomprimida de un JPEG también tiene una retícula en la DCT
8x8: la de su propia cuantización. Si no se tuviera en cuenta, todas estas
imágenes darían falsos positivos. Aletheia las reconoce por dos retículas
que QIM no genera: la del coeficiente DC y, en color, las del croma (Cb y
Cr, en la rejilla 8x8 o, con submuestreo 4:2:0, en la de 16x16). El DC
solo no basta: por encima de calidad 95 su paso es 1, y el redondeo a
píxeles lo borra.

En estas imágenes `qim-check` no da veredicto propio, y pasa la imagen al
[ataque de compatibilidad JPEG](/stego/aletheia/current/lsbr-attack-es/#el-ataque-de-compatibilidad-jpeg),
que detecta cualquier cambio de los píxeles hecho después de descomprimir.
Por ejemplo, con una imagen descomprimida de un JPEG de calidad 90, antes y
después de ocultar un mensaje con `qim-dct-sim`:

```bash
./aletheia.py qim-check 00084_dec.png
No verdict: the image comes from a JPEG, whose 8x8 grid hides the one of QIM. JPEG compatibility: No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible

./aletheia.py qim-check stego/00084_dec.png
No verdict: the image comes from a JPEG, whose 8x8 grid hides the one of QIM. JPEG compatibility: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 3986 of 4013 blocks were modified after the decompression
```

Cuando los cambios de QIM son tan grandes que el ataque de compatibilidad
no encuentra ninguna JPEG en la luminancia, y además hay retícula en la
DCT, el veredicto es que hay datos ocultos: la imagen tiene rastros de una
JPEG con los que su luminancia ya no encaja.


<br>
## Detección en ficheros JPEG

En un fichero JPEG, Aletheia lee directamente los coeficientes cuantizados.
QIM los lleva a múltiplos de T = Δ/2, lo que deja un **peine** en su
histograma: los múltiplos de T se llenan y sus vecinos se vacían. La
puntuación es la z de las cuentas en los múltiplos de T frente a la media
de sus vecinos, en la mejor frecuencia y con T de 2 a 8 pasos de
cuantización. Por encima de 6, hay datos ocultos:

```bash
./aletheia.py qim-check sample_images/qim/jpeg/
00084_cover.jpg: No lattice of QIM found (z 1.9)
00084_qim-jpeg.jpg: Hidden data found: lattice of QIM without dither, delta 4 quantization steps, in 15 frequencies (DCT (0,3), DCT (0,4), DCT (0,5), DCT (1,2), ...; z 24.0)
00124_cover.jpg: No lattice of QIM found (z 1.1)
00124_qim-jpeg.jpg: Hidden data found: lattice of QIM without dither, delta 4 quantization steps, in 15 frequencies (DCT (0,3), DCT (0,4), DCT (0,5), DCT (1,2), ...; z 22.9)
00124_stdm-jpeg.jpg: No lattice of QIM found (z 1.1)
00312_cover.jpg: No lattice of QIM found (z 1.1)
00312_qim-jpeg-dither.jpg: No lattice of QIM found (z 1.4)
00420_cover.jpg: No lattice of QIM found (z 2.2)
00420_dc-qim-jpeg.jpg: No lattice of QIM found (z 1.4)
00420_stdm-jpeg.jpg: No lattice of QIM found (z 1.9)
...
```

Como se ve en el ejemplo, las variantes con dither **no se detectan** en
JPEG. El dither reparte los valores por todos los enteros, así que el
histograma no tiene peine. Y, a diferencia de las imágenes sin comprimir,
en el fichero no hay una rejilla desplazada con la que comparar. Para
detectarlas haría falta un modelo entrenado o una calibración que estime
el histograma original.


<br>
## Resultados

Las medidas completas, con todos los conjuntos de imágenes, payloads y
valores de Δ, están en
[README-ATTACKS](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#robust-steganography-qim).
Un resumen con el Δ por defecto (% de imágenes detectadas, *payload*
0.10 / 0.40; la columna *Covers* es el % de *covers* que no dan positivo):

| Conjunto | Covers | QIM | DM | DC-QIM | STDM | QIM *wavelet* |
|----------|--------|-----|----|--------|------|---------------|
| BOSSbase | 100.0% | 98.7 / 99.8 | 72.3 / 91.8 | 51.8 / 85.3 | 22.5 / 79.7 | 99.8 / 100 |
| BOWS2 | 98.8% | 97.2 / 100 | 65.5 / 87.4 | 39.0 / 80.7 | 6.9 / 74.3 | 99.8 / 100 |
| ALASKA2 TIFF [[3](#referencias)] | 99.1% | 89.7 / 99.9 | 42.8 / 68.7 | 29.2 / 56.1 | 13.3 / 49.9 | 98.9 / 100 |
| DIV2K | 99.4% | 95.1 / 99.8 | 44.7 / 78.7 | 28.4 / 63.5 | 10.4 / 55.4 | 96.7 / 100 |
| CLIC (móvil) | 99.6% | 94.9 / 99.6 | 49.2 / 85.9 | 27.6 / 73.0 | 7.7 / 64.1 | 90.1 / 99.0 |
| CLIC (profesional) | 99.3% | 94.0 / 98.9 | 49.0 / 74.9 | 33.5 / 62.8 | 12.0 / 55.4 | 92.4 / 99.3 |

QIM sin dither se detecta casi siempre, tanto en la DCT como en la
*wavelet*. Las variantes con dither se detectan peor cuanto menos ruido
añaden (DM, luego DC-QIM y por último STDM), y peor en imágenes con mucha
textura, donde ese ruido se nota menos.

En ficheros JPEG (1000 imágenes de ALASKA2 de calidades variadas), QIM se
detecta en el 58% de las imágenes con *payload* 0.10 y en el 100% con
0.40, con un solo falso positivo. Las variantes con dither, en ninguna.

La esteganografía robusta se usa para que el mensaje sobreviva a una
compresión JPEG. Con las imágenes esteganográficas de los conjuntos sin
comprimir guardadas como JPEG (Pillow, 4:2:0), QIM sin dither en la DCT se
sigue detectando con calidad 95 (94-100% con *payload* 0.10, 100% con 0.40)
y con calidad 90 (15-23% y 99.6-100%), pero no con calidad 75, en la que
los pasos de cuantización de estas frecuencias son más o menos tan grandes
como la separación de la retícula. Las variantes con dither no se detectan
tras la compresión, y QIM en la *wavelet* solo en el 4-27% de las
imágenes. Los falsos positivos son como mucho del 1.9%.

Con calidad 95 y 90 el mensaje de todas las variantes sobrevive a la
compresión (98-100% de las imágenes; sobrevive si se leen mal menos del 10%
de sus bits), así que las imágenes que no se detectan son fallos reales.
Con calidad 75 y el Δ por defecto, en cambio, el mensaje de QIM, DM, DC-QIM
y QIM en la *wavelet* no sobrevive (0-3% de las imágenes): no queda nada
que detectar, y el esteganógrafo necesitaría un Δ mayor. Solo sobrevive el
de STDM (Δ 40, 98-100%), y no se detecta.

Si la imagen esteganográfica se recorta después de la inserción, su
rejilla 8x8 ya no empieza en el píxel (0, 0). Aletheia busca los 64
orígenes posibles de la rejilla, así que QIM sin dither se sigue
detectando (99-100% con *payload* 0.40, fuera de ALASKA2 JPEG), y las
variantes con dither pierden entre 5 y 15 puntos. En la *wavelet* hace lo
mismo con su rejilla de 4 u 8 píxeles, y QIM en la *wavelet* también se
sigue detectando (98-100%).


<br>
## Limitaciones

- **Dither en JPEG**: las variantes con dither (DM, DC-QIM y STDM) sobre
  los coeficientes de un JPEG no se detectan.
- **Recompresión**: tras una compresión JPEG de calidad 95 o 90 solo se
  detecta QIM sin dither en la DCT (y QIM en la *wavelet*, en parte),
  aunque el mensaje de todas las variantes sobrevive. Tras una de calidad
  75 sobrevive STDM, y no se detecta.
- **Recortes**: con las variantes con dither, la rejilla encontrada tras
  un recorte a menudo no es la de la inserción, y se detectan menos.
- **Pasos pequeños**: no se buscan Δ menores de 6 en imágenes sin
  comprimir, ni el nivel 1 de la *wavelet*, porque las imágenes
  redimensionadas o con *demosaicing* tienen estructuras de 2 y 4 píxeles
  que darían falsos positivos. En imágenes que vienen de una JPEG, QIM en
  la *wavelet* con Δ menor de 10 tampoco se detecta, porque la propia
  cuantización de la JPEG deja ahí una retícula con Δ entre 6 y 9.
- **JPEG en gris de calidad alta**: una imagen en escala de grises
  descomprimida de un JPEG de calidad superior a 95 no se reconoce como
  JPEG.
- **Imágenes sintéticas**: gráficos, iconos, dibujos y capturas de pantalla
  no tienen veredicto. El mismo borde entre los mismos dos colores cae en
  la misma posición de muchos bloques, así que sus coeficientes toman unos
  pocos valores repetidos cientos de veces, y la comparación con la
  rejilla desplazada, que funciona con fotografías, daba falsos positivos
  en cerca de la mitad de ellas. Además, los iconos se dibujan sobre una
  rejilla de 4 u 8 píxeles. Para estas imágenes está el artículo
  [LSB matching en imágenes sintéticas](/stego/aletheia/current/synthetic-attack-es/).


<br>
## Referencias

1. B. Chen and G. W. Wornell. Quantization Index Modulation: A Class of
   Provably Good Methods for Digital Watermarking and Information
   Embedding. IEEE Transactions on Information Theory, 47(4), 2001.

2. J. J. Eggers, R. Bäuml, R. Tzschoppe and B. Girod. Scalar Costa Scheme
   for Information Embedding. IEEE Transactions on Signal Processing,
   51(4), 2003.

3. R. Cogranne, Q. Giboulot and P. Bas. ALASKA#2: Challenging Academic
   Research on Steganalysis with Realistic Images. IEEE International
   Workshop on Information Forensics and Security (WIFS), 2020.


<br>
