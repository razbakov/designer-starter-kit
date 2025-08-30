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
</script>
