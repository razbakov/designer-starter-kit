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
        <div v-if="badge" class="absolute top-4 left-4">
          <Badge
            class="bg-primary text-primary-foreground shadow-lg px-3 py-1 text-xs font-semibold"
          >
            {{ badge }}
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
              class="text-muted-foreground text-base leading-relaxed"
            >
              {{ description }}
            </CardDescription>
          </div>

          <!-- Additional Info -->
          <div v-if="info" class="mt-6 relative">
            <div
              class="bg-muted/30 rounded-2xl p-6 border-l-4 border-primary/60 relative overflow-hidden"
            >
              <div
                class="absolute top-0 right-0 w-20 h-20 bg-primary/5 rounded-full -translate-y-10 translate-x-10"
              ></div>
              <div class="relative">
                <div class="flex items-center gap-3 mb-3">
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
                        d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
                      ></path>
                    </svg>
                  </div>
                  <h4
                    class="text-sm font-semibold text-foreground uppercase tracking-wide"
                  >
                    Wusstest du schon?
                  </h4>
                </div>
                <p class="text-sm text-muted-foreground leading-relaxed pl-11">
                  {{ info }}
                </p>
              </div>
            </div>
          </div>

          <!-- Price (if provided) -->
          <div v-if="price" class="mt-6 flex justify-between items-center">
            <span class="text-3xl font-bold text-primary">{{ price }}</span>
            <Button
              size="default"
              class="rounded-full px-6 py-2 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105"
            >
              Bestellen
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
  price?: string
  badge?: string
  info?: string
}

defineProps<Props>()
</script>
