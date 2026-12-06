---
layout: page
title: Identifying the steganographic scheme
subtitle: "" 
noindex: false
meta-title: "Identifying the steganographic scheme"
meta-description: "Blog post about the identification of the steganography scheme using the Aletheia steganalysis tool"
meta-keywords: "steganography, steganalysis, images"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch). The documentation for Aletheia v0.3 is available [here](/stego/aletheia/v03/identify-en/).

> In this article we are going to talk about how to identify the steganography 
> scheme that has been used to hide information. To do this, we will use the 
> [Aletheia](https://github.com/daniellerch/aletheia) steganalysis tool.

<div class='menu'></div>

1. [Options to consider](#options-to-consider)
2. [JPEG images](#jpeg-images)
3. [Uncompressed images](#uncompressed-images)


<br>
## Options to consider

Many times we can have suspicions that a specific steganography scheme has 
been used, which makes the analysis much easier. But many others we will 
have to identify what scheme has been used, if any has been used.

To do this, we will use the [Aletheia](https://github.com/daniellerch/aletheia)
stegoanalysis tool, so we will rely on the detection methods that this tool 
implements. That is, we will not attempt to identify steganography schemes 
for which we do not have detection methods.

Before anything else, it is worth ruling out the simplest methods, which 
are also very common: files appended after the end of the image, data in 
comments or metadata, and messages in the least significant bits of images 
with flat areas. Aletheia checks them with the **eof-check**, 
**metadata-check**, **lsb-check** and **bit-planes** commands, which need 
only one image, are fast and give conclusive results (the 
**auto** command runs all of them except **bit-planes**). For example:

```bash
$ ./aletheia.py eof-check suspicious_images/
1.jpg: No data after the end of the image
2.jpg: Hidden data found after the end of the image: 187 bytes at offset 52964, ZIP archive (or a ZIP-based document)

$ ./aletheia.py metadata-check suspicious_images/
1.jpg: No suspicious metadata
2.jpg: No suspicious metadata
```

These commands are explained in the 
[introduction to Aletheia](/stego/aletheia/current/intro-en/#quick-checks-appended-data-metadata-and-bit-planes).
Other tricks, such as drawing letters using hard-to-see colors or data in a 
fully transparent alpha channel, are covered in the article about 
[stego-puzzles](/stego/aletheia/current/stego-puzzles-en/).

It should be noted that what we are going to do is an **initial exploration**, 
and that therefore, it only helps us to get a first idea about which 
steganography methods are most likely to be used. Normally, it will be 
necessary to continue with a more in-depth analysis, such as that shown 
in other articles:

- [Practical attack on Steghide](/stego/aletheia/current/steghide-attack-en/).
- [Practical attack on F5](/stego/aletheia/current/f5-attack-en/).
- [Practical attack on LSB replacement: OpenStego and OpenPuff](/stego/aletheia/current/lsbr-attack-en/).


Since steganography techniques tend to be very different depending on whether 
we are dealing with a JPEG image or an uncompressed image (PNG, TIF, BMP, etc.), 
we are going to perform the analysis separately.

<br>
## JPEG images

The best detection methods Aletheia has for JPEG images are based on deep 
learning models, which are the ones used by the **auto** command. Therefore, 
for JPEG images, our best option is to use this command.

Let's look at an example where the most likely scheme appears to be Steghide.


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

Let's now look at another example where the most likely scheme appears to be nsF5:


```bash
$ ./aletheia.py auto actors/A3

                      F5^    Steghide      nsF5          J-UNIWARD *
-----------------------------------------------------------------------
10.jpg                 0.0     0.0  (1.0)    0.2  (1.0)    0.3  (0.7)
4.jpg                  0.0     0.0  (1.0)   [0.5] (0.9)    0.1  (0.8)
2.jpg                 [0.1]    0.0  (1.0)   [0.9] (0.8)   [0.9] (0.5)
8.jpg                  0.1     0.0  (1.0)   [0.9] (1.0)   [0.5] (0.7)
6.jpg                  0.0     0.0  (1.0)   [0.9] (1.0)   [0.9] (1.0)
5.jpg                  0.0     0.0  (1.0)   [0.9] (1.0)    0.2  (0.8)
3.jpg                  0.1     0.0  (1.0)   [0.9] (1.0)    0.2  (0.6)
7.jpg                  0.0     0.0  (1.0)   [0.6] (0.9)   [0.6] (0.9)
9.jpg                  0.0    [0.6] (0.6)   [0.9] (1.0)   [0.6] (0.8)
1.jpg                  0.0     0.0  (1.0)   [0.9] (1.0)   [0.9] (1.0)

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

And finally, let's see what happens with images of an actor using 
OutGuess, a method that the **auto** command does not analyze: the 
OutGuess models of Aletheia detect the recompression with quality 75 that 
OutGuess always performs, not the message, so they also report any 
recompressed image without a message.

```bash
$ ./aletheia.py auto actors/A5

                      F5^    Steghide      nsF5          J-UNIWARD *
-----------------------------------------------------------------------
10.jpg                 0.0    [0.9] (0.7)   [0.9] (1.0)   [0.9] (0.8)
4.jpg                  0.0    [0.8] (0.5)   [0.6] (0.8)   [0.7] (0.5)
2.jpg                  0.0    [0.9] (0.5)   [0.9] (0.5)    0.5  (0.8)
8.jpg                 [0.2]   [0.9] (0.8)   [0.9] (0.7)   [0.9] (0.5)
6.jpg                  0.1    [0.9] (0.5)   [0.7] (0.9)   [0.9] (1.0)
5.jpg                  0.1    [0.9] (0.8)   [0.8] (0.5)   [0.7] (0.7)
3.jpg                  0.0    [0.9] (0.8)   [0.9] (0.5)   [0.7] (0.9)
7.jpg                 [0.2]   [0.7] (0.6)   [0.6] (0.7)   [0.9] (0.5)
9.jpg                  0.0    [0.9] (0.7)   [0.6] (0.7)   [0.9] (0.5)
1.jpg                  0.0    [0.9] (1.0)   [0.9] (1.0)   [0.9] (0.5)

Data after the end of the image: none
Robust steganography (QIM):
  7.jpg: Hidden data found: lattice of QIM without dither, delta 6 quantization steps, in 1 frequency (DCT (1,0); z 11.1)
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  Instead of the probability: in LSBR the estimated payload (WS; '-' if
    the image does not fit the attack), and in F5 the calibration beta
    (modified nonzero AC coefficients, from 0.10).
```

All the models give positives, but none stands out. When this happens 
with images that may have been processed by a tool not covered by **auto**, 
such as OutGuess, the brute force attacks (**brute-force-outguess**) can 
confirm it. The **double-compression** command does not help in this case: 
OutGuess compresses again with quality 75 images that had a higher quality, 
and a recompression with a lower quality leaves no detectable trace.


<br>
## Uncompressed images

In uncompressed images, there is a possibility that the LSB replacement technique 
was used. For this technique there is a family of very reliable attacks, known as 
structural attacks. Therefore, it is a good idea to start with a couple of 
structural attacks.

Let's look at an example where we find hidden information:


```bash
$ ./aletheia.py spa sample_images/auto/spatial/00084_lsbr.png
Estimated payload: R 0.321, G 0.441, B 0.443
Hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)

$ ./aletheia.py ws sample_images/auto/spatial/00084_lsbr.png
Estimated payload: R 0.362, G 0.345, B 0.362
Hidden data found
```

Although we might not have found anything:

```bash
$ ./aletheia.py spa sample_images/auto/spatial/00084_cover.png
Estimated payload: R -0.091, G 0.029, B -0.034
No hidden data found
Note: in color images SPA and RS give many false positives; WS is more reliable (see README-ATTACKS.md)

$ ./aletheia.py ws sample_images/auto/spatial/00084_cover.png
Estimated payload: R -0.018, G 0.017, B -0.047
No hidden data found
```

If we can't find hidden data, it's time to try deep learning models, using the 
**auto** command. However, for a reliable steganalysis using deep learning  
we need more images, due to the CSM problem, which we describe in more detail 
in other articles:

- [Practical attack on Steghide](/stego/aletheia/current/steghide-attack-en/).
- [Practical attack on F5](/stego/aletheia/current/f5-attack-en/).
- [Practical attack on LSB replacement: OpenStego and OpenPuff](/stego/aletheia/current/lsbr-attack-en/).

Let's see an example in which we detect different steganography schemes:

```bash
$ ./aletheia.py auto sample_images/auto/spatial

                      LSBR^   LSBM          HILL          UNIWARD *
--------------------------------------------------------------------
00759_uniw.png         0      0.0  (1.0)   [0.7] (0.8)   [0.9] (0.9)
00084_lsbr.png       [0.36]  [0.9] (1.0)   [0.9] (0.5)   [0.9] (1.0)
00084_cover.png        0      0.0  (1.0)    0.1  (0.9)    0.1  (0.7)
00420_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (1.0)
00420_lsbr.png       [0.39]  [0.9] (0.9)   [0.9] (0.7)   [0.9] (0.6)
00124_lsbr.png       [0.39]  [0.9] (1.0)   [0.9] (0.5)   [0.9] (0.9)
00124_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (1.0)
00084_lsbm.png         0     [0.9] (1.0)   [0.9] (0.5)   [0.9] (1.0)
00759_cover.png        0      0.0  (1.0)    0.1  (1.0)    0.2  (0.9)
00124_lsbm.png         0     [0.9] (1.0)   [0.9] (0.5)   [0.9] (0.9)
00604_uniw.png         0      0.0  (1.0)   [0.9] (0.7)   [0.9] (0.7)
00604_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (0.7)
00604_lsbr.png       [0.38]  [0.9] (1.0)   [0.9] (0.5)   [0.9] (0.5)
00312_hill.png         0      0.4  (0.9)   [0.9] (1.0)   [0.9] (0.5)
00312_cover.png        0      0.0  (1.0)    0.0  (1.0)    0.0  (1.0)
00312_lsbr.png       [0.48]  [0.9] (1.0)   [0.9] (0.5)   [0.9] (1.0)
00420_hill.png         0      0.2  (0.9)   [0.9] (1.0)   [0.9] (0.6)
00759_lsbr.png       [0.38]  [0.9] (1.0)   [0.9] (0.9)   [0.9] (0.7)

Data after the end of the image: none
Message in the LSBs: none
Sequential message in the LSBs (WS by prefixes): none
JPEG compatibility (images that come from a JPEG):
  00759_uniw.png: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 2048 of 2775 blocks were modified after the decompression
  00084_lsbr.png: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 4015 of 4016 blocks were modified after the decompression
  00084_cover.png: No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible
  00420_cover.png: No verdict: it comes from a JPEG (libjpeg quality 95), but the quality is too high for the attack
  00420_lsbr.png: No verdict: it comes from a JPEG (libjpeg quality 95), but the quality is too high for the attack
  00124_lsbr.png: Hidden data found: the image comes from a JPEG (libjpeg quality 75), and 4096 of 4096 blocks were modified after the decompression
  00124_cover.png: No hidden data found: the image comes from a JPEG (libjpeg quality 75), and all its blocks are compatible
  00084_lsbm.png: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 4014 of 4014 blocks were modified after the decompression
  00759_cover.png: No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible
  00124_lsbm.png: Hidden data found: the image comes from a JPEG (libjpeg quality 75), and 4095 of 4096 blocks were modified after the decompression
  00604_uniw.png: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 2895 of 4001 blocks were modified after the decompression
  00604_cover.png: No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible
  00604_lsbr.png: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 4004 of 4004 blocks were modified after the decompression
  00312_hill.png: Hidden data found: the image comes from a JPEG (libjpeg quality 75), and 2574 of 4081 blocks were modified after the decompression
  00312_cover.png: No hidden data found: the image comes from a JPEG (libjpeg quality 75), and all its blocks are compatible
  00312_lsbr.png: Hidden data found: the image comes from a JPEG (libjpeg quality 75), and 4078 of 4080 blocks were modified after the decompression
  00420_hill.png: No verdict: it comes from a JPEG (libjpeg quality 95), but the quality is too high for the attack
  00759_lsbr.png: Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 2834 of 2834 blocks were modified after the decompression
Robust steganography (QIM): none
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  Instead of the probability: in LSBR the estimated payload (WS; '-' if
    the image does not fit the attack), and in F5 the calibration beta
    (modified nonzero AC coefficients, from 0.10).
    To inspect the bit planes of an uncompressed image:
    ./aletheia.py bit-planes <image> <output-dir>

```











