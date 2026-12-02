---
layout: page
title: Practical attack on F5
subtitle: "" 
noindex: false
comments: false
meta-title: "Practical attack on F5"
meta-description: "Blog post about the detection of JPEG images embedded with F5, using the Aletheia steganalysis tool"
meta-keywords: "steganography, steganalysis, images"
lang-suffix: "-en"
comments: false
---

<center style='margin-bottom:30px'>Aletheia <a href='https://github.com/daniellerch/aletheia'>current version</a></center>

> This article refers to the current version of Aletheia (master branch). The documentation for Aletheia v0.3 is available [here](/stego/aletheia/v03/f5-attack-en/).

> In this article we are going to talk about how to detect the steganography 
> scheme for **JPEG images** known as **F5**. To do this, we are going to 
> use the steganalysis tool [Aletheia](https://github.com/daniellerch/aletheia).

<div class='menu'></div>

1. [How F5 and nsF5 work](#how-f5-and-nsf5-work)
2. [Initial exploration](#initial-exploration)
3. [Calibration attack](#calibration-attack)
4. [Steganalysis with Deep Learning](#steganalysis-with-deep-learning)
5. [Can we trust the model?](#can-we-trust-the-model)
6. [References](#references)


<br>
## How F5 and nsF5 work?

**F5** [ [1](#references) ] is an algorithm for hiding information 
in JPEG images. Unlike previous methods, like 
[JSteg](https://github.com/daniellerch/stego-collection/tree/master/jsteg),
F5 does not modify the DCT coefficient histogram as much, so it is able 
to avoid the statistical attacks that existed when it was published.

To hide information, F5 decreases the absolute value of the coefficients: 
it subtracts 1 from the coefficients with a positive value and adds 1 to 
the coefficients with a negative value. 
The coefficients with a zero value are not modified, as this would alter 
the statistic of the image significantly.


This way of hiding information introduces a communication problem.
The receiver will extract the message by reading the LSB of the 
nonzero coefficients, since the zeros are not used. But if when 
modifying a coefficient with value 1 or -1, it has become zero, 
the receiver would lose that bit. 
The solution used by F5, when this situation occurs, is to hide the 
same bit in the next coefficient again. While this solves the 
communication problem, it considerably increases the number of 
modified coefficients. As a consequence, the capacity is reduced.
This problem is known as *shrinkage*. 


On the other hand, F5 uses *matrix embedding* techniques to hide 
the information. This allows it to hide the same amount of data with 
fewer changes to the image.

The original implementation of F5 is written in Java and can be 
easily found on the Internet, although there is no official 
repository. A copy can be downloaded 
[here](https://github.com/daniellerch/stego-collection/tree/master/F5).

This implementation is used by different tools. Perhaps one of the 
most popular is 
[Stegosuite](https://github.com/daniellerch/stego-collection/tree/master/stegosuite).


Let's see an example about how to use the Java implementation of F5. 
First we download a test image:





```bash
wget http://links.uwaterloo.ca/Repository/TIF/lena3.tif
convert lena3.tif -quality 100 lena3.jpg
```
And then we hide a message:

```bash
echo "My secret data" > secret.txt
java Embed -e secret.txt lena3.jpg lena3_f5.jpg 
```

> NOTE: With Java 9 or later, F5 needs the option 
> `--add-exports=java.base/sun.security.provider=ALL-UNNAMED` 
> (Aletheia adds it automatically). F5 also compresses the image again, 
> with quality 80 unless another quality is given with `-q`.

<br>
The name **nsF5** [[2](#references)] comes from *non shrinkage F5*. 
This algorithm uses **WPC** or *Wet Paper codes* techniques to hide 
information. These techniques allow data to be hidden by marking 
certain coefficients as "non-modifiable", in a transparent way for 
the receiver. This solves the *shrinkage* problem without reducing
the capacity. That is, even if new zeros are generated from 
coefficients with a value of 1 or -1, the receiver will be able to 
read the message.

From the point of view of the modifications made to the image, 
F5 and nsF5 are equivalent. So the same techniques used to detect 
nsF5 allow us to detect F5. However, for the same number of 
modifications, nsF5 can hide more information than F5.

Aletheia implements an nsF5 simulator, so we can generate a test image 
with the following command:



```bash
./aletheia.py nsf5-color-sim lena3.jpg 0.2 nsf5 
```

> NOTE: In the previous command 0.2 corresponds to the *payload*, 
> that is, we are hiding 0.2 bits per nonzero AC coefficient. The same 
> definition is used by the **f5-sim** simulator and by the other JPEG 
> simulators.

With a cover image and its corresponding stego image we can use 
Aletheia to see the type of modifications that are made. We do
this with the command "print-dct-diffs".

> NOTE: Most of the command output has been suppressed



```bash
./aletheia.py print-dct-diffs lena3.jpg nsf5/lena3.jpg 

Channel 0:
[(-8.0, -7.0, 1.0), (1.0, 0.0, -1.0), (2.0, 1.0, -1.0), ...]
[(1.0, 0.0, -1.0), (2.0, 1.0, -1.0), (40.0, 39.0, -1.0), ...]
[(2.0, 1.0, -1.0), (1.0, 0.0, -1.0), (-1.0, 0.0, 1.0), ...]
[(-1.0, 0.0, 1.0), (2.0, 1.0, -1.0), (-1.0, 0.0, 1.0), ...]
[(-1.0, 0.0, 1.0), (1.0, 0.0, -1.0), (-1.0, 0.0, 1.0), ...]
[(1.0, 0.0, -1.0), (-1.0, 0.0, 1.0), (-1.0, 0.0, 1.0), ...]
[(-1.0, 0.0, 1.0), (1.0, 0.0, -1.0), (-5.0, -4.0, 1.0), ...]
[(2.0, 1.0, -1.0), (-1.0, 0.0, 1.0), (-1.0, 0.0, 1.0), ...]
[(3.0, 2.0, -1.0), (-22.0, -21.0, 1.0), (9.0, 8.0, -1.0), ...]

...

Common DCT coefficients frequency variation:

Channel 0:
-3: -52
-2: -61
-1: -435
+0: 1189
+1: -417
+2: -94
+3: -37
...
```
In the first part of Aletheia's output we can see how the coefficients 
change. Information is displayed in triplets of values. The first value 
of the triplet corresponds to the original value of the coefficient, 
the second corresponds to the value of the modified coefficient and the 
third to the difference between the two. Thus, we can see how negative 
values always increase and positive values always decrease, that is, 
their absolute value always decreases. We can also 
see that there is no case in which a zero is modified.

In the second part of Aletheia's output we see a summary of the variation 
in the frequency of the central DCT coefficients. As we can see, the number 
of coefficients with value zero increases while the number of coefficients 
with values 1 and -1 decreases. This is the main attack vector in the 
calibration attack, which we will see later.



<br>
## Initial exploration

For the following experiments we will use the images in the folders 
**actors/A1** and **actors/A3** of Aletheia. Actor A1 is an innocent 
actor, that is, an actor who is not using steganography. Actor A3 is 
a guilty actor using steganography. And conveniently, 
he uses the nsF5 steganography algorithm.

In both cases, we can start with an automatic exploration using Aletheia's 
"auto" parameter.


Let's run the command for actor A1.


```bash
$ ./aletheia.py auto actors/A1

                      F5^    Steghide      nsF5          J-UNIWARD *
-----------------------------------------------------------------------
10.jpg                 0.1     0.0  (1.0)    0.4  (0.7)    0.1  (0.9)
4.jpg                  0.0     0.0  (1.0)    0.1  (1.0)    0.4  (0.8)
2.jpg                  0.0     0.0  (1.0)    0.3  (0.9)    0.3  (0.5)
8.jpg                  0.0     0.0  (1.0)   [0.7] (0.7)    0.5  (0.8)
6.jpg                  0.0     0.0  (1.0)    0.4  (0.8)    0.4  (0.7)
5.jpg                  0.0     0.1  (1.0)    0.2  (1.0)   [0.7] (0.7)
3.jpg                  0.1     0.0  (1.0)    0.3  (1.0)    0.3  (0.9)
7.jpg                  0.0     0.0  (0.8)    0.3  (0.9)   [0.6] (0.7)
9.jpg                  0.0     0.0  (1.0)    0.3  (0.9)   [0.5] (0.7)
1.jpg                  0.0     0.0  (1.0)    0.1  (1.0)    0.1  (0.8)

Data after the end of the image: none
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  Instead of the probability: in LSBR the estimated payload (WS; '-' if
    the image does not fit the attack), and in F5 the calibration beta
    (modified nonzero AC coefficients, from 0.10).
```

We see that only one image appears as stego for nsF5. In this case it is a 
false positive. There are also some false positives for the J-UNIWARD algorithm.



Now, let's run the command for actor A3.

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
Metadata: nothing suspicious

 *  Probability of steganographic content using the indicated method
    (shown at most as 0.9).
( ) Accuracy (confidence) of the results using the DCI-SI technique.
 ^  Instead of the probability: in LSBR the estimated payload (WS; '-' if
    the image does not fit the attack), and in F5 the calibration beta
    (modified nonzero AC coefficients, from 0.10).
```

We see that almost all the images are positive for nsF5. The F5 column 
(the calibration attack) only marks one image: the payloads of this actor 
are small for that attack, which we will see later. It should 
be noted that different methods can use similar techniques, so it 
is common to obtain positives with different steganography algorithms.

The **auto** command allows us to do an initial exploration to get
some information about the images. Is steganography likely to be used? 
And in that case, which algorithms are most likely to be used?





<br>
### The signature of the F5 tool

The **metadata-check** command, which **auto** also runs ("Metadata" line), 
looks for the signature that the F5 tool of Westfeld leaves in the file: 
a comment of the gd library ("CREATOR: gd-jpeg v1.0") written by the Java 
encoder of F5, whose file structure is different from that of gd 
(libjpeg). The images of actor A3 do not have it, because they were 
created with the nsF5 simulator of Aletheia and not with the F5 tool. In 
the sample images of Aletheia, it finds the two images created with F5:

```bash
$ ./aletheia.py metadata-check sample_images/auto/jpeg
00084_cover.jpg: No suspicious metadata
00084_jpeg-coeff.jpg: No suspicious metadata
00084_steghide.jpg: No suspicious metadata
00124_cover.jpg: No suspicious metadata
00124_f5.jpg: Hidden data indication: F5 signature: gd-jpeg comment written by the Java encoder of F5, not by gd/libjpeg
00124_jpeg-coeff.jpg: No suspicious metadata
00124_steghide.jpg: No suspicious metadata
00312_cover.jpg: No suspicious metadata
00312_f5.jpg: Hidden data indication: F5 signature: gd-jpeg comment written by the Java encoder of F5, not by gd/libjpeg
00312_jpeg-coeff.jpg: No suspicious metadata
00312_nsf5.jpg: No suspicious metadata
00420_cover.jpg: No suspicious metadata
00420_jpeg-coeff.jpg: No suspicious metadata
00420_nsf5.jpg: No suspicious metadata
00604_cover.jpg: No suspicious metadata
00604_jpeg-coeff.jpg: No suspicious metadata
00604_juniw.jpg: No suspicious metadata
00759_cover.jpg: No suspicious metadata
00759_jpeg-coeff.jpg: No suspicious metadata
00759_juniw.jpg: No suspicious metadata
```

When it finds this signature, the result is conclusive: the image has been 
saved by the F5 tool, whatever the payload. Other implementations of F5, 
such as the simulator of Aletheia, do not leave it, and saving the image 
again with another program usually removes the comment, so its absence 
does not prove anything.


<br>
## Calibration attack

When an uncompressed image represented as a bitmap is compressed to JPEG, 
the original image is divided into 8x8 blocks, to which a discrete cosine transform or 
[DCT](https://en.wikipedia.org/wiki/Discrete_cosine_transform)
is applied. Specially designed quantization matrices are applied to the 
DCT coefficients obtained to eliminate certain values with reduced visual 
impact, which generates many coefficients with zero value. This information 
is stored in the JPEG file and is used to generate the bitmap again when 
the image is displayed.

The calibration technique consists of decompressing the image to a bitmap, 
removing some rows and columns from the beginning (1-4), and compressing 
it again with JPEG. This forces the compression process to choose different 
8x8 blocks, so the new JPEG image may have a statistic more similar to the
original image than the stego image.

The idea of this process is to take the image we want to analyze, create 
another image through calibration and compare its statistics. If it is 
similar, it is that the analyzed image was cover. If it is very different, 
it is that the original image was stego.

This technique does not work for all types of JPEG steganography, but it 
does allow a very powerful attack against F5. The idea of this attack is 
to calculate the relationship between the number of ones and minus ones 
with respect to the number of zeros, Which, as we have seen previously, 
varied significantly. Details on the attack can be found in the article 
*Steganalysis of JPEG Images: Breaking the F5 Algorithm* [[3](#references)].

Aletheia implements this attack. Let's see an example.

First we create an F5 stego image with the F5 simulator of Aletheia, from one of
the JPEG images included with Aletheia (quality 75), hiding 0.40 bits per
nonzero AC coefficient:

```bash
./aletheia.py f5-sim sample_images/input/jpeg-color/00124.jpg 0.40 f5-0.40
```

Then we run the attack:

```bash
./aletheia.py calibration f5-0.40/00124.jpg
Using threshold: 0.1
Note: beta is the estimated fraction of nonzero AC luminance coefficients
modified by F5, not the payload. A previous JPEG compression is estimated
and compensated, but recompressed images can still give false positives.

Hidden data found. Modified nonzero AC coefficients (beta): 0.213
```

The result is *beta*, the estimated fraction of nonzero AC coefficients of 
the luminance modified by the embedding. It is not the payload. Aletheia 
reports hidden data when beta is above 0.10 (the threshold can be given 
as a second argument). With this threshold, 4% of 300 ALASKA2 covers and 
6% of the same covers recompressed with quality 80 are reported as F5. With 
F5 at its default quality 80, it detects about 70% of the images with 0.2 
bits per nonzero AC coefficient and more than 90% with 0.4, and small 
payloads are hard to detect, as the following examples show. The measured 
results are in [README-ATTACKS](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md).

If a JPEG image is saved again as JPEG (double compression), a simple 
calibration does not reproduce its statistics and beta can be high without 
any hidden message. This is also the usual case with F5, which always 
recompresses the image. Aletheia applies the correction proposed in the 
same paper: it estimates the quality of the first compression, reproduces 
the double compression in the calibrated image and reports the estimated 
first quality. For example, for ALASKA2 covers of quality 75 saved again 
with quality 80 without any message, the median beta drops from 0.15 to 
0.00. Some recompressed images can still give false positives.

In the example above, the detection was successful, although when the amount 
of hidden information is small, it is not very reliable. Let's see the 
following examples with lower payloads (0.20 and 0.10). The message is
random, so the values change slightly from one run to another:

```bash
./aletheia.py f5-sim sample_images/input/jpeg-color/00124.jpg 0.20 f5-0.20
./aletheia.py f5-sim sample_images/input/jpeg-color/00124.jpg 0.10 f5-0.10
```

```bash
./aletheia.py calibration f5-0.20/00124.jpg
Using threshold: 0.1
Note: beta is the estimated fraction of nonzero AC luminance coefficients
modified by F5, not the payload. A previous JPEG compression is estimated
and compensated, but recompressed images can still give false positives.

No hidden data found. beta: 0.078
```

```bash
./aletheia.py calibration f5-0.10/00124.jpg
Using threshold: 0.1
Note: beta is the estimated fraction of nonzero AC luminance coefficients
modified by F5, not the payload. A previous JPEG compression is estimated
and compensated, but recompressed images can still give false positives.

No hidden data found. beta: 0.037
```



<br>
## Steganalysis with Deep Learning

If we suspect that a particular steganography method is being used,
we can directly use the appropriate model to make the prediction.

Aletheia has multiple Deep Learning models already trained, waiting 
to be used. For nsF5, we have the model 
**aletheia-models/effnetb0-A-alaska2-nsf5.h5**, 
which uses the neural network EfficientNet B0 [[4](#references)].
There is also a model for F5 (**effnetb0-A-alaska2-f5.h5**).





Let's make a prediction for actor A1:

```bash
./aletheia.py effnetb0-predict actors/A1 aletheia-models/effnetb0-A-alaska2-nsf5.h5 0
...
actors/A1/1.jpg 0.059
actors/A1/10.jpg 0.177
actors/A1/2.jpg 0.23
actors/A1/3.jpg 0.119
actors/A1/4.jpg 0.059
actors/A1/5.jpg 0.116
actors/A1/6.jpg 0.155
actors/A1/7.jpg 0.194
actors/A1/8.jpg 0.528
actors/A1/9.jpg 0.301
```

Let's now make a prediction for actor A3:

```bash
./aletheia.py effnetb0-predict actors/A3 aletheia-models/effnetb0-A-alaska2-nsf5.h5 0
...
actors/A3/1.jpg 0.996
actors/A3/10.jpg 0.085
actors/A3/2.jpg 1.0
actors/A3/3.jpg 0.962
actors/A3/4.jpg 0.77
actors/A3/5.jpg 0.995
actors/A3/6.jpg 0.959
actors/A3/7.jpg 0.217
actors/A3/8.jpg 1.0
actors/A3/9.jpg 0.941
```

As we can see, for those two actors, the results are quite good.




In general, Machine Learning models, and more specifically 
Deep Learning models, are much more accurate than dedicated 
statistical attacks, such as the calibration attack performed above.
However, using these models creates a new problem, which to this day 
is still not solved: the **CSM** or Cover Source Mismatch.
This problem occurs when the images you want 
to analyze have different statistical properties than 
the ones used to train the model. As a consequence, the reliability
of the prediction is greatly reduced.



In the next section, we will use Aletheia's **DCI** [[5](#references)] 
method, which allows us to deal with the CSM.



<br>
## Can we trust the model?

As mentioned in the previous section, the CSM or Cover Source Mismatch 
problem occurs when the images to be analyzed have different statistical 
properties from those used to train the model, considerably reducing the 
reliability of the prediction.

Although attempts have been made to create diverse enough image 
databases to avoid this problem, in practice always appear image sets
with CSM. With this problem in mind, the DCI method was created, which 
allows us to evaluate the reliability of the prediction.

For the DCI method to be applied, the images to be analyzed must come 
from the same actor. If the analyzed images are a mixture of 
images with different statistical properties, the DCI results will not 
be reliable.

You can check the results of some experiments with CSM 
[here](https://github.com/daniellerch/aletheia/blob/master/aletheia-models/README.md),
where you can see how the precision of the model is reduced when there is CSM.
You can also see the predictions made by DCI.


First we are going to see what happens if we use the DCI method with 
the actors A1 and A3, which do not have CSM.






With actor A1:



```bash
$ ./aletheia.py dci nsf5-color-sim actors/A1
...
actors/A1/1.jpg          0
actors/A1/10.jpg         0
actors/A1/2.jpg          0
actors/A1/3.jpg          0
actors/A1/4.jpg          0
actors/A1/5.jpg          0
actors/A1/6.jpg          0
actors/A1/7.jpg          0
actors/A1/8.jpg          1 (inc)
actors/A1/9.jpg          0
DCI prediction score: 0.95
```

We see images marked "inc", which are **inconsistencies** in the 
classification detected by DCI (the results obtained in these predictions 
are not very reliable). We have a DCI prediction of 95%, so the model is 
reliable and, as we can see, almost all images classify as cover.


With actor A3:



```bash
$ ./aletheia.py dci nsf5-color-sim actors/A3
...
actors/A3/1.jpg          1
actors/A3/10.jpg         0
actors/A3/2.jpg          1
actors/A3/3.jpg          1
actors/A3/4.jpg          1
actors/A3/5.jpg          1
actors/A3/6.jpg          1
actors/A3/7.jpg          0
actors/A3/8.jpg          1
actors/A3/9.jpg          1
DCI prediction score: 1.0
```

In this case there are no inconsistencies and the DCI prediction is 100%. 
Almost all images classify as stego.

Let's now see what happens in CSM cases. Now we will use the actors B1 
and B3, which come from the image database **Imagenet**, and as we will 
see, suffers from CSM.

You can check out the different actors provided for testing by Aletheia 
at this [link](https://github.com/daniellerch/aletheia/blob/master/actors/README.md).

Let's start with B1, an innocent actor:


```bash
$ ./aletheia.py dci nsf5-color-sim actors/B1
...
actors/B1/1.jpg          1 (inc)
actors/B1/10.jpg         0 (inc)
actors/B1/2.jpg          1 (inc)
actors/B1/3.jpg          1 (inc)
actors/B1/4.jpg          0 (inc)
actors/B1/5.jpg          1 (inc)
actors/B1/6.jpg          1 (inc)
actors/B1/7.jpg          1 (inc)
actors/B1/8.jpg          0 (inc)
actors/B1/9.jpg          1
DCI prediction score: 0.55
```

For this set of images, the model does not seem very 
reliable and this is indicated by the DCI prediction of 55%.


Now let's see what happens to B3, a guilty actor using nsF5:


```bash
$ ./aletheia.py dci nsf5-color-sim actors/B3
...
actors/B3/1.jpg          1
actors/B3/10.jpg         1 (inc)
actors/B3/2.jpg          1 (inc)
actors/B3/3.jpg          1 (inc)
actors/B3/4.jpg          1
actors/B3/5.jpg          0
actors/B3/6.jpg          1 (inc)
actors/B3/7.jpg          1
actors/B3/8.jpg          1 (inc)
actors/B3/9.jpg          1 (inc)
DCI prediction score: 0.7
```

In this case the DCI prediction is 70%, better than with B1, but with many 
inconsistencies, so the results should be taken with caution.

Faced with this type of scenario, two important questions arise:




#### **What can we do if DCI tells us that the model is unreliable?**
One way to proceed is to improve the model, that is, 
to train a new model with more images. But finding enough images of the 
same type to improve the database is not an easy task. For this reason 
the CSM is one of the most important open problems in steganalysis.

In any case, if we know that the model is not reliable, we can decide 
not to use it, which is always better than obtaining incorrect results 
and not knowing it.

Another option may be to apply the calibration technique explained above, 
which although less reliable, does not have the problem of the CSM, since 
it only uses the image to be analyzed.

As a reference, with F5 at its default quality 80 the calibration attack 
detects about 20-30%, 70% and 95% of the images with payloads of 0.10, 0.20 
and 0.40, with 4-12% of false positives depending on the images (see 
[README-ATTACKS](https://github.com/daniellerch/aletheia/blob/master/README-ATTACKS.md)).
In addition, the F5 tool of Westfeld leaves a signature in the file that 
the **metadata-check** command finds in all the F5 images and in none of 
the covers of those tests. The EfficientNet B0 model for nsF5 
has an accuracy of about **81%** on the ALASKA2 test set. So calibration 
can be a good alternative when the DCI indicates that the model is not 
reliable, especially with large payloads.



#### **What happens when we have few images (<10) of the same actor?**
One option is to try to get more images of the same actor. If it is not 
possible, we can always use the calibration technique, which only needs 
the image to be analyzed.



<br>
## References

1. F5 - A Steganographic Algorithm. Andreas Westfeld. 4th Information Hiding
   Workshop, Pittsburgh, PA, USA, April 25-27, 2001.

2. Statistically undetectable JPEG steganography: Dead ends, challenges, 
   and opportunities. J. Fridrich, T. Pevný, and J. Kodovský. In J. Dittmann 
   and J. Fridrich, editors, Proceedings of the 9th ACM Multimedia & Security 
   Workshop, pages 3-14, Dallas, TX, September 20-21, 2007.

3. Steganalysis of JPEG Images: Breaking the F5 Algorithm, J. Fridrich, M. Goljan and 
   D. Hogea, 5th Information Hiding Workshop, Noordwijkerhout, The Netherlands, 
   7-9 October 2002, pp. 310-323.

4. EfficientNet: Rethinking model scaling for convolutional neural networks. 
   Mingxing Tan and Quoc V Le. In International Conference on Machine Learning, 2019.

5. Detection of Classifier Inconsistencies in Image Steganalysis. Daniel Lerch-Hostalot,
   David Megías. July 2019. Proceedings of the ACM Workshop on Information Hiding and 
   Multimedia Security.






<br>


