---
layout: page
title: Cómo identificar el esquema de esteganografía
subtitle: "" 
noindex: false
meta-title: "Cómo identificar el esquema de esteganografía"
meta-description: "Artículo acerca de cómo identificar el esquema de esteganografía que se ha usado para ocultar información, usando la herramienta Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes"
lang-suffix: "-es"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master). La documentación de Aletheia v0.3 está disponible [aquí](/stego/aletheia/v03/identify-es/).

> En este artículo vamos a ver cómo identificar el esquema de esteganografía 
> que se ha usado para ocultar información. Para ello, usaremos la herramienta 
> de estegoanálisis [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Opciones a considerar](#opciones-a-considerar)
2. [Imágenes JPEG](#imágenes-jpeg)
3. [Imágenes sin comprimir](#imágenes-sin-comprimir)


<br>
## Opciones a considerar

Muchas veces podemos tener sospechas de que se ha usado un esquema de 
esteganografía concreto, lo que facilita bastante el análisis. Pero muchas
otras tendremos que identificar qué esquema se ha usado, si es que se ha
usado alguno.

Para hacerlo, usaremos la herramienta de estegoanálisis
[Aletheia](https://github.com/daniellerch/aletheia) , por lo que nos basaremos
en los métodos de detección que incorpora esta herramienta. Es decir, no
intentaremos identificar esquemas de esteganografía para los que no disponemos
de métodos de detección.

Antes que nada, conviene descartar los métodos más sencillos, que también
son muy habituales: ficheros añadidos tras el final de la imagen, datos en
comentarios o metadatos, y mensajes en los bits menos significativos de
imágenes con zonas planas. Aletheia los comprueba con los comandos
**eof-check**, **metadata-check** y **bit-planes**, que solo necesitan una
imagen, tardan milisegundos y dan resultados concluyentes (el comando
**auto** ejecuta los dos primeros). Por ejemplo:

```bash
$ ./aletheia.py eof-check suspicious_images/
1.jpg: No data after the end of the image
2.jpg: Hidden data found after the end of the image: 187 bytes at offset 52964, ZIP archive (or a ZIP-based document)

$ ./aletheia.py metadata-check suspicious_images/
1.jpg: No suspicious metadata
2.jpg: No suspicious metadata
```

Estos comandos se explican en la
[introducción a Aletheia](/stego/aletheia/current/intro-es/#comprobaciones-rápidas-datos-añadidos-metadatos-y-planos-de-bits).
Otros trucos, como el dibujado de letras usando colores difíciles de ver o
los datos en un canal alfa totalmente transparente, se tratan en el
artículo sobre [stego-puzzles](/stego/aletheia/current/stego-puzzles-es/).

Cabe destacar que lo que vamos a hacer es una **exploración inicial**, y que
por lo tanto, únicamente nos sirve para hacernos una primera idea de cuáles 
son los métodos de esteganografía que es más probable que se estén usando.
Normalmente, será necesario continuar con un análisis más profundo, como el
que se muestra en otros artículos:

- [Ataque práctico a Steghide](/stego/aletheia/current/steghide-attack-es/).
- [Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/).
- [Ataque práctico a esquemas LSB replacement: OpenStego y OpenPuff](/stego/aletheia/current/lsbr-attack-es/).


Dado que las técnicas de esteganografía suelen ser muy diferentes en función
de si tratamos con una imagen JPEG o una imagen sin comprimir (PNG,
TIF, BMP, etc), realizaremos el análisis por separado.

<br>
## Imágenes JPEG

Los mejores métodos de detección de los que dispone Aletheia para imágenes 
JPEG están basados en modelos de *deep learning*, que son los que utiliza 
el comando **auto**. Por lo tanto, para imágenes JPEG, nuestra mejor opción 
es usar este comando.

Veamos un ejemplo en el que el esquema más probable parece ser Steghide.

```bash
./aletheia.py auto actors/A2

                     Outguess  Steghide   nsF5  J-UNIWARD *
-----------------------------------------------------------
2.jpg                  [1.0]    [1.0]    [0.9]     0.3   
4.jpg                  [1.0]    [1.0]    [0.7]     0.3   
10.jpg                  0.0     [1.0]     0.3      0.2   
6.jpg                   0.0     [1.0]     0.1      0.0   
7.jpg                  [1.0]    [1.0]     0.3      0.1   
8.jpg                   0.0     [1.0]     0.1      0.2   
9.jpg                  [0.8]    [1.0]    [0.7]     0.1   
1.jpg                  [1.0]    [1.0]    [0.8]     0.1   
3.jpg                  [1.0]    [1.0]    [1.0]     0.3   
5.jpg                   0.0      0.1     [0.7]    [0.6]  

```

Veamos ahora otro ejemplo en el que el esquema más probable parece ser nsF5:

```bash
./aletheia.py auto actors/A3

                     Outguess  Steghide   nsF5  J-UNIWARD *
-----------------------------------------------------------
2.jpg                   0.0      0.0     [1.0]    [1.0]  
4.jpg                   0.0      0.0     [0.6]     0.3   
10.jpg                  0.0      0.0      0.1      0.3   
6.jpg                   0.0      0.0     [0.9]    [1.0]  
7.jpg                   0.0      0.0     [0.6]     0.5   
8.jpg                   0.0      0.0     [0.9]     0.4   
9.jpg                   0.0     [1.0]    [0.9]     0.4   
1.jpg                   0.0      0.0     [0.6]    [0.5]  
3.jpg                   0.0      0.0     [0.5]     0.1   
5.jpg                   0.0      0.0     [0.9]     0.2   

* Probability of steganographic content using the indicated method.
```

Y finalmente, veamos un ejemplo para Outguess:

```bash
./aletheia.py auto actors/A5

                     Outguess  Steghide   nsF5  J-UNIWARD *
-----------------------------------------------------------
2.jpg                  [1.0]    [1.0]    [0.7]    [1.0]  
4.jpg                  [1.0]    [1.0]     0.4     [0.8]  
10.jpg                 [1.0]    [1.0]     0.3     [1.0]  
6.jpg                  [1.0]    [1.0]     0.4     [1.0]  
7.jpg                  [1.0]     0.0     [0.8]    [1.0]  
8.jpg                  [1.0]    [1.0]    [1.0]    [1.0]  
9.jpg                  [1.0]    [1.0]     0.4     [0.7]  
1.jpg                  [1.0]    [1.0]    [1.0]    [0.9]  
3.jpg                  [1.0]    [1.0]    [0.9]    [1.0]  
5.jpg                  [1.0]    [1.0]    [0.8]    [1.0]  

* Probability of steganographic content using the indicated method.
```

Aunque en este último caso es un poco más complicado saber qué método se usa,
puesto que otros modelos lo detectan con bastante fiabilidad.


<br>
## Imágenes sin comprimir

En imágenes sin comprimir, existe la posibilidad de que se haya usado la técnica
de LSB *replacement*. Para esta técnica existe una familia de 
ataques muy fiables, conocidos como ataques estructurales. Por ello, lo
más apropiado es empezar con un par de ataques estructurales.

Veamos un ejemplo en el que encontramos información oculta:

```bash
$ ./aletheia.py spa sample_images/auto/spatial/00084_lsbr.png
Using threshold: 0.05
Hidden data found in channel R 0.321
Hidden data found in channel G 0.441
Hidden data found in channel B 0.443

$ ./aletheia.py ws sample_images/auto/spatial/00084_lsbr.png
Using threshold: 0.05
Hidden data found in channel R 0.363
Hidden data found in channel G 0.345
Hidden data found in channel B 0.37
```

Aunque podríamos no haber encontrado nada:

```bash
$ ./aletheia.py spa sample_images/auto/spatial/00084_cover.png
Using threshold: 0.05
No hidden data found

$ ./aletheia.py ws sample_images/auto/spatial/00084_cover.png
Using threshold: 0.05
No hidden data found
```

Si no encontramos nada, es el momento de intentarlo con modelos de 
*deep learning*, usando el comando **auto**. Sin embargo, para un estegoanálisis
fiable usando *deep learning* necesitamos más imágenes, debido al problema del 
CSM, que describimos con más detalle en otros artículos:

- [Ataque práctico a Steghide](/stego/aletheia/current/steghide-attack-es/).
- [Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/).
- [Ataque práctico a esquemas LSB replacement: OpenStego y OpenPuff](/stego/aletheia/current/lsbr-attack-es/).

Veamos un ejemplo en el que detectamos diferentes esquemas de esteganografía:

```bash
$ ./aletheia.py auto sample_images/auto/spatial

                      LSBR^   LSBM          HILL          UNIWARD *
--------------------------------------------------------------------
00759_uniw.png       [0.2]    0.0  (1.0)   [0.7] (0.8)   [0.9] (0.9)
00084_lsbr.png       [0.4]   [0.9] (0.9)   [0.9] (0.5)   [0.9] (1.0)
00084_cover.png        0      0.0  (1.0)    0.1  (0.9)    0.1  (0.8)
00420_cover.png        0      0.0  (0.9)    0.0  (1.0)    0.0  (1.0)
00420_lsbr.png       [0.4]   [0.9] (0.9)   [0.9] (0.7)   [0.9] (0.6)
00124_lsbr.png       [0.4]   [0.9] (1.0)   [0.9] (0.5)   [0.9] (0.8)
00124_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (0.9)
00084_lsbm.png       [0.1]   [0.9] (1.0)   [0.9] (0.5)   [0.9] (0.9)
00759_cover.png      [0.2]    0.0  (1.0)    0.1  (1.0)    0.2  (0.9)
00124_lsbm.png         0     [0.9] (1.0)   [0.9] (0.5)   [0.9] (1.0)
00604_uniw.png         0      0.0  (1.0)   [0.9] (0.6)   [0.9] (0.7)
00604_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (0.8)
00604_lsbr.png       [0.4]   [0.9] (0.9)   [0.9] (0.5)   [0.9] (0.5)
00312_hill.png         0      0.4  (0.8)   [0.9] (1.0)   [0.9] (0.5)
00312_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (1.0)
00312_lsbr.png       [0.5]   [0.9] (1.0)   [0.9] (0.5)   [0.9] (1.0)
00420_hill.png         0      0.2  (0.7)   [0.9] (1.0)   [0.9] (0.6)
00759_lsbr.png       [0.5]   [0.9] (1.0)   [0.9] (0.9)   [0.9] (0.7)

Data after the end of the image: none
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  In LSBR the estimated payload is shown instead of the probability.

```











