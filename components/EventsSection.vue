<template>
  <section
    class="py-8 bg-gradient-to-r from-primary/5 via-primary/10 to-primary/5"
  >
    <div class="container mx-auto px-4">
      <div class="max-w-4xl mx-auto text-center">
        <!-- Section Header -->
        <div class="mb-6">
          <div class="inline-flex items-center gap-2 mb-2">
            <div class="w-4 h-0.5 bg-primary"></div>
            <span
              class="text-primary font-medium text-xs uppercase tracking-wide"
            >
              {{ sectionSubtitle }}
            </span>
            <div class="w-4 h-0.5 bg-primary"></div>
          </div>
          <h2 class="text-2xl md:text-3xl font-bold mb-3">
            {{ sectionTitle }}
          </h2>
          <p class="text-base text-muted-foreground mb-4">
            {{ sectionDescription }}
          </p>
        </div>

        <!-- Events Summary Stats -->
        <div
          class="flex flex-col sm:flex-row items-center justify-center gap-6 mb-6"
        >
          <!-- Next Event Info -->
          <div
            v-if="events.length > 0"
            class="flex items-center gap-3 bg-background/50 backdrop-blur-sm rounded-full px-4 py-2 border"
          >
            <div class="w-10 h-10 rounded-full overflow-hidden flex-shrink-0">
              <img
                :src="events[0].image"
                :alt="events[0].title"
                class="w-full h-full object-cover"
                loading="lazy"
              />
            </div>
            <div class="text-left">
              <div class="text-sm font-semibold">{{ events[0].title }}</div>
              <div class="text-xs text-muted-foreground">
                {{ events[0].date }}
              </div>
            </div>
          </div>

          <!-- Event Count -->
          <div
            class="flex items-center gap-2 bg-background/50 backdrop-blur-sm rounded-full px-4 py-2 border"
          >
            <div
              class="w-8 h-8 rounded-full bg-primary/10 flex items-center justify-center"
            >
              <svg
                class="w-4 h-4 text-primary"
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
            <div class="text-left">
              <div class="text-sm font-semibold">
                {{ events.length }}+ Events
              </div>
              <div class="text-xs text-muted-foreground">Geplant</div>
            </div>
          </div>

          <!-- Location Variety -->
          <div
            class="flex items-center gap-2 bg-background/50 backdrop-blur-sm rounded-full px-4 py-2 border"
          >
            <div
              class="w-8 h-8 rounded-full bg-primary/10 flex items-center justify-center"
            >
              <svg
                class="w-4 h-4 text-primary"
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
              </svg>
            </div>
            <div class="text-left">
              <div class="text-sm font-semibold">München & Umgebung</div>
              <div class="text-xs text-muted-foreground">
                Verschiedene Standorte
              </div>
            </div>
          </div>
        </div>

        <!-- Call to Action -->
        <div class="space-y-3">
          <Button
            size="lg"
            class="rounded-full px-8 py-3 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105 shadow-lg"
            @click="$emit('view-all-click')"
          >
            Alle Events & Termine entdecken
            <svg
              class="w-4 h-4 ml-2"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M17 8l4 4m0 0l-4 4m4-4H3"
              />
            </svg>
          </Button>
          <p class="text-xs text-muted-foreground">
            Erfahre wo und wann du uns als nächstes treffen kannst
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Event {
  id: string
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

interface Props {
  sectionTitle?: string
  sectionSubtitle?: string
  sectionDescription?: string
  events: Event[]
}

withDefaults(defineProps<Props>(), {
  sectionTitle: 'Weitere Termine',
  sectionSubtitle: 'So finden Sie uns',
  sectionDescription:
    'Hier sind die anstehenden Events, bei denen ihr uns demnächst treffen könnt. Stay tuned!',
})

const emit = defineEmits<{
  'view-all-click': []
  'event-click': [event: Event]
}>()

const handleEventClick = (event: Event) => {
  emit('event-click', event)
}
</script>
