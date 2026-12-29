---
layout: page
title: Firmas de herramientas de esteganografía
subtitle: "OpenStego, Steghide, SilentEye, PixelKnot, Invisible Secrets y Camouflage"
noindex: false
meta-title: "Firmas de herramientas de esteganografía con Aletheia"
meta-description: "Artículo sobre cómo probar que se usó una herramienta de esteganografía, y a veces extraer el mensaje sin la contraseña, a partir de los datos que escriben OpenStego, Steghide, SilentEye y otras herramientas, usando la herramienta Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes, OpenStego, Steghide, SilentEye, PixelKnot, firmas"
lang-suffix: "-es"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master).

> En este artículo vamos a ver cómo detectar la **firma** de algunas
> herramientas de esteganografía: datos que la herramienta escribe en un
> sitio y con un formato conocidos. Cuando están, prueban que se usó la
> herramienta, y a veces dan el mensaje sin la contraseña. Para ello,
> usaremos la herramienta de estegoanálisis
> [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Una prueba en lugar de una probabilidad](#una-prueba-en-lugar-de-una-probabilidad)
2. [OpenStego](#openstego)
3. [Steghide sin la contraseña](#steghide-sin-la-contraseña)
4. [SilentEye](#silenteye)
5. [Firmas en la estructura del fichero](#firmas-en-la-estructura-del-fichero)
6. [Resultados](#resultados)
7. [Limitaciones](#limitaciones)


<br>
## Una prueba en lugar de una probabilidad

Los ataques estadísticos y los modelos entrenados dan una probabilidad: la
imagen parece una stego. Muchas herramientas, además de cambiar los píxeles
o los coeficientes, escriben una cabecera con la longitud del mensaje, el
nombre del fichero o el cifrado. Si esa cabecera está en un sitio conocido,
o en uno que se puede encontrar, leerla no es una estimación: una imagen
solo la tiene si la escribió la herramienta.

Aletheia busca las firmas de estas herramientas:

| Herramienta | Comando | Sin la contraseña |
|-------------|---------|-------------------|
| OpenStego (RandomLSB) | `openstego-check`, `openstego-extract` | cabecera y mensaje, si se ocultó sin contraseña |
| Steghide | `steghide-check` | cabecera (tamaño y cifrado), y el mensaje si no está cifrado |
| SilentEye | `silenteye-check`, `silenteye-extract` | cabecera y mensaje, si no está cifrado |
| PixelKnot | `metadata-check` | el codificador que usa |
| Invisible Secrets | `metadata-check` | el comentario donde oculta los datos |
| Camouflage | `eof-check` | los datos tras el final de la imagen |

El comando **auto** ejecuta las comprobaciones de OpenStego y SilentEye, y
las de los metadatos y del final de la imagen.


<br>
## OpenStego

[OpenStego](https://github.com/syvaidya/openstego) oculta el mensaje con su
algoritmo RandomLSB: cada bit va al LSB de un píxel y un canal elegidos por
el generador de números aleatorios de Java, con la contraseña como semilla.
Los primeros bytes son una cabecera que empieza por `OPENSTEGO`, seguida de
la longitud del mensaje, el nombre de su fichero y si está comprimido o
cifrado.

Cuando el mensaje se oculta sin contraseña, la semilla es una constante de
OpenStego, así que las posiciones son las mismas en todas las imágenes: se
puede leer la cabecera, y también el mensaje, porque sin contraseña no está
cifrado.

```bash
$ ./aletheia.py openstego-check sample_images/tools/openstego.png
Hidden data found: OpenStego (RandomLSB) header, message 'message.txt', 86 bytes, compressed

$ ./aletheia.py openstego-extract sample_images/tools/openstego.png message.txt
Message saved in message.txt (86 bytes)
```

Con contraseña, la semilla sale de ella. La cabecera sigue ahí, pero en
otras posiciones. Para probar una contraseña basta con leer los 9 primeros
bytes, así que **brute-force-openstego** prueba una lista de contraseñas sin
ejecutar OpenStego, y descifra el mensaje cuando encuentra la buena:

```bash
$ ./aletheia.py brute-force-openstego sample_images/bruteforce/openstego-password.png sample_images/bruteforce/passwords.txt
Password found: aletheia-test-password
Message: message.txt, 86 bytes; extract it with: openstego-extract sample_images/bruteforce/openstego-password.png <output-file> aletheia-test-password

$ ./aletheia.py openstego-check sample_images/bruteforce/openstego-password.png aletheia-test-password
Hidden data found: OpenStego (RandomLSB) header, message 'message.txt', encrypted (AES128)
```


<br>
## Steghide sin la contraseña

[Steghide](https://steghide.sourceforge.net/) oculta el mensaje en imágenes
JPEG y BMP, en posiciones elegidas por un generador con la contraseña como
semilla. Los primeros bits son un número mágico de 24 bits, seguido de la
versión, el algoritmo de cifrado y el tamaño. La semilla solo tiene 32
bits, así que se pueden probar las 2^32 semillas, como hace
[stegseek](https://github.com/RickdeJager/stegseek): para cada una bastan
unos pocos bits para descartarla, y las semillas que dan el número mágico
se comprueban con el resto de la cabecera.

```bash
$ ./aletheia.py steghide-check sample_images/tools/steghide.jpg
Hidden data found: Steghide data, 113 bytes, encrypted with rijndael-128 (cbc); the passphrase is needed to read it
```

Esta imagen de ejemplo se ocultó con las opciones por defecto de Steghide,
que cifran el mensaje: se encuentra la cabecera, pero el mensaje necesita la
contraseña. La imagen del artículo de fuerza bruta se ocultó sin cifrado,
así que el mensaje se extrae sin conocer la contraseña:
`steghide-check <imagen> <fichero-de-salida>` lo guarda.

```bash
$ ./aletheia.py steghide-check sample_images/bruteforce/steghide-password.jpg
Hidden data found: Steghide data, message 86 bytes, not encrypted, checksum OK
```

La cabecera prueba que se usó Steghide y da el tamaño del mensaje y cómo
está cifrado, sin la contraseña. Si el mensaje no está cifrado
(`steghide embed -e none`), también se extrae. Si está cifrado, sigue
haciendo falta la contraseña, por ejemplo con **brute-force-steghide**, que
se explica en el artículo
[Ataque práctico a Steghide](/stego/aletheia/current/steghide-attack-es/).

Probar todas las semillas lleva mucho más que el resto de comprobaciones,
así que `auto` no lo hace: es un comando aparte, y usa el número de procesos
de la variable `WORKERS`. La búsqueda está escrita en C, y Aletheia la
compila la primera vez que se usa. Sin un compilador de C (como gcc) lo
indica y usa una versión en Python, mucho más lenta.


<br>
## SilentEye

[SilentEye](https://github.com/achorein/silenteye) escribe la longitud del
mensaje en una posición fija (por defecto, al 95 % del ancho y del alto de
la imagen) y reparte el mensaje por la imagen con un paso que solo depende
de esa longitud. No hay clave, así que las posiciones se pueden calcular.
Aletheia prueba todas las configuraciones del programa (posición de la
cabecera, distribución, de 1 a 6 bits y los colores usados) y solo da un
resultado cuando los datos tienen el formato de SilentEye: un mensaje
comprimido como lo hace SilentEye (también uno cifrado, que comprime después
del cifrado) o un texto con su dígito de formato.

```bash
$ ./aletheia.py silenteye-check sample_images/tools/silenteye.bmp
Hidden data found: SilentEye data, UTF-8 text, 86 bytes (header signature, equi, 3 bits of RGB)

$ ./aletheia.py silenteye-extract sample_images/tools/silenteye.bmp message.txt
Message saved in message.txt (86 bytes)
```


<br>
## Firmas en la estructura del fichero

Algunas herramientas dejan su marca en la estructura del fichero, no en los
píxeles:

- **PixelKnot** oculta el mensaje con F5, usando el codificador Java de F5.
  Ese codificador escribe las tablas de cuantización y de Huffman en un
  solo segmento cada una, algo que libjpeg no hace, y PixelKnot no escribe
  ningún comentario. El codificador podría venir de otro programa, así que
  se informa como sospechoso.
- **Invisible Secrets** oculta los datos en un comentario JPEG que empieza
  por su propia longitud.
- **Camouflage** añade sus datos tras el final de la imagen, con 20 bytes a
  cero después de los dos primeros.

```bash
$ ./aletheia.py metadata-check sample_images/tools
camouflage.jpg: No suspicious metadata
invisible-secrets.jpg: Hidden data indication: Invisible Secrets signature: JPEG comment with the length of its own data
openstego.png: No suspicious metadata
pixelknot.jpg: Suspicious: Encoded with the Java encoder of F5 without a comment, as PixelKnot (F5 for Android) writes it
silenteye.bmp: Not checked (only JPEG, PNG and GIF are supported)
steghide.jpg: No suspicious metadata

$ ./aletheia.py eof-check sample_images/tools/camouflage.jpg
Hidden data found after the end of the image: 108 bytes at offset 85296, data of Camouflage
```

La firma del F5 original, un comentario de la librería gd escrito por su
propio codificador Java, se explica en el artículo
[Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/).


<br>
## Resultados

Se ha medido con unas pocas stegos de cada herramienta, hechas con la propia
herramienta cuando funciona en Linux (OpenStego 0.8.6, Steghide 0.5.1 y el
codificador Java de F5 que usa PixelKnot), y con stegos construidas con el
formato de SilentEye, Invisible Secrets y Camouflage. Se encontraron todas, y
los mensajes extraídos eran los ocultados:

| Herramienta | Stegos | Encontradas sin la contraseña | Encontradas con la contraseña |
|-------------|--------|-------------------------------|-------------------------------|
| OpenStego, sin contraseña | 4 | 4 | — |
| OpenStego, con contraseña (con y sin cifrado) | 3 | 0 | 3 |
| Steghide | 5 | 2 de 2 probadas (`steghide-check`) | 5 |
| PixelKnot | 3 | 3 | — |
| SilentEye | 4 | 4 | — |
| Invisible Secrets, Camouflage | 4 | 4 | — |

Ninguna cover de los conjuntos públicos dio una firma: 23106 imágenes de la
Forchheim Image Database, 300 imágenes JPEG de ALASKA2 y 514 imágenes de
prueba de Pillow para la estructura del fichero, y 7000 fotografías
(BOSSbase, BOWS2, ALASKA2, DIV2K y CLIC) para OpenStego y SilentEye.

Los detalles están en las
[medidas de Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#signatures-of-steganography-tools).


<br>
## Limitaciones

- **Mensajes cifrados**: la firma prueba la herramienta y da el tamaño del
  mensaje, pero un mensaje cifrado necesita la contraseña.
- **OpenStego con contraseña**: la cabecera solo se encuentra con la
  contraseña (o por fuerza bruta).
- **Otros modos de las herramientas**: no se comprueban OpenStego con otro
  algoritmo, Steghide en ficheros de audio ni SilentEye en ficheros JPEG o
  de audio.
- **Herramientas sin firma**: OpenPuff, OutGuess, JPHide y muchas otras no
  escriben datos que se puedan leer sin la contraseña. Para ellas están los
  ataques estadísticos y los modelos de Aletheia.
