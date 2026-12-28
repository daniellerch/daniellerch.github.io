---
layout: page
title: LSB matching en imágenes sintéticas
subtitle: "Gráficos, iconos, dibujos y capturas de pantalla"
noindex: false
meta-title: "LSB matching en imágenes sintéticas con Aletheia"
meta-description: "Artículo sobre cómo detectar LSB matching y otras inserciones ±1 en gráficos, iconos, dibujos y capturas de pantalla sin entrenamiento, usando la herramienta Aletheia"
meta-keywords: "esteganografía, estegoanálisis, imágenes, LSB matching, gráficos, iconos, capturas de pantalla"
lang-suffix: "-es"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>versión actual</a></center>

> Este artículo se refiere a la versión actual de Aletheia (rama master).

> En este artículo vamos a ver cómo detectar **LSB matching** en
> **imágenes sintéticas**: gráficos, iconos, dibujos, diagramas y capturas
> de pantalla. En una fotografía, LSB matching se esconde en el ruido de la
> cámara y hace falta un modelo entrenado; en las imágenes sintéticas se
> puede detectar sin entrenamiento. Para ello, usaremos la herramienta de
> estegoanálisis [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Por qué las imágenes sintéticas son distintas](#por-qué-las-imágenes-sintéticas-son-distintas)
2. [¿Es una imagen sintética?](#es-una-imagen-sintética)
3. [Cómo se buscan los cambios de ±1](#cómo-se-buscan-los-cambios-de-1)
4. [Detección](#detección)
5. [Otros ataques en imágenes sintéticas](#otros-ataques-en-imágenes-sintéticas)
6. [Resultados](#resultados)
7. [Limitaciones](#limitaciones)


<br>
## Por qué las imágenes sintéticas son distintas

LSB matching (también llamado inserción ±1) esconde cada bit en el bit
menos significativo de un valor del píxel: cuando el bit no coincide, suma
o resta 1 al azar. A diferencia de LSB replacement, no deja ninguna huella
estructural, así que los ataques estructurales (SPA, RS, WS) no lo
detectan. En una fotografía el cambio es menor que el ruido de la cámara, y
la única forma de detectarlo es un modelo entrenado con imágenes de una
fuente parecida.

Las imágenes sintéticas son distintas. Un diagrama, un icono o una captura
de pantalla tienen zonas grandes de **exactamente un color**: todos los
píxeles de un fondo blanco valen 255, 255, 255. Un cambio de ±1 deja ahí
píxeles aislados a 254 que ningún renderizado produce. Lo mismo pasa con la
inserción adaptativa (HILL, S-UNIWARD) cuando el mensaje es largo: pone los
cambios en los bordes, pero sus costes se extienden a las zonas planas de
al lado.


<br>
## ¿Es una imagen sintética?

El primer paso decide si la imagen es sintética. La decisión tiene que ser
la misma para una cover y para su stego, incluso cuando todos los píxeles
llevan mensaje, así que solo usa medidas que un cambio de ±1 casi no
mueve:

- **Saltos fuertes**: al menos 50 diferencias de 40 o más entre dos
  vecinos. Sin ellos no hay contenido que analizar.
- **Colores planos**: el 90 % de los píxeles está a ±1 de 16 colores (4
  niveles de gris en las imágenes en gris), y dos de los colores
  principales están separados al menos 40 niveles. Una fotografía muy
  oscura, o una de cielo, también tiene sus colores cerca de unos pocos
  valores, pero todos juntos.
- **O saltos nítidos**: el 10 % de los saltos fuertes tiene píxeles planos a
  los dos lados.
- **O muchos colores planos**: el 60 % de los píxeles en zonas planas
  (ventanas de 5x5 con un rango de 4 o menos), dos colores principales
  separados al menos 40 niveles y el 3 % de los saltos fuertes nítidos.
  Dibujos con más colores que los 16 de arriba y bordes suavizados (el salto
  repartido en 2 o 3 píxeles), como la mayoría de los Noto Emoji.
- **O un solo color**: el 99 % de los píxeles opacos está a ±1 de un color,
  y hay al menos 50 saltos fuertes en el canal alfa. Un dibujo de un color
  con la forma solo en la transparencia (una silueta, un emoji en negro) no
  tiene saltos en el color; ninguna fotografía tiene todos sus píxeles de un
  color.

Solo se usan los píxeles totalmente opacos. Las fotografías no tienen
veredicto.


<br>
## Cómo se buscan los cambios de ±1

El segundo paso mira las zonas planas (ventanas de 5x5 con un rango de 4 o
menos) de cada canal, con tres medidas:

- **Píxeles aislados**: píxeles a ±1 de un anillo 3x3 de un solo valor. Es
  la medida más fuerte con mensajes cortos.
- **Extremos locales**: un +1 al lado de un -1, que ni el redondeo ni el
  dithering producen. Es la medida más fuerte con mensajes largos, cuando
  las zonas planas ya no son planas.
- **Zonas saturadas**: en una zona a 255, LSB matching solo puede bajar a
  254 (y en una a 0, solo subir a 1). Deja ahí píxeles a 254 dispersos.

Cada canal se mide por separado, así que también se encuentra un mensaje en
un solo canal (por ejemplo, solo en el azul).


<br>
## Detección

El comando **synthetic-check** analiza una imagen o un directorio:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/screenshot_cover.png
No hidden data found: synthetic image (0.00% isolated pixels at ±1 in flat areas, channel R; threshold 1.2%)

$ ./aletheia.py synthetic-check sample_images/synthetic/screenshot_lsbm-blue.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (3.33% isolated pixels at ±1 in flat areas, channel B; threshold 1.2%)
```

La segunda imagen tiene LSB matching 0.10 solo en el canal azul. En un
diagrama con LSB matching 0.05, la mayoría de los cambios del fondo blanco
solo pueden ir a 254:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/diagram_lsbm.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (5.27% scattered pixels at 254 (or 1) in areas at 255 (or 0), channel B; threshold 3.0%)
```

También se detecta S-UNIWARD con un *payload* de 0.40:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/chart_uniw.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (3.07% isolated pixels at ±1 in flat areas, channel R; threshold 1.2%)
```

Una fotografía no tiene veredicto:

```bash
$ ./aletheia.py synthetic-check sample_images/qim/spatial/07900_cover.png
No verdict: not a synthetic image (no flat colors with sharp edges)
```

Las imágenes con paleta (GIF, PNG con paleta) se convierten a RGB: se
analizan los colores, no los índices. Los ficheros JPEG no se analizan: un
JPEG no conserva los cambios de ±1 en los píxeles. El comando **auto**
también lo ejecuta, y en una imagen sintética no usa los modelos de LSB
matching, HILL y S-UNIWARD (están entrenados con fotografías): muestra «-»
en sus columnas.


<br>
## Otros ataques en imágenes sintéticas

Los ataques de Aletheia sin modelo pensados para fotografías,
**qim-check** y **jpeg-compatibility**, no dan veredicto en las imágenes
sintéticas:

```bash
$ ./aletheia.py qim-check sample_images/synthetic/icon_cover.png
No verdict: synthetic image (flat colors with sharp edges), where the attack gives false positives; use synthetic-check
```

En una imagen sintética, el mismo borde entre los mismos dos colores cae en
la misma posición de muchos bloques 8x8, así que los coeficientes de la DCT
y de la wavelet toman unos pocos valores repetidos cientos de veces. Los
dos ataques suponen los valores continuos de una fotografía. Antes de esta
comprobación, en 300 imágenes sintéticas sin mensaje (OpenMoji y Noto
Emoji), `qim-check` daba datos ocultos en el 9.7 % y
`jpeg-compatibility` en el 9.0 %.


<br>
## Resultados

Se ha medido con dos conjuntos públicos de emojis, OpenMoji 17.0.0 y Noto
Emoji v2.051, y, para comprobar los falsos positivos, con 6999 fotografías
(BOSSbase, BOWS2, ALASKA2, DIV2K y CLIC). Los umbrales se eligieron antes
con otras imágenes sintéticas (iconos, logotipos, capturas y diagramas) y
no se cambiaron para estos conjuntos, salvo los de muchos colores planos,
elegidos con estas imágenes y comprobados con otras: de otras 4951
fotografías (ALASKA2 y FODB) solo una se tomó como sintética, y no por los
muchos colores planos.

| Imágenes | OpenMoji (color) | OpenMoji (negro) | Noto Emoji |
|----------|------------------|------------------|------------|
| Reconocidas como sintéticas | 99.8 % | 100 % | 95.2 % |
| Sin mensaje (falsos positivos) | 0 % | 0 % | 0 % |
| LSB matching 0.05 | 100 % | 100 % | 99.5 % |
| LSB matching de 0.10 a 1.00 | 100 % | 100 % | 100 % |
| LSB matching 0.10, solo en el canal azul | 100 % | 100 % | 100 % |

Ninguna de las 6999 fotografías se tomó como sintética, ni con mensaje ni
sin él. Con inserción adaptativa (150 imágenes de cada conjunto):

| *Payload* | 0.05 | 0.10 | 0.20 | 0.40 |
|-----------|------|------|------|------|
| HILL, OpenMoji | 36.0 % | 78.7 % | 94.7 % | 98.0 % |
| HILL, Noto Emoji | 6.0 % | 8.7 % | 16.0 % | 63.8 % |
| S-UNIWARD, OpenMoji | 78.7 % | 98.7 % | 100 % | 100 % |
| S-UNIWARD, Noto Emoji | 7.3 % | 13.3 % | 37.3 % | 95.3 % |

Los detalles están en las
[medidas de Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#lsb-matching-in-synthetic-images).


<br>
## Limitaciones

- **Imágenes que no se reconocen como sintéticas**: los degradados, los
  iconos 3D con sombreado, las texturas, las capturas con fotografías o con
  mucho texto suavizado y las imágenes sin bordes fuertes no tienen
  veredicto.
- **Inserción adaptativa con mensajes cortos**: HILL y S-UNIWARD con
  *payloads* de 0.05 o 0.10 se detectan en pocas imágenes cuando el dibujo
  tiene bordes suavizados, muchos colores y sombreado (Noto Emoji; HILL
  también con 0.20): los cambios se quedan en las transiciones y pocos
  llegan a las zonas planas.
- **Ruido real**: las imágenes con dithering o ruido de renderizado en zonas
  blancas pueden dar falsos positivos (ninguno en los conjuntos de emojis,
  unos pocos en las imágenes con las que se eligieron los umbrales).
