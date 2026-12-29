---
layout: page
title: Blog
subtitle: "" 
noindex: true
meta-title: "Blog"
meta-description: "Artículos sobre esteganografía y estegoanálisis"
lang-suffix: "-es"
canonical: "/resources-es/"
sitemap: false
---

<style>
   .todo {
        display: none;
   }
</style>


<center style='margin-bottom:30px'>
[ &nbsp; <a href='#esteganografía'>Esteganografía</a> &nbsp;
| &nbsp; <a href='#estegoanálisis'>Estegoanálisis</a> &nbsp; ]
</center>


<div style='margin-bottom:50px'></div>


## Esteganografía
<hr style='border:1px solid #ccc'>

### Introducción:
- [Preguntas frecuentes sobre esteganografía](/stego/intro/faq-es/).
- [Herramientas de esteganografía](/stego/intro/tools-es/).
- [Comparativa de herramientas de esteganografía en imágenes](/stego/aletheia/current/tool-comparison-es/).
- [Esteganografía en texto con ChatGPT](/stego/text/chatgpt-es/).
- [Esteganografía LSB en imágenes y audio](/stego/intro/lsb-es/).
- Esteganografía F5.
- Esteganografía Steghide.
- Esteganografía LSB en vídeo.
- Esteganografía LSB en MP3.
- Esteganografía en texto.
- Esteganografía robusta.
- Esteganografía reversible.

<h3 class='todo'>Historia:</h3>
- Orígenes de la esteganografía.
- Tritemio y la Steganographia.
- Esteganografía en la primera guerra mundial.
- Esteganografía en la segunda guerra mundial.
- Esteganografía en la guerra fría.


<h3 class='todo'>Esteganografía robusta en imágenes:</h3>
- Esteganogragía robusta en imágenes mediante QIM.
- Esteganografía en imágenes para Whatsapp.
- Esteganografía en imágenes para Twitter/X.
- Esteganografía en imágenes para Linkedin.
- Esteganografía en imágenes para Facebook.
- Esteganografía en imágenes para Instagram.


<h3 class='todo'>Esteganografía con HStego:</h3>
- Introducción a HStego.
- HStego como módulo Python.
- Detalles técnicos de HStego I: mapas de bits.
- Detalles técnicos de HStego II: JPEG.
- Detalles técnicos de HStego III: Incrustación.

<h3 class='todo'>Esteganografía en redes sociales:</h3>
- Esteganografía mediante interacciones: likes, retweets, etc.
 

### Codificación del mensaje:
- [Códigos de Hamming binarios en esteganografía](/stego/codes/binary-hamming-es/).
- [Códigos de Hamming ternarios en esteganografía](/stego/codes/ternary-hamming-es/).


<h3 class='todo'>Funciones de coste:</h3>
- Funciones de coste para imágenes bitmap.
- Funciones de coste para imágenes JPEG.
- Polarización de costes.


<br>
## Estegoanálisis
<hr style='border:1px solid #ccc'>

### Estegoanálisis práctico con Aletheia:
- [Introducción al estegoanálisis con Aletheia](/stego/aletheia/current/intro-es/).
- [Cómo identificar el esquema de esteganografía](/stego/aletheia/current/identify-es/).
- [Ataque práctico a Steghide](/stego/aletheia/current/steghide-attack-es/).
- [Ataque práctico a F5](/stego/aletheia/current/f5-attack-es/).
- [Ataque práctico a esquemas LSB replacement: OpenStego y OpenPuff](/stego/aletheia/current/lsbr-attack-es/).
- [Detección de esteganografía robusta (QIM)](/stego/aletheia/current/qim-attack-es/).
- [Datos ocultos en los píxeles transparentes y en el canal alfa](/stego/aletheia/current/transparency-attack-es/).
- [LSB matching en imágenes sintéticas](/stego/aletheia/current/synthetic-attack-es/).
- [Firmas de herramientas de esteganografía](/stego/aletheia/current/tool-signatures-es/).
- [Resolución de stego-puzzles con Aletheia](/stego/aletheia/current/stego-puzzles-es/).
- [Entrenamiento de modelos para Aletheia](/stego/aletheia/current/training-es/).
- Comparación de funciones de coste para esteganografía en imágenes.

<h3 class='todo'>Ataques teóricos:</h3>
- Ataques de calibración a imágenes JPEG.
- Ataques estructurales a LSB replacement.
- JPEG Compatibility Attacks (JCA).



<hr>

<br><br>


<script>
var listItems = document.querySelectorAll('li');
listItems.forEach(function(item) {
    if (!item.querySelector('a')) {
        item.classList.add('todo');
    }
});
</script>

