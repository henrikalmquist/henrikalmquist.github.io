<template>
  <section class="adaptive-page">

    <!-- Intro image -->
    <div
      class="adaptive-image adaptive-image--intro"
      :class="{ 'is-ready': imageReady[images[0].src], 'is-failed': introFailed }"
    >
      <figure class="adaptive-photo">
        <img
          :src="images[0].src"
          :alt="images[0].alt"
          fetchpriority="high"
          @load="markImageReady(images[0].src, $event.target)"
          @error="introFailed = true"
        />
        <figcaption
          v-if="imageReady[images[0].src]"
          class="adaptive-legend aaa-display"
          :style="{
            '--legend-position': (images[0].legendPosition ?? 50) + '%',
            '--legend-color': images[0].legendColor || '#ffffff'
          }"
        >
          {{ images[0].legend }}
        </figcaption>
      </figure>

      <div class="adaptive-intro">
        <div class="adaptive-intro__grid">
          <div class="adaptive-intro__content">
            <div class="adaptive-intro__text">
              <p>AAA helps property owners, developers and municipalities unlock the potential of existing buildings and places.</p>

              <p>We identify opportunities for reuse, adaptation and development, combining architectural insight with strategic, economic and environmental thinking to assess scenarios of ways forward.</p>

              <p>Preserving what exists is often the most sustainable choice. As cities evolve and needs change, the challenge is as much about finding the right use as it is about adapting the building.</p>
            </div>
          </div>
        </div>
      </div>

    </div>

    <!-- Remaining images -->
    <div class="adaptive-images">
      <figure
        v-for="image in images.slice(1)"
        :key="image.src"
        class="adaptive-image"
      >
        <img
          :src="image.src"
          :alt="image.alt"
          loading="lazy"
          @load="markImageReady(image.src, $event.target)"
        />

        <figcaption
          v-if="imageReady[image.src]"
          class="adaptive-legend aaa-display"
          :style="{
            '--legend-position': (image.legendPosition ?? 50) + '%',
            '--legend-color': image.legendColor || '#ffffff'
          }"
        >
          {{ image.legend }}
        </figcaption>
      </figure>
    </div>

    <!-- A quiet invitation to begin a conversation -->
    <section class="adaptive-contact" aria-labelledby="adaptive-contact-title">
      <div class="adaptive-contact__content">
        <h2 id="adaptive-contact-title" class="aaa-display">What could your building or place become?</h2>
        <p>Good projects begin before the brief is written. AAA works alongside property owners to explore the future of their buildings, whether or not a project is already in sight.</p>
        <a href="mailto:contact@a-a-a.se">contact@a-a-a.se</a>
      </div>
      <figure class="adaptive-contact__drawing">
        <img
          src="/img/AAA020/AAA020_Vacant_Potential_01.jpg"
          alt="Axonometric drawing exploring new uses and interventions in an existing building"
          loading="lazy"
          decoding="async"
        />
      </figure>
    </section>

  </section>
</template>

<script>
export default {
  name: 'AdaptivePage',

  data() {
    return {
      imageReady: {},
      introFailed: false,
      // Set legendColor to '#000000' for black or '#ffffff' for white.
      images: [
        {
          src: '/img/AAA021/AAA021_02.jpg',
          alt: 'AAA021',
          legend: 'Many of the qualities we seek to create are already there.',
          legendPosition: 78,
          legendColor: '#ffffff'
        },
        {
          src: '/img/AAA021/20250918_131927.jpg',
          alt: 'AAA021',
          legend: 'The way we live and work is rapidly changing. To what extent does our built environment need to adapt?',
          legendPosition: 64,
          legendColor: '#ffffff'
        },
        {
          src: '/img/AAA021/DSCF9587_w.jpg',
          alt: 'AAA021',
          legend: 'Before committing to a single direction, we explore the range of the possible.',
          legendPosition: 79,
          legendColor: '#ffffff'
        },
        {
          src: '/img/AAA024/AAA024_Extending_into_the_Sun_01w.jpg',
          alt: 'AAA024 – Extending into the Sun',
          legend: 'Deciding what to keep / change / add and where new value can emerge – connects the material qualities with the wider ambitions of a building.',
          legendPosition: 60,
          legendColor: '#ffffff'
        }
      ]
    }
  },

  mounted() {
    // Also handle images that were already loaded from the browser cache.
    this.$el.querySelectorAll('.adaptive-image img').forEach((img) => {
      if (img.complete && img.naturalWidth > 0) {
        this.markImageReady(img.getAttribute('src'), img)
      }
    })
  },

  methods: {
    async markImageReady(src, img) {
      if (this.imageReady[src] || !img.naturalWidth) return

      // Wait until the browser has decoded the image, not just downloaded it.
      if (typeof img.decode === 'function') {
        try {
          await img.decode()
        } catch {
          // A loaded image may still be displayable if decode() rejects.
          if (!img.complete || !img.naturalWidth) return
        }
      }

      this.imageReady[src] = true
    }
  }
}
</script>

<style scoped>
.adaptive-page {
  width: 100%;
}

/* Images */

.adaptive-image {
  position: relative;
  width: 100vw;
  margin: 0 0 0 calc(50% - 50vw);
  padding: 0;
}

.adaptive-photo {
  position: relative;
  width: 100%;
  margin: 0;
}

.adaptive-image > img,
.adaptive-photo > img {
  display: block;
  width: 100%;
  height: auto;
}

.adaptive-images {
  display: flex;
  flex-direction: column;
  gap: 0;
}

/* Introductory text */

.adaptive-intro {
  position: absolute;
  inset: 0;
  z-index: 1;
  color: #000;
  pointer-events: none;
}

/* Do not overlay the intro until the image is ready. */
@media (min-width: 1400.01px) {
  .adaptive-image--intro:not(.is-ready):not(.is-failed) .adaptive-intro {
    visibility: hidden;
  }

  /* Keep the introduction accessible even if the image fails to load. */
  .adaptive-image--intro.is-failed .adaptive-intro {
    position: relative;
    inset: auto;
    background: #fff;
  }
}

.adaptive-intro__grid {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 5.4rem 48px 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 7rem;
  box-sizing: border-box;
}

.adaptive-intro__content {
  grid-column: 1;
  min-width: 0;
}

.adaptive-intro__text {
  pointer-events: auto;
  user-select: text;
}

.adaptive-intro__text p {
  margin: 0 0 1rem;
  font: inherit;
  color: #000;
}

/* Image legends */

.adaptive-legend {
  position: absolute;
  z-index: 2;
  left: max(12px, calc((100vw - 1280px) / 2 + 48px));
  top: var(--legend-position, 50%);
  transform: translateY(-50%);
  width: calc(50% - 48px);
  margin: 0;
  color: var(--legend-color, #ffffff);
  line-height: 1.2;
  text-align: left;
  font-size: 46px;
}

/* Contact */

.adaptive-contact {
  box-sizing: border-box;
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 5rem 48px;
  color: #000;
  background: #fff;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: 7rem;
  align-items: center;
}

.adaptive-contact__content {
  min-width: 0;
  max-width: 620px;
  text-align: left;
}

.adaptive-contact__drawing {
  min-width: 0;
  margin: 0;
}

.adaptive-contact__drawing img {
  display: block;
  width: 100%;
  height: auto;
}

.adaptive-contact h2 {
  text-align: left;
  margin: 0 0 1.5rem;
  line-height: 1.1;
  overflow-wrap: break-word;
}

.adaptive-contact p {
  margin: 0 0 1rem;
  font: inherit;
}

.adaptive-contact a {
  color: inherit;
  text-decoration: underline;
  text-underline-offset: 0.15em;
}

/* Mobile */

@media (max-width: 1400px) {
  /* Place the intro in a white area before the first image. */
  .adaptive-image--intro {
    display: flex;
    flex-direction: column;
  }

  .adaptive-intro {
    position: relative;
    inset: auto;
    order: 0;
    background: #fff;
  }

  .adaptive-image--intro > .adaptive-photo {
    order: 1;
  }

  .adaptive-intro__grid {
    padding: 0rem 12px 1rem;
    grid-template-columns: 1fr;
    gap: 0;
  }

  .adaptive-intro__content {
    grid-column: 1;
  }

  .adaptive-intro__text p {
    background: none;
    padding: 0;
    margin-bottom: 1rem;
  }

  .adaptive-contact {
    padding: 3rem 12px;
    gap: 3rem;
    font-size: 1rem;
      line-height: 1.2;
  }

  .adaptive-contact h2 {
  font-size: 1rem;
    line-height: 1.2;
}

  /* Keep the legends on the images, after loading. */
  .adaptive-legend {
font-size: 0.96rem;
    width: calc(100% - 24px);
        line-height: 1.2;
  }
}

@media (max-width: 900px) {
  .adaptive-contact {
    grid-template-columns: minmax(0, 1fr);
    gap: 2rem;
  }

}
</style>
