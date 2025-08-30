<template>
  <section class="py-8 bg-muted/20">
    <div class="container px-4 md:px-6">
      <div class="relative overflow-hidden">
        <div class="flex animate-scroll whitespace-nowrap">
          <!-- First set of logos -->
          <div class="flex items-center">
            <div
              v-for="logo in logos"
              :key="logo.alt"
              class="flex-shrink-0 mx-8 first:ml-0"
            >
              <img
                :src="logo.src"
                :alt="logo.alt"
                class="h-8 md:h-12 w-auto max-w-[100px] md:max-w-[120px] object-contain opacity-40 hover:opacity-70 transition-opacity duration-300 grayscale hover:grayscale-0"
                loading="lazy"
              />
            </div>
          </div>

          <!-- Duplicate set for seamless loop -->
          <div class="flex items-center">
            <div
              v-for="logo in logos"
              :key="`duplicate-${logo.alt}`"
              class="flex-shrink-0 mx-8"
            >
              <img
                :src="logo.src"
                :alt="logo.alt"
                class="h-8 md:h-12 w-auto max-w-[100px] md:max-w-[120px] object-contain opacity-40 hover:opacity-70 transition-opacity duration-300 grayscale hover:grayscale-0"
                loading="lazy"
              />
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Logo {
  src: string
  alt: string
}

const logos: Logo[] = [
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/6787658de581a909e7c9e90e_images.png',
    alt: 'Partner Logo',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d69efbd9102e10663d6_adesso.png',
    alt: 'Adesso',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d69bd9ccd45f5a94aaa_Macherei.jpeg',
    alt: 'Macherei',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d6366c60c0b00f60a76_M-park.png',
    alt: 'M-Park',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d62a0e6db3dbe309fb7_foodlife.jpeg',
    alt: 'Foodlife',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/678765ac4fc6c937a1c7185c_fenride.png',
    alt: 'Fenride',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d627d8cc4051314b8d6_HS_Muenchen.png',
    alt: 'HS München',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d61e1927c0f00c6ec71_kulturfest_ismaning.png',
    alt: 'Kulturfest Ismaning',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d617f505cbca37e690c_Kustermann.png',
    alt: 'Kustermann',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/677e4d611eb7aaa3eeb26743_corso_leopold.jpeg',
    alt: 'Corso Leopold',
  },
  {
    src: 'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f/678765acccd1b53f1a7da6a5_bankmuenchen.png',
    alt: 'Bank München',
  },
]
</script>

<style scoped>
@keyframes scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-100%);
  }
}

.animate-scroll {
  animation: scroll 30s linear infinite;
}

.animate-scroll:hover {
  animation-play-state: paused;
}
</style>
