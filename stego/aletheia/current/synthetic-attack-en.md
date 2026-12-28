---
layout: page
title: LSB matching in synthetic images
subtitle: "Graphics, icons, drawings and screenshots"
noindex: false
meta-title: "LSB matching in synthetic images with Aletheia"
meta-description: "Article on how to detect LSB matching and other ±1 embedding in graphics, icons, drawings and screenshots without training, using the Aletheia tool"
meta-keywords: "steganography, steganalysis, images, LSB matching, graphics, icons, screenshots"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch).

> In this article we will see how to detect **LSB matching** in
> **synthetic images**: graphics, icons, drawings, diagrams and
> screenshots. In photographs, LSB matching hides in the noise of the
> camera and needs a trained model; in synthetic images it can be detected
> without any training. We will use the steganalysis tool
> [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Why synthetic images are different](#why-synthetic-images-are-different)
2. [Is the image synthetic?](#is-the-image-synthetic)
3. [Finding the ±1 changes](#finding-the-1-changes)
4. [Detection](#detection)
5. [Other attacks on synthetic images](#other-attacks-on-synthetic-images)
6. [Results](#results)
7. [Limitations](#limitations)


<br>
## Why synthetic images are different

LSB matching (also called ±1 embedding) hides each bit in the least
significant bit of a pixel value: when the bit does not match, it adds or
subtracts 1 at random. Unlike LSB replacement, it leaves no structural
trace, so the structural attacks (SPA, RS, WS) do not detect it. In a
photograph the change is smaller than the noise of the camera, and the
only way to detect it is a model trained with images from a similar
source.

Synthetic images are different. A diagram, an icon or a screenshot has
large areas of **exactly one color**: every pixel of a white background is
255, 255, 255. A ±1 change there leaves isolated pixels at 254
that no rendering makes. The same happens with adaptive embedding (HILL,
S-UNIWARD) when the payload is high: it puts the changes at the edges, but
its costs spread to the flat areas next to them.


<br>
## Is the image synthetic?

The first step decides whether the image is synthetic. The decision must be
the same for a cover and for its stego, even when all the pixels carry a
message, so it only uses measures that a ±1 change barely moves:

- **Strong steps**: at least 50 differences of 40 or more between two
  neighbors. Without them there is no content to analyze.
- **Flat colors**: 90% of the pixels are within ±1 of 16 colors (4 gray
  levels in grayscale images), and two of the main colors are at least 40
  levels apart. A very dark photograph, or one of the sky, also has its
  colors close to a few values, but all of them together.
- **Or sharp steps**: 10% of the strong steps have flat pixels at both
  sides.
- **Or many flat colors**: 60% of the pixels in flat areas (5x5 windows
  with a range of 4 or less), two main colors at least 40 levels apart and
  3% of the strong steps sharp. Drawings with more colors than the 16 above
  and antialiased edges (the step spread over 2 or 3 pixels), as most Noto
  Emoji.
- **Or a single color**: 99% of the opaque pixels within ±1 of one color,
  and at least 50 strong steps in the alpha channel. A drawing of one color
  with its shape only in the transparency (a silhouette, a black emoji) has
  no steps in the color; no photograph has all its pixels of one color.

Only the fully opaque pixels are used. Photographs get no verdict.


<br>
## Finding the ±1 changes

The second step looks at the flat areas (5x5 windows with a range of 4 or
less) of each channel, with three measures:

- **Isolated pixels**: pixels at ±1 from a 3x3 ring of exactly one value.
  This is the strongest measure with short messages.
- **Local extrema**: a +1 next to a -1, which rounding and dithering do not
  make. This is the strongest measure with long messages, when the flat
  areas are no longer flat.
- **Saturated areas**: in an area at 255, LSB matching can only go down to
  254 (and at 0, only up to 1). It leaves scattered pixels at 254 there.

Each channel is measured apart, so a message in a single channel (only the
blue one, for example) is found too.


<br>
## Detection

The **synthetic-check** command analyzes an image or a directory:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/screenshot_cover.png
No hidden data found: synthetic image (0.00% isolated pixels at ±1 in flat areas, channel R; threshold 1.2%)

$ ./aletheia.py synthetic-check sample_images/synthetic/screenshot_lsbm-blue.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (3.33% isolated pixels at ±1 in flat areas, channel B; threshold 1.2%)
```

The second image has LSB matching 0.10 only in the blue channel. In a
diagram with LSB matching 0.05, most of the changes in the white
background can only go to 254:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/diagram_lsbm.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (5.27% scattered pixels at 254 (or 1) in areas at 255 (or 0), channel B; threshold 3.0%)
```

S-UNIWARD with payload 0.40 is detected too:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/chart_uniw.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (3.07% isolated pixels at ±1 in flat areas, channel R; threshold 1.2%)
```

A photograph gets no verdict:

```bash
$ ./aletheia.py synthetic-check sample_images/qim/spatial/07900_cover.png
No verdict: not a synthetic image (no flat colors with sharp edges)
```

Palette images (GIF, PNG with a palette) are converted to RGB: the colors
are analyzed, not the indices. JPEG files are not analyzed: a JPEG does not
keep ±1 changes in the pixels. The **auto** command also runs it, and on a
synthetic image it does not use the models of LSB matching, HILL and
S-UNIWARD (they are trained with photographs): it shows '-' in their columns.


<br>
## Other attacks on synthetic images

The attacks of Aletheia built for photographs that do not use a model,
**qim-check** and **jpeg-compatibility**, give no verdict on synthetic
images:

```bash
$ ./aletheia.py qim-check sample_images/synthetic/icon_cover.png
No verdict: synthetic image (flat colors with sharp edges), where the attack gives false positives; use synthetic-check
```

In a synthetic image the same edge between the same two colors falls at the
same position of many 8x8 blocks, so the coefficients of the DCT and of
the wavelet take a few values repeated hundreds of times. Both attacks
assume the continuous values of a photograph. Before this test, on 300
synthetic images without any message (OpenMoji and Noto Emoji),
`qim-check` reported hidden data in 9.7% and `jpeg-compatibility` in
9.0%.


<br>
## Results

It was measured with two public emoji sets, OpenMoji 17.0.0 and Noto Emoji
v2.051, and, to check the false positives, with 6999 photographs
(BOSSbase, BOWS2, ALASKA2, DIV2K and CLIC). The thresholds were chosen
beforehand with other synthetic images (icons, logos, screenshots and
diagrams) and were not changed for these sets, except those of the many
flat colors, chosen with these images and checked with others: of 4951
other photographs (ALASKA2 and FODB) only one was taken as synthetic, and
not by the many flat colors.

| Images | OpenMoji (color) | OpenMoji (black) | Noto Emoji |
|--------|------------------|------------------|------------|
| Taken as synthetic | 99.8% | 100% | 95.2% |
| Without a message (false positives) | 0% | 0% | 0% |
| LSB matching 0.05 | 100% | 100% | 99.5% |
| LSB matching 0.10 to 1.00 | 100% | 100% | 100% |
| LSB matching 0.10, blue channel only | 100% | 100% | 100% |

None of the 6999 photographs was taken as synthetic, with or without a
message. With adaptive embedding (150 images of each set):

| Payload | 0.05 | 0.10 | 0.20 | 0.40 |
|---------|------|------|------|------|
| HILL, OpenMoji | 36.0% | 78.7% | 94.7% | 98.0% |
| HILL, Noto Emoji | 6.0% | 8.7% | 16.0% | 63.8% |
| S-UNIWARD, OpenMoji | 78.7% | 98.7% | 100% | 100% |
| S-UNIWARD, Noto Emoji | 7.3% | 13.3% | 37.3% | 95.3% |

The details are in the
[measurements of Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#lsb-matching-in-synthetic-images).


<br>
## Limitations

- **Images that are not taken as synthetic**: gradients, 3D icons with
  shading, textures, screenshots with photographs or with a lot of
  antialiased text, and images without strong edges get no verdict.
- **Adaptive embedding with short messages**: HILL and S-UNIWARD with
  payloads of 0.05 or 0.10 are detected in few images when the drawing has
  antialiased edges, many colors and shading (Noto Emoji; HILL also with
  0.20): the changes stay in the transitions and few reach the flat areas.
- **Real noise**: images with dithering or rendering noise in white areas
  can give false positives (none in the emoji sets, a few in the images used
  to choose the thresholds).
