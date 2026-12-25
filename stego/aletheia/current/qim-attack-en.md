---
layout: page
title: Detection of robust steganography (QIM)
subtitle: "QIM, dither modulation, DC-QIM and STDM"
noindex: false
meta-title: "Detection of robust steganography (QIM) with Aletheia"
meta-description: "Blog post about the detection of robust steganography based on quantization index modulation (QIM) and its variants in uncompressed and JPEG images, using the Aletheia steganalysis tool"
meta-keywords: "steganography, steganalysis, images, QIM, watermarking"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch).

> In this article we are going to see how to detect **robust
> steganography** based on quantization index modulation (QIM), the
> watermarking technique that lets a message survive a recompression or
> other small changes of the image. To do so, we will use the
> steganalysis tool [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [How QIM works](#how-qim-works)
2. [Dithered variants: DM, DC-QIM and STDM](#dithered-variants-dm-dc-qim-and-stdm)
3. [Simulators](#simulators)
4. [Detection in uncompressed images](#detection-in-uncompressed-images)
5. [Images that come from a JPEG](#images-that-come-from-a-jpeg)
6. [Detection in JPEG files](#detection-in-jpeg-files)
7. [Results](#results)
8. [Limitations](#limitations)
9. [References](#references)


<br>
## How QIM works

Most steganography methods (LSB, HILL, J-UNIWARD...) make changes of ±1,
so small that a recompression or a light filtering erases them. When the
message has to survive those changes, as in watermarking, **robust
steganography** is used. The best known technique is the quantization
index modulation (QIM) of Chen and Wornell [[1](#references)].

QIM uses two interleaved lattices with a step Δ. To hide a bit in a
transform coefficient (the 8x8 DCT or the wavelet), the coefficient is
rounded to the nearest point of the lattice of that bit:

- bit 0: multiples of Δ (…, −Δ, 0, Δ, 2Δ, …)
- bit 1: multiples of Δ shifted by Δ/2 (…, −Δ/2, Δ/2, 3Δ/2, …)

To read the bit it is enough to see which lattice the coefficient is
closer to, so the message survives any change smaller than Δ/4. The
larger Δ is, the more robust the message, and also the more visible.

The price of that robustness is that the coefficients used all end up on
the lattice of step Δ/2. And that is what steganalysis looks for.


<br>
## Dithered variants: DM, DC-QIM and STDM

In **dither modulation** (DM) [[1](#references)], before rounding, the
lattice of each coefficient is shifted by a secret amount d (the
*dither*), generated from the key. For example, with Δ = 4 and d between
0 and 3:

- a coefficient with d = 1 goes to 1, 5, 9… (bit 0) or to 3, 7, 11… (bit 1),
- another with d = 2 goes to 2, 6, 10… or to 0, 4, 8…,
- another with d = 3 goes to 3, 7, 11… or to 1, 5, 9…

Whoever has the key knows each d and reads the message without problems.
But, without the key, each coefficient is on a different lattice and,
seen together, the values spread over all the integers: there is no
lattice in sight.

Two more variants also use dither:

- **DC-QIM** (distortion-compensated QIM, or *scalar Costa scheme*
  [[2](#references)]): it only moves the coefficient a fraction α of the
  way to the lattice. It distorts less and the lattice is even more
  blurred.
- **STDM** (spread-transform dither modulation [[1](#references)]): it
  does not quantize each coefficient, but the projection of a vector of
  coefficients (a block) on a secret direction, and spreads the change
  over all of them.


<br>
## Simulators

Aletheia includes simulators of all these schemes, to prepare test images
and train models:

| Simulator | Domain | Scheme | Default Δ |
|-----------|--------|--------|-----------|
| `qim-dct-sim` | 8x8 DCT of the luminance, 15 coefficients with 3 ≤ u+v ≤ 5 | Plain QIM | 16 |
| `qim-dct-dither-sim` | The same | Dither modulation | 16 |
| `dc-qim-dct-sim` | The same | DC-QIM (α = 0.7) | 16 |
| `stdm-dct-sim` | The same | STDM, one bit per block | 40 |
| `qim-dwt-sim` | Haar wavelet of the luminance, level 2, HL and LH | Plain QIM | 16 |
| `qim-jpeg-sim`, `qim-jpeg-dither-sim`, `dc-qim-jpeg-sim`, `stdm-jpeg-sim` | Quantized luminance coefficients of a JPEG, the same 15 frequencies | The same four schemes | 4 quantization steps (8 for DC-QIM and STDM) |

The payload is the fraction of the coefficients of the band that carry a
bit (STDM: the fraction of the blocks). In color images the change of the
luminance is added to R, G and B, so the chroma does not change. With the
default Δ, the message of the spatial simulators survives a JPEG
compression of quality 90 (STDM, quality 75), and that of the JPEG
simulators survives recompressions of the same or a higher quality.

They are used like the other simulators of Aletheia, with an optional
parameter for Δ:

```bash
./aletheia.py qim-dct-sim sample_images/qim/spatial/07900_cover.png 0.40 qim-stego
./aletheia.py qim-dct-dither-sim sample_images/qim/spatial/07900_cover.png 0.40 dm-stego
./aletheia.py qim-dct-sim sample_images/qim/spatial/07900_cover.png 0.40 qim-stego-d24 24
```

`sample_images/qim/spatial` and `sample_images/qim/jpeg` have ready-made
examples of each simulator, next to their cover image.


<br>
## Detection in uncompressed images

The command to detect QIM is **qim-check**, which accepts an image or a
directory. **auto** runs it too ("Robust steganography (QIM)" line):

```bash
./aletheia.py qim-check sample_images/qim/spatial/07900_cover.png
No hidden data found (score 2.5)

./aletheia.py qim-check sample_images/qim/spatial/07900_qim-dct.png
Hidden data found: lattice of QIM without dither, delta about 16, in the 8x8 DCT: 15 positions (DCT (0,3), DCT (0,4), DCT (0,5), DCT (1,2), ...; score 26.7)
```

The attack needs no training. For each of the 64 positions of the 8x8 DCT
and each period T, it measures how much the values of the coefficients
concentrate around the multiples of T. To do so it computes the modulus R
of the mean of exp(2πi·x/T): on a lattice R is close to 1, and in a
normal image it is close to 0. But some images have structures of their
own that also give high values of R, so a reference is needed. Since the
lattice of QIM only exists in the grid of blocks where the message was
embedded, Aletheia measures the same in a grid shifted by half a block,
and uses the difference between the two. The score is the largest of those
differences times the square root of the number of coefficients, and above
6 the verdict is that there is hidden data. Periods T from 3 to 32 are
searched (Δ from 6 to 64).

The same is done in the Haar wavelet (levels 2 and 3), in each subband and
in HL and LH together:

```bash
./aletheia.py qim-check sample_images/qim/spatial/49744_qim-dwt.png
Hidden data found: lattice of QIM without dither, delta about 16, in the Haar wavelet (level 2): 3 positions (Haar level 2 HL, Haar level 2 LH, Haar level 2 HL+LH; score 42.1)
```

Besides the verdict, Aletheia estimates Δ and tells the positions of the
lattice, which are usually those used by the steganography tool.

The dithered variants leave no lattice, but they do leave a trace: their
noise, of up to ±Δ/2 per coefficient, falls on the aligned grid, while in
the shifted one it appears mixed between neighbouring blocks. That also
raises the score, although less. To tell the two cases apart, Aletheia
repeats the measure only with the coefficients far from 0 (|x| ≥ 0.75T):
plain QIM moves them to ±T, ±2T…, and the dithered variants do not. When
the lattice does not appear far from 0, the message speaks of "changes
aligned with the grid":

```bash
./aletheia.py qim-check sample_images/qim/spatial/36088_qim-dct-dither.png
Hidden data found: changes aligned with the grid of the 8x8 DCT (score 25.4), as dither modulation, DC-QIM or STDM leave

./aletheia.py qim-check sample_images/qim/spatial/36088_stdm-dct.png
Hidden data found: changes aligned with the grid of the 8x8 DCT (score 13.1), as dither modulation, DC-QIM or STDM leave
```

With a directory, each image is analyzed:

```bash
./aletheia.py qim-check sample_images/qim/spatial/
```


<br>
## Images that come from a JPEG

An image decompressed from a JPEG also has a lattice in the 8x8 DCT: the
one of its own quantization. Without taking it into account, all these
images would give false positives. Aletheia recognizes them by two
lattices that QIM does not make: the one of the DC coefficient and, in
color, the ones of the chroma (Cb and Cr, in the 8x8 grid or, with 4:2:0
subsampling, in the 16x16 one). The DC alone is not enough: above quality
95 its step is 1, and the rounding to pixels erases it.

For these images `qim-check` gives no verdict of its own, and passes the
image to the
[JPEG compatibility attack](/stego/aletheia/current/lsbr-attack-en/#the-jpeg-compatibility-attack),
which detects any change of the pixels made after the decompression. For
example, with an image decompressed from a JPEG of quality 90, before and
after hiding a message with `qim-dct-sim`:

```bash
./aletheia.py qim-check 00084_dec.png
No verdict: the image comes from a JPEG, whose 8x8 grid hides the one of QIM. JPEG compatibility: No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible

./aletheia.py qim-check stego/00084_dec.png
No verdict: the image comes from a JPEG, whose 8x8 grid hides the one of QIM. JPEG compatibility: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 3986 of 4013 blocks were modified after the decompression
```

When the changes of QIM are so large that the compatibility attack finds
no JPEG at all in the luminance, and there is also a lattice in the DCT,
the verdict is that there is hidden data: the image has traces of a JPEG
that its luminance no longer fits.


<br>
## Detection in JPEG files

In a JPEG file, Aletheia reads the quantized coefficients directly. QIM
moves them to multiples of T = Δ/2, which leaves a **comb** in their
histogram: the multiples of T fill up and their neighbours empty. The
score is the z of the counts at the multiples of T against the mean of
their neighbours, at the best frequency and with T from 2 to 8
quantization steps. Above 6, there is hidden data:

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

As the example shows, the dithered variants are **not detected** in JPEG.
The dither spreads the values over all the integers, so the histogram has
no comb. And, unlike in uncompressed images, the file has no shifted grid
to compare with. Detecting them would need a trained model or a
calibration that estimates the original histogram.


<br>
## Results

The full measurements, with all the image sets, payloads and values of Δ,
are in
[README-ATTACKS](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#robust-steganography-qim).
A summary with the default Δ (% of images detected, payload 0.10 / 0.40;
the *Covers* column is the % of covers not reported as stego):

| Set | Covers | QIM | DM | DC-QIM | STDM | QIM wavelet |
|-----|--------|-----|----|--------|------|-------------|
| BOSSbase | 100.0% | 98.7 / 99.8 | 72.3 / 91.8 | 51.8 / 85.3 | 22.5 / 79.7 | 99.8 / 100 |
| BOWS2 | 98.8% | 97.2 / 100 | 65.5 / 87.4 | 39.0 / 80.7 | 6.9 / 74.3 | 99.8 / 100 |
| ALASKA2 TIFF [[3](#references)] | 99.1% | 89.7 / 99.9 | 42.8 / 68.7 | 29.2 / 56.1 | 13.3 / 49.9 | 98.9 / 100 |
| DIV2K | 99.4% | 95.1 / 99.8 | 44.7 / 78.7 | 28.4 / 63.5 | 10.4 / 55.4 | 96.7 / 100 |
| CLIC (mobile) | 99.6% | 94.9 / 99.6 | 49.2 / 85.9 | 27.6 / 73.0 | 7.7 / 64.1 | 90.1 / 99.0 |
| CLIC (professional) | 99.3% | 94.0 / 98.9 | 49.0 / 74.9 | 33.5 / 62.8 | 12.0 / 55.4 | 92.4 / 99.3 |

Plain QIM is almost always detected, both in the DCT and in the wavelet.
The dithered variants are detected worse the less noise they add (DM,
then DC-QIM and last STDM), and worse in highly textured images, where
that noise is less noticeable.

In JPEG files (1000 images of ALASKA2 of various qualities), QIM is
detected in 58% of the images with payload 0.10 and in 100% with 0.40,
with a single false positive. The dithered variants, in none.

Robust steganography is used so that the message survives a JPEG
compression. With the stegos of the uncompressed sets saved as JPEG
(Pillow, 4:2:0), plain QIM in the DCT is still detected with quality 95
(94-100% with payload 0.10, 100% with 0.40) and with quality 90 (15-23%
and 99.6-100%), but not with quality 75, where the quantization steps of
these frequencies are about as large as the spacing of the lattice. The
dithered variants are not detected after the compression, and QIM in the
wavelet only in 4-27% of the images. The false positives are at most
1.9%.

With quality 95 and 90 the message of all the variants survives the
compression (98-100% of the images; it survives when less than 10% of its
bits are read wrong), so the stegos that are not detected are real misses.
With quality 75 and the default Δ, on the other hand, the message of QIM,
DM, DC-QIM and QIM in the wavelet does not survive (0-3% of the images):
there is nothing left to detect, and the steganographer would need a larger
Δ. Only STDM (Δ 40) survives (98-100%), and it is not detected.

If the stego image is cropped after the embedding, its 8x8 grid no longer
starts at pixel (0, 0). Aletheia searches the 64 possible origins of the
grid, so plain QIM is still detected (99-100% with payload 0.40, outside
ALASKA2 JPEG), and the dithered variants lose 5-15 points. In the wavelet
it does the same with its grid of 4 or 8 pixels, and QIM in the wavelet is
also still detected (98-100%).


<br>
## Limitations

- **Dither in JPEG**: the dithered variants (DM, DC-QIM and STDM) on the
  coefficients of a JPEG are not detected.
- **Recompression**: after a JPEG compression of quality 95 or 90 only
  plain QIM in the DCT is detected (and QIM in the wavelet, partly),
  although the message of all the variants survives. After one of quality
  75 STDM survives and is not detected.
- **Cropping**: with the dithered variants the grid found after a crop is
  often not the one of the embedding, and they are detected less.
- **Small steps**: Δ below 6 is not searched in uncompressed images, nor
  is level 1 of the wavelet, because resized or demosaicked images have
  structures of 2 and 4 pixels that would give false positives. In images
  that come from a JPEG, QIM in the wavelet with Δ below 10 is not
  detected either, because the quantization of the JPEG itself leaves
  there a lattice with Δ between 6 and 9.
- **High-quality grayscale JPEG**: a grayscale image decompressed from a
  JPEG of quality above 95 is not recognized as a JPEG.
- **Synthetic images**: graphics, icons, drawings and screenshots get no
  verdict. The same edge between the same two colors falls at the same
  position of many blocks, so their coefficients take a few values
  repeated hundreds of times, and the comparison with the shifted grid,
  which works with photographs, gave false positives in about half of
  them. Icons are also drawn on a grid of 4 or 8 pixels. For these images
  there is the article [LSB matching in synthetic images](/stego/aletheia/current/synthetic-attack-en/).


<br>
## References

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
