<template>
  <div>
    <LandingVideoHero
      title="Kubanisches Foodtruck in München"
      subtitle="Erlebe den Geschmack der Karibik"
      body="Frisches, handgemachtes Streetfood bringt die Aromen Kubas direkt auf deinen Teller. Ob für dein Mittagessen oder dein Event – wir sorgen für ein kulinarisches Erlebnis voller Leidenschaft und Geschmack."
      cta-label="Jetzt anfragen"
      cta-href="#kontakt"
      video-url="https://videos.pexels.com/video-files/2657691/2657691-uhd_2560_1440_25fps.mp4"
      :google-rating="{ rating: '5.0', reviewCount: '140' }"
    />

    <PartnerLogos />

    <MenuHighlights />

    <!-- Catering Services Section -->
    <section class="py-24 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <div class="inline-flex items-center gap-2 mb-6">
            <div class="w-12 h-0.5 bg-primary"></div>
            <span
              class="text-primary font-semibold text-sm uppercase tracking-wider"
            >
              Unsere Services
            </span>
            <div class="w-12 h-0.5 bg-primary"></div>
          </div>
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Catering für jeden Anlass
          </h2>
          <p class="text-xl text-muted-foreground max-w-3xl mx-auto">
            Von intimen Familienfeiern bis zu großen Hochzeiten – wir machen Ihr
            Event zu einem kulinarischen Erlebnis
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
          <!-- Private Events -->
          <div
            class="bg-background rounded-lg p-8 text-center hover:shadow-lg transition-shadow"
          >
            <div
              class="w-16 h-16 mx-auto mb-6 bg-primary/10 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-8 h-8 text-primary"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Hochzeiten & Geburtstage</h3>
            <p class="text-muted-foreground mb-6">
              Authentisches kubanisches Catering für Ihre besonderen Momente. Ab
              20 Personen.
            </p>
            <div class="text-lg font-semibold text-primary mb-4">
              ab 15€ pro Person
            </div>
            <Button
              variant="outline"
              class="w-full"
              @click="navigateTo('/catering')"
            >
              Mehr erfahren
            </Button>
          </div>

          <!-- Business Events -->
          <div
            class="bg-background rounded-lg p-8 text-center hover:shadow-lg transition-shadow"
          >
            <div
              class="w-16 h-16 mx-auto mb-6 bg-primary/10 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-8 h-8 text-primary"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Firmen-Events</h3>
            <p class="text-muted-foreground mb-6">
              Begeistern Sie Ihre Mitarbeiter und Kunden mit außergewöhnlichem
              Catering.
            </p>
            <div class="text-lg font-semibold text-primary mb-4">
              ab 16€ pro Person
            </div>
            <Button
              variant="outline"
              class="w-full"
              @click="navigateTo('/catering')"
            >
              Mehr erfahren
            </Button>
          </div>

          <!-- Event Locations -->
          <div
            class="bg-background rounded-lg p-8 text-center hover:shadow-lg transition-shadow"
          >
            <div
              class="w-16 h-16 mx-auto mb-6 bg-primary/10 rounded-full flex items-center justify-center"
            >
              <svg
                class="w-8 h-8 text-primary"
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
            <h3 class="text-2xl font-bold mb-4">Partner für Locations</h3>
            <p class="text-muted-foreground mb-6">
              Erweitern Sie Ihr Angebot als Hochzeitslocation oder Event-Venue.
            </p>
            <div class="text-lg font-semibold text-primary mb-4">
              bis zu 15% Provision
            </div>
            <Button
              variant="outline"
              class="w-full"
              @click="navigateTo('/business')"
            >
              Partner werden
            </Button>
          </div>
        </div>

        <div class="text-center">
          <Button
            size="lg"
            class="rounded-full px-8 py-4 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105 shadow-lg"
            @click="navigateTo('/catering')"
          >
            Kostenloses Angebot anfordern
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

    <EventsSection
      :events="upcomingEvents"
      @view-all-click="navigateToEvents"
      @event-click="handleEventClick"
    />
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

// Sample upcoming events for homepage preview
const upcomingEvents = ref<Event[]>([
  {
    id: '1',
    title: 'Street Food Panda Tropical',
    subtitle: 'Festival',
    description:
      'Willkommen im kulinarischen Tropenparadies! Wir verwandeln das Werksviertel-Mitte in ein farbenfrohes Street Food Festival mit tropischem Flair',
    image:
      'https://images.unsplash.com/photo-1555939594-58d7cb561ad1?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2787&q=80',
    type: 'Festival',
    date: '13.9.2025 - 14.9.2025',
    hours: 'Samstag, 13.09.25 | 11 - 22 Uhr\nSonntag, 14.09.25 | 11 - 22 Uhr',
    location: 'WERKSVIERTEL-MITTE\nMax-Mannheimer Platz\n85221 Dachau',
    ctaLabel: 'Mehr erfahren',
  },
])

const navigateToEvents = () => {
  navigateTo('/events')
}

const handleEventClick = (event: Event) => {
  // Navigate to events page or handle specific event action
  navigateTo('/events')
}

// SEO
useHead({
  title:
    'Kubanisches Catering München | Hochzeit & Geburtstag | Asere Que Bola',
  meta: [
    {
      name: 'description',
      content:
        'Authentisches kubanisches Catering für Hochzeiten, Geburtstage und Events in München. Foodtruck-Service für private Feiern und Business-Events. Jetzt anfragen!',
    },
    {
      name: 'keywords',
      content:
        'Catering München, Hochzeitscatering, Geburtstagscatering, kubanisches Essen, Foodtruck München, Event Catering, Streetfood Catering',
    },
    {
      property: 'og:title',
      content: 'Kubanisches Catering München | Hochzeit & Geburtstag',
    },
    {
      property: 'og:description',
      content:
        'Authentisches kubanisches Catering für Hochzeiten, Geburtstage und Events in München. Foodtruck-Service für private Feiern.',
    },
    {
      property: 'og:image',
      content:
        'https://images.unsplash.com/photo-1519225421980-715cb0215aed?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80',
    },
    {
      name: 'robots',
      content: 'index, follow',
    },
  ],
  link: [
    {
      rel: 'canonical',
      href: 'https://asere-que-bola.de/',
    },
  ],
})

// Structured data for SEO
// Note: Schema.org structured data can be added via useHead or server-side rendering
</script>
