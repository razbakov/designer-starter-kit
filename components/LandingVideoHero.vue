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
          <p class="text-lg md:text-xl text-muted-foreground mb-8">
            {{ body }}
          </p>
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
}

withDefaults(defineProps<Props>(), {
  posterUrl:
    'https://cdn.prod.website-files.com/675ff1b7c1f9110e5d72f31f%2F6771e359f525177e16abd470_Asere%20Landingpage1-poster-00001.jpg',
})
</script>
