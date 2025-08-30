<template>
  <section class="bg-background min-h-screen flex items-center">
    <div class="container px-4 md:px-6">
      <div class="grid lg:grid-cols-2 gap-12 items-center">
        <!-- Content Side -->
        <div class="order-2 lg:order-1">
          <p
            v-if="subtitle"
            class="mb-4 text-primary font-semibold tracking-wide uppercase text-sm"
          >
            {{ subtitle }}
          </p>
          <h1
            class="text-4xl sm:text-5xl md:text-6xl font-extrabold leading-tight text-foreground mb-6"
          >
            {{ title }}
          </h1>
          <p class="text-lg md:text-xl text-muted-foreground mb-6">
            {{ body }}
          </p>

          <!-- Google Rating -->
          <div v-if="googleRating" class="flex items-center gap-2 mb-8">
            <div class="flex items-center">
              <svg
                v-for="star in 5"
                :key="star"
                class="w-5 h-5 text-yellow-400 fill-current"
                viewBox="0 0 20 20"
              >
                <path
                  d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                />
              </svg>
            </div>
            <span class="text-foreground font-semibold">{{
              googleRating.rating
            }}</span>
            <span class="text-muted-foreground"
              >({{ googleRating.reviewCount }} reviews)</span
            >
          </div>

          <div>
            <Button
              as="a"
              :href="ctaHref"
              variant="accent"
              size="lg"
              class="px-8 py-4 text-lg"
            >
              {{ ctaLabel }}
            </Button>
          </div>
        </div>

        <!-- Video Side -->
        <div class="order-1 lg:order-2">
          <div class="relative rounded-2xl overflow-hidden shadow-2xl">
            <video
              class="w-full h-[400px] lg:h-[500px] object-cover"
              :src="videoUrl"
              :poster="posterUrl"
              autoplay
              muted
              loop
              playsinline
            />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Props {
  title: string
  subtitle?: string
  body: string
  ctaLabel: string
  ctaHref: string
  videoUrl: string
  posterUrl?: string
  googleRating?: {
    rating: string
    reviewCount: string
  }
}

withDefaults(defineProps<Props>(), {
  posterUrl:
    'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f%2F6771e359f525177e16abd470_Asere%20Landingpage1-poster-00001.jpg',
})
</script>
