---
layout: page
title: "Introducción al estegoanálisis con Aletheia"
subtitle: "" 
noindex: false
meta-title: "Introducción al estegoanálisis con Aletheia"
meta-description: "Artículo acerca del uso básico de la herramienta para estegoanálisis Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes"
lang-suffix: "-es"
comments: false
software_schema:
  name: "Aletheia"
  description: "Herramienta libre de estegoanálisis de imágenes para detectar mensajes ocultos."
  author: "Daniel Lerch Hostalot"
  applicationCategory: "SecurityApplication"
  operatingSystem: "Linux, Windows, macOS"
  programmingLanguage: "Python"
  codeRepository: "https://github.com/daniellerch/aletheia"
  keywords: "esteganografía, estegoanálisis, estegoanálisis de imágenes, detección de mensajes ocultos"
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master). La documentación de Aletheia v0.3 está disponible [aquí](/stego/aletheia/v03/intro-es/).


> En este artículo vamos a ver cómo usar los comandos que ofrece la herramienta 
> [Aletheia](https://github.com/daniellerch/aletheia) para el estegoanálisis de imágenes.

> Para probar los métodos de Aletheia sin instalar nada, usa
> [StegoScan](https://stegoscan.com/), que los ejecuta en el navegador.

Para una visión más general del problema de detección, consulta
[estegoanálisis en imágenes](/image-steganalysis-es/) y la página complementaria
sobre [esteganografía en imágenes](/image-steganography-es/).

<div class='menu'></div>

## Contenido

1. [Comandos de Aletheia](#comandos-de-aletheia)
2. [Herramientas automatizadas](#herramientas-automatizadas)
3. [Comprobaciones rápidas: datos añadidos, metadatos y planos de bits](#comprobaciones-rápidas-datos-añadidos-metadatos-y-planos-de-bits)
4. [Ataques estructurales](#ataques-estructurales)
5. [Ataques de calibración](#ataques-de-calibración)
6. [Simuladores](#simuladores)
7. [Estegoanálisis basado en *Machine/Deep Learning*](#estegoanálisis-basado-en-machinedeep-learning)
8. [Ataques de fuerza bruta](#ataques-de-fuerza-bruta)
9. [Otras herramientas](#otras-herramientas)


<br>
## Comandos de Aletheia

[Aletheia](https://github.com/daniellerch/aletheia) es una herramienta de 
estegoanálisis para imágenes basada en comandos. A continuación veremos
como usarlos.

Los detalles para la instalación de Aletheia pueden encontrarse 
[aquí](https://github.com/daniellerch/aletheia/blob/master/INSTALL.md).

Una vez instalada, la ejecución de Aletheia sin parámetros nos permite ver
un listado de los comandos disponibles.


```bash
$ ./aletheia.py
./aletheia.py <command>

COMMANDS:

  Automated tools:
  - auto:      Try different steganalysis methods.
  - dci:       Predict a set of images using DCI evaluation.
  - dci-si:    Predict an image using the DCI-SI method.

  Quick scan of a directory (without models):
  - scan:      One line per image with what the quick checks find.

  Structural LSB detectors (Statistical attacks to LSB replacement):
  - spa:           Sample Pairs Analysis.
  - rs:            RS attack.
  - ws:            Weighted Stego Attack.
  - triples:       Triples Attack.
  - aump:          AUMP detector.
  - spa-score:     Accuracy of SPA on a set of cover and stego images.
  - ws-score:      Accuracy of WS on a set of cover and stego images.

  JPEG compatibility (uncompressed images that come from a JPEG):
  - jpeg-compatibility: Detect pixels modified after decompressing a JPEG.

  Robust steganography (quantization index modulation):
  - qim-check:     Detect QIM and similar robust embedding (DCT, wavelet, JPEG).

  Synthetic images (graphics, icons, drawings, screenshots):
  - synthetic-check: Detect ±1 changes (LSB matching) in the flat areas.

  Calibration attacks to JPEG steganography:
  - calibration:   Calibration attack on F5.
  - double-compression: Detect a previous JPEG compression.

  Feature extractors:
  - srm:           Full Spatial Rich Models.
  - srmq1:         Spatial Rich Models with fixed quantization q=1c.
  - scrmq1:        Spatial Color Rich Models with fixed quantization q=1c.
  - gfr:           JPEG steganalysis with 2D Gabor Filters.
  - dctr:          JPEG Low complexity features extracted from DCT residuals.

  Embedding simulators:
  - lsbr-sim:             LSB replacement simulator.
  - lsbm-sim:             LSB matching simulator.
  - hugo-sim:             HUGO simulator.
  - wow-sim:              WOW simulator.
  - s-uniward-sim:        Spatial UNIWARD simulator.
  - s-uniward-color-sim:  Spatial UNIWARD color simulator.
  - j-uniward-sim:        JPEG UNIWARD simulator.
  - j-uniward-color-sim:  JPEG UNIWARD color simulator.
  - j-mipod-sim:          JPEG MiPOD simulator.
  - j-mipod-color-sim:    JPEG MiPOD color simulator.
  - hill-sim:             HILL simulator.
  - hill-color-sim:       HILL color simulator.
  - ebs-sim:              EBS simulator.
  - ebs-color-sim:        EBS color simulator.
  - ued-sim:              UED simulator.
  - ued-color-sim:        UED color simulator.
  - nsf5-sim:             nsF5 simulator.
  - nsf5-color-sim:       nsF5 color simulator.
  - steghide-sim:         Steghide simulator.
  - outguess-sim:         Outguess simulator.
  - steganogan-sim:       SteganoGAN simulator.
  - f5-sim:               F5 simulator.
  - qim-dct-sim:          QIM simulator (DCT, robust).
  - qim-dct-dither-sim:   Dither modulation simulator (DCT, robust).
  - dc-qim-dct-sim:       Distortion-compensated QIM simulator (DCT, robust).
  - stdm-dct-sim:         Spread transform dither modulation simulator (DCT, robust).
  - qim-dwt-sim:          QIM simulator (Haar wavelet, robust).
  - qim-jpeg-sim:         QIM simulator (JPEG coefficients, robust).
  - qim-jpeg-dither-sim:  Dither modulation simulator (JPEG coefficients, robust).
  - dc-qim-jpeg-sim:      Distortion-compensated QIM simulator (JPEG coefficients, robust).
  - stdm-jpeg-sim:        Spread transform dither modulation simulator (JPEG coefficients, robust).

  ML-based steganalysis:
  - split-sets:            Prepare sets for training and testing.
  - split-sets-dci:        Prepare sets for training and testing (DCI).
  - create-actors:         Prepare actors for training and testing.
  - srnet:                 Train a model with SRNet.
  - srnet-score:           Score with SRNet.
  - srnet-predict:         Predict with SRNet.
  - effnetb0:              Train a model with EfficientNet B0.
  - effnetb0-score:        Score with EfficientNet B0.
  - effnetb0-predict:      Predict with EfficientNet B0.
  - srnet-shift:           Train SRNet with cyclic-shift augmentation.
  - srnet-shift-pairs:     Train SRNet with shifts and cover/stego pairs.
  - srnet-shift-score:     Score with the shift-augmented SRNet.
  - srnet-shift-predict:   Predict with the shift-augmented SRNet.
  - effnetb0-shift:        Train EfficientNet B0 with cyclic-shift augmentation.
  - effnetb0-shift-score:  Score with the shift-augmented EfficientNet B0.
  - effnetb0-shift-predict: Predict with the shift-augmented EfficientNet B0.
  - effnetb0-dci-score:    DCI Score with EfficientNet B0.
  - effnetb0-dci-predict:  DCI Prediction with EfficientNet B0.
  - e4s:                   Train Ensemble Classifiers for Steganalysis.
  - e4s-predict:           Predict using EC.
  - actor-predict-fea:     Predict features for an actor.
  - actors-predict-fea:    Predict features for a set of actors.

  Find password by brute force using a list of passwords:
  - brute-force-f5:            Brute force a password using F5
  - brute-force-steghide:      Brute force a password using StegHide
  - brute-force-outguess:      Brute force a password using Outguess
  - brute-force-openstego:     Brute force a password using OpenStego
  - brute-force-generic:       Generic tool for finding the password using a command

  Tools:
  - hpf:                   High-pass filter.
  - print-diffs:           Differences between two images.
  - print-dct-diffs:       Differences between the DCT coefficients of two JPEG images.
  - print-pixels:          Print a range of pixels.
  - print-coeffs:          Print a range of JPEG coefficients.
  - rm-alpha:              Opacity of the alpha channel to 255.
  - plot-histogram:        Plot histogram.
  - plot-dct-histogram:    Plot DCT histogram.
  - bit-planes:            Save the bit planes of each channel as images.
  - eof-check:             Detect data after the end of the image.
  - metadata-check:        Detect suspicious metadata and encoder signatures.
  - eof-extract:           Extract the data after EOF.
  - lsb-check:             Detect messages written sequentially in the LSBs.
  - lsb-extract:           Extract a message found by lsb-check.
  - transparency-check:    Detect data hidden in transparent pixels and in the alpha channel.
  - transparency-extract:  Extract the data of the transparent pixels.
  - print-metadata:        Print Exif metadata.
  - download-external:     Download all the external code (Octave, F5, e4s).
```


Cada comando dispone de sus propios parámetros. Para saber que parámetros 
requiere un comando solo tenemos que ejecutarlo. Por ejemplo, supongamos
que queremos realizar un ataque WS. Para ver los parámetros que requiere,
solo tenemos que ejecutar dicho comando:


```bash
$ ./aletheia.py ws
./aletheia.py ws <image> [threshold]
```

Como podemos ver, este comando necesita la imagen que queremos analizar
y, opcionalmente, el umbral de detección. Por lo tanto, podemos efectuar el
ataque con un comando como el siguiente:

```bash
$ ./aletheia.py ws sample_images/auto/spatial/00084_lsbr.png
Estimated payload: R 0.362, G 0.345, B 0.362
Hidden data found
```

Como se puede ver en la salida de Aletheia, el *payload* estimado es de
unos 0.35 bits por píxel en cada uno de los tres canales, y Aletheia encuentra
información oculta.


La dinámica de uso es la misma para todos los comandos.


<br>
## Herramientas automatizadas


Aletheia dispone de diferentes comandos automatizados que simplifican
bastante algunas tareas habituales de estegoanálisis. Corresponde a
la sección:


```bash
  Automated tools:
  - auto:      Try different steganalysis methods.
  - dci:       Predict a set of images using DCI evaluation.
  - dci-si:    Predict an image using the DCI-SI method.
```

**El comando "auto"**:

El primer comando es el
comando **auto**, que realiza un análisis exploratorio intentando
identificar la técnica de estegoanálisis usada. Veamos un ejemplo:

```bash
$ ./aletheia.py auto actors/A2

                      F5^    Steghide      nsF5          J-UNIWARD *
-----------------------------------------------------------------------
10.jpg                 0.1    [0.8] (0.5)    0.3  (0.9)    0.2  (0.6)
4.jpg                  0.0    [0.9] (1.0)   [0.8] (0.8)    0.3  (0.9)
2.jpg                  0.0    [0.9] (0.7)   [0.9] (0.9)    0.3  (0.8)
8.jpg                  0.0    [0.9] (0.8)    0.4  (0.8)    0.2  (0.7)
6.jpg                  0.1    [0.9] (0.5)    0.4  (0.8)    0.0  (0.9)
5.jpg                  0.0     0.1  (0.5)   [0.6] (0.6)   [0.6] (0.5)
3.jpg                  0.0    [0.9] (0.6)   [0.9] (1.0)    0.4  (0.9)
7.jpg                  0.0    [0.9] (1.0)   [0.9] (1.0)    0.1  (0.5)
9.jpg                  0.0    [0.9] (0.5)   [0.7] (0.9)    0.3  (0.8)
1.jpg                  0.0    [0.9] (0.6)   [0.8] (0.5)   [0.5] (0.9)

Data after the end of the image: none
Robust steganography (QIM): none
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  Instead of the probability: in LSBR the estimated payload (WS; '-' if
    the image does not fit the attack), and in F5 the calibration beta
    (modified nonzero AC coefficients, from 0.10).
```

De lo que deducimos que el esquema de esteganografía más probable
es Steghide.

La columna **F5** no es un modelo: muestra la *beta* del ataque de
calibración, que veremos más adelante, entre corchetes cuando supera 0.10.
Las últimas líneas son las comprobaciones rápidas de datos tras el final de
la imagen y en los metadatos, que también se explican más adelante.


Este comando usa internamente los modelos 
[effnetb0](https://github.com/daniellerch/aletheia/tree/master/aletheia-models),
que son modelos entrenados con la base de datos de imágenes 
[Alaska2](https://github.com/daniellerch/aletheia/blob/master/README-MODELS.md).
Son modelos para imágenes en color, por lo que no se pueden usar con imágenes
en escala de grises. 
Las imágenes con canal alfa (RGBA) se analizan usando solo sus canales de 
color; el canal alfa se ignora.
Por otra parte, el uso de estos modelos para predecir imágenes con características 
estadísticas diferentes a las de las imagenes de Alaska2, podría dar lugar
a resultados poco fiables. Debido a esto, conviene usar el comando **dci**
que veremos a continuación.


**El comando "dci"**:

El segundo comando es el comando **dci**, usado para detectar casos en 
los que los modelos usados por Aletheia podrían no ser apropiados para
las imágenes que estamos analizando. Este problema, conocido como 
CSM o *Cover Source Mismatch*, se trata con cierto detalle en los
siguientes artículos:

- [Ataque práctico a Steghide](/stego/aletheia/current/steghide-attack-es/#podemos-confiar-en-el-modelo).
- [Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/#podemos-confiar-en-el-modelo).


Vamos a ver un par de ejemplos a continuación. Empezaremos continuando el
ejemplo anterior. Hemos visto que el comando **auto** nos indicaba que
el método más probable es Steghide.

Por ello, a continuación es conveniente ver si los modelos disponibles en
Aletheia son apropiados para hacer predicciones sobre estas imágenes, con
Steghide.
Para ello usamos el comando **dci** de la siguiente manera:

```bash
$ ./aletheia.py dci steghide-sim actors/A2
...
actors/A2/1.jpg          1
actors/A2/10.jpg         1 (inc)
actors/A2/2.jpg          1
actors/A2/3.jpg          1 (inc)
actors/A2/4.jpg          1
actors/A2/5.jpg          0 (inc)
actors/A2/6.jpg          1 (inc)
actors/A2/7.jpg          1 (inc)
actors/A2/8.jpg          1
actors/A2/9.jpg          1 (inc)
DCI prediction score: 0.7
```

Como podemos ver, obtenemos una predicción DCI de 0,7. Esto significa que los
modelos usados aciertan, aproximadamente, el 70% de las veces. Si consideramos
que este porcentaje de aciertos es suficiente, podemos confiar en el resultado.


Vamos a ver ahora, qué ocurre cuando, debido al problema del CSM, los modelos
no son adecuados. 

Usamos el comando **auto** con el actor de prueba B4:

```bash
$ ./aletheia.py auto actors/B4

                      F5^    Steghide      nsF5          J-UNIWARD *
-----------------------------------------------------------------------
10.jpg                 0.0    [0.9] (0.5)    0.5  (0.9)    0.5  (0.5)
4.jpg                  0.0    [0.9] (0.9)   [0.5] (0.5)   [0.8] (0.5)
2.jpg                  0.0    [0.6] (0.5)    0.2  (0.8)   [0.5] (0.5)
8.jpg                  0.0     0.3  (0.7)   [0.7] (0.8)   [0.7] (0.5)
6.jpg                  0.0     0.0  (1.0)    0.3  (0.8)   [0.9] (0.5)
5.jpg                  0.0     0.0  (0.8)   [0.7] (0.9)   [0.6] (0.5)
3.jpg                 [0.4]   [0.7] (0.6)   [0.7] (0.9)   [0.7] (0.5)
7.jpg                  0.0     0.0  (1.0)    0.1  (1.0)   [0.9] (0.5)
9.jpg                  0.1     0.4  (0.8)    0.3  (0.6)   [0.9] (0.5)
1.jpg                 [0.3]    0.4  (0.8)    0.2  (0.7)   [0.8] (0.5)

Data after the end of the image: none
Robust steganography (QIM): none
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  Instead of the probability: in LSBR the estimated payload (WS; '-' if
    the image does not fit the attack), and in F5 the calibration beta
    (modified nonzero AC coefficients, from 0.10).
```

Usando el comando **auto**, vemos que el método que se predice con más 
probabilidad es **J-UNIWARD**. Ahora nos interesa saber si los modelos son 
fiables para realizar esta predicción. La fiabilidad que **auto** muestra
entre paréntesis ya es un aviso: 0,5 en todas las imágenes, es decir, no
mejor que el azar.

Ejecutamos el comando **dci**, esta vez para J-UNIWARD:

```bash
$ ./aletheia.py dci j-uniward-color-sim actors/B4
...
actors/B4/1.jpg          1 (inc)
actors/B4/10.jpg         0 (inc)
actors/B4/2.jpg          1 (inc)
actors/B4/3.jpg          1 (inc)
actors/B4/4.jpg          1 (inc)
actors/B4/5.jpg          1 (inc)
actors/B4/6.jpg          1 (inc)
actors/B4/7.jpg          1 (inc)
actors/B4/8.jpg          1 (inc)
actors/B4/9.jpg          1 (inc)
DCI prediction score: 0.5
```

Como podemos ver, la predicción que se realiza es de 0,5. Un 50% de 
probabilidad de acierto es muy baja, por lo que no es conveniente confiar
en los resultados obtenidos. Se trata de un caso de CSM.

**NOTA IMPORTANTE:** Conviene tener en cuenta que el comando "dci" requiere que se analice
un actor, no una sola imagen. Es decir, que necesitamos disponer de varias
imágenes del mismo actor (con las mismas propiedades estadísticas) para poder 
aplicar este método. Unas 10 imágenes suelen ser suficientes, aunque la
precisión mejora con la cantidad de imágenes.

**NOTA IMPORTANTE:** La puntuación DCI estima la precisión del modelo para el
método de inserción y la carga útil simulados (por ejemplo, LSBM al 0.40 en
toda la imagen con "lsbm-sim"). Si el esquema real inserta de otra forma, por
ejemplo solo en algunas regiones o canales de la imagen, la puntuación no es
válida para él. Esto es especialmente relevante en imágenes con grandes zonas
planas, donde la inserción simulada es muy fácil de detectar.



<br>
## Comprobaciones rápidas: datos añadidos, metadatos y planos de bits

Antes de usar ataques estadísticos o modelos, conviene descartar las formas
más sencillas de ocultar datos, que también son muy habituales: ficheros
añadidos tras el final de la imagen, datos guardados en comentarios o
metadatos, y mensajes ocultos en los bits menos significativos de imágenes
con zonas planas. Estas comprobaciones solo necesitan la imagen, son
rápidas y, cuando encuentran algo, el resultado es concluyente. El
comando **auto** las ejecuta todas en cada imagen, salvo **bit-planes**.

El comando **eof-check** busca datos tras el final de una imagen JPEG, PNG
o GIF y los identifica por su firma:

```bash
$ ./aletheia.py eof-check sample_images/input/special/eof-payload.png
Hidden data found after the end of the image: 187 bytes at offset 368751, ZIP archive (or a ZIP-based document)
```

Los datos que las cámaras añaden tras la imagen, como el *gain map* de un
JPEG multiimagen, se indican como tales y no como datos ocultos. Los datos
se pueden extraer con **eof-extract**.

El comando **metadata-check** busca datos en comentarios, *chunks* de texto
y segmentos desconocidos, y la firma del codificador JPEG que usa F5. Los
datos de depuración que algunas cámaras de móvil escriben en sus propios
segmentos se reconocen y no se indican:

```bash
$ ./aletheia.py metadata-check sample_images/input/special/metadata-comment-zip.jpg
Hidden data indication: JPEG comment contains ZIP archive (or a ZIP-based document) (187 bytes)

$ ./aletheia.py metadata-check sample_images/input/special/f5-signature.jpg
Hidden data indication: F5 signature: gd-jpeg comment written by the Java encoder of F5, not by gd/libjpeg
```

F5 escribe el mismo comentario que la librería gd, pero con su propio
codificador Java, cuya estructura de fichero es distinta de la de gd
(libjpeg). Steghide y OutGuess no dejan firma.

Finalmente, el comando **bit-planes** guarda cada plano de bits de cada
canal como una imagen en blanco y negro, lo que permite ver mensajes
ocultos de forma secuencial en el LSB:

```bash
$ ./aletheia.py bit-planes sample_images/input/special/lsb-sequential-text.png planes
24 bit planes saved in planes
```

Este es el bit 0 (el LSB) del canal rojo. El texto oculto al principio de
la imagen aparece como una franja rayada en la parte superior:

<img class='image-center' src="{{ site.baseurl }}/stego/aletheia/current/resources/bit_plane_text_R0.png"/>

En imágenes naturales el plano LSB ya parece ruido, por lo que un mensaje
aleatorio o cifrado no se ve. En imágenes con zonas planas, sí:

<img class='image-center' src="{{ site.baseurl }}/stego/aletheia/current/resources/bit_plane_flat_R0.png"/>

El comando **bit-planes** no admite imágenes JPEG, pues el mensaje no está
en los píxeles, ni imágenes con paleta (GIF, PNG con paleta), pues sus
píxeles son índices de una tabla de colores.


El comando **lsb-check** no necesita ver el mensaje: lee los LSB en el
orden en que los escriben las herramientas LSB sencillas y busca al
principio un texto o un fichero:

```bash
$ ./aletheia.py lsb-check sample_images/input/special/lsb-sequential-text.png
Hidden data found in the LSBs: text of 17214 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "\n# Aletheia: an open-source toolbox for steganalysis\n[![DOI]..."
```

Prueba el bit 0 o los bits 1-0 de cada valor; los canales R, G y B por
separado o juntos (RGB, BGR; con alfa también A, RGBA y BGRA); filas desde
arriba, filas desde abajo (como se guardan en los ficheros BMP) o columnas;
los dos órdenes de los bits en el byte, y el formato de stepic. El mensaje
puede ir tras una cabecera de hasta 8 bytes, como su longitud. Encuentra
los mensajes de Stegano, stepic, stegpy y stego-lsb, incluso los cortos,
que los ataques estructurales no detectan. No encuentra mensajes escritos
en posiciones pseudoaleatorias (OpenStego, OpenPuff, Steghide) ni cifrados
sin cabecera, pues parecen ruido. No dio ningún falso positivo en 7000
imágenes de las [medidas de Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#messages-written-sequentially-in-the-lsbs).
El mensaje se guarda con **lsb-extract**:

```bash
$ ./aletheia.py lsb-extract sample_images/input/special/lsb-sequential-text.png message.txt
Saved to message.txt: text of 17214 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "\n# Aletheia: an open-source toolbox for steganalysis\n[![DOI]..."
```

En las imágenes con transparencia, el color de los píxeles transparentes
no se ve y se puede sustituir por un mensaje. El comando
**transparency-check** busca datos ahí y en los LSB del canal alfa, y
**transparency-extract** los guarda:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_transparent-text.png
94500 transparent pixels with several colors (some editors keep the image there), without noise or random data
Alpha channel: no LSB noise found
Hidden data found in the transparent pixels: text of 113 characters (bytes of R,G,B of the transparent pixels, rows from the top; layout bytes,RGB,rows): "The meeting is moved to Thursday at 18:30, same place as las..."
```

Puede verse con detalle en el artículo
[Datos ocultos en los píxeles transparentes y en el canal alfa](/stego/aletheia/current/transparency-attack-es/).


**Revisar un directorio entero: el comando "scan"**

Para revisar muchas imágenes, por ejemplo todas las de un dispositivo, el
comando **scan** ejecuta estas comprobaciones rápidas, que no necesitan un
modelo, en todas las imágenes de un directorio y de sus subdirectorios, y da
una línea por imagen con lo que encuentra: datos tras el final de la imagen,
metadatos y firmas de codificador, mensajes en los LSB, las firmas de
OpenStego y SilentEye, píxeles transparentes y canal alfa, LSB matching en
imágenes sintéticas y LSB replacement (el ataque WS confirmado por AUMP).

El veredicto de cada imagen es "Hidden data detected" cuando se encuentra
una firma, datos o un mensaje, lo que prueba que se ocultó algo, y "Possible
hidden data" para los metadatos sospechosos y para LSB replacement: es una
estimación estadística, y lo da aproximadamente un 1 % de las fotografías sin
mensaje. Con un fichero CSV como último argumento, los resultados también se
guardan en él, y la variable `WORKERS` da el número de procesos.

```bash
$ ./aletheia.py scan sample_images/input/special
animated.gif: Nothing found
double-compression.jpg: Nothing found
eof-mpf.jpg: Nothing found
eof-payload.gif: Hidden data detected: Hidden data found after the end of the image: 187 bytes at offset 823727, ZIP archive (or a ZIP-based document)
eof-payload.jpg: Hidden data detected: Hidden data found after the end of the image: 187 bytes at offset 52964, ZIP archive (or a ZIP-based document)
eof-payload.png: Hidden data detected: Hidden data found after the end of the image: 187 bytes at offset 368751, ZIP archive (or a ZIP-based document)
f5-signature.jpg: Hidden data detected: F5 signature: gd-jpeg comment written by the Java encoder of F5, not by gd/libjpeg
grayscale.jpg: Nothing found
grayscale.png: Nothing found
hpf-hidden-text.png: Nothing found
jpeg-decoded-lsb.png: Nothing found
lsb-flat.png: Possible hidden data: Sequential message found: the first 104873 pixels (40.01% of the image, rows from the top), about 39327 bytes at 1 bit per sample (statistic 372.7, WS 1.00 in the message and -0.00 after it)
lsb-sequential-random.png: Possible hidden data: Sequential message found: the first 2801 pixels (1.07% of the image, rows from the top), about 1050 bytes at 1 bit per sample (statistic 28.7, WS 0.83 in the message and 0.00 after it)
lsb-sequential-text.png: Hidden data detected: text of 17214 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "\n# Aletheia: an open-source toolbox for steganalysis\n[![DOI]..."; Sequential message found: the first 45964 pixels (17.53% of the image, rows from the top), about 17236 bytes at 1 bit per sample (statistic 59.9, WS 0.63 in the message and 0.00 after it)
lsb-short-text.png: Hidden data detected: text of 38 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "Meet me at the old bridge at midnight."
lsb-zip-header.png: Hidden data detected: ZIP archive (or a ZIP-based document) (154 bytes; bits 1-0 of R,G,B, rows from the top, MSB first; layout b2,RGB,rows,msb, after a header of 3 bytes)
metadata-comment-zip.jpg: Hidden data detected: JPEG comment contains ZIP archive (or a ZIP-based document) (187 bytes)
metadata-text-base64.png: Possible hidden data: PNG text chunk 'Comment' contains a base64/hex-like string of 512 characters (512 bytes)
metadata.jpg: Nothing found
palette.png: Nothing found
rgba.png: Nothing found

Hidden data detected: 8, Possible hidden data: 3, Nothing found: 10, Not checked: 0
Only the quick checks were run: an image without findings may still
contain data hidden by adaptive methods (use auto on it).
```

Una imagen sin hallazgos puede contener igualmente datos ocultos con métodos
adaptativos o en los coeficientes de un JPEG, que solo detectan los modelos:
las imágenes que interese mirar con detalle se analizan después con **auto**
y el resto de comandos.


<br>
## Ataques estructurales

Los ataques estructurales están diseñados para detectar algoritmos que 
usan la técnica de sustitución del bit menos significativo (LSB 
*replacement*). Esta técnica es usada por herramientas como 
[OpenStego](https://www.openstego.com/) o
[OpenPuff](https://embeddedsw.net/OpenPuff_Steganography_Home.html), entre muchas otras.


Corresponde a la sección:

```bash
  Structural LSB detectors (Statistical attacks to LSB replacement):
  - spa:           Sample Pairs Analysis.
  - rs:            RS attack.
  - ws:            Weighted Stego Attack.
  - triples:       Triples Attack.
  - aump:          AUMP detector.
  - spa-score:     Accuracy of SPA on a set of cover and stego images.
  - ws-score:      Accuracy of WS on a set of cover and stego images.

  JPEG compatibility (uncompressed images that come from a JPEG):
  - jpeg-compatibility: Detect pixels modified after decompressing a JPEG.

  Robust steganography (quantization index modulation):
  - qim-check:     Detect QIM and similar robust embedding (DCT, wavelet, JPEG).

  Synthetic images (graphics, icons, drawings, screenshots):
  - synthetic-check: Detect ±1 changes (LSB matching) in the flat areas.
```



Aletheia implementa ataques estructurales como el ataque RS, el ataque SPA, 
el ataque WS, etc. En el primer apartado hemos visto un ejemplo de uso del
ataque WS. Ahora, vemos un ejemplo del ataque SPA.

```bash
./aletheia.py spa sample_images/auto/spatial/00084_lsbr.png
Using threshold: 0.05
Hidden data found in channel R 0.321
Hidden data found in channel G 0.441
Hidden data found in channel B 0.443
``` 

Como podemos ver, encuentra información oculta en los tres canales.

Aletheia también implementa el detector AUMP, que además de decidir si hay
datos ocultos estima el *payload*:

```bash
$ ./aletheia.py aump sample_images/auto/spatial/00084_lsbr.png
Using threshold: 3
Hidden data found in channel R. Estimated payload: 0.31 (AUMP statistic: 11.126)
Hidden data found in channel G. Estimated payload: 0.34 (AUMP statistic: 12.265)
Hidden data found in channel B. Estimated payload: 0.363 (AUMP statistic: 12.904)
```

La estimación del *payload* de AUMP suele quedar un 10-15% por debajo de la
real.

Todos estos ataques rechazan las imágenes JPEG (un mensaje en el LSB de los
píxeles no sobrevive a la compresión JPEG, y las imágenes JPEG
descomprimidas dan falsos positivos) y las imágenes con paleta.

El comando **qim-check** detecta esteganografía robusta basada en
*quantization index modulation* (QIM) y sus variantes con *dither*, tanto en
imágenes sin comprimir como en ficheros JPEG:

```bash
./aletheia.py qim-check sample_images/qim/spatial/07900_qim-dct.png
Hidden data found: lattice of QIM without dither, delta about 16, in the 8x8 DCT: 15 positions (DCT (0,3), DCT (0,4), DCT (0,5), DCT (1,2), ...; score 26.7)
```

El comando **auto** también lo ejecuta. Puede verse con detalle en el artículo
[Detección de esteganografía robusta (QIM)](/stego/aletheia/current/qim-attack-es/).

En imágenes sintéticas (gráficos, iconos, dibujos, diagramas y capturas de
pantalla), el comando **synthetic-check** detecta LSB matching y otras
inserciones ±1: sus zonas planas tienen exactamente un color, y un cambio
de ±1 deja píxeles aislados que ningún renderizado produce. Las fotografías
no tienen veredicto:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/screenshot_lsbm-blue.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (3.33% isolated pixels at ±1 in flat areas, channel B; threshold 1.2%)
```

El comando **auto** también lo ejecuta. Se explica en detalle en el artículo
[LSB matching en imágenes sintéticas](/stego/aletheia/current/synthetic-attack-es/).

Algunas herramientas escriben una cabecera que se puede leer:
**openstego-check**, **silenteye-check** y **steghide-check** encuentran los
datos de OpenStego, SilentEye y Steghide, lo que prueba que se usó la
herramienta y a veces da el mensaje sin la contraseña:

```bash
$ ./aletheia.py openstego-check sample_images/tools/openstego.png
Hidden data found: OpenStego (RandomLSB) header, message 'message.txt', 86 bytes, compressed
```

Se explica en el artículo
[Firmas de herramientas de esteganografía](/stego/aletheia/current/tool-signatures-es/).

<br>
## Ataques de calibración

Los ataques de calibración son ataques que fuerzan la recompresión de una
imagen JPEG con el objetivo de obtener una nueva imagen con características
estadísticas similares a las de la imagen *cover* original. Aletheia implementa
el ataque de calibración al esquema de esteganografía F5.

Corresponde a la sección:

```bash
  Calibration attacks to JPEG steganography:
  - calibration:   Calibration attack on F5.
  - double-compression: Detect a previous JPEG compression.
```

Se puede realizar dicho ataque con un comando como el siguiente:

```bash
./aletheia.py f5-sim sample_images/input/jpeg-color/00124.jpg 0.40 f5-0.40
./aletheia.py calibration f5-0.40/00124.jpg
Using threshold: 0.1
Note: beta is the estimated fraction of nonzero AC luminance coefficients
modified by F5, not the payload. A previous JPEG compression is estimated
and compensated, but recompressed images can still give false positives.

Hidden data found. Modified nonzero AC coefficients (beta): 0.213
```

Una compresión JPEG anterior también se puede detectar por sí sola, con el
comando **double-compression**. Busca los picos y huecos que una segunda
cuantización deja en los histogramas de los coeficientes DCT y, cuando los
encuentra, estima la calidad de la primera compresión:

```bash
$ ./aletheia.py double-compression sample_images/input/special/double-compression.jpg
Using threshold: 0.09
Double compression detected (statistic 1.0). Estimated first quality: 73
```

Esta imagen se comprimió con calidad 75 y se volvió a guardar con calidad 90.
El detector es fiable cuando la segunda compresión tiene una calidad similar
o mayor que la primera (como hace F5, con calidad 80 por defecto), pero no
detecta una recompresión con la misma calidad ni con una menor.

Los resultados medidos del ataque de calibración, del detector de doble
compresión y de los ataques estructurales están en
[README-ATTACKS](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md).

Más detalles sobre este ataque en el artículo:
- [Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/).





<br>
## Simuladores

Para poder realizar experimentos y para entrenar modelos
de *machine/deep learning* es necesario disponer de imágenes con
mensajes ocultos. Para ello, Aletheia proporciona múltiples simuladores
de esquemas de esteganografía, que permiten ocultar mensajes aleatorios
en todas las imágenes de una carpeta proporcionada.

Corresponde a la sección:

```bash
  Embedding simulators:
  - lsbr-sim:             LSB replacement simulator.
  - lsbm-sim:             LSB matching simulator.
  - hugo-sim:             HUGO simulator.
  - wow-sim:              WOW simulator.
  - s-uniward-sim:        Spatial UNIWARD simulator.
  - s-uniward-color-sim:  Spatial UNIWARD color simulator.
  - j-uniward-sim:        JPEG UNIWARD simulator.
  - j-uniward-color-sim:  JPEG UNIWARD color simulator.
  - j-mipod-sim:          JPEG MiPOD simulator.
  - j-mipod-color-sim:    JPEG MiPOD color simulator.
  - hill-sim:             HILL simulator.
  - hill-color-sim:       HILL color simulator.
  - ebs-sim:              EBS simulator.
  - ebs-color-sim:        EBS color simulator.
  - ued-sim:              UED simulator.
  - ued-color-sim:        UED color simulator.
  - nsf5-sim:             nsF5 simulator.
  - nsf5-color-sim:       nsF5 color simulator.
  - steghide-sim:         Steghide simulator.
  - outguess-sim:         Outguess simulator.
  - steganogan-sim:       SteganoGAN simulator.
  - f5-sim:               F5 simulator.
  - qim-dct-sim:          QIM simulator (DCT, robust).
  - qim-dct-dither-sim:   Dither modulation simulator (DCT, robust).
  - dc-qim-dct-sim:       Distortion-compensated QIM simulator (DCT, robust).
  - stdm-dct-sim:         Spread transform dither modulation simulator (DCT, robust).
  - qim-dwt-sim:          QIM simulator (Haar wavelet, robust).
  - qim-jpeg-sim:         QIM simulator (JPEG coefficients, robust).
  - qim-jpeg-dither-sim:  Dither modulation simulator (JPEG coefficients, robust).
  - dc-qim-jpeg-sim:      Distortion-compensated QIM simulator (JPEG coefficients, robust).
  - stdm-jpeg-sim:        Spread transform dither modulation simulator (JPEG coefficients, robust).
```

En el siguiente ejemplo ocultamos mensajes aleatorios usando la 
ténica de esteganografía LSB *matching*. El tamaño de 
estos mensajes es de, aproximadamente, el 20% del número total 
de píxeles.

```bash
./aletheia.py lsbm-sim cover_image_dir/ 0.2 stego_image_dir/
```

Este comando, obtendrá todas las imágenes de la carpeta **cover_image_dir**
y les ocultará un mensaje aleatorio, guardando las imágenes *stego*
en la carpeta **stego_image_dir**.


También se puede especificar el *payload* en un rango de valores.
Por ejemplo, para ocultar mensajes de un tamaño aleatorio entre
el 5% y el 40% del tamaño de la imagen, podemos ejecutar el 
siguiente comando:

```bash
./aletheia.py lsbm-sim cover_image_dir/ 0.05-0.40 stego_image_dir/
```



<br>
## Estegoanálisis basado en *Machine/Deep Learning*

Las herramientas usadas para crear y usar modelos de 
*machine/deep learning* se encuentran en las dos secciones siguientes:




```bash
  Feature extractors:
  - srm:           Full Spatial Rich Models.
  - srmq1:         Spatial Rich Models with fixed quantization q=1c.
  - scrmq1:        Spatial Color Rich Models with fixed quantization q=1c.
  - gfr:           JPEG steganalysis with 2D Gabor Filters.
  - dctr:          JPEG Low complexity features extracted from DCT residuals.
```
   
```bash
  ML-based steganalysis:
  - split-sets:            Prepare sets for training and testing.
  - split-sets-dci:        Prepare sets for training and testing (DCI).
  - create-actors:         Prepare actors for training and testing.
  - srnet:                 Train a model with SRNet.
  - srnet-score:           Score with SRNet.
  - srnet-predict:         Predict with SRNet.
  - effnetb0:              Train a model with EfficientNet B0.
  - effnetb0-score:        Score with EfficientNet B0.
  - effnetb0-predict:      Predict with EfficientNet B0.
  - srnet-shift:           Train SRNet with cyclic-shift augmentation.
  - srnet-shift-pairs:     Train SRNet with shifts and cover/stego pairs.
  - srnet-shift-score:     Score with the shift-augmented SRNet.
  - srnet-shift-predict:   Predict with the shift-augmented SRNet.
  - effnetb0-shift:        Train EfficientNet B0 with cyclic-shift augmentation.
  - effnetb0-shift-score:  Score with the shift-augmented EfficientNet B0.
  - effnetb0-shift-predict: Predict with the shift-augmented EfficientNet B0.
  - effnetb0-dci-score:    DCI Score with EfficientNet B0.
  - effnetb0-dci-predict:  DCI Prediction with EfficientNet B0.
  - e4s:                   Train Ensemble Classifiers for Steganalysis.
  - e4s-predict:           Predict using EC.
  - actor-predict-fea:     Predict features for an actor.
  - actors-predict-fea:    Predict features for a set of actors.
```

El *machine learning* tradicional se realiza en dos pasos. Primero se
extraen características de las imágenes, para lo que se usan los comandos
de la seccion *Feature extractors*. A continuación se entrena un clasificador
y se usa para hacer predicciones. Sin embargo, este enfoque ha quedado atrás
respecto al *deep learning*, por lo que no entraremos en esta parte. El
lector puede explorar los comandos por si mismo, pues siguen la dinámica 
habitual de los comandos de Aletheia.

En cuanto al uso de *deep learning*, la predicción usando los modelos
pre-entrenados que proporciona Aletheia, puede verse en los siguientes
artículos:
- [Ataque práctico a Steghide](/stego/aletheia/current/steghide-attack-es/).
- [Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/).





<br>
## Ataques de fuerza bruta

Aletheia implementa ataques de fuerza bruta a diferentes herramientas
de esteganografía. Esto puede ser útil si sabemos, o sospechamos, que
se ha usado una herramienta concreta y queremos obtener la contraseña
y el mensaje oculto.


Corresponde a la sección:

```bash
  Find password by brute force using a list of passwords:
  - brute-force-f5:            Brute force a password using F5
  - brute-force-steghide:      Brute force a password using StegHide
  - brute-force-outguess:      Brute force a password using Outguess
  - brute-force-openstego:     Brute force a password using OpenStego
  - brute-force-generic:       Generic tool for finding the password using a command
```


Podemos realizar ataques a diferentes herramientas de esteganografía. 
Aquí, vamos a ver solo dos ataques, pues todos son similares.
Aletheia incluye imágenes de prueba para estos ataques en
**sample_images/bruteforce**, junto con una pequeña lista de contraseñas.

Primero, veamos como realizar un ataque a la conocida herramienta
[OpenStego](https://www.openstego.com/). Un mensaje se puede ocultar en una
imagen PNG, protegido por contraseña, con un comando como el siguiente:

```bash
$ openstego embed -p <password> -mf secret.txt -cf cover.png -sf stego.png
```

A continuación, usamos Aletheia para encontrar la contraseña y extraer el mensaje:

```bash
$ ./aletheia.py brute-force-openstego sample_images/bruteforce/openstego-password.png sample_images/bruteforce/passwords.txt
Using 16 processes
Password found: aletheia-test-password
```

Ahora realizaremos un ataque a [Steghide](http://steghide.sourceforge.net/).
Un mensaje se puede ocultar en una imagen JPEG con:

```bash
$ steghide embed -cf cover.jpg -sf stego.jpg -ef secret.txt -p <password>
```

Y usamos Aletheia para encontrar la contraseña:

```bash
$ ./aletheia.py brute-force-steghide sample_images/bruteforce/steghide-password.jpg sample_images/bruteforce/passwords.txt
Using 16 processes
Password found: aletheia-test-password
```



<br>
## Otras herramientas

Finalmente, existe un conjunto de comandos que pueden usarse para diferentes
tareas. Todos ellos están agrupados en la última sección:

```bash
  Tools:
  - hpf:                   High-pass filter.
  - print-diffs:           Differences between two images.
  - print-dct-diffs:       Differences between the DCT coefficients of two JPEG images.
  - print-pixels:          Print a range of pixels.
  - print-coeffs:          Print a range of JPEG coefficients.
  - rm-alpha:              Opacity of the alpha channel to 255.
  - plot-histogram:        Plot histogram.
  - plot-dct-histogram:    Plot DCT histogram.
  - bit-planes:            Save the bit planes of each channel as images.
  - eof-check:             Detect data after the end of the image.
  - metadata-check:        Detect suspicious metadata and encoder signatures.
  - eof-extract:           Extract the data after EOF.
  - lsb-check:             Detect messages written sequentially in the LSBs.
  - lsb-extract:           Extract a message found by lsb-check.
  - transparency-check:    Detect data hidden in transparent pixels and in the alpha channel.
  - transparency-extract:  Extract the data of the transparent pixels.
  - print-metadata:        Print Exif metadata.
  - download-external:     Download all the external code (Octave, F5, e4s).
```


Los comandos **bit-planes**, **eof-check**, **metadata-check**,
**eof-extract**, **lsb-check**, **lsb-extract** y **print-metadata** se explican en el apartado de
[comprobaciones rápidas](#comprobaciones-rápidas-datos-añadidos-metadatos-y-planos-de-bits)
y en el artículo sobre [stego-puzzles](/stego/aletheia/current/stego-puzzles-es/).
Los comandos **transparency-check** y **transparency-extract** se explican
en el artículo sobre [datos ocultos en los píxeles transparentes y en el canal alfa](/stego/aletheia/current/transparency-attack-es/).
El comando **download-external** descarga todo el código externo que
necesitan algunos comandos (código Octave, F5 y e4s), tras aceptar sus
licencias.

No explicaremos el resto de estos comandos. Solo mencionar, que los dos comandos más
interesantes son **print-diffs** y **print-dct-diffs**. Estos nos permiten ver las
diferencias entre una imagen *cover* y la misma imagen *stego* (con un mensaje oculto).
Esto resulta muy útil cuando analizamos una herramienta de esteganografía y no sabemos
exactamente lo que hace. 


El lector puede explorar los comandos restantes, pues son sencillos y siguen la
dinámica habitual de Aletheia.



