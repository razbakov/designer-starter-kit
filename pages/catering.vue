<template>
  <div class="min-h-screen">
    <!-- Hero Section -->
    <section
      class="relative py-32 bg-gradient-to-br from-primary/5 via-background to-muted/10 overflow-hidden"
    >
      <div
        class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1519225421980-715cb0215aed?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80')] bg-cover bg-center opacity-10"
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
              Catering Service
            </span>
            <div class="w-12 h-0.5 bg-primary"></div>
          </div>

          <h1
            class="text-5xl md:text-7xl font-bold mb-8 bg-gradient-to-r from-foreground via-foreground to-foreground/70 bg-clip-text text-transparent"
          >
            Kubanisches Catering für Ihre Feier
          </h1>

          <p
            class="text-xl md:text-2xl text-muted-foreground leading-relaxed mb-12"
          >
            Machen Sie Ihre Hochzeit, Ihren Geburtstag oder Ihr Event
            unvergesslich mit authentischem kubanischem Streetfood. Frisch
            zubereitet, leidenschaftlich serviert.
          </p>

          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <Button
              size="lg"
              class="rounded-full px-8 py-4 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105 shadow-lg"
              @click="scrollToContact"
            >
              Kostenlos anfragen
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
            <Button
              variant="outline"
              size="lg"
              class="rounded-full px-8 py-4 border-2 hover:bg-primary/5 transition-all duration-200"
              @click="scrollToServices"
            >
              Unsere Leistungen
            </Button>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust Indicators -->
    <section class="py-16 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 text-center">
          <div class="space-y-2">
            <div class="text-3xl font-bold text-primary">150+</div>
            <div class="text-sm text-muted-foreground">Erfolgreiche Events</div>
          </div>
          <div class="space-y-2">
            <div class="text-3xl font-bold text-primary">5.0★</div>
            <div class="text-sm text-muted-foreground">Google Bewertung</div>
          </div>
          <div class="space-y-2">
            <div class="text-3xl font-bold text-primary">24h</div>
            <div class="text-sm text-muted-foreground">Antwortzeit</div>
          </div>
          <div class="space-y-2">
            <div class="text-3xl font-bold text-primary">100%</div>
            <div class="text-sm text-muted-foreground">Zufriedenheit</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-24">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Perfekt für Ihre Feier
          </h2>
          <p class="text-xl text-muted-foreground max-w-3xl mx-auto">
            Ob intime Geburtstagsfeier oder große Hochzeit - wir bringen
            kubanisches Flair zu Ihrem Event
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-16">
          <!-- Wedding Catering -->
          <Card class="p-8 text-center hover:shadow-lg transition-shadow">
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
            <h3 class="text-2xl font-bold mb-4">Hochzeits-Catering</h3>
            <p class="text-muted-foreground mb-6">
              Machen Sie Ihren schönsten Tag unvergesslich mit authentischem
              kubanischem Essen. Von 20 bis 200 Gästen.
            </p>
            <ul class="text-sm text-left space-y-2 mb-6">
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Individuelle Menüplanung
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Kompletter Service vor Ort
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Vegetarische Optionen
              </li>
            </ul>
            <div class="text-2xl font-bold text-primary mb-4">
              ab 18€ pro Person
            </div>
          </Card>

          <!-- Birthday Catering -->
          <Card class="p-8 text-center hover:shadow-lg transition-shadow">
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
                  d="M21 15.546c-.523 0-1.046.151-1.5.454a2.704 2.704 0 01-3 0 2.704 2.704 0 00-3 0 2.704 2.704 0 01-3 0 2.704 2.704 0 00-3 0 2.704 2.704 0 01-3 0A2.704 2.704 0 003 15.546V12c0-6.627 5.373-12 12-12s12 5.373 12 12v3.546z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Geburtstags-Catering</h3>
            <p class="text-muted-foreground mb-6">
              Feiern Sie Ihren besonderen Tag mit Familie und Freunden bei
              leckerem kubanischem Essen.
            </p>
            <ul class="text-sm text-left space-y-2 mb-6">
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Flexible Portionsgrößen
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Kinderfreundliche Optionen
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Einfache Abwicklung
              </li>
            </ul>
            <div class="text-2xl font-bold text-primary mb-4">
              ab 15€ pro Person
            </div>
          </Card>

          <!-- Corporate Events -->
          <Card class="p-8 text-center hover:shadow-lg transition-shadow">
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
              Catering für Ihr Firmenevent.
            </p>
            <ul class="text-sm text-left space-y-2 mb-6">
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Professioneller Service
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Rechnung für Unternehmen
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Große Gruppen möglich
              </li>
            </ul>
            <div class="text-2xl font-bold text-primary mb-4">
              ab 16€ pro Person
            </div>
          </Card>
        </div>
      </div>
    </section>

    <!-- How It Works -->
    <section class="py-24 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">So einfach geht's</h2>
          <p class="text-xl text-muted-foreground max-w-3xl mx-auto">
            In nur 3 Schritten zu Ihrem perfekten Catering-Event
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div class="text-center">
            <div
              class="w-20 h-20 mx-auto mb-6 bg-primary rounded-full flex items-center justify-center text-white text-2xl font-bold"
            >
              1
            </div>
            <h3 class="text-xl font-bold mb-4">Anfrage senden</h3>
            <p class="text-muted-foreground">
              Teilen Sie uns Ihre Wünsche mit: Datum, Gästeanzahl und besondere
              Anforderungen.
            </p>
          </div>

          <div class="text-center">
            <div
              class="w-20 h-20 mx-auto mb-6 bg-primary rounded-full flex items-center justify-center text-white text-2xl font-bold"
            >
              2
            </div>
            <h3 class="text-xl font-bold mb-4">Persönliche Beratung</h3>
            <p class="text-muted-foreground">
              Wir erstellen ein individuelles Angebot und beraten Sie zu Menü
              und Ablauf.
            </p>
          </div>

          <div class="text-center">
            <div
              class="w-20 h-20 mx-auto mb-6 bg-primary rounded-full flex items-center justify-center text-white text-2xl font-bold"
            >
              3
            </div>
            <h3 class="text-xl font-bold mb-4">Genießen Sie Ihr Event</h3>
            <p class="text-muted-foreground">
              Wir kümmern uns um alles - Sie können sich entspannt auf Ihre
              Gäste konzentrieren.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="py-24">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Was unsere Kunden sagen
          </h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <Card class="p-6">
            <div class="flex items-center mb-4">
              <div class="flex text-yellow-400">
                <svg
                  v-for="i in 5"
                  :key="i"
                  class="w-5 h-5 fill-current"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>
            </div>
            <p class="text-muted-foreground mb-4">
              "Das Catering für unsere Hochzeit war einfach perfekt! Die Gäste
              schwärmen heute noch von dem leckeren kubanischen Essen. Absolut
              empfehlenswert!"
            </p>
            <div class="font-semibold">Sarah & Michael K.</div>
            <div class="text-sm text-muted-foreground">Hochzeit in München</div>
          </Card>

          <Card class="p-6">
            <div class="flex items-center mb-4">
              <div class="flex text-yellow-400">
                <svg
                  v-for="i in 5"
                  :key="i"
                  class="w-5 h-5 fill-current"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>
            </div>
            <p class="text-muted-foreground mb-4">
              "Für den 60. Geburtstag meines Vaters haben wir Asere Que Bola
              engagiert. Das Essen war fantastisch und der Service sehr
              professionell!"
            </p>
            <div class="font-semibold">Familie Müller</div>
            <div class="text-sm text-muted-foreground">Geburtstagsfeier</div>
          </Card>

          <Card class="p-6">
            <div class="flex items-center mb-4">
              <div class="flex text-yellow-400">
                <svg
                  v-for="i in 5"
                  :key="i"
                  class="w-5 h-5 fill-current"
                  viewBox="0 0 20 20"
                >
                  <path
                    d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                  />
                </svg>
              </div>
            </div>
            <p class="text-muted-foreground mb-4">
              "Unser Firmenevent war dank des kubanischen Caterings ein voller
              Erfolg! Die Mitarbeiter waren begeistert und sprechen heute noch
              davon."
            </p>
            <div class="font-semibold">TechStart GmbH</div>
            <div class="text-sm text-muted-foreground">Firmenevent</div>
          </Card>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="contact" class="py-24 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-6">
              Jetzt kostenlos anfragen
            </h2>
            <p class="text-xl text-muted-foreground">
              Lassen Sie uns gemeinsam Ihr perfektes Event planen
            </p>
          </div>

          <Card class="p-8">
            <form @submit.prevent="submitForm" class="space-y-6">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <Label for="name">Name *</Label>
                  <Input
                    id="name"
                    v-model="form.name"
                    type="text"
                    required
                    class="mt-2"
                    placeholder="Ihr vollständiger Name"
                  />
                </div>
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
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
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
                  <Label for="eventType">Art der Veranstaltung *</Label>
                  <Select v-model="form.eventType" required>
                    <SelectTrigger class="mt-2">
                      <SelectValue placeholder="Wählen Sie eine Option" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="wedding">Hochzeit</SelectItem>
                      <SelectItem value="birthday">Geburtstag</SelectItem>
                      <SelectItem value="corporate">Firmenevent</SelectItem>
                      <SelectItem value="other">Sonstiges</SelectItem>
                    </SelectContent>
                  </Select>
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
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
                <Label for="location">Veranstaltungsort</Label>
                <Input
                  id="location"
                  v-model="form.location"
                  type="text"
                  class="mt-2"
                  placeholder="Adresse oder Beschreibung des Ortes"
                />
              </div>

              <div>
                <Label for="message">Nachricht</Label>
                <Textarea
                  id="message"
                  v-model="form.message"
                  class="mt-2"
                  rows="4"
                  placeholder="Teilen Sie uns weitere Details zu Ihrem Event mit..."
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
                <span v-if="!isSubmitting">Kostenlose Anfrage senden</span>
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
  </div>
</template>

<script setup lang="ts">
// Form handling
const form = ref({
  name: '',
  email: '',
  phone: '',
  eventType: '',
  date: '',
  guests: '',
  location: '',
  message: '',
  privacy: false,
})

const isSubmitting = ref(false)

const submitForm = async () => {
  isSubmitting.value = true

  try {
    // Here you would typically send the form data to your backend
    console.log('Form submitted:', form.value)

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 1000))

    // Show success message or redirect
    alert(
      'Vielen Dank für Ihre Anfrage! Wir melden uns innerhalb von 24 Stunden bei Ihnen.'
    )

    // Reset form
    form.value = {
      name: '',
      email: '',
      phone: '',
      eventType: '',
      date: '',
      guests: '',
      location: '',
      message: '',
      privacy: false,
    }
  } catch (error) {
    console.error('Error submitting form:', error)
    alert(
      'Es gab einen Fehler beim Senden Ihrer Anfrage. Bitte versuchen Sie es erneut.'
    )
  } finally {
    isSubmitting.value = false
  }
}

// Smooth scrolling
const scrollToContact = () => {
  document.getElementById('contact')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToServices = () => {
  document.getElementById('services')?.scrollIntoView({ behavior: 'smooth' })
}

// SEO
useHead({
  title:
    'Kubanisches Catering München | Hochzeit & Geburtstag | Asere Que Bola',
  meta: [
    {
      name: 'description',
      content:
        'Authentisches kubanisches Catering für Hochzeiten, Geburtstage und Events in München. Frisch zubereitet, professioneller Service. Jetzt kostenlos anfragen!',
    },
    {
      name: 'keywords',
      content:
        'Catering München, Hochzeitscatering, Geburtstagscatering, kubanisches Essen, Foodtruck Catering, Event Catering München',
    },
    {
      property: 'og:title',
      content: 'Kubanisches Catering München | Hochzeit & Geburtstag',
    },
    {
      property: 'og:description',
      content:
        'Authentisches kubanisches Catering für Hochzeiten, Geburtstage und Events in München. Frisch zubereitet, professioneller Service.',
    },
    {
      property: 'og:image',
      content:
        'https://images.unsplash.com/photo-1519225421980-715cb0215aed?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80',
    },
    {
      name: 'robots',
      content: 'index, follow',
    },
  ],
  link: [
    {
      rel: 'canonical',
      href: 'https://asere-que-bola.de/catering',
    },
  ],
})

// Note: Schema.org structured data can be added via useHead or server-side rendering
</script>
