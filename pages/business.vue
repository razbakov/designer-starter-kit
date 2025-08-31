<template>
  <div class="min-h-screen">
    <!-- Hero Section -->
    <section
      class="relative py-32 bg-gradient-to-br from-primary/5 via-background to-muted/10 overflow-hidden"
    >
      <div
        class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1511795409834-ef04bbd61622?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80')] bg-cover bg-center opacity-10"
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
              Business Partner
            </span>
            <div class="w-12 h-0.5 bg-primary"></div>
          </div>

          <h1
            class="text-5xl md:text-7xl font-bold mb-8 bg-gradient-to-r from-foreground via-foreground to-foreground/70 bg-clip-text text-transparent"
          >
            Partner für Event-Locations
          </h1>

          <p
            class="text-xl md:text-2xl text-muted-foreground leading-relaxed mb-12"
          >
            Erweitern Sie Ihr Angebot mit authentischem kubanischem Catering.
            Perfekt für Hochzeitslocation, Event-Venues und Veranstaltungsorte.
          </p>

          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <Button
              size="lg"
              class="rounded-full px-8 py-4 bg-primary hover:bg-primary/90 transition-all duration-200 hover:scale-105 shadow-lg"
              @click="scrollToPartnership"
            >
              Partnerschaft anfragen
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
              Unsere Services
            </Button>
          </div>
        </div>
      </div>
    </section>

    <!-- Why Partner With Us -->
    <section class="py-24">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Warum mit uns zusammenarbeiten?
          </h2>
          <p class="text-xl text-muted-foreground max-w-3xl mx-auto">
            Bieten Sie Ihren Kunden ein einzigartiges kulinarisches Erlebnis und
            differenzieren Sie sich von der Konkurrenz
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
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
                  d="M13 10V3L4 14h7v7l9-11h-7z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Einzigartiges Angebot</h3>
            <p class="text-muted-foreground">
              Authentisches kubanisches Streetfood hebt Sie von anderen
              Locations ab und begeistert Ihre Gäste.
            </p>
          </Card>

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
                  d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Zusätzliche Einnahmen</h3>
            <p class="text-muted-foreground">
              Profitieren Sie von attraktiven Provisionen und steigern Sie Ihren
              Umsatz pro Event.
            </p>
          </Card>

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
                  d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Rundum-Service</h3>
            <p class="text-muted-foreground">
              Wir übernehmen die komplette Abwicklung - Sie müssen sich um
              nichts kümmern.
            </p>
          </Card>
        </div>
      </div>
    </section>

    <!-- Services for Venues -->
    <section id="services" class="py-24 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Unsere Services für Locations
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
          <div>
            <img
              src="https://images.unsplash.com/photo-1555244162-803834f70033?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2070&q=80"
              alt="Catering Service"
              class="rounded-lg shadow-lg w-full h-96 object-cover"
            />
          </div>

          <div class="space-y-8">
            <div class="flex gap-4">
              <div
                class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center flex-shrink-0"
              >
                <svg
                  class="w-6 h-6 text-primary"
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
              </div>
              <div>
                <h3 class="text-xl font-bold mb-2">Hochzeits-Catering</h3>
                <p class="text-muted-foreground">
                  Komplettes Catering für Hochzeiten von 20-200 Personen.
                  Individuelle Menüs und professioneller Service.
                </p>
              </div>
            </div>

            <div class="flex gap-4">
              <div
                class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center flex-shrink-0"
              >
                <svg
                  class="w-6 h-6 text-primary"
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
              </div>
              <div>
                <h3 class="text-xl font-bold mb-2">Event-Catering</h3>
                <p class="text-muted-foreground">
                  Für alle Arten von Events: Geburtstage, Firmenfeiern, Jubiläen
                  und besondere Anlässe.
                </p>
              </div>
            </div>

            <div class="flex gap-4">
              <div
                class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center flex-shrink-0"
              >
                <svg
                  class="w-6 h-6 text-primary"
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
              </div>
              <div>
                <h3 class="text-xl font-bold mb-2">Foodtruck vor Ort</h3>
                <p class="text-muted-foreground">
                  Unser mobiler Foodtruck kommt direkt zu Ihrer Location und
                  sorgt für ein authentisches Erlebnis.
                </p>
              </div>
            </div>

            <div class="flex gap-4">
              <div
                class="w-12 h-12 bg-primary/10 rounded-full flex items-center justify-center flex-shrink-0"
              >
                <svg
                  class="w-6 h-6 text-primary"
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
              </div>
              <div>
                <h3 class="text-xl font-bold mb-2">Marketing-Unterstützung</h3>
                <p class="text-muted-foreground">
                  Gemeinsame Bewerbung, Foto-Material und Social Media Support
                  für Ihre Events.
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Partnership Models -->
    <section class="py-24">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Partnerschaftsmodelle
          </h2>
          <p class="text-xl text-muted-foreground max-w-3xl mx-auto">
            Wählen Sie das Modell, das am besten zu Ihrer Location passt
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <!-- Preferred Partner -->
          <Card
            class="p-8 text-center hover:shadow-lg transition-shadow border-2 border-primary/20"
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
                  d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"
                />
              </svg>
            </div>
            <div
              class="bg-primary text-white px-3 py-1 rounded-full text-sm font-semibold mb-4 inline-block"
            >
              EMPFOHLEN
            </div>
            <h3 class="text-2xl font-bold mb-4">Preferred Partner</h3>
            <p class="text-muted-foreground mb-6">
              Werden Sie unser bevorzugter Partner und profitieren Sie von
              exklusiven Vorteilen.
            </p>
            <ul class="text-left space-y-3 mb-8">
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                15% Provision pro Event
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Priorität bei Terminen
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Gemeinsames Marketing
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Exklusive Menü-Optionen
              </li>
            </ul>
            <div class="text-2xl font-bold text-primary mb-4">
              15% Provision
            </div>
          </Card>

          <!-- Standard Partner -->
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
                  d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Standard Partner</h3>
            <p class="text-muted-foreground mb-6">
              Perfekt für den Einstieg in unsere Partnerschaft.
            </p>
            <ul class="text-left space-y-3 mb-8">
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                10% Provision pro Event
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Flexible Terminplanung
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Standard Menü-Auswahl
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Basis Marketing-Support
              </li>
            </ul>
            <div class="text-2xl font-bold text-primary mb-4">
              10% Provision
            </div>
          </Card>

          <!-- Event-Based -->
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
                  d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"
                />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Event-basiert</h3>
            <p class="text-muted-foreground mb-6">
              Für gelegentliche Zusammenarbeit ohne feste Bindung.
            </p>
            <ul class="text-left space-y-3 mb-8">
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                5% Provision pro Event
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Keine Mindestabnahme
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Basis Menü-Auswahl
              </li>
              <li class="flex items-center gap-2">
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
                    d="M5 13l4 4L19 7"
                  />
                </svg>
                Verfügbarkeit nach Anfrage
              </li>
            </ul>
            <div class="text-2xl font-bold text-primary mb-4">5% Provision</div>
          </Card>
        </div>
      </div>
    </section>

    <!-- Success Stories -->
    <section class="py-24 bg-muted/30">
      <div class="container mx-auto px-4">
        <div class="text-center mb-16">
          <h2 class="text-4xl md:text-5xl font-bold mb-6">
            Erfolgsgeschichten
          </h2>
          <p class="text-xl text-muted-foreground">
            Unsere Partner berichten über ihre Erfahrungen
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
          <Card class="p-8">
            <div class="flex items-center mb-6">
              <img
                src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=687&q=80"
                alt="Partner"
                class="w-16 h-16 rounded-full object-cover mr-4"
              />
              <div>
                <div class="font-semibold">Marcus Weber</div>
                <div class="text-sm text-muted-foreground">
                  Schloss Nymphenburg Events
                </div>
              </div>
            </div>
            <p class="text-muted-foreground mb-4">
              "Die Zusammenarbeit mit Asere Que Bola hat unser Catering-Angebot
              revolutioniert. Unsere Hochzeitspaare sind begeistert von dem
              authentischen kubanischen Essen. Die Buchungen sind um 30%
              gestiegen!"
            </p>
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
          </Card>

          <Card class="p-8">
            <div class="flex items-center mb-6">
              <img
                src="https://images.unsplash.com/photo-1494790108755-2616c6d4c0e4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=687&q=80"
                alt="Partner"
                class="w-16 h-16 rounded-full object-cover mr-4"
              />
              <div>
                <div class="font-semibold">Sandra Müller</div>
                <div class="text-sm text-muted-foreground">
                  Villa Stuck Events
                </div>
              </div>
            </div>
            <p class="text-muted-foreground mb-4">
              "Professionell, zuverlässig und das Essen ist einfach fantastisch!
              Unsere Gäste fragen immer nach dem Catering. Die Partnerschaft ist
              ein echter Gewinn für unser Geschäft."
            </p>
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
          </Card>
        </div>
      </div>
    </section>

    <!-- Contact Form -->
    <section id="partnership" class="py-24">
      <div class="container mx-auto px-4">
        <div class="max-w-4xl mx-auto">
          <div class="text-center mb-16">
            <h2 class="text-4xl md:text-5xl font-bold mb-6">
              Werden Sie unser Partner
            </h2>
            <p class="text-xl text-muted-foreground">
              Lassen Sie uns gemeinsam außergewöhnliche Events schaffen
            </p>
          </div>

          <Card class="p-8">
            <form @submit.prevent="submitForm" class="space-y-6">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <Label for="contactName">Ansprechpartner *</Label>
                  <Input
                    id="contactName"
                    v-model="form.contactName"
                    type="text"
                    required
                    class="mt-2"
                    placeholder="Ihr Name"
                  />
                </div>
                <div>
                  <Label for="companyName">Firmenname *</Label>
                  <Input
                    id="companyName"
                    v-model="form.companyName"
                    type="text"
                    required
                    class="mt-2"
                    placeholder="Name Ihrer Location/Firma"
                  />
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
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

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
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
                  <Label for="partnershipType"
                    >Gewünschte Partnerschaft *</Label
                  >
                  <Select v-model="form.partnershipType" required>
                    <SelectTrigger class="mt-2">
                      <SelectValue placeholder="Wählen Sie ein Modell" />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectItem value="preferred"
                        >Preferred Partner (15%)</SelectItem
                      >
                      <SelectItem value="standard"
                        >Standard Partner (10%)</SelectItem
                      >
                      <SelectItem value="event-based"
                        >Event-basiert (5%)</SelectItem
                      >
                    </SelectContent>
                  </Select>
                </div>
              </div>

              <div>
                <Label for="location">Adresse Ihrer Location</Label>
                <Input
                  id="location"
                  v-model="form.location"
                  type="text"
                  class="mt-2"
                  placeholder="Vollständige Adresse"
                />
              </div>

              <div>
                <Label for="eventsPerMonth">Geschätzte Events pro Monat</Label>
                <Input
                  id="eventsPerMonth"
                  v-model="form.eventsPerMonth"
                  type="number"
                  class="mt-2"
                  placeholder="z.B. 5"
                  min="1"
                />
              </div>

              <div>
                <Label for="message">Nachricht</Label>
                <Textarea
                  id="message"
                  v-model="form.message"
                  class="mt-2"
                  rows="4"
                  placeholder="Erzählen Sie uns mehr über Ihre Location und Ihre Vorstellungen..."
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
                <span v-if="!isSubmitting">Partnerschaftsanfrage senden</span>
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
  contactName: '',
  companyName: '',
  email: '',
  phone: '',
  locationType: '',
  partnershipType: '',
  location: '',
  eventsPerMonth: '',
  message: '',
  privacy: false,
})

const isSubmitting = ref(false)

const submitForm = async () => {
  isSubmitting.value = true

  try {
    // Here you would typically send the form data to your backend
    console.log('Partnership form submitted:', form.value)

    // Simulate API call
    await new Promise((resolve) => setTimeout(resolve, 1000))

    // Show success message or redirect
    alert(
      'Vielen Dank für Ihr Interesse! Wir melden uns innerhalb von 24 Stunden bei Ihnen.'
    )

    // Reset form
    form.value = {
      contactName: '',
      companyName: '',
      email: '',
      phone: '',
      locationType: '',
      partnershipType: '',
      location: '',
      eventsPerMonth: '',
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
const scrollToPartnership = () => {
  document.getElementById('partnership')?.scrollIntoView({ behavior: 'smooth' })
}

const scrollToServices = () => {
  document.getElementById('services')?.scrollIntoView({ behavior: 'smooth' })
}

// SEO
useHead({
  title:
    'Business Partner | Event-Locations & Hochzeitslocations | Asere Que Bola',
  meta: [
    {
      name: 'description',
      content:
        'Werden Sie Partner von Asere Que Bola! Kubanisches Catering für Hochzeitslocations, Event-Venues und Veranstaltungsorte. Attraktive Provisionen und Rundum-Service.',
    },
    {
      name: 'keywords',
      content:
        'Catering Partner München, Hochzeitslocation Partner, Event Venue Catering, Foodtruck Partner, Business Catering München',
    },
    {
      property: 'og:title',
      content: 'Business Partner | Event-Locations & Hochzeitslocations',
    },
    {
      property: 'og:description',
      content:
        'Werden Sie Partner von Asere Que Bola! Kubanisches Catering für Event-Locations mit attraktiven Provisionen.',
    },
    {
      property: 'og:image',
      content:
        'https://images.unsplash.com/photo-1511795409834-ef04bbd61622?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2069&q=80',
    },
    {
      name: 'robots',
      content: 'index, follow',
    },
  ],
  link: [
    {
      rel: 'canonical',
      href: 'https://asere-que-bola.de/business',
    },
  ],
})

// Note: Schema.org structured data can be added via useHead or server-side rendering
</script>
