<template>
  <div class="min-h-screen">
    <!-- Hero Section -->
    <section
      class="relative py-32 bg-gradient-to-br from-primary/5 via-background to-muted/10 overflow-hidden"
    >
      <div
        class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1423666639041-f56000c27a9a?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2074&q=80')] bg-cover bg-center opacity-10"
      ></div>
      <div
        class="absolute inset-0 bg-gradient-to-t from-background via-background/50 to-transparent"
      ></div>

      <div class="container mx-auto px-4 relative z-10">
        <div class="text-center max-w-4xl mx-auto">
          <div class="inline-flex items-center gap-2 mb-6">
            <div class="w-12 h-0.5 bg-primary"></div>
            <span
              class="text-primary font-semibold text-sm uppercase tracking-wider"
            >
              Kontakt
            </span>
            <div class="w-12 h-0.5 bg-primary"></div>
          </div>

          <h1
            class="text-5xl md:text-7xl font-bold mb-8 bg-gradient-to-r from-foreground via-foreground to-foreground/70 bg-clip-text text-transparent"
          >
            Lassen Sie uns sprechen
          </h1>

          <p
            class="text-xl md:text-2xl text-muted-foreground leading-relaxed mb-12"
          >
            Haben Sie Fragen zu unserem Catering? Möchten Sie ein Angebot für
            Ihr Event? Wir sind hier, um Ihnen zu helfen.
          </p>
        </div>
      </div>
    </section>

    <!-- Contact Options -->
    <section class="py-24">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Wie können wir Ihnen helfen?
          </h2>
          <p class="text-xl text-muted-foreground max-w-3xl mx-auto">
            Wählen Sie die passende Option für Ihre Anfrage
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-16">
          <!-- Private Events -->
          <Card
            class="p-8 text-center hover:shadow-lg transition-all cursor-pointer"
            :class="{
              'ring-2 ring-primary': selectedContactType === 'private',
            }"
            @click="selectContactType('private')"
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
            <h3 class="text-2xl font-bold mb-4">Private Feier</h3>
            <p class="text-muted-foreground mb-4">
              Hochzeit, Geburtstag oder Familienfeier
            </p>
            <Button
              variant="outline"
              class="w-full"
              :class="{
                'bg-primary text-white': selectedContactType === 'private',
              }"
            >
              Auswählen
            </Button>
          </Card>

          <!-- Business Events -->
          <Card
            class="p-8 text-center hover:shadow-lg transition-all cursor-pointer"
            :class="{
              'ring-2 ring-primary': selectedContactType === 'business',
            }"
            @click="selectContactType('business')"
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
            <h3 class="text-2xl font-bold mb-4">Firmen-Event</h3>
            <p class="text-muted-foreground mb-4">
              Mitarbeiterfeier oder Kundenveranstaltung
            </p>
            <Button
              variant="outline"
              class="w-full"
              :class="{
                'bg-primary text-white': selectedContactType === 'business',
              }"
            >
              Auswählen
            </Button>
          </Card>

          <!-- Partnership -->
          <Card
            class="p-8 text-center hover:shadow-lg transition-all cursor-pointer"
            :class="{
              'ring-2 ring-primary': selectedContactType === 'partnership',
            }"
            @click="selectContactType('partnership')"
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
                  d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Partnerschaft</h3>
            <p class="text-muted-foreground mb-4">
              Event-Location oder Geschäftspartnerschaft
            </p>
            <Button
              variant="outline"
              class="w-full"
              :class="{
                'bg-primary text-white': selectedContactType === 'partnership',
              }"
            >
              Auswählen
            </Button>
          </Card>
        </div>

        <!-- Contact Form -->
        <div v-if="selectedContactType" class="max-w-4xl mx-auto">
          <Card class="p-8">
            <div class="mb-8">
              <h3 class="text-2xl font-bold mb-2">
                {{ getFormTitle() }}
              </h3>
              <p class="text-muted-foreground">
                {{ getFormDescription() }}
              </p>
            </div>

            <form @submit.prevent="submitForm" class="space-y-6">
              <!-- Common Fields -->
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <Label for="name"
                    >{{
                      selectedContactType === 'partnership'
                        ? 'Ansprechpartner'
                        : 'Name'
                    }}
                    *</Label
                  >
                  <Input
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    class="mt-2"
                    :placeholder="
                      selectedContactType === 'partnership'
                        ? 'Ihr Name'
                        : 'Ihr vollständiger Name'
                    "
                  />
                </div>
                <div v-if="selectedContactType === 'partnership'">
                  <Label for="company">Firmenname *</Label>
                  <Input
                    id="company"
                    v-model="form.company"
                    type="text"
                    required
                    class="mt-2"
                    placeholder="Name Ihrer Location/Firma"
                  />
                </div>
                <div v-else>
                  <Label for="email">E-Mail *</Label>
                  <Input
                    id="email"
                    v-model="form.email"
                    type="email"
                    required
                    class="mt-2"
                    placeholder="ihre@email.de"
                  />
                </div>
              </div>

              <div
                v-if="selectedContactType === 'partnership'"
                class="grid grid-cols-1 md:grid-cols-2 gap-6"
              >
                <div>
                  <Label for="email">E-Mail *</Label>
                  <Input
                    id="email"
                    v-model="form.email"
                    type="email"
                    required
                    class="mt-2"
                    placeholder="ihre@email.de"
                  />
                </div>
                <div>
                  <Label for="phone">Telefon</Label>
                  <Input
                    id="phone"
                    v-model="form.phone"
                    type="tel"
                    class="mt-2"
                    placeholder="+49 123 456789"
                  />
                </div>
              </div>

              <div v-else class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <Label for="phone">Telefon</Label>
                  <Input
                    id="phone"
                    v-model="form.phone"
                    type="tel"
                    class="mt-2"
                    placeholder="+49 123 456789"
                  />
                </div>
                <div>
                  <Label for="eventType"
                    >{{
                      selectedContactType === 'business'
                        ? 'Art des Events'
                        : 'Art der Feier'
                    }}
                    *</Label
                  >
                  <Select v-model="form.eventType" required>
                    <SelectTrigger class="mt-2">
                      <SelectValue placeholder="Wählen Sie eine Option" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem
                        v-if="selectedContactType === 'private'"
                        value="wedding"
                        >Hochzeit</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'private'"
                        value="birthday"
                        >Geburtstag</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'private'"
                        value="anniversary"
                        >Jubiläum</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'private'"
                        value="family"
                        >Familienfeier</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'business'"
                        value="corporate"
                        >Firmenevent</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'business'"
                        value="conference"
                        >Konferenz</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'business'"
                        value="teambuilding"
                        >Teambuilding</SelectItem
                      >
                      <SelectItem
                        v-if="selectedContactType === 'business'"
                        value="launch"
                        >Produktlaunch</SelectItem
                      >
                      <SelectItem value="other">Sonstiges</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
              </div>

              <!-- Partnership specific fields -->
              <div
                v-if="selectedContactType === 'partnership'"
                class="grid grid-cols-1 md:grid-cols-2 gap-6"
              >
                <div>
                  <Label for="locationType">Art der Location *</Label>
                  <Select v-model="form.locationType" required>
                    <SelectTrigger class="mt-2">
                      <SelectValue placeholder="Wählen Sie eine Option" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="wedding-venue"
                        >Hochzeitslocation</SelectItem
                      >
                      <SelectItem value="event-venue"
                        >Event-Location</SelectItem
                      >
                      <SelectItem value="hotel">Hotel</SelectItem>
                      <SelectItem value="restaurant">Restaurant</SelectItem>
                      <SelectItem value="other">Sonstiges</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
                <div>
                  <Label for="eventsPerMonth">Events pro Monat</Label>
                  <Input
                    id="eventsPerMonth"
                    v-model="form.eventsPerMonth"
                    type="number"
                    class="mt-2"
                    placeholder="z.B. 5"
                    min="1"
                  />
                </div>
              </div>

              <!-- Event specific fields -->
              <div v-else class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <Label for="date">Gewünschtes Datum</Label>
                  <Input
                    id="date"
                    v-model="form.date"
                    type="date"
                    class="mt-2"
                  />
                </div>
                <div>
                  <Label for="guests">Anzahl Gäste *</Label>
                  <Input
                    id="guests"
                    v-model="form.guests"
                    type="number"
                    required
                    class="mt-2"
                    placeholder="z.B. 50"
                    min="10"
                  />
                </div>
              </div>

              <div>
                <Label for="location">{{
                  selectedContactType === 'partnership'
                    ? 'Adresse Ihrer Location'
                    : 'Veranstaltungsort'
                }}</Label>
                <Input
                  id="location"
                  v-model="form.location"
                  type="text"
                  class="mt-2"
                  :placeholder="
                    selectedContactType === 'partnership'
                      ? 'Vollständige Adresse'
                      : 'Adresse oder Beschreibung des Ortes'
                  "
                />
              </div>

              <div>
                <Label for="message">Nachricht</Label>
                <Textarea
                  id="message"
                  v-model="form.message"
                  class="mt-2"
                  rows="4"
                  :placeholder="getMessagePlaceholder()"
                />
              </div>

              <div class="flex items-center space-x-2">
                <Checkbox id="privacy" v-model="form.privacy" required />
                <Label for="privacy" class="text-sm">
                  Ich stimme der Verarbeitung meiner Daten gemäß der
                  <NuxtLink
                    to="/datenschutz"
                    class="text-primary hover:underline"
                    >Datenschutzerklärung</NuxtLink
                  >
                  zu. *
                </Label>
              </div>

              <Button
                type="submit"
                size="lg"
                class="w-full rounded-full bg-primary hover:bg-primary/90 transition-all duration-200"
                :disabled="isSubmitting"
              >
                <span v-if="!isSubmitting">{{ getSubmitButtonText() }}</span>
                <span v-else>Wird gesendet...</span>
                <svg
                  v-if="!isSubmitting"
                  class="w-5 h-5 ml-2"
                  fill="none"
                  stroke="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"
                  />
                </svg>
              </Button>
            </form>
          </Card>
        </div>
      </div>
    </section>

    <!-- Contact Information -->
    <section class="py-24 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Weitere Kontaktmöglichkeiten
          </h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <!-- Phone -->
          <Card class="p-8 text-center">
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
                  d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-bold mb-4">Telefon</h3>
            <p class="text-muted-foreground mb-4">
              Rufen Sie uns direkt an für eine schnelle Beratung
            </p>
            <a
              href="tel:+49XXXXXXXXX"
              class="text-primary font-semibold hover:underline"
            >
              +49 XXX XXX XXXX
            </a>
          </Card>

          <!-- Email -->
          <Card class="p-8 text-center">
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
                  d="M3 8l7.89 4.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-bold mb-4">E-Mail</h3>
            <p class="text-muted-foreground mb-4">
              Schreiben Sie uns eine E-Mail mit Ihren Fragen
            </p>
            <a
              href="mailto:info@asere-que-bola.de"
              class="text-primary font-semibold hover:underline"
            >
              info@asere-que-bola.de
            </a>
          </Card>

          <!-- WhatsApp -->
          <Card class="p-8 text-center">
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
                  d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"
                />
              </svg>
            </div>
            <h3 class="text-xl font-bold mb-4">WhatsApp</h3>
            <p class="text-muted-foreground mb-4">
              Schnelle Antworten über WhatsApp
            </p>
            <a
              href="https://wa.me/49XXXXXXXXX"
              class="text-primary font-semibold hover:underline"
            >
              WhatsApp Chat
            </a>
          </Card>
        </div>

        <!-- Response Time -->
        <div class="text-center mt-16">
          <div
            class="inline-flex items-center gap-2 bg-primary/10 rounded-full px-6 py-3"
          >
            <svg
              class="w-5 h-5 text-primary"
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
            <span class="text-primary font-semibold"
              >Antwortzeit: Innerhalb von 24 Stunden</span
            >
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
// Contact type selection
const selectedContactType = ref<'private' | 'business' | 'partnership' | null>(
  null
)

// Form data
const form = ref({
  name: '',
  company: '',
  email: '',
  phone: '',
  eventType: '',
  locationType: '',
  eventsPerMonth: '',
  date: '',
  guests: '',
  location: '',
  message: '',
  privacy: false,
})

const isSubmitting = ref(false)

// Methods
const selectContactType = (type: 'private' | 'business' | 'partnership') => {
  selectedContactType.value = type
  // Reset form when switching types
  Object.keys(form.value).forEach((key) => {
    if (typeof form.value[key] === 'boolean') {
      form.value[key] = false
    } else {
      form.value[key] = ''
    }
  })
}

const getFormTitle = () => {
  switch (selectedContactType.value) {
    case 'private':
      return 'Anfrage für Private Feier'
    case 'business':
      return 'Anfrage für Firmen-Event'
    case 'partnership':
      return 'Partnerschaftsanfrage'
    default:
      return ''
  }
}

const getFormDescription = () => {
  switch (selectedContactType.value) {
    case 'private':
      return 'Teilen Sie uns die Details zu Ihrer Hochzeit, Ihrem Geburtstag oder Ihrer Familienfeier mit.'
    case 'business':
      return 'Lassen Sie uns wissen, wie wir Ihr Firmenevent zu einem besonderen Erlebnis machen können.'
    case 'partnership':
      return 'Interessiert an einer Geschäftspartnerschaft? Erzählen Sie uns mehr über Ihre Location.'
    default:
      return ''
  }
}

const getMessagePlaceholder = () => {
  switch (selectedContactType.value) {
    case 'private':
      return 'Erzählen Sie uns mehr über Ihre Feier: Besondere Wünsche, Allergien, Vorlieben...'
    case 'business':
      return 'Beschreiben Sie Ihr Event: Zielgruppe, Atmosphäre, besondere Anforderungen...'
    case 'partnership':
      return 'Erzählen Sie uns mehr über Ihre Location und Ihre Vorstellungen zur Zusammenarbeit...'
    default:
      return ''
  }
}

const getSubmitButtonText = () => {
  switch (selectedContactType.value) {
    case 'private':
      return 'Catering-Anfrage senden'
    case 'business':
      return 'Business-Anfrage senden'
    case 'partnership':
      return 'Partnerschaftsanfrage senden'
    default:
      return 'Anfrage senden'
  }
}

const submitForm = async () => {
  isSubmitting.value = true

  try {
    // Here you would typically send the form data to your backend
    console.log('Contact form submitted:', {
      type: selectedContactType.value,
      data: form.value,
    })

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 1000))

    // Show success message
    alert(
      'Vielen Dank für Ihre Anfrage! Wir melden uns innerhalb von 24 Stunden bei Ihnen.'
    )

    // Reset form
    form.value = {
      name: '',
      company: '',
      email: '',
      phone: '',
      eventType: '',
      locationType: '',
      eventsPerMonth: '',
      date: '',
      guests: '',
      location: '',
      message: '',
      privacy: false,
    }

    selectedContactType.value = null
  } catch (error) {
    console.error('Error submitting form:', error)
    alert(
      'Es gab einen Fehler beim Senden Ihrer Anfrage. Bitte versuchen Sie es erneut.'
    )
  } finally {
    isSubmitting.value = false
  }
}

// SEO
useHead({
  title: 'Kontakt | Kubanisches Catering München | Asere Que Bola',
  meta: [
    {
      name: 'description',
      content:
        'Kontaktieren Sie Asere Que Bola für Ihr kubanisches Catering in München. Hochzeiten, Geburtstage, Firmen-Events oder Geschäftspartnerschaften. Schnelle Antwort garantiert!',
    },
    {
      name: 'keywords',
      content:
        'Kontakt Catering München, Catering Anfrage, Hochzeitscatering Kontakt, Foodtruck buchen München',
    },
    {
      property: 'og:title',
      content: 'Kontakt | Kubanisches Catering München',
    },
    {
      property: 'og:description',
      content:
        'Kontaktieren Sie uns für Ihr kubanisches Catering in München. Schnelle Antwort innerhalb von 24 Stunden.',
    },
    {
      name: 'robots',
      content: 'index, follow',
    },
  ],
  link: [
    {
      rel: 'canonical',
      href: 'https://asere-que-bola.de/contact',
    },
  ],
})

// Note: Schema.org structured data can be added via useHead or server-side rendering
</script>
