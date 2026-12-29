---
layout: page
title: Signatures of steganography tools
subtitle: "OpenStego, Steghide, SilentEye, PixelKnot, Invisible Secrets and Camouflage"
noindex: false
meta-title: "Signatures of steganography tools with Aletheia"
meta-description: "Article on how to prove that a steganography tool was used, and sometimes extract the message without the password, from the data that OpenStego, Steghide, SilentEye and other tools write, using the Aletheia tool"
meta-keywords: "steganography, steganalysis, images, OpenStego, Steghide, SilentEye, PixelKnot, signatures"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch).

> In this article we will see how to detect the **signature** of some
> steganography tools: data that the tool writes in a known place and with a
> known format. When it is there, it proves that the tool was used, and
> sometimes it gives the message without the password. We will use the
> steganalysis tool [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [Proof instead of probability](#proof-instead-of-probability)
2. [OpenStego](#openstego)
3. [Steghide without the passphrase](#steghide-without-the-passphrase)
4. [SilentEye](#silenteye)
5. [Signatures in the file structure](#signatures-in-the-file-structure)
6. [Results](#results)
7. [Limitations](#limitations)


<br>
## Proof instead of probability

The statistical attacks and the trained models give a probability: the
image looks like a stego. Many tools, besides changing the pixels or the
coefficients, write a header with the length of the message, the name of
the file or the encryption. If that header is in a known place, or in a
place that can be found, reading it is not a guess: an image only has it if
the tool wrote it.

Aletheia looks for the signatures of these tools:

| Tool | Command | Without the password |
|------|---------|----------------------|
| OpenStego (RandomLSB) | `openstego-check`, `openstego-extract` | header and message, when it was hidden without a password |
| Steghide | `steghide-check` | header (size and encryption), and the message when it is not encrypted |
| SilentEye | `silenteye-check`, `silenteye-extract` | header and message, when it is not encrypted |
| PixelKnot | `metadata-check` | the encoder it uses |
| Invisible Secrets | `metadata-check` | the comment where it hides the data |
| Camouflage | `eof-check` | the data after the end of the image |

The **auto** command runs the checks of OpenStego and SilentEye, and those of
the metadata and of the end of the image.


<br>
## OpenStego

[OpenStego](https://github.com/syvaidya/openstego) hides the message with
its RandomLSB algorithm: each bit goes to the LSB of a pixel and a channel
chosen by the random number generator of Java, seeded by the password. The
first bytes are a header that starts with `OPENSTEGO`, followed by the
length of the message, its file name, and whether it is compressed or
encrypted.

When the message is hidden without a password, the seed is a constant
of OpenStego, so the positions are the same for every image: the header can
be read, and the message too, because without a password it is not
encrypted.

```bash
$ ./aletheia.py openstego-check sample_images/tools/openstego.png
Hidden data found: OpenStego (RandomLSB) header, message 'message.txt', 86 bytes, compressed

$ ./aletheia.py openstego-extract sample_images/tools/openstego.png message.txt
Message saved in message.txt (86 bytes)
```

With a password, the seed is taken from it. The header is still there, but
at other positions. Testing a password only needs to read the first 9 bytes,
so **brute-force-openstego** tries a list of passwords without running
OpenStego, and decrypts the message when it finds the right one:

```bash
$ ./aletheia.py brute-force-openstego sample_images/bruteforce/openstego-password.png sample_images/bruteforce/passwords.txt
Password found: aletheia-test-password
Message: message.txt, 86 bytes; extract it with: openstego-extract sample_images/bruteforce/openstego-password.png <output-file> aletheia-test-password

$ ./aletheia.py openstego-check sample_images/bruteforce/openstego-password.png aletheia-test-password
Hidden data found: OpenStego (RandomLSB) header, message 'message.txt', encrypted (AES128)
```


<br>
## Steghide without the passphrase

[Steghide](https://steghide.sourceforge.net/) hides the message in JPEG and
BMP images, at positions chosen by a generator seeded by the passphrase.
The first bits are a magic number of 24 bits, followed by the version, the
encryption algorithm and the size. The seed has only 32 bits, so all the
2^32 seeds can be tried, as [stegseek](https://github.com/RickdeJager/stegseek)
does: for each one, a few bits are enough to discard it, and the seeds that
give the magic number are checked with the rest of the header.

```bash
$ ./aletheia.py steghide-check sample_images/tools/steghide.jpg
Hidden data found: Steghide data, 113 bytes, encrypted with rijndael-128 (cbc); the passphrase is needed to read it
```

This sample was hidden with the default options of Steghide, which encrypt
the message: the header is found, but the message needs the passphrase.
The sample of the brute force article was hidden without encryption, so the
message is extracted without knowing the passphrase:
`steghide-check <image> <output-file>` saves it.

```bash
$ ./aletheia.py steghide-check sample_images/bruteforce/steghide-password.jpg
Hidden data found: Steghide data, message 86 bytes, not encrypted, checksum OK
```

The header proves that Steghide was used and gives the size of the message
and how it is encrypted, without the passphrase. When the message is not
encrypted (`steghide embed -e none`), it is also extracted. When it is
encrypted, the passphrase is still needed, for example with
**brute-force-steghide**, explained in the article
[Practical attack on Steghide](/stego/aletheia/current/steghide-attack-en/).

Trying all the seeds takes much longer than the other checks, so `auto`
does not do it: it is a command of its own, and it uses the number of
processes of the variable `WORKERS`. The search is written in C, and
Aletheia compiles it the first time it is used. Without a C compiler (such
as gcc) it says so and uses a Python version, which is much slower.


<br>
## SilentEye

[SilentEye](https://github.com/achorein/silenteye) writes the length of the
message at a fixed position (by default, at 95% of the width and of the
height of the image) and spreads the message over the image with a step
that only depends on that length. There is no key, so the positions can be
computed. Aletheia tries every configuration of the program (position of
the header, distribution, 1 to 6 bits and the colors used) and only gives a
result when the data has the format of SilentEye: a message compressed as
SilentEye does it (also an encrypted one, which it compresses after the
encryption) or a text with its format digit.

```bash
$ ./aletheia.py silenteye-check sample_images/tools/silenteye.bmp
Hidden data found: SilentEye data, UTF-8 text, 86 bytes (header signature, equi, 3 bits of RGB)

$ ./aletheia.py silenteye-extract sample_images/tools/silenteye.bmp message.txt
Message saved in message.txt (86 bytes)
```


<br>
## Signatures in the file structure

Some tools leave their mark in the structure of the file, not in the pixels:

- **PixelKnot** hides the message with F5, using the Java encoder of F5.
  That encoder writes the quantization and Huffman tables in one segment
  each, something libjpeg does not do, and PixelKnot writes no comment. The
  encoder could come from another program, so it is reported as
  suspicious.
- **Invisible Secrets** hides the data in a JPEG comment that starts with
  its own length.
- **Camouflage** adds its data after the end of the image, with 20 bytes at
  zero after the first two.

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

The signature of the original F5, a comment of the gd library written by its
own Java encoder, is explained in the article
[Practical attack on F5](/stego/aletheia/current/f5-attack-en/).


<br>
## Results

It was measured with a few stegos of each tool, made with the tool when it
runs on Linux (OpenStego 0.8.6, Steghide 0.5.1 and the Java encoder of F5
used by PixelKnot), and with stegos built with the format of SilentEye,
Invisible Secrets and Camouflage. All of them were found, and the messages
extracted were the ones hidden:

| Tool | Stegos | Found without the password | Found with the password |
|------|--------|----------------------------|-------------------------|
| OpenStego, without a password | 4 | 4 | — |
| OpenStego, with a password (with and without encryption) | 3 | 0 | 3 |
| Steghide | 5 | 2 of 2 tried (`steghide-check`) | 5 |
| PixelKnot | 3 | 3 | — |
| SilentEye | 4 | 4 | — |
| Invisible Secrets, Camouflage | 4 | 4 | — |

None of the covers of public sets gave a signature: 23106 images of the
Forchheim Image Database, 300 ALASKA2 JPEG images and 514 test images of
Pillow for the structure of the file, and 7000 photographs (BOSSbase, BOWS2,
ALASKA2, DIV2K and CLIC) for OpenStego and SilentEye.

The details are in the
[measurements of Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#signatures-of-steganography-tools).


<br>
## Limitations

- **Encrypted messages**: the signature proves the tool and gives the size
  of the message, but an encrypted message needs the password.
- **OpenStego with a password**: the header is only found with the password
  (or by brute force).
- **Other modes of the tools**: OpenStego with another algorithm, Steghide
  in audio files and SilentEye in JPEG or audio files are not checked.
- **Tools without a signature**: OpenPuff, OutGuess, JPHide and many others
  do not write data that can be read without the password. For them there
  are the statistical attacks and the models of Aletheia.
