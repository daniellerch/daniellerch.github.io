---
layout: page
title: Practical attack on LSB replacement
subtitle: "OpenStego and OpenPuff" 
noindex: false
meta-title: "Practical attack on LSB replacement: OpenStego and OpenPuff"
meta-description: "Blog post about the detection of images embedded using LSB replacement (OpenStego and OpenPufF), using the Aletheia steganalysis tool."
meta-keywords: "steganography, steganalysis, images"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch). The documentation for Aletheia v0.3 is available [here](/stego/aletheia/v03/lsbr-attack-en/).

> In this article we are going to talk about how to detect tools that use the LSB replacement
or LSB replacement technique in uncompressed images. To do this, we are going to use the 
steganalysis tool [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [How LSB replacement works](#how-lsb-replacement-works)
2. [OpenStego](#openstego)
3. [OpenPuff](#openpuff)
4. [Initial exploration](#initial-exploration)
5. [Structural steganalysis](#structural-steganalysis)
6. [The JPEG compatibility attack](#the-jpeg-compatibility-attack)
7. [Brute force attack on OpenStego](#brute-force-attack-on-openstego)
8. [LSB matching: a simple alternative to LSB replacement](#lsb-matching-a-simple-alternative-to-lsb-replacement)



<br>
## How LSB replacement works

In uncompressed images represented as bitmaps, it is common to represent each pixel by 
three bytes: the **R** byte, which indicates the amount of red, the **G** 
byte, which indicates the amount of green and the **B** byte, which 
indicates the amount of blue. Since the modification of these bytes by 
a few units is not perceptible to the human visual system, this can be 
exploited to hide information.

Since each byte is made up of 8 bits, a simple way to hide information 
without altering the value of the pixel too much is to substitute the value 
of the least significant bit (LSB or Least Significant Bit ), by the value 
of the bit of the message that we want to hide.

Suppose that the first three pixels of an RGB image have the following values:

|   R |  G  |   B | 
| 160 | 60  |  53 | 
| 128 | 111 |  43 | 
| 84  | 125 | 125 |

If we represent their values in binary, we get:

|        R |        G |        B |
| 10100000 | 00111100 | 00110101 | 
| 10000000 | 01101111 | 00101011 | 
| 01010100 | 01111101 | 01111101 |

As an example, we are going to hide the letter 'A' in ASCII code. That is, the binary 
value **01000001**. To hide this information in the first three pixels, we only have 
to replace the value of the LSB with the value of the message:

|            R |            G |            B |
| 1010000**0** | 0011110**1** | 0011010**0** |
| 1000000**0** | 0110111**0** | 0010101**0** | 
| 0101010**0** | 0111110**1** | 01111101     |


Unfortunately, this type of insertion is not very secure and there are many attacks 
that exploit it. The first of these attacks are from the late 1990s, although they 
evolved significantly in later years. Currently, these types of attacks, known 
as **structural attacks**, are good enough to consider to LSB replacement a steganographic 
technique to avoid.

Curiously, there are still many tools that implement LSB replacement. For Example 
[OpenStego](https://www.openstego.com/) and
[OpenPuff](https://embeddedsw.net/OpenPuff_Steganography_Home.html), 
which we analyze in this article.


<br>
## OpenStego

[OpenStego](https://www.openstego.com/) is an open source tool developed in Java to hide messages in images (steganography and *watermarking*). Next, we are going to analyze this tool in its version v0.8.0.

To perform the analysis we are going to download an image from the Waterloo repository. Specifically the "Monarch" image. Next, we will convert it to PNG, since OpenStego does not support the TIFF format.


```bash
wget http://links.uwaterloo.ca/Repository/TIF/monarch.tif
convert monarch.tif monarch.png
```

We get this image:

<center><img src="/stego/aletheia/current/resources/monarch.png"/></center>


We are going to hide a 20000 byte message. We generate the message with the following command:


```bash
dd if=/dev/urandom of=secret.txt bs=1 count=20000
20000+0 registros leídos
20000+0 registros escritos
20000 bytes (20 kB, 20 KiB) copied, 0,0451231 s, 443 kB/s
```

Next, we will use OpenStego to hide the message.

<center><img src="/stego/aletheia/current/resources/openstego-1.png"/></center>


Leaving an image *stego* indistinguishable from the original for the human eye.

<center><img src="/stego/aletheia/current/resources/monarch_openstego.png"/></center>



<br>
## OpenPuff

[OpenPuff](https://embeddedsw.net/OpenPuff_Steganography_Home.html) is a free tool for hiding information on different types of media. Next, we are going to analyze this tool in its version v4.0.1, when the images in which the information is hidden are uncompressed.


<center><img src="/stego/aletheia/current/resources/openpuff-1.png"/></center>

To perform the analysis we will download an image from the Waterloo repository. Specifically the image "Peppers". And then we will convert it to PNG, since OpenPuff does not support the TIFF format.

```bash
wget http://links.uwaterloo.ca/Repository/TIF/peppers3.tif
convert peppers3.tif peppers3.png
```

We get this image:

<center><img src="/stego/aletheia/current/resources/peppers3.png"/></center>



We will hide a message of about 5000 bytes, which is the maximum that OpenPuff allows us to save when we use the minimum and safest payload (12.5%). We generate the message with the following command:


```bash
dd if=/dev/urandom of=secret.txt bs=1 count=5000
5000+0 registros leídos
5000+0 registros escritos
5000 bytes (5,0 kB, 4,9 KiB) copied, 0,0106255 s, 471 kB/s

```

Next, we will use OpenPuff to hide the message.


<center><img src="/stego/aletheia/current/resources/openpuff-3.png"/></center>


We get the following stego image:

<center><img src="/stego/aletheia/current/resources/peppers3_openpuff.png"/></center>





<br>
## Initial exploration

To know what attacks we can carry out, it is necessary to know what insertion technique was used. OpenStego uses LSB replacement so we can use all the techniques that Aletheia implements to attack LSB replacement.

We can see that OpenStego does indeed use LSB replacement by comparing an original image with an image with a hidden message. Aletheia offers us the command **print-diffs** that shows us the differences between the pixels. With this command we can see what happens when hiding a message.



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

We see that pixels are usually modified by one unit. For example, the original value of the first modified pixel is 98, which is modified to 99, a +1 operation. The second is a pixel with value 129 which becomes 128, an operation of -1. The important detail to pay attention to is that the operations are not indiscriminately +1 or -1 (which would indicate that it is LSB matching), but that the odd pixels are always modified with -1 and the even with +1. This tells us that LSB replacement is being used, since it is precisely the effect of replacing the least significant bit of each pixel.


If we run the same command with the OpenPuff images, we get similar results:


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
## Structural steganalysis

Since we know LSB replacement is being used, we can use all the attacks Aletheia implements for this type of steganography. Here we will use four: the SPA attack (Sample Pairs Analysis), the RS attack, the AUMP detector and the WS (Weighted Stego) attack. In all cases, as a reference, we will first carry out an attack on the cover image and then an attack on the image with the hidden message (stego).


### The SPA attack (Sample Pairs Analysis)

Cover images:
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


Stego images:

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

### The RS attack

Cover images:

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

Stego images:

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

### The AUMP detector

AUMP does not estimate the payload directly: it gives a statistic for each
channel, which grows with the amount of hidden data, and reports hidden data
from 3. It also gives an estimate of the payload, which tends to be 10-15%
below the real one.

Cover images:

```bash
$ ./aletheia.py aump monarch.png
Using threshold: 3
No hidden data found (AUMP statistic: R -1.858, G 1.8, B -1.569)

$ ./aletheia.py aump peppers3.png
Using threshold: 3
No hidden data found (AUMP statistic: R -0.886, G -0.396, B -1.58)
```

Stego images:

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

Alone, AUMP detects small payloads less often than WS, but its false
positives are different from those of WS. That is why the `ws`, `spa` and
`rs` commands use it to confirm their verdict, as explained below.

### The WS attack (Weighted Stego)

Cover images:

```bash
$ ./aletheia.py ws monarch.png
Estimated payload: R -0.002, G 0.012, B -0.017
No hidden data found

$ ./aletheia.py ws peppers3.png
Estimated payload: R 0.012, G -0.026, B -0.021
No hidden data found
```

Stego images:

```bash
$ ./aletheia.py ws monarch_openstego.png
Estimated payload: R 0.146, G 0.15, B 0.127
Hidden data found

$ ./aletheia.py ws peppers3_openpuff.png
Estimated payload: R 0.266, G 0.246, B 0.243
Hidden data found
```

The values are the estimated payload, in bits per pixel of each channel. In
color images Aletheia reports hidden data when the three channels reach 0.02
(tools usually spread the message over R, G and B) or one of them reaches 0.3
(a message in a single channel), and the AUMP detector confirms it, which
removes most of the false positives. In grayscale images, from 0.035 with the
confirmation of AUMP, or from 0.08 without it. A single channel above 0.05 is
not enough:
natural photographs often give values like those of SPA in channels G and B
of **peppers3.png**, which is a cover image. Even with this rule, SPA and RS
give many more false positives than WS in color images, so WS is the attack
to trust (see the
[measurements](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md)).


### Short messages written from the first pixel

Many simple tools write the message from the first pixel, one bit in the 
LSB of each sample, and leave the rest of the image untouched. WS over the 
whole image dilutes a short message: 1000 bytes in a 512x512 color image 
are about 1% of the samples, and the estimate is about 0.01, below any 
threshold. That is why the **ws** command also looks for the message at 
the start of the image: it accumulates the WS terms of each pixel in the 
order the tools use (rows from the top, rows from the bottom as in BMP 
files, columns) and, for every prefix, compares the WS estimate of the 
prefix with that of the rest of the image [1, 2, 3]. A sequential message 
gives an estimate near 1 in the prefix (each LSB carries a random bit) and 
near 0 after it, and the prefix where the difference is most significant 
gives the length of the message [4]:

```bash
$ ./aletheia.py ws sample_images/input/special/lsb-sequential-random.png
Estimated payload: R 0.019, G 0.017, B 0.016
Hidden data found
Sequential message found: the first 2801 pixels (1.07% of the image, rows from the top), about 1050 bytes at 1 bit per sample (statistic 28.7, WS 0.83 in the message and 0.00 after it)
```

The image carries 1000 random bytes, an encrypted message: the estimates 
of the whole image (0.019, 0.017, 0.016) would not detect it, and 
**lsb-check** finds nothing because it is not text or a known file. The 
estimated length (1050 bytes) is close to the real one. In the 
[measurements of Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#sequential-messages-located-by-ws) 
it detects most messages from about 0.5% of the samples (about 490 bytes 
in a 512x512 color image), where the estimate of the whole image detects 
almost none, with one false positive in 7000 cover images. It finds where 
the message is and how long it is, but it does not recover it. The 
**auto** command also runs it.

References:

1. J. Fridrich and M. Goljan. On Estimation of Secret Message Length in LSB Steganography in Spatial Domain. Proc. SPIE 5306, Security, Steganography, and Watermarking of Multimedia Contents VI, 2004.
2. A. D. Ker and R. Böhme. Revisiting Weighted Stego-Image Steganalysis. Proc. SPIE 6819, Security, Forensics, Steganography, and Watermarking of Multimedia Contents X, 2008.
3. A. D. Ker. Locating Steganographic Payload via WS Residuals. 10th ACM Workshop on Multimedia and Security (MM&Sec), 2008.
4. S. Trivedi and R. Chandramouli. Secret Key Estimation in Sequential Steganography. IEEE Transactions on Signal Processing, 53(2), 2005.


### Measuring the accuracy on a set of images: ws-score

To know how well an attack works on a type of images, we can measure it on a
directory of cover images and a directory with the same images carrying a
message. For example, with the color images of Aletheia and LSB replacement
with a payload of 0.10:

```bash
$ ./aletheia.py lsbr-sim sample_images/input/spatial-color 0.10 stego-0.10
$ ./aletheia.py ws-score sample_images/input/spatial-color stego-0.10
Covers reported as cover: 16/16 (100.0%)
Stego images reported as stego: 16/16 (100.0%)
score: 1.0
```

`spa-score` does the same with SPA. Both accept a threshold on any channel
as a third parameter instead of the verdict rule. With 0.05 there is a false
positive:

```bash
$ ./aletheia.py ws-score sample_images/input/spatial-color stego-0.10 0.05
Using threshold: 0.05 on any channel
Covers reported as cover: 15/16 (93.8%)
Stego images reported as stego: 16/16 (100.0%)
score: 0.96875
```

The messages are embedded at random, so the results can change slightly
from one run to another. To measure the false positives reliably many more
images are needed: the
[measurements](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md)
of Aletheia use sets of 1000 images.


<br>
## The JPEG compatibility attack

Many PNG or BMP images are, in fact, decompressed JPEG images: a photo 
converted to PNG to hide a message in it, for example. Each 8x8 block of 
such an image is exactly what the JPEG decoder gives for some integer 
coefficients times the quantization table. If a single pixel is changed 
afterwards, the block is no longer compatible with any JPEG [1]. The 
**jpeg-compatibility** command finds the 8x8 grid and the quantization 
table [2], recompresses each block and checks whether the decoder gives 
back exactly the same pixels:

```bash
$ ./aletheia.py jpeg-compatibility sample_images/input/spatial-color/00759.png
No hidden data found: the image comes from a JPEG (libjpeg quality 90), and all its blocks are compatible

$ ./aletheia.py jpeg-compatibility sample_images/input/special/jpeg-decoded-lsb.png
Hidden data found: the image comes from a JPEG (libjpeg quality 90), and 15 of 2762 blocks were modified after the decompression

$ ./aletheia.py jpeg-compatibility sample_images/auto/spatial/00312_hill.png
Hidden data found: the image comes from a JPEG (libjpeg quality 75), and 2574 of 4081 blocks were modified after the decompression
```

The first image is a cover: all its blocks are compatible. In the second 
one, 64 random bytes were hidden in the LSBs from the first pixel: WS and 
**lsb-check** find nothing, but 15 blocks were modified. The third one 
was made with HILL, an adaptive method that the structural attacks do not 
detect. The attack needs no training and, unlike [3], does not use a 
classifier: a block is compatible or not. It detects any modification of 
the pixels, so an edit of the image (a text written on it, a color 
adjustment) also gives a positive. With qualities of 93 or more the 
rounding is ambiguous and there is no verdict (the reverse JPEG 
compatibility attack [4] would be needed). It gave no false positives in 
the [measurements of Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#jpeg-compatibility), and it is also 
run by the **auto** command.

References:

1. J. Fridrich, M. Goljan and R. Du. Steganalysis Based on JPEG Compatibility. Proc. SPIE 4518, Multimedia Systems and Applications IV, 2001.
2. Z. Fan and R. L. de Queiroz. Identification of Bitmap Compression History: JPEG Detection and Quantizer Estimation. IEEE Transactions on Image Processing, 12(2), 2003.
3. J. Kodovský and J. Fridrich. JPEG-Compatibility Steganalysis Using Block-Histogram of Recompression Artifacts. Information Hiding, LNCS 7692, 2012.
4. J. Butora and J. Fridrich. Reverse JPEG Compatibility Attack. IEEE Transactions on Information Forensics and Security, 15, 2020.

<br>
## Brute force attack on OpenStego

Aletheia implements brute force attacks on different steganography tools. 
This can be useful if we know, or suspect, that a specific tool has been used 
and we want to obtain the password and the hidden message.

First, let's see how to carry out an attack on the well-known tool
[OpenStego](https://www.openstego.com/).

We hide a message in a PNG image protected by password:


```bash
$ openstego embed -p 123456 -mf secret.txt -cf sample_images/input/spatial-color/00084.png -sf stego.png
```

Next, we use Aletheia to find the password and extract the message:

```bash
./aletheia.py brute-force-openstego stego.png passwords.txt
Using 16 processes
Password found: 123456
```

Aletheia also shows the size of the message and how to extract it
(`openstego-extract`). It does not need to run OpenStego for this: it reads the header that
OpenStego writes, which also allows finding the message of an image hidden
without a password. It is explained in the article
[Signatures of steganography tools](/stego/aletheia/current/tool-signatures-en/).

<br>
## LSB matching: a simple alternative to LSB replacement

It is curious that steganography tools that use LSB replacement are still being developed, when there are attacks as powerful as those that have been shown.
Mainly, taking into account that there is an alternative as simple as the LSB replacement itself that avoids all these attacks. This is the LSB matching.

Instead of substituting those LSBs that do not match the bits of the message that we want to hide, what we have to do is add or subtract one from those values. The effect on LSB is exactly the same, but this way of hiding data does not produce the statistical anomalies that make LSB replacement so detectable.

Returning to the example with which the article was started, if we have the following values in binary:


|        R |        G |        B |
| 10100000 | 00111100 | 00110101 | 
| 10000000 | 01101111 | 00101011 | 
| 01010100 | 01111101 | 01111101 |

and we want to hide the byte **01000001** corresponding to the letter 'A', we can do it by adding or subtracting one randomly, when necessary:

|            R |                 G |                 B |
| 10100000     | 0011110**1** (+1) | 001101**10** (+1) |
| 10000000     | 0110111**0** (-1) | 0010101**0** (-1) | 
| 01010100     | 01111101          | 01111101          |

As can be seen from the example, the fundamental difference between LSB replacement and LSB matching is that the latter produces carry while the former does not. In fact, LSB replacement never adds one to an odd value and never subtracts one from an even value, producing the anomaly exploited by structural detection methods.






