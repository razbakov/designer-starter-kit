<template>
  <div class="min-h-screen bg-muted">
    <!-- Header -->
    <header>
      <div class="container mx-auto px-4 py-4">
        <nav class="flex items-center justify-between">
          <div class="flex items-center gap-6">
            <div class="flex items-center gap-2">
              <div class="w-6 h-6 bg-primary rounded"></div>
              <span class="font-semibold">WeDance</span>
            </div>
            <div class="hidden md:flex items-center gap-6 text-sm">
              <a
                href="#"
                class="text-foreground hover:text-primary transition-colors"
                >Events</a
              >
              <a
                href="#"
                class="text-muted-foreground hover:text-foreground transition-colors"
                >Calendars</a
              >
              <a
                href="#"
                class="text-muted-foreground hover:text-foreground transition-colors"
                >Discover</a
              >
            </div>
          </div>
          <div class="flex items-center gap-4">
            <span class="text-sm text-muted-foreground hidden md:block"
              >4:42 PM GMT+2</span
            >
            <Button variant="outline" size="sm" class="hidden sm:flex"
              >Create Event</Button
            >
            <Button variant="ghost" size="icon" class="md:hidden">
              <svg
                class="w-5 h-5"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M4 6h16M4 12h16M4 18h16"
                />
              </svg>
            </Button>
            <div class="w-8 h-8 bg-muted rounded-full"></div>
          </div>
        </nav>
      </div>
    </header>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-6 md:py-8">
      <div
        class="grid grid-cols-1 lg:grid-cols-3 gap-6 lg:gap-8 max-w-4xl mx-auto"
      >
        <!-- Left Column - Event Image -->
        <div class="lg:col-span-1 order-1 lg:order-1">
          <div class="lg:sticky lg:top-8">
            <img
              src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=400&h=300&fit=crop&crop=center"
              alt="Event cover"
              class="w-full aspect-square rounded-lg shadow-sm"
            />

            <!-- Hosted By Section - Desktop Only -->
            <div class="hidden lg:block mt-6">
              <h3 class="text-sm font-medium text-muted-foreground mb-3">
                Hosted By
              </h3>
              <div class="space-y-3">
                <div class="flex items-center gap-3">
                  <div
                    class="w-8 h-8 bg-amber-500 rounded-full flex items-center justify-center"
                  >
                    <span class="text-white text-sm font-medium">R</span>
                  </div>
                  <span class="text-sm font-medium">Robina von Stein</span>
                </div>
                <div class="flex items-center gap-3">
                  <div
                    class="w-8 h-8 bg-green-500 rounded-full flex items-center justify-center"
                  >
                    <span class="text-white text-sm font-medium">P</span>
                  </div>
                  <span class="text-sm font-medium">Philipp Kirchhoff</span>
                </div>
                <div class="flex items-center gap-3">
                  <div
                    class="w-8 h-8 bg-purple-500 rounded-full flex items-center justify-center"
                  >
                    <span class="text-white text-sm font-medium">E</span>
                  </div>
                  <span class="text-sm font-medium">Elisabeth Schrey</span>
                </div>
              </div>

              <!-- Going Count -->
              <div class="mt-6">
                <p class="text-sm font-medium text-foreground mb-2">60 Going</p>
                <div class="flex items-center gap-1">
                  <div class="flex -space-x-2">
                    <div
                      class="w-6 h-6 bg-red-500 rounded-full border-2 border-background"
                    ></div>
                    <div
                      class="w-6 h-6 bg-blue-500 rounded-full border-2 border-background"
                    ></div>
                    <div
                      class="w-6 h-6 bg-green-500 rounded-full border-2 border-background"
                    ></div>
                    <div
                      class="w-6 h-6 bg-purple-500 rounded-full border-2 border-background"
                    ></div>
                  </div>
                  <span class="text-xs text-muted-foreground ml-2"
                    >Jerrit Jungmann, Victor Szabo and 58 others</span
                  >
                </div>
              </div>

              <!-- Contact Actions -->
              <div class="mt-6 space-y-2">
                <Button
                  variant="ghost"
                  size="sm"
                  class="w-full justify-start text-muted-foreground"
                >
                  Contact the Host
                </Button>
                <Button
                  variant="ghost"
                  size="sm"
                  class="w-full justify-start text-muted-foreground"
                >
                  Report Event
                </Button>
              </div>
            </div>
          </div>
        </div>

        <!-- Right Column - Event Details -->
        <div class="lg:col-span-2 order-2 lg:order-2">
          <!-- Featured Badge -->
          <div class="mb-4">
            <Badge
              variant="secondary"
              class="bg-orange-100 text-orange-800 border-orange-200"
            >
              📍 Featured in Munich
            </Badge>
          </div>

          <!-- Event Title -->
          <h1 class="text-3xl lg:text-4xl font-bold text-foreground mb-6">
            Energy Morning Run and/or Coffee @Bits & Pretzels
          </h1>

          <!-- Event Meta Info -->
          <div class="space-y-4 mb-8">
            <div class="flex items-start gap-3">
              <div
                class="w-12 h-12 bg-muted rounded-lg flex items-center justify-center border"
              >
                <span class="text-lg font-bold text-primary">29</span>
              </div>
              <div>
                <p class="font-medium text-foreground">Monday, September 29</p>
                <p class="text-sm text-muted-foreground">7:30 AM - 9:00 AM</p>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div
                class="w-12 h-12 bg-muted rounded-lg flex items-center justify-center border"
              >
                <span class="text-lg">📍</span>
              </div>
              <div>
                <p class="font-medium text-foreground">LAP COFFEE</p>
                <p class="text-sm text-muted-foreground">München, Bayern</p>
              </div>
            </div>
          </div>

          <!-- Registration Section -->
          <div class="bg-muted/30 rounded-lg p-6 mb-8">
            <h3 class="font-semibold text-foreground mb-2">Registration</h3>
            <p class="text-sm text-muted-foreground mb-4">
              Welcome! To join the event, please register below.
            </p>

            <div class="flex items-center gap-3 mb-4">
              <div
                class="w-8 h-8 bg-purple-500 rounded-full flex items-center justify-center"
              >
                <span class="text-white text-sm font-medium">A</span>
              </div>
              <div>
                <p class="text-sm font-medium">Aleksey Razbakov</p>
                <p class="text-xs text-muted-foreground">
                  razbakov.aleksey@gmail.com
                </p>
              </div>
            </div>

            <Button class="w-full bg-purple-600 hover:bg-purple-700 text-white">
              One-Click RSVP
            </Button>
          </div>

          <!-- About Event -->
          <div class="mb-8">
            <h3 class="font-semibold text-foreground mb-4">About Event</h3>
            <div
              class="prose prose-sm max-w-none text-muted-foreground space-y-4"
            >
              <p>
                Contrarian Ventures together with DeepTech & Climate Fonds and
                Allianz Climate team are inviting you to kick off Bits &
                Pretzels the right way: fresh air, good energy, and even better
                people.
              </p>

              <p>
                Meet us Monday morning at 7:30 in front of Lap Coffee (you can
                drop your bags inside). We'll take a relaxed 6 km loop through
                the Englischer Garten, then return to Lap for coffee &
                croissants, perfect fuel for the week ahead.
              </p>

              <p>
                If you don't feel like running, pop by around 8 for just coffee
                and carbs! Some of our team will be there too!
              </p>

              <p>
                No racing, no pressure, just a friendly pace, good
                conversations, and time to connect around climate, energy, and
                deep tech before the conference buzz takes over.
              </p>

              <div class="space-y-2 my-4">
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">👋</span>
                  <span>All levels welcome</span>
                </p>
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">☕</span>
                  <span>Post-run refuel at Lap</span>
                </p>
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">⚡</span>
                  <span>Your green-energy boost for a hectic week</span>
                </p>
              </div>

              <p>
                Come run, connect, and start Bits & Pretzels with vibe &
                purpose.
              </p>

              <p class="font-medium">xx</p>
              <p class="font-medium">Elisabeth, Philipp + Robina</p>
            </div>
          </div>

          <!-- Tags -->
          <div class="mb-8">
            <div class="flex flex-wrap gap-2">
              <Badge variant="outline" class="text-xs"># Climate</Badge>
              <Badge variant="outline" class="text-xs"># Fitness</Badge>
            </div>
          </div>

          <!-- Location -->
          <div>
            <h3 class="font-semibold text-foreground mb-4">Location</h3>
            <div class="bg-muted/30 rounded-lg p-4">
              <h4 class="font-medium text-foreground">LAP COFFEE</h4>
              <p class="text-sm text-muted-foreground">
                Barer Str. 54, 80799 München, Germany
              </p>
            </div>
          </div>
        </div>
      </div>

      <!-- Hosted By and Going Section - Mobile Bottom, Desktop Sidebar -->
      <div class="lg:hidden mt-8 space-y-8">
        <!-- Hosted By Section -->
        <div>
          <h3 class="text-sm font-medium text-muted-foreground mb-3">
            Hosted By
          </h3>
          <div class="space-y-3">
            <div class="flex items-center gap-3">
              <div
                class="w-8 h-8 bg-amber-500 rounded-full flex items-center justify-center"
              >
                <span class="text-white text-sm font-medium">R</span>
              </div>
              <span class="text-sm font-medium">Robina von Stein</span>
            </div>
            <div class="flex items-center gap-3">
              <div
                class="w-8 h-8 bg-green-500 rounded-full flex items-center justify-center"
              >
                <span class="text-white text-sm font-medium">P</span>
              </div>
              <span class="text-sm font-medium">Philipp Kirchhoff</span>
            </div>
            <div class="flex items-center gap-3">
              <div
                class="w-8 h-8 bg-purple-500 rounded-full flex items-center justify-center"
              >
                <span class="text-white text-sm font-medium">E</span>
              </div>
              <span class="text-sm font-medium">Elisabeth Schrey</span>
            </div>
          </div>
        </div>

        <!-- Going Count -->
        <div>
          <p class="text-sm font-medium text-foreground mb-2">60 Going</p>
          <div class="flex items-center gap-1">
            <div class="flex -space-x-2">
              <div
                class="w-6 h-6 bg-red-500 rounded-full border-2 border-background"
              ></div>
              <div
                class="w-6 h-6 bg-blue-500 rounded-full border-2 border-background"
              ></div>
              <div
                class="w-6 h-6 bg-green-500 rounded-full border-2 border-background"
              ></div>
              <div
                class="w-6 h-6 bg-purple-500 rounded-full border-2 border-background"
              ></div>
            </div>
            <span class="text-xs text-muted-foreground ml-2"
              >Jerrit Jungmann, Victor Szabo and 58 others</span
            >
          </div>
        </div>

        <!-- Contact Actions -->
        <div class="space-y-2">
          <Button
            variant="ghost"
            size="sm"
            class="w-full justify-start text-muted-foreground"
          >
            Contact the Host
          </Button>
          <Button
            variant="ghost"
            size="sm"
            class="w-full justify-start text-muted-foreground"
          >
            Report Event
          </Button>
        </div>
      </div>
    </main>

    <!-- Footer -->
    <footer class="border-t border-border mt-12 md:mt-16">
      <div class="container mx-auto px-4 py-6 md:py-8">
        <div
          class="flex flex-col md:flex-row items-center justify-between gap-4"
        >
          <div class="flex items-center gap-6 text-sm text-muted-foreground">
            <a href="#" class="hover:text-foreground transition-colors"
              >Discover</a
            >
            <a href="#" class="hover:text-foreground transition-colors"
              >Pricing</a
            >
            <a href="#" class="hover:text-foreground transition-colors">Help</a>
          </div>
          <div class="flex items-center gap-4">
            <a
              href="#"
              class="text-muted-foreground hover:text-foreground transition-colors"
            >
              <span class="sr-only">Twitter</span>
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                <path
                  d="M8.29 20.251c7.547 0 11.675-6.253 11.675-11.675 0-.178 0-.355-.012-.53A8.348 8.348 0 0022 5.92a8.19 8.19 0 01-2.357.646 4.118 4.118 0 001.804-2.27 8.224 8.224 0 01-2.605.996 4.107 4.107 0 00-6.993 3.743 11.65 11.65 0 01-8.457-4.287 4.106 4.106 0 001.27 5.477A4.072 4.072 0 012.8 9.713v.052a4.105 4.105 0 003.292 4.022 4.095 4.095 0 01-1.853.07 4.108 4.108 0 003.834 2.85A8.233 8.233 0 012 18.407a11.616 11.616 0 006.29 1.84"
                />
              </svg>
            </a>
            <a
              href="#"
              class="text-muted-foreground hover:text-foreground transition-colors"
            >
              <span class="sr-only">Instagram</span>
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24">
                <path
                  d="M12.017 0C5.396 0 .029 5.367.029 11.987c0 6.62 5.367 11.987 11.988 11.987s11.987-5.367 11.987-11.987C24.014 5.367 18.647.001 12.017.001zM8.449 16.988c-1.297 0-2.448-.49-3.323-1.297C4.198 14.895 3.708 13.744 3.708 12.447s.49-2.448 1.418-3.323c.875-.875 2.026-1.297 3.323-1.297s2.448.422 3.323 1.297c.928.875 1.418 2.026 1.418 3.323s-.49 2.448-1.418 3.244c-.875.807-2.026 1.297-3.323 1.297zm7.83-9.404h-1.297V6.287h1.297v1.297zm-1.297 2.448c-.875-.875-2.026-1.297-3.323-1.297s-2.448.422-3.323 1.297c-.928.875-1.418 2.026-1.418 3.323s.49 2.448 1.418 3.244c.875.807 2.026 1.297 3.323 1.297s2.448-.49 3.323-1.297c.928-.807 1.418-1.959 1.418-3.244s-.49-2.448-1.418-3.323z"
                />
              </svg>
            </a>
          </div>
        </div>
        <div class="mt-6 text-center">
          <p class="text-sm text-muted-foreground">
            <a href="#" class="text-info hover:underline"
              >Host your event with Luma ↗</a
            >
          </p>
        </div>
      </div>
    </footer>
  </div>
</template>
