<template>
  <section class="py-24 bg-gradient-to-b from-background to-muted/20">
    <div class="container mx-auto px-4">
      <!-- Section Header -->
      <div class="text-center mb-16">
        <div class="inline-flex items-center gap-2 mb-4">
          <div class="w-8 h-0.5 bg-primary"></div>
          <span class="text-primary font-semibold text-sm uppercase tracking-wider">
            {{ sectionSubtitle }}
          </span>
          <div class="w-8 h-0.5 bg-primary"></div>
        </div>
        <h2 class="text-4xl md:text-5xl font-bold mb-6 bg-gradient-to-r from-foreground to-foreground/70 bg-clip-text text-transparent">
          {{ sectionTitle }}
        </h2>
        <p class="text-xl text-muted-foreground max-w-3xl mx-auto leading-relaxed">
          {{ sectionDescription }}
        </p>
      </div>

      <!-- Events Grid -->
      <div class="space-y-8 mb-12">
        <EventCard
          v-for="event in events"
          :key="event.id"
          :title="event.title"
          :subtitle="event.subtitle"
          :description="event.description"
          :image="event.image"
          :type="event.type"
          :date="event.date"
          :hours="event.hours"
          :location="event.location"
          :cta-label="event.ctaLabel"
          @cta-click="handleEventClick(event)"
        />
      </div>

      <!-- View All Events Button -->
      <div class="text-center">
        <Button
          size="lg"
          class="rounded-full px-8 py-3 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105 shadow-lg"
          @click="$emit('view-all-click')"
        >
          Alle Events anzeigen
          <svg
            class="w-5 h-5 ml-2"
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
  sectionDescription: 'Hier sind die anstehenden Events, bei denen ihr uns demnächst treffen könnt. Stay tuned!'
})

const emit = defineEmits<{
  'view-all-click': []
  'event-click': [event: Event]
}>()

const handleEventClick = (event: Event) => {
  emit('event-click', event)
}
</script>
