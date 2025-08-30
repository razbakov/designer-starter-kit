<template>
  <Card
    class="overflow-hidden hover:shadow-xl transition-all duration-500 group border-0 shadow-lg bg-gradient-to-br from-background to-background/50 backdrop-blur-sm"
  >
    <div class="md:flex">
      <!-- Image -->
      <div class="md:w-2/5 relative overflow-hidden">
        <img
          :src="image"
          :alt="title"
          class="w-full h-64 md:h-full object-cover group-hover:scale-110 transition-transform duration-700"
          loading="lazy"
        />
        <div
          class="absolute inset-0 bg-gradient-to-t from-black/20 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300"
        ></div>
        <div v-if="type" class="absolute top-4 left-4">
          <Badge
            class="bg-primary text-primary-foreground shadow-lg px-3 py-1 text-xs font-semibold"
          >
            {{ type }}
          </Badge>
        </div>
      </div>

      <!-- Content -->
      <div class="md:w-3/5">
        <CardContent class="p-8">
          <div class="mb-6">
            <CardTitle
              class="text-2xl md:text-3xl font-bold mb-2 group-hover:text-primary transition-colors duration-300"
            >
              {{ title }}
            </CardTitle>
            <div
              v-if="subtitle"
              class="text-base text-primary font-semibold mb-3 uppercase tracking-wide"
            >
              {{ subtitle }}
            </div>
            <CardDescription
              class="text-muted-foreground text-base leading-relaxed mb-4"
            >
              {{ description }}
            </CardDescription>
          </div>

          <!-- Event Details -->
          <div class="space-y-4 mb-6">
            <!-- Date -->
            <div v-if="date" class="flex items-center gap-3">
              <div
                class="flex items-center justify-center w-8 h-8 rounded-full bg-primary/10 text-primary"
              >
                <svg
                  class="w-4 h-4"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"
                  />
                </svg>
              </div>
              <div>
                <div class="text-sm font-semibold text-foreground">Datum:</div>
                <div class="text-sm text-muted-foreground">{{ date }}</div>
              </div>
            </div>

            <!-- Opening Hours -->
            <div v-if="hours" class="flex items-start gap-3">
              <div
                class="flex items-center justify-center w-8 h-8 rounded-full bg-primary/10 text-primary mt-0.5"
              >
                <svg
                  class="w-4 h-4"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                  />
                </svg>
              </div>
              <div>
                <div class="text-sm font-semibold text-foreground">Öffnungszeiten:</div>
                <div class="text-sm text-muted-foreground whitespace-pre-line">{{ hours }}</div>
              </div>
            </div>

            <!-- Location -->
            <div v-if="location" class="flex items-start gap-3">
              <div
                class="flex items-center justify-center w-8 h-8 rounded-full bg-primary/10 text-primary mt-0.5"
              >
                <svg
                  class="w-4 h-4"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"
                  />
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"
                  />
                </svg>
              </div>
              <div>
                <div class="text-sm font-semibold text-foreground">Location:</div>
                <div class="text-sm text-muted-foreground whitespace-pre-line">{{ location }}</div>
              </div>
            </div>
          </div>

          <!-- Action Button -->
          <div v-if="ctaLabel" class="flex justify-end">
            <Button
              size="default"
              class="rounded-full px-6 py-2 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105"
              @click="$emit('cta-click')"
            >
              {{ ctaLabel }}
            </Button>
          </div>
        </CardContent>
      </div>
    </div>
  </Card>
</template>

<script setup lang="ts">
interface Props {
  title: string
  subtitle?: string
  description: string
  image: string
  type?: string
  date?: string
  hours?: string
  location?: string
  ctaLabel?: string
}

defineProps<Props>()
defineEmits<{
  'cta-click': []
}>()
</script>
