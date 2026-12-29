---
layout: page
title: Ataque práctico a esquemas LSB replacement
subtitle: "OpenStego y OpenPuff" 
noindex: false
meta-title: "Ataque práctico a LSB replacement: OpenStego y OpenPuff"
meta-description: "Artículo sobre cómo detectar herramientas que usan la técnica LSB replacement en imágenes sin comprimir, usando la herramienta Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes"
lang-suffix: "-es"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master). La documentación de Aletheia v0.3 está disponible [aquí](/stego/aletheia/v03/lsbr-attack-es/).

> En este artículo vamos a ver cómo detectar herramientas que usan de 
> LSB *replacement* en imágenes sin comprimir. Para ello, usaremos la herramienta 
> de estegoanálisis [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Cómo funciona la técnica del LSB replacement](#cómo-funciona-la-técnica-del-lsb-replacement)
2. [OpenStego](#openstego)
3. [OpenPuff](#openpuff)
4. [Exploración inicial](#exploración-inicial)
5. [Estegoanálisis estructural](#estegoanálisis-estructural)
6. [El ataque de compatibilidad JPEG](#el-ataque-de-compatibilidad-jpeg)
7. [Ataque de fuerza bruta a OpenStego](#ataque-de-fuerza-bruta-a-openstego)
8. [LSB *matching*: una alternativa sencilla al LSB replacement](#lsb-matching-una-alternativa-sencilla-a-lsb-replacement)


<br>
## Cómo funciona la técnica del LSB *replacement*

En imágenes sin comprimir representadas como mapas de bits (bitmap), es habitual 
que cada píxel sea 
representado mediante tres bytes: el byte **R**, que nos indica la cantidad de 
rojo, el byte **G**, que nos indica la cantidad de verde y el byte **B**, que nos 
indica la cantidad de azul. Dado que la modificación de estos bytes en unas 
pocas unidades, no es perceptible para el sistema visual humano, esto puede 
ser aprovechado para ocultar información.

Dado que cada byte está formado por 8 bits, una forma sencilla de ocultar 
información sin alterar demasiado el valor del píxel consiste en sustituir
el valor del bit menos significativo (LSB o *Least Significant Bit*), por el 
valor de un bit del mensaje que queremos ocultar.

Supongamos que los primeros tres píxeles de una imagen RGB tienen los
siguientes valores:

|   R |  G  |   B | 
| 160 | 60  |  53 | 
| 128 | 111 |  43 | 
| 84  | 125 | 125 |

Si representamos sus valores en binario, nos quedaría:

|        R |        G |        B |
| 10100000 | 00111100 | 00110101 | 
| 10000000 | 01101111 | 00101011 | 
| 01010100 | 01111101 | 01111101 |

Como ejemplo, vamos a ocultar la letra 'A' en código ASCII. Es decir, 
el valor binario **01000001**. Para ocultar esta información en los primeros 
tres píxeles, solo tendremos que sustituir el valor del LSB por el
valor del mensaje. Quedando así:

|            R |            G |            B |
| 1010000**0** | 0011110**1** | 0011010**0** |
| 1000000**0** | 0110111**0** | 0010101**0** | 
| 0101010**0** | 0111110**1** | 01111101     |


Desafortunadamente, este tipo de inserción no es muy segura y existen muchos
ataques que la explotan. Los primeros de estos ataques son de finales los 90, 
aunque evolucionaron significativamente en años posteriores. 
Actualmente, este tipo de ataques, conocidos como 
**ataques estructurales**, son suficientemente precisos como para considerar
al LSB *replacement* una técnica esteganográfica a evitar.

Por suerte o por desgracia, todavía son muchas las herramientas que implementan
LSB *replacement*. Por Ejemplo 
[OpenStego](https://www.openstego.com/) y 
[OpenPuff](https://embeddedsw.net/OpenPuff_Steganography_Home.html),
que vemos en este artículo.





<br>
## OpenStego
[OpenStego](https://www.openstego.com/) es una herramienta *open source* desarrollada en Java para ocultar mensajes en imágenes (esteganografía y *watermarking*). A continuación, vamos a estegoanalizar esta herramienta en su versión v0.8.0.


Para realizar el análisis descargaremos una imagen del repositorio de Waterloo. Concretamente la imagen "Monarch". A continuación, la convertiremos a PNG, puesto que OpenStego no soporta el formato TIFF.

```bash
wget http://links.uwaterloo.ca/Repository/TIF/monarch.tif
convert monarch.tif monarch.png
```

La imagen es la siguiente:

<center><img src="/stego/aletheia/current/resources/monarch.png"/></center>


Ocultaremos un mensaje de 20000 bytes. Generamos el mensaje con el siguiente comando:


```bash
dd if=/dev/urandom of=secret.txt bs=1 count=20000
20000+0 registros leídos
20000+0 registros escritos
20000 bytes (20 kB, 20 KiB) copied, 0,0451231 s, 443 kB/s
```

A continuación, usaremos OpenStego para ocultar el mensaje. 

<center><img src="/stego/aletheia/current/resources/openstego-1.png"/></center>


Quedando una imagen *stego* indistinguible de la original para el ojo humano.

<center><img src="/stego/aletheia/current/resources/monarch_openstego.png"/></center>



<br>
## OpenPuff

[OpenPuff](https://embeddedsw.net/OpenPuff_Steganography_Home.html) es una herramienta gratuita para esconder información en diferentes tipos de medios. A continuación, vamos a estegoanalizar esta herramienta en su  versión v4.0.1, cuando las imágenes en las que se esconde la información son imágenes sin comprimir.


<center><img src="/stego/aletheia/current/resources/openpuff-1.png"/></center>

Para realizar el análisis descargaremos una imagen del repositorio de Waterloo. Concretamente la imagen "Peppers". Y a continuación, la convertiremos a PNG, puesto que OpenPuff no soporta el formato TIFF.

```bash
wget http://links.uwaterloo.ca/Repository/TIF/peppers3.tif
convert peppers3.tif peppers3.png
```

La imagen es la siguiente:

<center><img src="/stego/aletheia/current/resources/peppers3.png"/></center>


Ocultaremos un mensaje de unos 5000 bytes, que es lo máximo que nos permite guardar OpenPuff cuando usamos el *payload* mínimo y más seguro (12.5%). Generamos el mensaje con el siguiente comando:




```bash
dd if=/dev/urandom of=secret.txt bs=1 count=5000
5000+0 registros leídos
5000+0 registros escritos
5000 bytes (5,0 kB, 4,9 KiB) copied, 0,0106255 s, 471 kB/s

```


A continuación, usaremos OpenPuff para ocultar el mensaje. 


<center><img src="/stego/aletheia/current/resources/openpuff-3.png"/></center>



Obtenemos la siguiente imagen *stego*:

<center><img src="/stego/aletheia/current/resources/peppers3_openpuff.png"/></center>





<br>
## Exploración inicial



Para saber qué ataques podemos realizar es necesario conocer que técnica de inserción de información usa el programa. OpenStego usa LSB *replacement* por lo que podremos usar todas las técnicas que implementa Aletheia para atacar LSB *replacement*.

Podemos ver que, efectivamente, OpenStego usa LSB *replacement* comparando una imagen original con una imagen con un mensaje oculto. Aletheia nos ofrece el comando "print-diffs" que nos muestra las diferencias entre los píxeles. Con este comando podemos ver qué ocurre al ocultar un mensaje.



```bash
$ ./aletheia.py print-diffs monarch.png monarch_openstego.png

Channel 1:
[(98, 99, 1), (129, 128, -1), (132, 133, 1), (160, 161, 1), (206, 207, 1)]
[(219, 218, -1), (221, 220, -1), (212, 213, 1), (155, 154, -1), (154, 155, 1)]
[(143, 142, -1), (167, 166, -1), (134, 135, 1), (112, 113, 1), (98, 99, 1)]
[(82, 83, 1), (78, 79, 1), (81, 80, -1), (76, 77, 1), (89, 88, -1)]
[(103, 102, -1), (113, 112, -1), (116, 117, 1), (114, 115, 1), (121, 120, -1)]
[(130, 131, 1), (132, 133, 1), (109, 108, -1), (106, 107, 1), (103, 102, -1)]
[(102, 103, 1), (101, 100, -1), (99, 98, -1), (98, 99, 1), (100, 101, 1)]
[(118, 119, 1), (122, 123, 1), (128, 129, 1), (123, 122, -1), (137, 136, -1)]
[(139, 138, -1), (141, 140, -1), (141, 140, -1), (145, 144, -1), (125, 124, -1)]

...
```

Vemos que los píxeles suelen modificarse en una unidad. Por ejemplo, el valor original del primer píxel modificado es 98, que se modifica pasando a ser 99, una operación de +1. El segundo es un píxel con valor 129 que pasa a ser 128, una operación de -1. El detalle importante en el que hay que fijarse es que las operaciones no son +1 o -1 indiscriminadamente (lo que nos indicaría que se trata de LSB *matching*), sino que los píxeles impares siempre se modifican con -1 y los pares con +1. Esto nos indica que se está usando LSB *replacement*, pues es precisamente, el efecto de reemplazar el bit menos significativo de cada píxel.


Si ejecutamos el mismo comando con las imágenes de OpenPuff, obtenemos resultados similares:

```bash
$ ./aletheia.py print-diffs peppers3.png peppers3_openpuff.png

Channel 1:
[(147, 146, -1), (177, 176, -1), (177, 176, -1), (169, 168, -1), (180, 181, 1)]
[(181, 180, -1), (180, 181, 1), (179, 178, -1), (178, 179, 1), (177, 176, -1)]
[(176, 177, 1), (175, 174, -1), (165, 164, -1), (170, 171, 1), (178, 179, 1)]
[(184, 185, 1), (159, 158, -1), (144, 145, 1), (186, 187, 1), (191, 190, -1)]
[(191, 190, -1), (192, 193, 1), (186, 187, 1), (187, 186, -1), (152, 153, 1)]
[(144, 145, 1), (149, 148, -1), (199, 198, -1), (200, 201, 1), (198, 199, 1)]
[(201, 200, -1), (198, 199, 1), (201, 200, -1), (200, 201, 1), (197, 196, -1)]
[(180, 181, 1), (179, 178, -1), (180, 181, 1), (183, 182, -1), (184, 185, 1)]
[(183, 182, -1), (183, 182, -1), (183, 182, -1), (209, 208, -1), (92, 93, 1)]

...
```

<br>
## Estegoanálisis estructural

Puesto que sabemos que se está usando LSB *replacement*, podemos usar todas los ataques que implementa Aletheia para este tipo de esteganografía. Aquí usaremos cuatro: el ataque SPA (Sample Pairs Analysis), el ataque RS, el detector AUMP y el ataque WS (Weighted Stego). En todos los casos, como referencia, realizaremos primero un ataque sobre la imagen original y después un ataque sobre la imagen con el mensaje oculto.

### El ataque SPA (Sample Pairs Analysis)

Imágenes originales:
```bash
$ ./aletheia.py spa monarch.png
Estimated payload: R 0.02, G 0.004, B -0.019
No hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)

$ ./aletheia.py spa peppers3.png
Estimated payload: R 0.027, G 0.089, B 0.098
No hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)
```



Imágenes con  mensaje oculto.

```bash
$ ./aletheia.py spa monarch_openstego.png
Estimated payload: R 0.151, G 0.136, B 0.117
Hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)

$ ./aletheia.py spa peppers3_openpuff.png
Estimated payload: R 0.293, G 0.312, B 0.231
Hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)
```

### El ataque RS

Imágenes originales:

```bash
$ ./aletheia.py rs monarch.png
Estimated payload: R 0.007, G 0.006, B -0.025
No hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)

$ ./aletheia.py rs peppers3.png
Estimated payload: R 0.005, G 0.054, B 0.031
No hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)
```

Imágenes con mensaje oculto.

```bash
$ ./aletheia.py rs monarch_openstego.png
Estimated payload: R 0.141, G 0.141, B 0.114
Hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)

$ ./aletheia.py rs peppers3_openpuff.png
Estimated payload: R 0.285, G 0.275, B 0.199
Hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)
```

### El detector AUMP

AUMP no estima el *payload* directamente: da un estadístico para cada canal,
que crece con la cantidad de datos ocultos, e indica que hay datos ocultos a
partir de 3. También da una estimación del *payload*, que suele quedar un
10-15% por debajo del real.

Imágenes originales:

```bash
$ ./aletheia.py aump monarch.png
Using threshold: 3
No hidden data found (AUMP statistic: R -1.858, G 1.8, B -1.569)

$ ./aletheia.py aump peppers3.png
Using threshold: 3
No hidden data found (AUMP statistic: R -0.886, G -0.396, B -1.58)
```

Imágenes con mensaje oculto.

```bash
$ ./aletheia.py aump monarch_openstego.png
Using threshold: 3
Hidden data found in channel R. Estimated payload: 0.11 (AUMP statistic: 16.02)
Hidden data found in channel G. Estimated payload: 0.133 (AUMP statistic: 19.324)
Hidden data found in channel B. Estimated payload: 0.109 (AUMP statistic: 14.993)

$ ./aletheia.py aump peppers3_openpuff.png
Using threshold: 3
Hidden data found in channel R. Estimated payload: 0.22 (AUMP statistic: 21.025)
Hidden data found in channel G. Estimated payload: 0.212 (AUMP statistic: 19.617)
Hidden data found in channel B. Estimated payload: 0.204 (AUMP statistic: 16.992)
```

Por sí solo, AUMP detecta *payloads* pequeños con menos frecuencia que WS,
pero sus falsos positivos son distintos de los de WS. Por eso los comandos
`ws`, `spa` y `rs` lo usan para confirmar su veredicto, como se explica más
abajo.

### El ataque WS (Weighted Stego)

Imágenes originales:

```bash
$ ./aletheia.py ws monarch.png
Estimated payload: R -0.002, G 0.012, B -0.017
No hidden data found

$ ./aletheia.py ws peppers3.png
Estimated payload: R 0.012, G -0.026, B -0.021
No hidden data found
```

Imágenes con mensaje oculto.

```bash
$ ./aletheia.py ws monarch_openstego.png
Estimated payload: R 0.146, G 0.15, B 0.127
Hidden data found

$ ./aletheia.py ws peppers3_openpuff.png
Estimated payload: R 0.266, G 0.246, B 0.243
Hidden data found
```

Los valores son el *payload* estimado, en bits por píxel de cada canal. En
imágenes en color, Aletheia indica que hay datos ocultos cuando los tres
canales llegan a 0.02 (las herramientas suelen repartir el mensaje entre R, G
y B) o uno de ellos llega a 0.3 (un mensaje en un solo canal), y el detector
AUMP lo confirma, lo que elimina la mayoría de los falsos positivos. En
imágenes en escala de grises, desde 0.035 con la confirmación de AUMP, o desde
0.08 sin ella. No basta con
que un canal pase de 0.05: las fotografías naturales dan a menudo valores como
los de SPA en los canales G y B de **peppers3.png**, que es una imagen cover.
Aun con esta regla, SPA y RS dan muchos más falsos positivos que WS en
imágenes en color, así que WS es el ataque en el que confiar (ver las
[mediciones](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md)).


### Mensajes cortos escritos desde el primer píxel

Muchas herramientas sencillas escriben el mensaje desde el primer píxel, un 
bit en el LSB de cada muestra, y dejan el resto de la imagen intacto. WS 
sobre toda la imagen diluye un mensaje corto: 1000 bytes en una imagen en 
color de 512x512 son alrededor del 1% de las muestras, y la estimación es 
de alrededor de 0.01, por debajo de cualquier umbral. Por eso el comando 
**ws** busca también el mensaje al principio de la imagen: acumula los 
términos de WS de cada píxel en el orden que usan las herramientas (filas 
desde arriba, filas desde abajo como en los ficheros BMP, columnas) y, para 
cada prefijo, compara la estimación de WS del prefijo con la del resto de 
la imagen [1, 2, 3]. Un mensaje secuencial da una estimación cercana a 1 en 
el prefijo (cada LSB lleva un bit aleatorio) y cercana a 0 después, y el 
prefijo donde la diferencia es más significativa da la longitud del 
mensaje [4]:

```bash
$ ./aletheia.py ws sample_images/input/special/lsb-sequential-random.png
Estimated payload: R 0.019, G 0.017, B 0.016
Hidden data found
Sequential message found: the first 2801 pixels (1.07% of the image, rows from the top), about 1050 bytes at 1 bit per sample (statistic 28.7, WS 0.83 in the message and 0.00 after it)
```

La imagen lleva 1000 bytes aleatorios, un mensaje cifrado: las 
estimaciones de toda la imagen (0.019, 0.017, 0.016) no lo detectarían, y 
**lsb-check** no encuentra nada porque no es texto ni un fichero conocido. 
La longitud estimada (1050 bytes) se acerca a la real. En las 
[medidas de Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#sequential-messages-located-by-ws) 
detecta la mayoría de los mensajes desde alrededor del 0.5% de las 
muestras (unos 490 bytes en una imagen en color de 512x512), donde la 
estimación de toda la imagen casi no detecta ninguno, con un falso 
positivo en 7000 imágenes *cover*. Encuentra dónde está el mensaje y 
cuánto mide, pero no lo recupera. El comando **auto** también lo ejecuta.

Referencias:

1. J. Fridrich and M. Goljan. On Estimation of Secret Message Length in LSB Steganography in Spatial Domain. Proc. SPIE 5306, Security, Steganography, and Watermarking of Multimedia Contents VI, 2004.
2. A. D. Ker and R. Böhme. Revisiting Weighted Stego-Image Steganalysis. Proc. SPIE 6819, Security, Forensics, Steganography, and Watermarking of Multimedia Contents X, 2008.
3. A. D. Ker. Locating Steganographic Payload via WS Residuals. 10th ACM Workshop on Multimedia and Security (MM&Sec), 2008.
4. S. Trivedi and R. Chandramouli. Secret Key Estimation in Sequential Steganography. IEEE Transactions on Signal Processing, 53(2), 2005.


### Medir el acierto sobre un conjunto de imágenes: ws-score

Para saber cómo funciona un ataque con un tipo de imágenes, podemos medirlo
sobre un directorio de imágenes cover y otro con las mismas imágenes con un
mensaje. Por ejemplo, con las imágenes en color de Aletheia y LSB
*replacement* con un *payload* de 0.10:

```bash
$ ./aletheia.py lsbr-sim sample_images/input/spatial-color 0.10 stego-0.10
$ ./aletheia.py ws-score sample_images/input/spatial-color stego-0.10
Covers reported as cover: 16/16 (100.0%)
Stego images reported as stego: 16/16 (100.0%)
score: 1.0
```

`spa-score` hace lo mismo con SPA. Los dos aceptan como tercer parámetro un
umbral sobre cualquier canal en lugar de la regla del veredicto. Con 0.05
aparece un falso positivo:

```bash
$ ./aletheia.py ws-score sample_images/input/spatial-color stego-0.10 0.05
Using threshold: 0.05 on any channel
Covers reported as cover: 15/16 (93.8%)
Stego images reported as stego: 16/16 (100.0%)
score: 0.96875
```

Los mensajes se ocultan al azar, así que los resultados pueden variar un poco
de una ejecución a otra. Para medir bien los falsos positivos hacen falta
muchas más imágenes: las
[mediciones](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md)
de Aletheia usan conjuntos de 1000 imágenes.


<br>
## El ataque de compatibilidad JPEG

Muchas imágenes PNG o BMP son, en realidad, imágenes JPEG descomprimidas:
una foto convertida a PNG para ocultar en ella un mensaje, por ejemplo.
Cada bloque de 8x8 de una imagen así es exactamente lo que da el
decodificador JPEG para unos coeficientes enteros por la tabla de
cuantificación. Si después se cambia un solo píxel, el bloque deja de ser
compatible con cualquier JPEG [1]. El comando **jpeg-compatibility**
encuentra la rejilla de 8x8 y la tabla de cuantificación [2], recomprime
cada bloque y comprueba si el decodificador devuelve exactamente los
mismos píxeles:

```bash
$ ./aletheia.py jpeg-compatibility sample_images/input/spatial-color/00759.png
No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible

$ ./aletheia.py jpeg-compatibility sample_images/input/special/jpeg-decoded-lsb.png
Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 15 of 2762 blocks were modified after the decompression

$ ./aletheia.py jpeg-compatibility sample_images/auto/spatial/00312_hill.png
Hidden data found: the image comes from a JPEG (libjpeg quality 75), and 2574 of 4081 blocks were modified after the decompression
```

La primera imagen es una cover: todos sus bloques son compatibles. En la
segunda se ocultaron 64 bytes aleatorios en los LSB desde el primer píxel:
WS y **lsb-check** no encuentran nada, pero 15 bloques se modificaron. La
tercera se hizo con HILL, un método adaptativo que los ataques
estructurales no detectan. El ataque no necesita entrenamiento y, a
diferencia de [3], no usa un clasificador: un bloque es compatible o no lo
es. Detecta cualquier modificación de los píxeles, por lo que una edición
de la imagen (un texto escrito encima, un ajuste de color) también da
positivo. Con calidades de 93 o más el redondeo es ambiguo y no hay
veredicto (haría falta el ataque de compatibilidad JPEG inverso [4]). No
dio ningún falso positivo en las
[medidas de Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#jpeg-compatibility), y también lo ejecuta el
comando **auto**.

Referencias:

1. J. Fridrich, M. Goljan and R. Du. Steganalysis Based on JPEG Compatibility. Proc. SPIE 4518, Multimedia Systems and Applications IV, 2001.
2. Z. Fan and R. L. de Queiroz. Identification of Bitmap Compression History: JPEG Detection and Quantizer Estimation. IEEE Transactions on Image Processing, 12(2), 2003.
3. J. Kodovský and J. Fridrich. JPEG-Compatibility Steganalysis Using Block-Histogram of Recompression Artifacts. Information Hiding, LNCS 7692, 2012.
4. J. Butora and J. Fridrich. Reverse JPEG Compatibility Attack. IEEE Transactions on Information Forensics and Security, 15, 2020.

<br>
## Ataque de fuerza bruta a OpenStego

Aletheia implementa ataques de fuerza bruta a diferentes herramientas
de esteganografía. Esto puede ser útil si sabemos, o sospechamos, que
se ha usado una herramienta concreta y queremos obtener la contraseña
y el mensaje oculto.


Veamos como realizar un ataque a la herramienta
[OpenStego](https://www.openstego.com/). 

Ocultamos un mensaje en una imagen PNG, protegida por contraseña:


```bash
$ openstego embed -p 123456 -mf secret.txt -cf sample_images/input/spatial-color/00084.png -sf stego.png
```

A continuación, usamos Aletheia para encontrar la contraseña y extraer el mensaje:

```bash
./aletheia.py brute-force-openstego stego.png passwords.txt
Using 16 processes
Password found: 123456
```

Aletheia también muestra el tamaño del mensaje y cómo extraerlo
(`openstego-extract`). No necesita ejecutar OpenStego para esto: lee la cabecera que
escribe OpenStego, lo que también permite encontrar el mensaje de una imagen
ocultado sin contraseña. Se explica en el artículo
[Firmas de herramientas de esteganografía](/stego/aletheia/current/tool-signatures-es/).

<br>
## LSB *matching*: una alternativa sencilla a LSB replacement

Resulta curioso que todavía se desarrollen herramientas de esteganografía que
usen LSB replacement, cuando existen ataques tan potentes como los que se han mostrado.
Principalmente, teniendo en cuenta que existe una alternativa tan sencilla
como el propio LSB replacement que evita todos estos ataques. Se tratat del LSB *matching*. 

En lugar de sustutir aquellos LSBs que no coinciden con los bits del mensaje
que queremos ocultar, lo que tenemos que hacer es sumar o restar uno a esos
valores. El efecto sobre el LSB es exactamente el mismo, pero esta forma de
ocultar datos no producte las anomalías estadísticas que hacen que LSB replacement sea 
tan detectable. 


Volviendo al ejemplo con el que se ha iniciado el artículo, si disponemos de
los siguientes valores en binario:

|        R |        G |        B |
| 10100000 | 00111100 | 00110101 | 
| 10000000 | 01101111 | 00101011 | 
| 01010100 | 01111101 | 01111101 |

y queremos ocultar el byte **01000001** correspondiente a la letra 'A', podemos
hacerlo sumando o restando uno aleatoriamente, cuando sea necesario:

|            R |                 G |                 B |
| 10100000     | 0011110**1** (+1) | 001101**10** (+1) |
| 10000000     | 0110111**0** (-1) | 0010101**0** (-1) | 
| 01010100     | 01111101          | 01111101          |


Como se puede ver en el ejemplo, la diferencia fundamental entre LSB replacement y LSB *matching*
es que el segundo produce acarreo mientras que el primero no. De hecho, con 
LSB *replacement* nunca se le suma uno a un valor impar y nunca se le resta uno a un valor
par, lo que produce la anomalía que explotan los métodos de detección 
estructurales.





