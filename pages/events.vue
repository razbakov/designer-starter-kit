<template>
  <div class="min-h-screen">
    <!-- Hero Section -->
    <section class="relative py-32 bg-gradient-to-br from-primary/5 via-background to-muted/10 overflow-hidden">
      <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1514525253161-7a46d19cd819?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80')] bg-cover bg-center opacity-5"></div>
      <div class="absolute inset-0 bg-gradient-to-t from-background via-background/50 to-transparent"></div>
      
      <div class="container mx-auto px-4 relative z-10">
        <div class="text-center max-w-4xl mx-auto">
          <div class="inline-flex items-center gap-2 mb-6">
            <div class="w-12 h-0.5 bg-primary"></div>
            <span class="text-primary font-semibold text-sm uppercase tracking-wider">
              So finden Sie uns
            </span>
            <div class="w-12 h-0.5 bg-primary"></div>
          </div>
          
          <h1 class="text-5xl md:text-7xl font-bold mb-8 bg-gradient-to-r from-foreground via-foreground to-foreground/70 bg-clip-text text-transparent">
            Events & Termine
          </h1>
          
          <p class="text-xl md:text-2xl text-muted-foreground leading-relaxed mb-12">
            Hier sind die anstehenden Events, bei denen ihr uns demnächst treffen könnt. Stay tuned!
          </p>
          
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <Button
              size="lg"
              class="rounded-full px-8 py-4 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105 shadow-lg"
            >
              Nächstes Event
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
                  d="M19 14l-7 7m0 0l-7-7m7 7V3"
                />
              </svg>
            </Button>
            <Button
              variant="outline"
              size="lg"
              class="rounded-full px-8 py-4 border-2 hover:bg-primary/5 transition-all duration-200"
            >
              Kontakt für Events
            </Button>
          </div>
        </div>
      </div>
    </section>

    <!-- Events List -->
    <section class="py-24">
      <div class="container mx-auto px-4">
        <!-- Upcoming Events -->
        <div class="mb-20">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-6 bg-gradient-to-r from-foreground to-foreground/70 bg-clip-text text-transparent">
              Kommende Events
            </h2>
            <p class="text-xl text-muted-foreground max-w-3xl mx-auto leading-relaxed">
              Verpasse nicht die Gelegenheit, uns bei diesen aufregenden Veranstaltungen zu treffen!
            </p>
          </div>

          <div class="space-y-8">
            <EventCard
              v-for="event in upcomingEvents"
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
        </div>

        <!-- Past Events -->
        <div v-if="pastEvents.length > 0">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-6 bg-gradient-to-r from-foreground to-foreground/70 bg-clip-text text-transparent">
              Vergangene Events
            </h2>
            <p class="text-xl text-muted-foreground max-w-3xl mx-auto leading-relaxed">
              Schau dir an, wo wir schon waren und was wir erlebt haben.
            </p>
          </div>

          <div class="space-y-8">
            <EventCard
              v-for="event in pastEvents"
              :key="event.id"
              :title="event.title"
              :subtitle="event.subtitle"
              :description="event.description"
              :image="event.image"
              :type="event.type"
              :date="event.date"
              :hours="event.hours"
              :location="event.location"
              :cta-label="'Mehr erfahren'"
              @cta-click="handleEventClick(event)"
            />
          </div>
        </div>

        <!-- Newsletter Signup -->
        <div class="mt-24 text-center">
          <div class="bg-gradient-to-r from-primary/5 via-primary/10 to-primary/5 rounded-3xl p-12 border border-primary/20">
            <h3 class="text-3xl font-bold mb-4">Bleib auf dem Laufenden!</h3>
            <p class="text-muted-foreground mb-8 max-w-2xl mx-auto">
              Abonniere unseren Newsletter und erfahre als Erste*r von neuen Events und Terminen.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 max-w-md mx-auto">
              <Input
                type="email"
                placeholder="Deine E-Mail-Adresse"
                class="rounded-full"
              />
              <Button
                class="rounded-full px-6 bg-primary hover:bg-primary/90 transition-all duration-200"
              >
                Anmelden
              </Button>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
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

// Sample event data - in a real app, this would come from an API or CMS
const upcomingEvents = ref<Event[]>([
  {
    id: '1',
    title: 'Street Food Panda Tropical',
    subtitle: 'Festival',
    description: 'Willkommen im kulinarischen Tropenparadies! Wir verwandeln das Werksviertel-Mitte in ein farbenfrohes Street Food Festival mit tropischem Flair',
    image: 'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2787&q=80',
    type: 'Festival',
    date: '13.9.2025 - 14.9.2025',
    hours: 'Samstag, 13.09.25 | 11 - 22 Uhr\nSonntag, 14.09.25 | 11 - 22 Uhr',
    location: 'WERKSVIERTEL-MITTE\nMax-Mannheimer Platz\n85221 Dachau',
    ctaLabel: 'Mehr erfahren'
  },
  {
    id: '2',
    title: 'Münchner Streetfood Festival',
    subtitle: 'Festival',
    description: 'Das größte Streetfood Festival Münchens! Erlebe kulinarische Vielfalt aus aller Welt an einem Ort. Wir sind mit unserem kubanischen Foodtruck dabei.',
    image: 'https://images.unsplash.com/photo-1414235077428-338989a2e8c0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80',
    type: 'Festival',
    date: '20.10.2025 - 22.10.2025',
    hours: 'Freitag - Sonntag | 10 - 23 Uhr',
    location: 'Olympiapark München\nSpiridon-Louis-Ring 21\n80809 München',
    ctaLabel: 'Tickets kaufen'
  }
])

const pastEvents = ref<Event[]>([
  {
    id: '3',
    title: 'Sommerfest Marienplatz',
    subtitle: 'Stadtfest',
    description: 'Ein unvergessliches Sommerfest mitten im Herzen Münchens. Danke an alle, die dabei waren!',
    image: 'https://images.unsplash.com/photo-1533900298318-6b8da08a523e?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80',
    type: 'Stadtfest',
    date: '15.7.2024 - 17.7.2024',
    hours: 'Täglich | 12 - 22 Uhr',
    location: 'Marienplatz\n80331 München',
    ctaLabel: 'Fotos ansehen'
  }
])

const handleEventClick = (event: Event) => {
  // Handle event click - could navigate to event detail page or external link
  console.log('Event clicked:', event)
}

// SEO
useHead({
  title: 'Events & Termine - Asere Que Bola',
  meta: [
    {
      name: 'description',
      content: 'Entdecke alle kommenden Events und Termine von Asere Que Bola. Treffe uns bei Festivals, Märkten und besonderen Veranstaltungen in München und Umgebung.'
    }
  ]
})
</script>
