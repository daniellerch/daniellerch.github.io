---
layout: page
title: Bienvenida
subtitle: ""
noindex: false
meta-title: "Daniel Lerch — Esteganografía y estegoanálisis de imágenes"
meta-description: "Investigador en esteganografía y estegoanálisis de imágenes"
lang-suffix: "-es"
alternate-en: "/"
alternate-es: "/index-es/"
---

<section class="home-intro">
  <p>¡Bienvenido! Mi nombre es Daniel Lerch y este sitio está dedicado a la esteganografía y el estegoanálisis: el estudio de cómo ocultar información y detectar su presencia.</p>

  <figure class="home-stego-demo">
    <div class="home-image-pair">
      <div>
        <img src="/images/hns_peppers.jpg" alt="Imagen A: pimientos">
        <span>Cover image</span>
      </div>
      <div>
        <img src="/images/hns_peppers_stego.jpg" alt="Imagen B: pimientos con información oculta">
        <span>Stego image</span>
      </div>
    </div>
  </figure>

  <p>Las imágenes anteriores parecen idénticas, pero una contiene información oculta. Esto ilustra el problema central de la esteganografía y el estegoanálisis de imágenes: cómo ocultar información sin revelar su presencia y cómo detectar las trazas que puede dejar.</p>

  <p>Empieza por las páginas de referencia sobre <a href="/image-steganography-es/">esteganografía en imágenes</a> y <a href="/image-steganalysis-es/">estegoanálisis en imágenes</a> para una visión general de técnicas, herramientas, payload, formatos y detectabilidad.</p>
</section>

<section class="home-work" aria-labelledby="explore">
  <h2 id="explore">Explora</h2>

  <article class="home-work-item">
    <h3>Esteganografía en imágenes</h3>
    <p>Una introducción práctica a métodos espaciales, incrustación en JPEG, esteganografía adaptativa, límites de payload y herramientas para ocultar información en imágenes.</p>
    <a href="/image-steganography-es/">Leer la guía <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>Estegoanálisis en imágenes</h3>
    <p>Una referencia sobre detección de mensajes ocultos en imágenes, desde ataques LSB hasta estegoanálisis JPEG, aprendizaje automático y Cover Source Mismatch.</p>
    <a href="/image-steganalysis-es/">Leer la guía <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>StegoRank</h3>
    <p>Seguimiento del estado actual de las técnicas y herramientas de esteganografía en imágenes, con especial atención a cómo de detectables son frente al estegoanálisis práctico.</p>
    <a href="/stegorank-es/">Explorar StegoRank <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>StegoLab</h3>
    <p>Implementaciones de investigación y herramientas prácticas para esteganografía, estegoanálisis y <i>watermarking</i>. Incluye <a href="https://github.com/daniellerch/aletheia">Aletheia</a>, una herramienta libre para detectar mensajes ocultos en imágenes, y <a href="https://github.com/daniellerch/hstego">HStego</a>, una herramienta para ocultar información en imágenes de mapa de bits y JPEG.</p>
    <a href="/stegolab-es/">Explorar StegoLab <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>StegoScan</h3>
    <p>Estegoanálisis gratuito en el navegador. Analiza una imagen, o una carpeta de imágenes, y estima si contienen un mensaje oculto, con los métodos de Aletheia y sin instalar nada. Las imágenes no salen de tu dispositivo.</p>
    <a href="https://stegoscan.com/">Abrir StegoScan <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>HStego</h3>
    <p>Esteganografía gratuita en el navegador. Oculta un texto o un archivo en una imagen PNG o JPEG con una contraseña, de forma difícil de detectar, y extráelo después. Compatible con HStego para escritorio; las imágenes no salen de tu dispositivo.</p>
    <a href="https://hstego.com/">Abrir HStego <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>StegoApp</h3>
    <p>Oculta mensajes en imágenes que se comparten en redes sociales, con un método robusto. Funciona en el navegador; las imágenes no salen de tu dispositivo.</p>
    <a href="https://stego.app/">Abrir StegoApp <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>Invisible Marks</h3>
    <p>Marcas de agua invisibles gratuitas para imágenes, PDF y vídeo. Da a cada destinatario su propia copia marcada y comprueba después de quién es una copia filtrada. Los archivos se procesan en el navegador.</p>
    <a href="https://invisible-marks.com/">Abrir Invisible Marks <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>Image Sanitizer</h3>
    <p>Herramienta gratuita para ver y eliminar lo que una imagen lleva además de la foto: ubicación GPS, datos de la cámara y del software, comentarios, archivos añadidos al final y mensajes ocultos con esteganografía. Las imágenes no salen de tu dispositivo.</p>
    <a href="https://sanitizer.stegolabs.com/">Abrir Image Sanitizer <span aria-hidden="true">→</span></a>
  </article>

  <article class="home-work-item">
    <h3>Publications</h3>
    <p>Mis artículos científicos, preprints y materiales relacionados con investigación en esteganografía, estegoanálisis, <i>watermarking</i> y seguridad de la información.</p>
    <a href="/papers-es/">Ver publicaciones <span aria-hidden="true">→</span></a>
  </article>
</section>
