---
layout: page
title: Data hidden in the transparent pixels and in the alpha channel
subtitle: "PNG images with transparency"
noindex: false
meta-title: "Data hidden in the transparent pixels and in the alpha channel with Aletheia"
meta-description: "Article on how to detect and extract messages hidden in the color of the transparent pixels and in the alpha channel of PNG images, using the Aletheia tool"
meta-keywords: "steganography, steganalysis, images, PNG, transparency, alpha channel"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch).

> In this article we will see how to detect messages hidden in **images
> with transparency**: in the color of the transparent pixels, which is not
> shown, and in the alpha channel. We will use the steganalysis tool
> [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Where a message can be hidden](#where-a-message-can-be-hidden)
2. [The LSB attacks and the transparent pixels](#the-lsb-attacks-and-the-transparent-pixels)
3. [Detection](#detection)
4. [Extraction](#extraction)
5. [Results](#results)
6. [Limitations](#limitations)


<br>
## Where a message can be hidden

A PNG image with transparency stores, for each pixel, its color (R, G and
B, or a gray level) and its opacity: the alpha channel, from 0 (fully
transparent) to 255 (opaque). This gives three places to hide a message:

- **The color of the transparent pixels.** A pixel with alpha 0 is not
  shown, whatever its color. Its color can be replaced by the message, byte
  by byte, without any visible change: a logo with a transparent background
  holds tens or hundreds of KB. The message can also go only in their LSBs.
- **The LSBs of the alpha channel.** The alpha channel is one more channel,
  and LSB replacement or LSB matching can be applied to it. A change of
  opacity from 255 to 254 is not visible either.
- **The LSBs of the color of the opaque or semi-transparent pixels.** This
  is the usual LSB steganography, detected by the
  [structural attacks](/stego/aletheia/current/intro-en/#structural-attacks).

Most programs write a constant color in the transparent pixels (black,
white or the color of the image). Some editors keep the original image
there (GIMP can save the color of the transparent pixels) or extend the
colors of the edges outwards. The alpha channel, on the other hand, almost
always has large flat areas: 255 where the image is opaque and 0 where it
is transparent.

`sample_images/transparency` has examples of each case: two cover images
cut out as a circle (one with a black transparent background and one that
keeps the photograph under it) and six images with a message.


<br>
## The LSB attacks and the transparent pixels

The structural attacks (**spa**, **rs**, **ws**, **aump**, the LSBR column
of **auto** and the search of sequential messages with WS) leave the fully
transparent pixels out and say so:

```bash
$ ./aletheia.py ws sample_images/transparency/07900_rgb-lsbr.png
Transparent pixels left out: 94500 (36.0%); use transparency-check to analyze them
Estimated payload: R 0.39, G 0.387, B 0.344
Hidden data found
```

The color of those pixels is usually constant, which biases the estimates,
and when it is not, it is analyzed by **transparency-check**, described
below.

If the message is written sequentially in the LSBs of the alpha channel,
**lsb-check** also finds it, since it tries the layouts with A:

```bash
$ ./aletheia.py lsb-check sample_images/transparency/07900_alpha-text.png
Hidden data found in the LSBs: text of 113 characters (bit 0 of A, rows from the top, MSB first; layout b1,A,rows,msb): "The meeting is moved to Thursday at 18:30, same place as las..."
```


<br>
## Detection

The **transparency-check** command takes an image or a directory, and
**auto** runs it too. With the two cover images:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_cover.png
94500 transparent pixels, all with the color (0, 0, 0)
Alpha channel: no LSB noise found

$ ./aletheia.py transparency-check sample_images/transparency/22203_cover.png
94500 transparent pixels with several colors (some editors keep the image there), without noise or random data
Alpha channel: no LSB noise found
```

It looks for four things:

**Random bytes in the color of the transparent pixels.** An encrypted
message looks like noise. For each transparent pixel, the median of the 5
transparent pixels around it in its row is computed, and how far the pixel
is from it. In a clean image the color of the transparent pixels is
constant or smooth, and jumps of 16 levels or more are rare; with random
bytes, almost every pixel has them:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/22203_transparent-random.png
Hidden data found: random bytes in the color of the transparent pixels (first 282 transparent pixels (rows from the top), statistic 0.986)
Alpha channel: no LSB noise found
```

**Noise in the LSBs of the color of the transparent pixels.** If only the
LSBs change, the jumps are of ±1. In a flat area, a pixel off the median of
its neighbours both along its row and along its column is an isolated
change, which neither an edge nor a line makes:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_transparent-lsbr.png
Hidden data found: LSB noise in the color of the transparent pixels (first 650 transparent pixels (rows from the top), statistic 0.483)
Alpha channel: no LSB noise found
```

**Noise in the LSBs of the alpha channel.** The same measure, on the flat
areas of the alpha channel: LSB replacement or matching turns the 255 of
the opaque areas into 254/255, and the 0 of the transparent ones into 0/1:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/22203_alpha-lsbr.png
75635 transparent pixels with several colors (some editors keep the image there), without noise or random data
Hidden data found: LSB noise in the flat areas of the alpha channel (first 464 pixels (rows from the bottom), statistic 0.166)
```

**A text or a file.** As **lsb-check** does, it looks for a file
signature or a text at the start of the bytes or of the LSBs of the
transparent pixels:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_transparent-text.png
94500 transparent pixels with several colors (some editors keep the image there), without noise or random data
Alpha channel: no LSB noise found
Hidden data found in the transparent pixels: text of 113 characters (bytes of R,G,B of the transparent pixels, rows from the top; layout bytes,RGB,rows): "The meeting is moved to Thursday at 18:30, same place as las..."
```

Tools write the message from the first pixel, so the fractions are
computed for every prefix in three scan orders (rows from the top, rows
from the bottom as in BMP files, and columns), and the highest one is
kept. This way a short message is not diluted by the rest of the image:
the output says in which order and how many pixels it takes. The
thresholds are 20% of large jumps for random bytes, 5% of noisy pixels in
the color of the transparent pixels and 3% in the alpha channel, with at
least 64 noisy pixels.


<br>
## Extraction

The **transparency-extract** command saves the message found or, if there
is no recognizable one (because it is encrypted, for example), the bytes of
the color of the transparent pixels, to analyze them separately:

```bash
$ ./aletheia.py transparency-extract sample_images/transparency/07900_transparent-text.png message.txt
Saved to message.txt: text of 113 characters (bytes of R,G,B of the transparent pixels, rows from the top; layout bytes,RGB,rows): "The meeting is moved to Thursday at 18:30, same place as las..."

$ ./aletheia.py transparency-extract sample_images/transparency/22203_transparent-random.png data.bin
Saved to data.bin: no message found; the bytes of R,G,B of the transparent pixels, rows from the top (283500 bytes)
```

An optional last parameter chooses another layout: `bytes`, `b1` or `b2`
(bit 0, or bits 1-0), `RGB` or `BGR`, the scan order and, for the LSBs, the
order of the bits in the byte; for example, `b1,RGB,rows,msb`.


<br>
## Results

It was measured with two public emoji sets with transparency, OpenMoji
17.0.0 (in color and in black) and Noto Emoji v2.051, 10007 images in all,
and with the same images with several messages. The thresholds were chosen
beforehand with other images (icons, logos and screenshots) and were not
changed for these sets.

| Images | OpenMoji | Noto Emoji |
|--------|----------|------------|
| Without a message (false positives) | 0% | 0% |
| Random bytes in the transparent pixels (all of them, or 256 bytes) | 100% | 100% |
| Text in the bytes of the transparent pixels | 100% | 100% |
| LSB replacement or matching in the transparent pixels (all of them, or 256 bytes) | 100% | 100% |
| LSB replacement or matching in the alpha channel (payload 0.10 and 0.40, or 256 bytes from the first pixel) | 100% | 100% |
| LSB replacement 0.40 in R, G and B, ignoring the alpha channel | 100% | 100% |

In OpenMoji the color of the transparent pixels, (71, 112, 76), are the
bytes of the characters `GpL`, so a text written there would go on with
`GpLGpLGpL...`. That is why a text ends where 8 pixels in a row have the
most common color of the transparent pixels.

The details are in the
[measurements of Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#transparent-pixels-and-alpha-channel).


<br>
## Limitations

- **Few transparent pixels**: with fewer than 256, their color is not
  analyzed.
- **Alpha channel with gradients**: noise is only looked for in the flat
  areas. A message in a gradient (the shadow of a screenshot, soft edges)
  is not detected.
- **Real noise in the alpha channel**: an alpha channel with dithering or a
  noise texture gives false positives or cannot be analyzed.
- **Noisy content under the transparency**: if the editor keeps a noisy
  photograph under the transparency, a message in its LSBs can be confused
  with that noise (not measured separately).
- **Messages in random positions** of the color of the transparent pixels,
  without a signature or a text, are detected by the noise, but not
  extracted in order.
