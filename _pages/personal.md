---
layout: page
title: Personal
permalink: /personal/
description: Fun facts about me :)	
nav: true
nav_order: 5
---

Outside of my academic work, I enjoy doing hands-on hobbies such as origami folding, journaling, and drawing. I start learning how to watercolor painting lately, and take photos of landscapes whenever I have the chance.

### :jigsaw: Origami Folding

Here are three of my favorite origami designs. I folded them myself, based on the following models:

<style>
  .origami-overlay-container {
    position: relative;
    overflow: hidden;
    border-radius: 0px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  }
  .origami-overlay-image {
    display: block;
    width: 100%;
    height: auto;
    transition: transform 0.3s ease;
  }
  .origami-overlay-container:hover .origami-overlay-image {
    transform: scale(1.02); /* lightly enlarged */
  }
  .origami-overlay-caption {
    position: absolute;
    bottom: 0;
    background: rgba(0, 139, 139, 0.7); /* mint blue + half transparent */
    color: white;
    width: 100%;
    padding: 0.3em 0.5em;
    font-size: 0.75em;
    text-align: center;
    opacity: 0;
    transition: opacity 0.25s ease;
  }
  .origami-overlay-container:hover .origami-overlay-caption {
    opacity: 1;
  }
</style>

<div style="display: flex; gap: 1.5em; justify-content: center; flex-wrap: wrap;">
  <div class="origami-overlay-container" style="width: 220px;">
    <img class="origami-overlay-image" src="/assets/img/personal/origami2_I_heart_cat.jpg" alt="I Heart Cat">
    <div class="origami-overlay-caption">
      Model: I Heart Cat<br>Designer: Michelle Fung
    </div>
  </div>
  <div class="origami-overlay-container" style="width: 220px;">
    <img class="origami-overlay-image" src="/assets/img/personal/origami3_wintertale.jpg" alt="Winter Tale">
    <div class="origami-overlay-caption">
      Model: Winter Tale<br>Designer: Valentina Minayeva
    </div>
  </div>
  <div class="origami-overlay-container" style="width: 220px;">
    <img class="origami-overlay-image" src="/assets/img/personal/origami1_anise.jpg" alt="Anise">
    <div class="origami-overlay-caption">
      Model: Anise<br>Designer: Ekaterina Lukasheva
    </div>
  </div>
</div>

<div style="margin-top: 3em;"></div>


### :art: Watercolor Paintings

I have been enjoying watercolor painting and experimenting with live sketching lately.

<!-- PhotoSwipe CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe.css">

<style>
  /* Main gallery: one painting per row */
  .watercolor-gallery {
    display: grid;
    grid-template-columns: 1fr;
    gap: 28px;
    width: 100%;
    max-width: 650px;
    margin: 1.5em auto;
  }

  .watercolor-entry {
    width: 100%;
    min-width: 0;
  }

  /* First painting: landscape */
  .watercolor-landscape {
    width: 100%;
  }

  /* Second and third paintings: portrait */
  .watercolor-portrait {
    width: 100%;
    max-width: 450px;
    margin: 0 auto;
  }

  /* Interactive animated paintings */
  .watercolor-animated {
    position: relative;
    display: block;
    width: 100%;
    padding: 0;
    border: none;
    background: transparent;
    cursor: pointer;
    overflow: hidden;
    border-radius: 0;
    appearance: none;
  }

  /* Original JPG controls the dimensions */
  .watercolor-still {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0;
  }

  /* MP4 overlays the original JPG */
  .watercolor-motion {
    position: absolute;
    inset: 0;
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
    opacity: 0;
    pointer-events: none;
    border-radius: 0;
  }

  .watercolor-animated.is-playing .watercolor-motion {
    opacity: 1;
  }

  /* Live Photo-style icon */
  .watercolor-motion-icon {
    position: absolute;
    right: 12px;
    bottom: 12px;
    z-index: 2;

    display: flex;
    align-items: center;
    justify-content: center;

    width: 34px;
    height: 34px;

    color: white;
    background: rgba(0, 0, 0, 0.3);
    border-radius: 50%;

    pointer-events: none;
    transition: opacity 0.2s ease;
  }

  .watercolor-motion-icon svg {
    display: block;
  }

  /* Hide icon during playback */
  .watercolor-animated.is-playing .watercolor-motion-icon {
    opacity: 0;
  }

  /* Regular clickable photograph */
  .watercolor-photo {
    display: block;
    width: 100%;
    overflow: hidden;
    border-radius: 0;
  }

  .watercolor-photo img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 0;
  }

  /* Centered location captions */
  .watercolor-caption {
    text-align: center;
    font-size: 0.85em;
    color: var(--global-text-color-light);
    margin: 0.6em 0 0;
  }

  /* Keyboard accessibility */
  .watercolor-animated:focus-visible {
    outline: 2px solid var(--global-theme-color);
    outline-offset: 3px;
  }

  @media (prefers-reduced-motion: reduce) {
    .watercolor-motion {
      display: none;
    }
  }
</style>

<div class="watercolor-gallery" id="watercolor-gallery">

  <!-- 1. Anza-Borrego Desert State Park -->
  <div class="watercolor-entry watercolor-landscape">

    <button
      class="watercolor-animated"
      type="button"
      aria-label="Play Anza-Borrego watercolor animation"
      aria-pressed="false">

      <img
        class="watercolor-still"
        src="/assets/img/personal/IMG_4085.JPG"
        alt="Watercolor painting at Anza-Borrego Desert State Park">

      <video
        class="watercolor-motion"
        muted
        loop
        playsinline
        preload="none">
        <source
          src="/assets/img/personal/IMG_4085.mp4"
          type="video/mp4">
      </video>

      <!-- Live Photo-style icon -->
      <span class="watercolor-motion-icon" aria-hidden="true">
        <svg viewBox="0 0 48 48" width="26" height="26">
          <g
            fill="none"
            stroke="currentColor"
            stroke-width="2.6"
            stroke-linecap="round">

            <circle cx="24" cy="24" r="6"/>

            <path d="M24 10 A14 14 0 0 1 38 24"/>
            <path d="M38 24 A14 14 0 0 1 24 38"/>
            <path d="M24 38 A14 14 0 0 1 10 24"/>
            <path d="M10 24 A14 14 0 0 1 24 10"/>

            <path d="M24 4 A20 20 0 0 1 44 24"/>
            <path d="M44 24 A20 20 0 0 1 24 44"/>
            <path d="M24 44 A20 20 0 0 1 4 24"/>
            <path d="M4 24 A20 20 0 0 1 24 4"/>

          </g>
        </svg>
      </span>

    </button>

    <p class="watercolor-caption">
      Anza-Borrego Desert State Park · Borrego Springs, CA
    </p>

  </div>

  <!-- 2. Myrtle Edwards Park -->
  <div class="watercolor-entry watercolor-portrait">

    <button
      class="watercolor-animated"
      type="button"
      aria-label="Play Myrtle Edwards watercolor animation"
      aria-pressed="false">

      <img
        class="watercolor-still"
        src="/assets/img/personal/IMG_E2015.jpg"
        alt="Watercolor painting at Myrtle Edwards Park">

      <video
        class="watercolor-motion"
        muted
        loop
        playsinline
        preload="none">
        <source
          src="/assets/img/personal/IMG_E2015.mp4"
          type="video/mp4">
      </video>

      <!-- Live Photo-style icon -->
      <span class="watercolor-motion-icon" aria-hidden="true">
        <svg viewBox="0 0 48 48" width="26" height="26">
          <g
            fill="none"
            stroke="currentColor"
            stroke-width="2.6"
            stroke-linecap="round">

            <circle cx="24" cy="24" r="6"/>

            <path d="M24 10 A14 14 0 0 1 38 24"/>
            <path d="M38 24 A14 14 0 0 1 24 38"/>
            <path d="M24 38 A14 14 0 0 1 10 24"/>
            <path d="M10 24 A14 14 0 0 1 24 10"/>

            <path d="M24 4 A20 20 0 0 1 44 24"/>
            <path d="M44 24 A20 20 0 0 1 24 44"/>
            <path d="M24 44 A20 20 0 0 1 4 24"/>
            <path d="M4 24 A20 20 0 0 1 24 4"/>

          </g>
        </svg>
      </span>

    </button>

    <p class="watercolor-caption">
      Myrtle Edwards Park · Seattle, WA
    </p>

  </div>

  <!-- 3. Fallen Star, UC San Diego -->
  <div class="watercolor-entry watercolor-portrait">

    <a
      class="watercolor-photo"
      href="/assets/img/personal/IMG_7510.JPG">

      <img
        src="/assets/img/personal/IMG_7510.JPG"
        alt="Watercolor painting of Fallen Star at UC San Diego"
        loading="lazy">

    </a>

    <p class="watercolor-caption">
      Fallen Star · Jacobs Hall - UC San Diego · La Jolla, CA
    </p>

  </div>

</div>

<!-- Hover to animate, tap to toggle -->
<script>
  document.querySelectorAll(
    '#watercolor-gallery .watercolor-animated'
  ).forEach(function (button) {

    const video = button.querySelector('video');

    const hoverSupported = window.matchMedia(
      '(hover: hover) and (pointer: fine)'
    );

    const reducedMotion = window.matchMedia(
      '(prefers-reduced-motion: reduce)'
    );

    let playRequest = 0;

    async function startAnimation() {
      if (reducedMotion.matches) return;

      const request = ++playRequest;

      try {
        await video.play();

        if (request !== playRequest) {
          video.pause();
          return;
        }

        button.classList.add('is-playing');
        button.setAttribute('aria-pressed', 'true');
        button.setAttribute(
          'aria-label',
          'Pause watercolor animation'
        );
      } catch (error) {
        console.error('Watercolor playback failed:', error);
      }
    }

    function stopAnimation() {
      ++playRequest;

      video.pause();

      if (video.readyState > 0) {
        video.currentTime = 0;
      }

      button.classList.remove('is-playing');
      button.setAttribute('aria-pressed', 'false');
      button.setAttribute(
        'aria-label',
        'Play watercolor animation'
      );
    }

    /* Desktop: hover to animate */
    button.addEventListener('mouseenter', function () {
      if (hoverSupported.matches) {
        startAnimation();
      }
    });

    button.addEventListener('mouseleave', function () {
      if (hoverSupported.matches) {
        stopAnimation();
      }
    });

    /* Mobile: tap to toggle
       Keyboard: Enter or Space toggles playback */
    button.addEventListener('click', function (event) {
      if (hoverSupported.matches && event.detail !== 0) {
        return;
      }

      if (video.paused) {
        startAnimation();
      } else {
        stopAnimation();
      }
    });

    /* Pause when leaving the browser tab */
    document.addEventListener('visibilitychange', function () {
      if (document.hidden) {
        stopAnimation();
      }
    });

    /* Respect reduced-motion preferences */
    reducedMotion.addEventListener('change', function (event) {
      if (event.matches) {
        stopAnimation();
      }
    });

  });
</script>

<!-- PhotoSwipe for Fallen Star -->
<script type="module">
  import PhotoSwipeLightbox from
    'https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe-lightbox.esm.min.js';

  const lightbox = new PhotoSwipeLightbox({
    gallery: '#watercolor-gallery',
    children: 'a.watercolor-photo',
    pswpModule: () => import(
        'https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe.esm.min.js'
    )
  });

  lightbox.addFilter('itemData', (itemData) => {
    const img = itemData.element?.querySelector('img');

    if (img?.naturalWidth && img?.naturalHeight) {
      itemData.width = img.naturalWidth;
      itemData.height = img.naturalHeight;
    }

    return itemData;
  });

  lightbox.init();
</script>


### :camera_flash: Photography

In Fall 2026, two of my photographs were selected for *Dream Destinations*, a student photography and digital art exhibition organized by UC San Diego's University Centers and displayed at the Price Center!

<!-- PhotoSwipe CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe.css" />

<style>
  /* Featured photo gallery */
  .featured-gallery {
    display: flex;
    gap: 12px;
    justify-content: center;
    margin: 1.5em 0 0.5em;
  }

  .featured-photo {
    position: relative;
    display: block;
    width: 48%;
    overflow: hidden;
    border-radius: 0px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    cursor: zoom-in;
  }

  .featured-photo img {
    display: block;
    width: 100%;
    height: auto;
    transition: transform 0.3s ease;
  }

  .featured-photo:hover img {
    transform: scale(1.02);
  }

  /* Mint-blue hover caption */
  .featured-photo-caption {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 0.4em 0.5em;
    background: rgba(0, 139, 139, 0.7);
    color: white;
    font-size: 0.75em;
    text-align: center;
    opacity: 0;
    transition: opacity 0.25s ease;
    pointer-events: none;
  }

  .featured-photo:hover .featured-photo-caption,
  .featured-photo:focus-visible .featured-photo-caption {
    opacity: 1;
  }

  /* Regular photography gallery */
  .gallery-photo {
    display: block;
    width: 80%;
    max-width: 900px;
    margin: 0 auto 1.5em;
    overflow: hidden;
    border-radius: 0px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.15);
    cursor: zoom-in;
  }

  .gallery-photo img {
    display: block;
    width: 100%;
    height: auto;
    transition: transform 0.3s ease;
  }

  .gallery-photo:hover img {
    transform: scale(1.02);
  }

  /* Mobile layout */
  @media (max-width: 600px) {
    .featured-gallery {
      flex-direction: column;
      align-items: center;
    }

    .featured-photo,
    .gallery-photo {
      width: 100%;
    }
  }
</style>

<!-- Featured photographs -->
<div id="featured-gallery" class="featured-gallery">

  <!-- Scripps Pier -->
  <a class="featured-photo"
     href="/assets/img/personal/NancyQiu_Scripps_Pier.jpeg"
     data-pswp-width="6000"
     data-pswp-height="4000">

    <img src="/assets/img/personal/Scripps_Pier_PC_Display.jpg"
         alt="Scripps Pier: What one saw after Scrippshenge."
         loading="lazy">

    <span class="featured-photo-caption">
      click to view the original photo
    </span>
  </a>

  <!-- Xmas Town -->
  <a class="featured-photo"
     href="/assets/img/personal/NancyQiu_Xmas_Town.jpeg"
     data-pswp-width="6000"
     data-pswp-height="4000">

    <img src="/assets/img/personal/Xmas_Town_PC_Display.jpg"
         alt="Xmas Town: It is the holiday season again."
         loading="lazy">

    <span class="featured-photo-caption">
      click to view the original photo
    </span>
  </a>

</div>

<p style="text-align: center; font-size: 0.85em; color: var(--global-text-color-light);">
  Dream Destinations · Price Center - UC San Diego  · Fall 2026
</p>

<!-- Other photographs -->
<p>More moments I captured:</p>

<div id="gallery" style="margin: 2em 0;">

  <a class="gallery-photo"
     href="/assets/img/personal/SeattleDSCF0663.jpg"
     data-pswp-width="2048"
     data-pswp-height="1365">
    <img src="/assets/img/personal/SeattleDSCF0663.jpg"
         alt="Seattle landscape"
         loading="lazy">
  </a>

  <a class="gallery-photo"
     href="/assets/img/personal/DSCF0686.jpg"
     data-pswp-width="2048"
     data-pswp-height="1365">
    <img src="/assets/img/personal/DSCF0686.jpg"
         alt="Landscape photograph"
         loading="lazy">
  </a>

  <a class="gallery-photo"
     href="/assets/img/personal/DSCF0172.jpg"
     data-pswp-width="2048"
     data-pswp-height="1365">
    <img src="/assets/img/personal/DSCF0172.jpg"
         alt="Landscape photograph"
         loading="lazy">
  </a>

  <a class="gallery-photo"
     href="/assets/img/personal/DSCF0181.jpg"
     data-pswp-width="2048"
     data-pswp-height="1365">
    <img src="/assets/img/personal/DSCF0181.jpg"
         alt="Landscape photograph"
         loading="lazy">
  </a>

  <a class="gallery-photo"
     href="/assets/img/personal/DSCF0188.jpg"
     data-pswp-width="2048"
     data-pswp-height="1365">
    <img src="/assets/img/personal/DSCF0188.jpg"
         alt="Landscape photograph"
         loading="lazy">
  </a>

</div>

<!-- PhotoSwipe JavaScript -->
<script type="module">
  import PhotoSwipeLightbox from 'https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe-lightbox.esm.min.js';

  const lightbox = new PhotoSwipeLightbox({
    gallery: '#featured-gallery, #gallery',
    children: 'a',
    pswpModule: () => import('https://cdn.jsdelivr.net/npm/photoswipe@5.4.4/dist/photoswipe.esm.min.js')
  });

  lightbox.init();
</script>
