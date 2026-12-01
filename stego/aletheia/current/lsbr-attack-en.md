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
6. [Brute force attack on OpenStego](#brute-force-attack-on-openstego)
7. [LSB matching: a simple alternative to LSB replacement](#lsb-matching-a-simple-alternative-to-lsb-replacement)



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

Since we know LSB replacement is being used, we can use all the attacks Aletheia implements for this type of steganography. Here we will use two attacks: The SPA attack (Sample Pairs Analysis) and the WS (Weighted Stego) attack, two efficient and precise attacks. In all cases, as a reference, we will first carry out an attack on the cover image and then an attack on the image with the hidden message (stego).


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
color images Aletheia reports hidden data when the three channels reach 0.03
(tools usually spread the message over R, G and B) or one of them reaches 0.2
(a message in a single channel). A single channel above 0.05 is not enough:
natural photographs often give values like those of SPA in channels G and B
of **peppers3.png**, which is a cover image. Even with this rule, SPA and RS
give many more false positives than WS in color images, so WS is the attack
to trust (see the
[measurements](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md)).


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






