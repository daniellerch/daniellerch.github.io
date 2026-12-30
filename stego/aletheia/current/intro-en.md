---
layout: page
title: "Introduction to steganalysis with Aletheia"
subtitle: "" 
noindex: false
meta-title: "Introduction to steganalysis with Aletheia"
meta-description: "Blog post about the basic usage of the Aletheia steganalysis tool"
meta-keywords: "steganography, steganalysis, images"
lang-suffix: "-en"
comments: false
software_schema:
  name: "Aletheia"
  description: "Open source image steganalysis toolbox for detecting hidden messages in images."
  author: "Daniel Lerch Hostalot"
  applicationCategory: "SecurityApplication"
  operatingSystem: "Linux, Windows, macOS"
  programmingLanguage: "Python"
  codeRepository: "https://github.com/daniellerch/aletheia"
  keywords: "steganography, steganalysis, image steganalysis, hidden message detection"
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch). The documentation for Aletheia v0.3 is available [here](/stego/aletheia/v03/intro-en/).


> In this article we are going to talk about how to use the commands offered by 
> the [Aletheia](https://github.com/daniellerch/aletheia) tool for image steganalysis.

> To try Aletheia's methods without installing anything, use
> [StegoScan](https://stegoscan.com/), which runs them in the browser.

For a broader overview of the detection problem, see
[image steganalysis](/image-steganalysis-en/) and the companion page on
[image steganography](/image-steganography-en/).

<div class='menu'></div>

1. [Aletheia commands](#aletheia-commands)
2. [Automated tools](#automated-tools)
3. [Quick checks: appended data, metadata and bit planes](#quick-checks-appended-data-metadata-and-bit-planes)
4. [Structural attacks](#structural-attacks)
5. [Calibration attacks](#calibration-attacks)
6. [Simulators](#simulators)
7. [Machine/Deep Learning based steganalysis](#machinedeep-learning-based-steganalysis)
8. [Bruteforce attacks](#bruteforce-attacks)
9. [Other tools](#other-tools)


<br>
## Aletheia commands

[Aletheia](https://github.com/daniellerch/aletheia) is a command-based tool
for image steganalysis. Next we will see how to use these commands.

Details for installing Aletheia can be found
[here](https://github.com/daniellerch/aletheia/blob/master/INSTALL.md).

Once installed, executing Aletheia without parameters allows us to see a list 
of the available commands



```bash
$ ./aletheia.py
./aletheia.py <command>

COMMANDS:

  Automated tools:
  - auto:      Try different steganalysis methods.
  - dci:       Predict a set of images using DCI evaluation.
  - dci-si:    Predict an image using the DCI-SI method.

  Quick scan of a directory (without models):
  - scan:      One line per image with what the quick checks find.

  Structural LSB detectors (Statistical attacks to LSB replacement):
  - spa:           Sample Pairs Analysis.
  - rs:            RS attack.
  - ws:            Weighted Stego Attack.
  - triples:       Triples Attack.
  - aump:          AUMP detector.
  - spa-score:     Accuracy of SPA on a set of cover and stego images.
  - ws-score:      Accuracy of WS on a set of cover and stego images.

  JPEG compatibility (uncompressed images that come from a JPEG):
  - jpeg-compatibility: Detect pixels modified after decompressing a JPEG.

  Robust steganography (quantization index modulation):
  - qim-check:     Detect QIM and similar robust embedding (DCT, wavelet, JPEG).

  Synthetic images (graphics, icons, drawings, screenshots):
  - synthetic-check: Detect ±1 changes (LSB matching) in the flat areas.

  Calibration attacks to JPEG steganography:
  - calibration:   Calibration attack on F5.
  - double-compression: Detect a previous JPEG compression.

  Feature extractors:
  - srm:           Full Spatial Rich Models.
  - srmq1:         Spatial Rich Models with fixed quantization q=1c.
  - scrmq1:        Spatial Color Rich Models with fixed quantization q=1c.
  - gfr:           JPEG steganalysis with 2D Gabor Filters.
  - dctr:          JPEG Low complexity features extracted from DCT residuals.

  Embedding simulators:
  - lsbr-sim:             LSB replacement simulator.
  - lsbm-sim:             LSB matching simulator.
  - hugo-sim:             HUGO simulator.
  - wow-sim:              WOW simulator.
  - s-uniward-sim:        Spatial UNIWARD simulator.
  - s-uniward-color-sim:  Spatial UNIWARD color simulator.
  - j-uniward-sim:        JPEG UNIWARD simulator.
  - j-uniward-color-sim:  JPEG UNIWARD color simulator.
  - j-mipod-sim:          JPEG MiPOD simulator.
  - j-mipod-color-sim:    JPEG MiPOD color simulator.
  - hill-sim:             HILL simulator.
  - hill-color-sim:       HILL color simulator.
  - ebs-sim:              EBS simulator.
  - ebs-color-sim:        EBS color simulator.
  - ued-sim:              UED simulator.
  - ued-color-sim:        UED color simulator.
  - nsf5-sim:             nsF5 simulator.
  - nsf5-color-sim:       nsF5 color simulator.
  - steghide-sim:         Steghide simulator.
  - outguess-sim:         Outguess simulator.
  - steganogan-sim:       SteganoGAN simulator.
  - f5-sim:               F5 simulator.
  - qim-dct-sim:          QIM simulator (DCT, robust).
  - qim-dct-dither-sim:   Dither modulation simulator (DCT, robust).
  - dc-qim-dct-sim:       Distortion-compensated QIM simulator (DCT, robust).
  - stdm-dct-sim:         Spread transform dither modulation simulator (DCT, robust).
  - qim-dwt-sim:          QIM simulator (Haar wavelet, robust).
  - qim-jpeg-sim:         QIM simulator (JPEG coefficients, robust).
  - qim-jpeg-dither-sim:  Dither modulation simulator (JPEG coefficients, robust).
  - dc-qim-jpeg-sim:      Distortion-compensated QIM simulator (JPEG coefficients, robust).
  - stdm-jpeg-sim:        Spread transform dither modulation simulator (JPEG coefficients, robust).

  ML-based steganalysis:
  - split-sets:            Prepare sets for training and testing.
  - split-sets-dci:        Prepare sets for training and testing (DCI).
  - create-actors:         Prepare actors for training and testing.
  - srnet:                 Train a model with SRNet.
  - srnet-score:           Score with SRNet.
  - srnet-predict:         Predict with SRNet.
  - effnetb0:              Train a model with EfficientNet B0.
  - effnetb0-score:        Score with EfficientNet B0.
  - effnetb0-predict:      Predict with EfficientNet B0.
  - srnet-shift:           Train SRNet with cyclic-shift augmentation.
  - srnet-shift-pairs:     Train SRNet with shifts and cover/stego pairs.
  - srnet-shift-score:     Score with the shift-augmented SRNet.
  - srnet-shift-predict:   Predict with the shift-augmented SRNet.
  - effnetb0-shift:        Train EfficientNet B0 with cyclic-shift augmentation.
  - effnetb0-shift-score:  Score with the shift-augmented EfficientNet B0.
  - effnetb0-shift-predict: Predict with the shift-augmented EfficientNet B0.
  - effnetb0-dci-score:    DCI Score with EfficientNet B0.
  - effnetb0-dci-predict:  DCI Prediction with EfficientNet B0.
  - e4s:                   Train Ensemble Classifiers for Steganalysis.
  - e4s-predict:           Predict using EC.
  - actor-predict-fea:     Predict features for an actor.
  - actors-predict-fea:    Predict features for a set of actors.

  Find password by brute force using a list of passwords:
  - brute-force-f5:            Brute force a password using F5
  - brute-force-steghide:      Brute force a password using StegHide
  - brute-force-outguess:      Brute force a password using Outguess
  - brute-force-openstego:     Brute force a password using OpenStego
  - brute-force-generic:       Generic tool for finding the password using a command

  Tools:
  - hpf:                   High-pass filter.
  - print-diffs:           Differences between two images.
  - print-dct-diffs:       Differences between the DCT coefficients of two JPEG images.
  - print-pixels:          Print a range of pixels.
  - print-coeffs:          Print a range of JPEG coefficients.
  - rm-alpha:              Opacity of the alpha channel to 255.
  - plot-histogram:        Plot histogram.
  - plot-dct-histogram:    Plot DCT histogram.
  - bit-planes:            Save the bit planes of each channel as images.
  - eof-check:             Detect data after the end of the image.
  - metadata-check:        Detect suspicious metadata and encoder signatures.
  - eof-extract:           Extract the data after EOF.
  - lsb-check:             Detect messages written sequentially in the LSBs.
  - lsb-extract:           Extract a message found by lsb-check.
  - transparency-check:    Detect data hidden in transparent pixels and in the alpha channel.
  - transparency-extract:  Extract the data of the transparent pixels.
  - print-metadata:        Print Exif metadata.
  - download-external:     Download all the external code (Octave, F5, e4s).
```


Each command has its own parameters. To know what parameters a command 
requires, we just have to execute it. For example, suppose we want to 
perform a WS attack. To know what parameters we need, we just have to 
execute this command:


```bash
$ ./aletheia.py ws
./aletheia.py ws <image> [threshold]
```

As we can see, this command needs the image that we want to analyze and, 
optionally, the detection threshold. Therefore, we can carry out the attack 
with a command like the following:


```bash
$ ./aletheia.py ws sample_images/auto/spatial/00084_lsbr.png
Estimated payload: R 0.362, G 0.345, B 0.362
Hidden data found
```
As you can see from Aletheia's output, the estimated payload is about 0.35
bits per pixel in each of the three channels, and Aletheia finds hidden
information.


The dynamics of use is the same for all commands.



<br>
## Automated tools


Aletheia has different commands that greatly simplify some common 
steganalysis tasks. It belongs to the section:



```bash
  Automated tools:
  - auto:      Try different steganalysis methods.
  - dci:       Predict a set of images using DCI evaluation.
  - dci-si:    Predict an image using the DCI-SI method.
```


**The "auto" command:**

The first command is the **auto** command, which performs an exploratory 
analysis trying to identify the steganalysis technique used. 
Let's see an example:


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


From which we deduce that the most probable steganography scheme is Steghide.

The **F5** column is not a model: it shows the *beta* of the calibration 
attack, which we will see later, in brackets when it is above 0.10. The 
last lines are the quick checks for data after the end of the image and in 
the metadata, also explained below.

This command internally uses the 
[effnetb0](https://github.com/daniellerch/aletheia/tree/master/aletheia-models), 
models, which are models trained with the 
[Alaska2](https://github.com/daniellerch/aletheia/blob/master/README-MODELS.md). 
image database .
They are models for color images, so they cannot be used with grayscale images. 
Images with an alpha channel (RGBA) are analyzed using only their color 
channels; the alpha channel is ignored.
On the other hand, using these models to predict images with statistical characteristics 
different from those of the Alaska2 images could lead to unreliable results. 
Because of this, it is advisable to use the **dci** command, which we will see next.



**The "dci" command**:


The second command is the **dci** command, used to detect cases in which the 
models used by Aletheia might not be appropriate for the images we are analyzing. 
This issue, known as CSM or *Cover Source Mismatch* is covered in some detail 
in the following articles:


- [Practical attack on Steghide](/stego/aletheia/current/steghide-attack-en/#can-we-trust-the-model).
- [Practical attack on F5](/stego/aletheia/current/f5-attack-en/#can-we-trust-the-model).


Therefore, it is advisable next to see if the models available in 
Aletheia are suitable for making predictions on these images, with 
Steghide. 
For this, we use the **dci** command in the following way:

```bash
$ ./aletheia.py dci steghide-sim actors/A2
...
actors/A2/1.jpg          1
actors/A2/10.jpg         1 (inc)
actors/A2/2.jpg          1
actors/A2/3.jpg          1 (inc)
actors/A2/4.jpg          1
actors/A2/5.jpg          0 (inc)
actors/A2/6.jpg          1 (inc)
actors/A2/7.jpg          1 (inc)
actors/A2/8.jpg          1
actors/A2/9.jpg          1 (inc)
DCI prediction score: 0.7
```

As we can see, we get a DCI prediction of 0.7. This means that the
models used are correct, approximately, 70% of the time. If we consider
this percentage of success sufficient, we can trust the result.

Now, let's see what happens when, due to the CSM problem, the models
are not suitable.

We use the auto command with the B4 test actor:

```bash
$ ./aletheia.py auto actors/B4

                      F5^    Steghide      nsF5          J-UNIWARD *
-----------------------------------------------------------------------
10.jpg                 0.0    [0.9] (0.5)    0.5  (0.9)    0.5  (0.5)
4.jpg                  0.0    [0.9] (0.9)   [0.5] (0.5)   [0.8] (0.5)
2.jpg                  0.0    [0.6] (0.5)    0.2  (0.8)   [0.5] (0.5)
8.jpg                  0.0     0.3  (0.7)   [0.7] (0.8)   [0.7] (0.5)
6.jpg                  0.0     0.0  (1.0)    0.3  (0.8)   [0.9] (0.5)
5.jpg                  0.0     0.0  (0.8)   [0.7] (0.9)   [0.6] (0.5)
3.jpg                 [0.4]   [0.7] (0.6)   [0.7] (0.9)   [0.7] (0.5)
7.jpg                  0.0     0.0  (1.0)    0.1  (1.0)   [0.9] (0.5)
9.jpg                  0.1     0.4  (0.8)    0.3  (0.6)   [0.9] (0.5)
1.jpg                 [0.3]    0.4  (0.8)    0.2  (0.7)   [0.8] (0.5)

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


Using the **auto** command, we see that the method most likely predicted is **J-UNIWARD**. Now, we are interested in knowing if the models are reliable for making this prediction. The reliability that **auto** shows in parentheses is already a warning: 0.5 in all the images, that is, no better than chance.

We execute the **dci** command, this time for J-UNIWARD:

```bash
$ ./aletheia.py dci j-uniward-color-sim actors/B4
...
actors/B4/1.jpg          1 (inc)
actors/B4/10.jpg         0 (inc)
actors/B4/2.jpg          1 (inc)
actors/B4/3.jpg          1 (inc)
actors/B4/4.jpg          1 (inc)
actors/B4/5.jpg          1 (inc)
actors/B4/6.jpg          1 (inc)
actors/B4/7.jpg          1 (inc)
actors/B4/8.jpg          1 (inc)
actors/B4/9.jpg          1 (inc)
DCI prediction score: 0.5
```

As we can see, the prediction made is 0.5. A 50% probability of success is very low, so it is not advisable to trust the results obtained. This is a case of CSM.


**IMPORTANT NOTE**: It should be noted that the "dci" command requires the analysis of an actor, not just a single image. This means that we need to have several images of the same actor (with the same statistical properties) to apply this method. About 10 images are usually sufficient, although the accuracy improves with the number of images.


**IMPORTANT NOTE**: The DCI score estimates the accuracy of the model for the simulated embedding method and payload (for example, LSBM at 0.40 over the whole image with "lsbm-sim"). If the real scheme embeds differently, for example only in some regions or channels of the image, the score does not apply to it. This is especially relevant in images with large flat areas, where the simulated embedding is very easy to detect.




<br>
## Quick checks: appended data, metadata and bit planes

Before using statistical attacks or models, it is worth ruling out the 
simplest ways of hiding data, which are also very common: files appended 
after the end of the image, data stored in comments or metadata, and 
messages hidden in the least significant bits of images with flat areas. 
These checks need only the image, are fast and, when they find 
something, the result is conclusive. The **auto** command runs all of 
them except **bit-planes** on every image.

The **eof-check** command looks for data after the end of a JPEG, PNG or 
GIF image and identifies it by its signature:

```bash
$ ./aletheia.py eof-check sample_images/input/special/eof-payload.png
Hidden data found after the end of the image: 187 bytes at offset 368751, ZIP archive (or a ZIP-based document)
```

Data that cameras add after the image, such as the gain map of a 
multi-picture JPEG, is reported as such and not as hidden data. The data 
can be extracted with **eof-extract**.

The **metadata-check** command looks for data in comments, text chunks 
and unknown segments, and for the signature of the JPEG encoder used by F5. 
The debug data that some phone cameras write in their own segments is 
recognized and not reported:

```bash
$ ./aletheia.py metadata-check sample_images/input/special/metadata-comment-zip.jpg
Hidden data indication: JPEG comment contains ZIP archive (or a ZIP-based document) (187 bytes)

$ ./aletheia.py metadata-check sample_images/input/special/f5-signature.jpg
Hidden data indication: F5 signature: gd-jpeg comment written by the Java encoder of F5, not by gd/libjpeg
```

F5 writes the same comment as the gd library, but with its own Java 
encoder, whose file structure is different from that of gd (libjpeg). 
Steghide and OutGuess leave no signature.

Finally, the **bit-planes** command saves each bit plane of each channel as 
a black and white image, which allows us to see messages hidden 
sequentially in the LSB:

```bash
$ ./aletheia.py bit-planes sample_images/input/special/lsb-sequential-text.png planes
24 bit planes saved in planes
```

This is bit 0 (the LSB) of the red channel. The text hidden at the 
beginning of the image appears as a striped band at the top:

<img class='image-center' src="{{ site.baseurl }}/stego/aletheia/current/resources/bit_plane_text_R0.png"/>

In natural images the LSB plane already looks like noise, so a random or 
encrypted message is not visible there. In images with flat areas, it is:

<img class='image-center' src="{{ site.baseurl }}/stego/aletheia/current/resources/bit_plane_flat_R0.png"/>

The **bit-planes** command does not accept JPEG images, since the message 
is not in the pixels, nor palette images (GIF, PNG with a palette), since 
their pixels are indices into a color table.


The **lsb-check** command does not need to see the message: it reads the 
LSBs in the order in which simple LSB tools write them and looks for a 
text or a file at the beginning:

```bash
$ ./aletheia.py lsb-check sample_images/input/special/lsb-sequential-text.png
Hidden data found in the LSBs: text of 17214 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "\n# Aletheia: an open-source toolbox for steganalysis\n[![DOI]..."
```

It tries bit 0 or bits 1-0 of each value; the R, G and B channels alone or 
together (RGB, BGR; with alpha also A, RGBA and BGRA); rows from the top, 
rows from the bottom (as stored in BMP files) or columns; both bit orders 
in the byte, and the format of stepic. The message can follow a header of 
up to 8 bytes, such as its length. It finds the messages of Stegano, 
stepic, stegpy and stego-lsb, even short ones, which the structural 
attacks do not detect. It does not find messages written in pseudorandom 
positions (OpenStego, OpenPuff, Steghide) or encrypted without a header, 
since they look like noise. It gave no false positives in 7000 images of 
the [measurements of Aletheia](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md#messages-written-sequentially-in-the-lsbs). 
The message is saved with **lsb-extract**:

```bash
$ ./aletheia.py lsb-extract sample_images/input/special/lsb-sequential-text.png message.txt
Saved to message.txt: text of 17214 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "\n# Aletheia: an open-source toolbox for steganalysis\n[![DOI]..."
```

In images with transparency, the color of the transparent pixels is not
shown and can be replaced by a message. The **transparency-check** command
looks for data there and in the LSBs of the alpha channel, and
**transparency-extract** saves it:

```bash
$ ./aletheia.py transparency-check sample_images/transparency/07900_transparent-text.png
94500 transparent pixels with several colors (some editors keep the image there), without noise or random data
Alpha channel: no LSB noise found
Hidden data found in the transparent pixels: text of 113 characters (bytes of R,G,B of the transparent pixels, rows from the top; layout bytes,RGB,rows): "The meeting is moved to Thursday at 18:30, same place as las..."
```

It is explained in detail in the article
[Data hidden in the transparent pixels and in the alpha channel](/stego/aletheia/current/transparency-attack-en/).


**Checking a whole directory: the "scan" command**

To check many images, for example all the images of a device, the **scan**
command runs these quick checks, which do not need a model, on every image of
a directory and of its subdirectories, and gives one line per image with what
it finds: data after the end of the image, metadata and encoder signatures,
messages in the LSBs, the signatures of OpenStego and SilentEye, transparent
pixels and the alpha channel, LSB matching in synthetic images and LSB
replacement (the WS attack confirmed by AUMP).

The verdict of each image is "Hidden data detected" when a signature, data
or a message is found, which proves that something was hidden, and "Possible
hidden data" for suspicious metadata and for LSB replacement: it is a
statistical estimate, and about 1% of the photographs without a message give
it. With a CSV file as the last argument, the results are also saved there,
and the variable `WORKERS` gives the number of processes.

```bash
$ ./aletheia.py scan sample_images/input/special
animated.gif: Nothing found
double-compression.jpg: Nothing found
eof-mpf.jpg: Nothing found
eof-payload.gif: Hidden data detected: Hidden data found after the end of the image: 187 bytes at offset 823727, ZIP archive (or a ZIP-based document)
eof-payload.jpg: Hidden data detected: Hidden data found after the end of the image: 187 bytes at offset 52964, ZIP archive (or a ZIP-based document)
eof-payload.png: Hidden data detected: Hidden data found after the end of the image: 187 bytes at offset 368751, ZIP archive (or a ZIP-based document)
f5-signature.jpg: Hidden data detected: F5 signature: gd-jpeg comment written by the Java encoder of F5, not by gd/libjpeg
grayscale.jpg: Nothing found
grayscale.png: Nothing found
hpf-hidden-text.png: Nothing found
jpeg-decoded-lsb.png: Nothing found
lsb-flat.png: Possible hidden data: Sequential message found: the first 104873 pixels (40.01% of the image, rows from the top), about 39327 bytes at 1 bit per sample (statistic 372.7, WS 1.00 in the message and -0.00 after it)
lsb-sequential-random.png: Possible hidden data: Sequential message found: the first 2801 pixels (1.07% of the image, rows from the top), about 1050 bytes at 1 bit per sample (statistic 28.7, WS 0.83 in the message and 0.00 after it)
lsb-sequential-text.png: Hidden data detected: text of 17214 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "\n# Aletheia: an open-source toolbox for steganalysis\n[![DOI]..."; Sequential message found: the first 45964 pixels (17.53% of the image, rows from the top), about 17236 bytes at 1 bit per sample (statistic 59.9, WS 0.63 in the message and 0.00 after it)
lsb-short-text.png: Hidden data detected: text of 38 characters (bit 0 of R,G,B, rows from the top, MSB first; layout b1,RGB,rows,msb): "Meet me at the old bridge at midnight."
lsb-zip-header.png: Hidden data detected: ZIP archive (or a ZIP-based document) (154 bytes; bits 1-0 of R,G,B, rows from the top, MSB first; layout b2,RGB,rows,msb, after a header of 3 bytes)
metadata-comment-zip.jpg: Hidden data detected: JPEG comment contains ZIP archive (or a ZIP-based document) (187 bytes)
metadata-text-base64.png: Possible hidden data: PNG text chunk 'Comment' contains a base64/hex-like string of 512 characters (512 bytes)
metadata.jpg: Nothing found
palette.png: Nothing found
rgba.png: Nothing found

Hidden data detected: 8, Possible hidden data: 3, Nothing found: 10, Not checked: 0
Only the quick checks were run: an image without findings may still
contain data hidden by adaptive methods (use auto on it).
```

An image without findings may still contain data hidden by adaptive methods
or in the coefficients of a JPEG, which only the models detect: the images to
look at in detail are analyzed afterwards with **auto** and the other
commands.


<br>
## Structural attacks

Structural attacks are designed to detect algorithms that use the least significant 
bit replacement technique (LSB replacement). This technique is used by 
tools such as [OpenStego](https://www.openstego.com/) or 
[OpenPuff](https://embeddedsw.net/OpenPuff_Steganography_Home.html), among many others.


It belongs to the section:

```bash
  Structural LSB detectors (Statistical attacks to LSB replacement):
  - spa:           Sample Pairs Analysis.
  - rs:            RS attack.
  - ws:            Weighted Stego Attack.
  - triples:       Triples Attack.
  - aump:          AUMP detector.
  - spa-score:     Accuracy of SPA on a set of cover and stego images.
  - ws-score:      Accuracy of WS on a set of cover and stego images.

  JPEG compatibility (uncompressed images that come from a JPEG):
  - jpeg-compatibility: Detect pixels modified after decompressing a JPEG.

  Robust steganography (quantization index modulation):
  - qim-check:     Detect QIM and similar robust embedding (DCT, wavelet, JPEG).

  Synthetic images (graphics, icons, drawings, screenshots):
  - synthetic-check: Detect ±1 changes (LSB matching) in the flat areas.
```

Aletheia implements structural attacks like RS attack, SPA attack, WS attack, etc. 
In the first section we have seen an example of the use of the WS attack. 
Now, we see an example of the SPA attack.



```bash
./aletheia.py spa sample_images/auto/spatial/00084_lsbr.png
Using threshold: 0.05
Hidden data found in channel R 0.321
Hidden data found in channel G 0.441
Hidden data found in channel B 0.443
``` 

As we can see, it finds hidden information in the three channels.

Aletheia also implements the AUMP detector, which besides deciding whether 
there is hidden data estimates the payload:

```bash
$ ./aletheia.py aump sample_images/auto/spatial/00084_lsbr.png
Using threshold: 3
Hidden data found in channel R. Estimated payload: 0.31 (AUMP statistic: 11.126)
Hidden data found in channel G. Estimated payload: 0.34 (AUMP statistic: 12.265)
Hidden data found in channel B. Estimated payload: 0.363 (AUMP statistic: 12.904)
```

The AUMP payload estimate tends to be 10-15% below the real one.

All these attacks reject JPEG images (a message in the LSB of the pixels 
does not survive JPEG compression, and decompressed JPEG images give false 
positives) and palette images.

The **qim-check** command detects robust steganography based on
quantization index modulation (QIM) and its dithered variants, both in
uncompressed images and in JPEG files:

```bash
./aletheia.py qim-check sample_images/qim/spatial/07900_qim-dct.png
Hidden data found: lattice of QIM without dither, delta about 16, in the 8x8 DCT: 15 positions (DCT (0,3), DCT (0,4), DCT (0,5), DCT (1,2), ...; score 26.7)
```

The **auto** command also runs it. It is explained in detail in the article
[Detection of robust steganography (QIM)](/stego/aletheia/current/qim-attack-en/).

In synthetic images (graphics, icons, drawings, diagrams and screenshots),
the **synthetic-check** command finds LSB matching and other ±1 embedding:
their flat areas have exactly one color, and a ±1 change leaves isolated
pixels that no rendering makes. Photographs get no verdict:

```bash
$ ./aletheia.py synthetic-check sample_images/synthetic/screenshot_lsbm-blue.png
Hidden data found: synthetic image with ±1 changes in its flat areas, as LSB matching and other ±1 embedding leave (3.33% isolated pixels at ±1 in flat areas, channel B; threshold 1.2%)
```

The **auto** command also runs it. It is explained in detail in the article
[LSB matching in synthetic images](/stego/aletheia/current/synthetic-attack-en/).

Some tools write a header that can be read: **openstego-check**,
**silenteye-check** and **steghide-check** find the data of OpenStego,
SilentEye and Steghide, which proves that the tool was used and sometimes
gives the message without the password:

```bash
$ ./aletheia.py openstego-check sample_images/tools/openstego.png
Hidden data found: OpenStego (RandomLSB) header, message 'message.txt', 86 bytes, compressed
```

It is explained in the article
[Signatures of steganography tools](/stego/aletheia/current/tool-signatures-en/).

<br>
## Calibration attacks



Calibration attacks are attacks that force recompression of a JPEG image in order 
to obtain a new image with similar statistical properties to those of the 
original *cover* image. Aletheia implements the calibration attack on the F5 
steganography scheme.

It belongs to the section:

```bash
  Calibration attacks to JPEG steganography:
  - calibration:   Calibration attack on F5.
  - double-compression: Detect a previous JPEG compression.
```

This attack can be carried out with a command like the following:

```bash
./aletheia.py f5-sim sample_images/input/jpeg-color/00124.jpg 0.40 f5-0.40
./aletheia.py calibration f5-0.40/00124.jpg
Using threshold: 0.1
Note: beta is the estimated fraction of nonzero AC luminance coefficients
modified by F5, not the payload. A previous JPEG compression is estimated
and compensated, but recompressed images can still give false positives.

Hidden data found. Modified nonzero AC coefficients (beta): 0.213
```

A previous JPEG compression can also be detected on its own, with the 
**double-compression** command. It looks for the bumps and gaps that a 
second quantization leaves in the histograms of the DCT coefficients, and 
when it finds them it estimates the quality of the first compression:

```bash
$ ./aletheia.py double-compression sample_images/input/special/double-compression.jpg
Using threshold: 0.09
Double compression detected (statistic 1.0). Estimated first quality: 73
```

This image was compressed with quality 75 and saved again with quality 90. 
The detector is reliable when the second compression has a similar or 
higher quality than the first (as F5 does, with quality 80 by default), but 
it does not detect a recompression with the same quality or with a lower 
one.

The measured performance of the calibration attack, the double compression 
detector and the structural attacks is in 
[README-ATTACKS](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md).

More details about this attack in the article:
- [Practical attack on F5](/stego/aletheia/current/f5-attack-en/).





<br>
## Simulators

To be able to perform experiments and to train models
of *machine / deep learning* it is necessary to have images with
hidden messages. To do this, Aletheia provides multiple steganography scheme 
simulators, which allow us to hide random messages into a set of images.

It belongs to the section:

```bash
  Embedding simulators:
  - lsbr-sim:             LSB replacement simulator.
  - lsbm-sim:             LSB matching simulator.
  - hugo-sim:             HUGO simulator.
  - wow-sim:              WOW simulator.
  - s-uniward-sim:        Spatial UNIWARD simulator.
  - s-uniward-color-sim:  Spatial UNIWARD color simulator.
  - j-uniward-sim:        JPEG UNIWARD simulator.
  - j-uniward-color-sim:  JPEG UNIWARD color simulator.
  - j-mipod-sim:          JPEG MiPOD simulator.
  - j-mipod-color-sim:    JPEG MiPOD color simulator.
  - hill-sim:             HILL simulator.
  - hill-color-sim:       HILL color simulator.
  - ebs-sim:              EBS simulator.
  - ebs-color-sim:        EBS color simulator.
  - ued-sim:              UED simulator.
  - ued-color-sim:        UED color simulator.
  - nsf5-sim:             nsF5 simulator.
  - nsf5-color-sim:       nsF5 color simulator.
  - steghide-sim:         Steghide simulator.
  - outguess-sim:         Outguess simulator.
  - steganogan-sim:       SteganoGAN simulator.
  - f5-sim:               F5 simulator.
  - qim-dct-sim:          QIM simulator (DCT, robust).
  - qim-dct-dither-sim:   Dither modulation simulator (DCT, robust).
  - dc-qim-dct-sim:       Distortion-compensated QIM simulator (DCT, robust).
  - stdm-dct-sim:         Spread transform dither modulation simulator (DCT, robust).
  - qim-dwt-sim:          QIM simulator (Haar wavelet, robust).
  - qim-jpeg-sim:         QIM simulator (JPEG coefficients, robust).
  - qim-jpeg-dither-sim:  Dither modulation simulator (JPEG coefficients, robust).
  - dc-qim-jpeg-sim:      Distortion-compensated QIM simulator (JPEG coefficients, robust).
  - stdm-jpeg-sim:        Spread transform dither modulation simulator (JPEG coefficients, robust).
```

In the following example we hide random messages using the
LSB matching steganography technique. The size of
these messages is approximately 20% of the total number
of pixels.

```bash
./aletheia.py lsbm-sim cover_image_dir/ 0.2 stego_image_dir/
```

This command will hide a random message in the images into **cover_image_dir** and 
save them into the **stego_image_dir** folder.

You can also specify the payload in a range of values.
For example, to hide messages of a random size between 5% and 40% of the image 
size, we can run the following command:

```bash
./aletheia.py lsbm-sim cover_image_dir/ 0.05-0.40 stego_image_dir/
```



<br>
## Machine/Deep Learning based steganalysis


The tools used to create and use machine/deep learning models belong
the following two sections:



```bash
  Feature extractors:
  - srm:           Full Spatial Rich Models.
  - srmq1:         Spatial Rich Models with fixed quantization q=1c.
  - scrmq1:        Spatial Color Rich Models with fixed quantization q=1c.
  - gfr:           JPEG steganalysis with 2D Gabor Filters.
  - dctr:          JPEG Low complexity features extracted from DCT residuals.
```
   
```bash
  ML-based steganalysis:
  - split-sets:            Prepare sets for training and testing.
  - split-sets-dci:        Prepare sets for training and testing (DCI).
  - create-actors:         Prepare actors for training and testing.
  - srnet:                 Train a model with SRNet.
  - srnet-score:           Score with SRNet.
  - srnet-predict:         Predict with SRNet.
  - effnetb0:              Train a model with EfficientNet B0.
  - effnetb0-score:        Score with EfficientNet B0.
  - effnetb0-predict:      Predict with EfficientNet B0.
  - srnet-shift:           Train SRNet with cyclic-shift augmentation.
  - srnet-shift-pairs:     Train SRNet with shifts and cover/stego pairs.
  - srnet-shift-score:     Score with the shift-augmented SRNet.
  - srnet-shift-predict:   Predict with the shift-augmented SRNet.
  - effnetb0-shift:        Train EfficientNet B0 with cyclic-shift augmentation.
  - effnetb0-shift-score:  Score with the shift-augmented EfficientNet B0.
  - effnetb0-shift-predict: Predict with the shift-augmented EfficientNet B0.
  - effnetb0-dci-score:    DCI Score with EfficientNet B0.
  - effnetb0-dci-predict:  DCI Prediction with EfficientNet B0.
  - e4s:                   Train Ensemble Classifiers for Steganalysis.
  - e4s-predict:           Predict using EC.
  - actor-predict-fea:     Predict features for an actor.
  - actors-predict-fea:    Predict features for a set of actors.
```

Traditional machine learning is done in two steps. First, some features are 
extracted from the images, for which the commands in the *Feature extractors* 
section are used. A classifier is then trained and used to make predictions. 
However, this approach has become obsolete due to deep learning, much more
accurate. That is why we do not go into details.
The reader can explore the commands by himself, as they follow the usual dynamics
of Aletheia's commands.


Regarding the use of deep learning, the prediction using pretrained models 
provided by Aletheia is detailed in the following articles:

- [Practical attack on Steghide](/stego/aletheia/current/steghide-attack-en/).
- [Practical attack on F5](/stego/aletheia/current/f5-attack-en/).



<br>
## Bruteforce attacks

Aletheia implements brute force attacks on different steganography tools. 
This can be useful if we know, or suspect, that a specific tool has been used 
and we want to obtain the password and the hidden message.


It belongs to the section:

```bash
  Find password by brute force using a list of passwords:
  - brute-force-f5:            Brute force a password using F5
  - brute-force-steghide:      Brute force a password using StegHide
  - brute-force-outguess:      Brute force a password using Outguess
  - brute-force-openstego:     Brute force a password using OpenStego
  - brute-force-generic:       Generic tool for finding the password using a command
```

We can carry out attacks on different steganography tools.
Here, we are going to see only two attacks, as they are all similar.
Aletheia includes test images for these attacks in 
**sample_images/bruteforce**, together with a small list of passwords.

First, let's see how to carry out an attack on the well-known tool
[OpenStego](https://www.openstego.com/). A message can be hidden in a PNG 
image, protected by password, with a command like the following:

```bash
$ openstego embed -p <password> -mf secret.txt -cf cover.png -sf stego.png
```

Next, we use Aletheia to find the password and extract the message:

```bash
$ ./aletheia.py brute-force-openstego sample_images/bruteforce/openstego-password.png sample_images/bruteforce/passwords.txt
Using 16 processes
Password found: aletheia-test-password
```

Now we are going to attack [Steghide](http://steghide.sourceforge.net/).
A message can be hidden in a JPEG image with:

```bash
$ steghide embed -cf cover.jpg -sf stego.jpg -ef secret.txt -p <password>
```

And we use Aletheia to find the password:

```bash
$ ./aletheia.py brute-force-steghide sample_images/bruteforce/steghide-password.jpg sample_images/bruteforce/passwords.txt
Using 16 processes
Password found: aletheia-test-password
```



<br>
## Other tools

Finally, there is a set of commands that can be used for various unrelated tasks. 
All of them are grouped in the last section:


```bash
  Tools:
  - hpf:                   High-pass filter.
  - print-diffs:           Differences between two images.
  - print-dct-diffs:       Differences between the DCT coefficients of two JPEG images.
  - print-pixels:          Print a range of pixels.
  - print-coeffs:          Print a range of JPEG coefficients.
  - rm-alpha:              Opacity of the alpha channel to 255.
  - plot-histogram:        Plot histogram.
  - plot-dct-histogram:    Plot DCT histogram.
  - bit-planes:            Save the bit planes of each channel as images.
  - eof-check:             Detect data after the end of the image.
  - metadata-check:        Detect suspicious metadata and encoder signatures.
  - eof-extract:           Extract the data after EOF.
  - lsb-check:             Detect messages written sequentially in the LSBs.
  - lsb-extract:           Extract a message found by lsb-check.
  - transparency-check:    Detect data hidden in transparent pixels and in the alpha channel.
  - transparency-extract:  Extract the data of the transparent pixels.
  - print-metadata:        Print Exif metadata.
  - download-external:     Download all the external code (Octave, F5, e4s).
```

The **bit-planes**, **eof-check**, **metadata-check**, **eof-extract**, 
**lsb-check**, **lsb-extract** and **print-metadata** commands are explained in the 
[quick checks](#quick-checks-appended-data-metadata-and-bit-planes) section 
and in the article about [stego-puzzles](/stego/aletheia/current/stego-puzzles-en/).
The **transparency-check** and **transparency-extract** commands are
explained in the article about [data hidden in the transparent pixels and in the alpha channel](/stego/aletheia/current/transparency-attack-en/).
The **download-external** command downloads all the external code that some 
commands need (Octave code, F5 and e4s), after accepting its licenses.

We will not explain the rest of these commands. Just to mention, the two most interesting 
commands are **print-diffs** and **print-dct-diffs**. These commands allow us 
to see the differences between an image and the same image containing
a hidden message. This is very useful when we are analyzing a 
steganography tool and we do not know exactly what it does.


The reader can explore the remaining commands, as they are simple and work 
as usual.
