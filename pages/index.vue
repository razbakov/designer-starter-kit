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
              src="https://images.unsplash.com/photo-1504609813442-a8924e83f76e?w=400&h=400&fit=crop&crop=center"
              alt="Deutschland Dance Festival 2025"
              class="w-full aspect-square rounded-lg shadow-sm"
            />

            <!-- Hosted By Section - Desktop Only -->
            <div class="hidden lg:block mt-6">
              <h3 class="text-sm font-medium text-muted-foreground mb-3">
                Organized By
              </h3>
              <div class="space-y-3">
                <div class="flex items-center gap-3">
                  <div
                    class="w-8 h-8 bg-red-500 rounded-full flex items-center justify-center"
                  >
                    <span class="text-white text-sm font-medium">D</span>
                  </div>
                  <span class="text-sm font-medium">DDF Organization Team</span>
                </div>
                <div class="flex items-center gap-3">
                  <div
                    class="w-8 h-8 bg-blue-500 rounded-full flex items-center justify-center"
                  >
                    <span class="text-white text-sm font-medium">M</span>
                  </div>
                  <span class="text-sm font-medium"
                    >Meet and Dance Tanzschule</span
                  >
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
              🕺 Featured Dance Festival
            </Badge>
          </div>

          <!-- Event Title -->
          <h1 class="text-3xl lg:text-4xl font-bold text-foreground mb-6">
            DDF 2025 – Deutschland Dance Festival
          </h1>

          <!-- Event Meta Info -->
          <div class="space-y-4 mb-8">
            <!-- Event Schedule -->
            <div class="space-y-4">
              <div class="flex items-center justify-between">
                <EventSchedule
                  :schedule="[
                    {
                      date: 'Friday, October 17th, 2025',
                      startTime: '6:00 PM',
                      endTime: '4:00 AM',
                    },
                    {
                      date: 'Saturday, October 18th, 2025',
                      startTime: '1:30 PM',
                      endTime: '5:00 AM',
                    },
                  ]"
                />
                <Button
                  variant="outline"
                  size="sm"
                  @click="showSchedule = !showSchedule"
                  class="flex-shrink-0 ml-4"
                >
                  <Icon
                    :name="
                      showSchedule ? 'mdi:chevron-up' : 'mdi:calendar-clock'
                    "
                    class="w-4 h-4 mr-2"
                  />
                  {{ showSchedule ? 'Hide Schedule' : 'See Schedule' }}
                </Button>
              </div>

              <!-- Detailed Festival Schedule -->
              <div v-if="showSchedule" class="mt-6">
                <FestivalSchedule />
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div
                class="w-12 h-12 bg-muted rounded-lg flex items-center justify-center border border-orange-200"
              >
                <Icon name="mdi:map-marker" class="w-6 h-6 text-orange-300" />
              </div>
              <div>
                <p class="font-medium text-foreground">
                  Meet and Dance Tanzschule
                </p>
                <p class="text-sm text-muted-foreground">
                  Münchner Straße 87b, 85221 Dachau
                </p>
              </div>
            </div>
          </div>

          <!-- Registration Section -->
          <div class="bg-muted/30 rounded-lg p-6 mb-8">
            <h3 class="font-semibold text-foreground mb-2">
              Tickets & Registration
            </h3>
            <p class="text-sm text-muted-foreground mb-4">
              Entry only with Fullpass / Day-Pass / Party-Pass or Social-Pass.
              By purchasing a pass, you agree to photos and videos being used
              for promotional purposes.
            </p>

            <!-- Price Increase Timer -->
            <PriceIncreaseTimer
              target-date="2025-09-31T23:59:59"
              message="Early Bird pricing ends soon! Secure your spot before prices increase."
            />

            <Button class="w-full bg-purple-600 hover:bg-purple-700 text-white">
              Get Your Tickets
            </Button>
          </div>

          <!-- About Event -->
          <div id="about" class="mb-8">
            <h3 class="font-semibold text-foreground mb-4">About Event</h3>
            <div
              class="prose prose-sm max-w-none text-muted-foreground space-y-4"
            >
              <p>
                Our concept combines high dance quality, an inclusive social
                atmosphere, and active care for our participants. We believe
                that dance is not only an art form but also an opportunity to
                connect with others, grow together, and create an environment
                where everyone feels seen, respected, and supported.
              </p>

              <div class="space-y-2 my-4">
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">🕺</span>
                  <span>High dance quality with international teachers</span>
                </p>
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">🤝</span>
                  <span>Inclusive social atmosphere</span>
                </p>
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">❤️</span>
                  <span
                    >Active care for participants - "Caring is Sharing"</span
                  >
                </p>
                <p class="flex items-center gap-2">
                  <span class="text-yellow-500">🚫</span>
                  <span>Zero tolerance for discrimination</span>
                </p>
              </div>

              <!-- Kizomba Section -->
              <div id="artists" class="bg-muted/20 rounded-lg p-4 my-6">
                <h4 class="font-semibold text-foreground mb-3">
                  🎵 Kizomba Artists & DJs
                </h4>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div>
                    <p class="font-medium mb-2">Teachers:</p>
                    <ul class="text-sm space-y-1">
                      <li>JP & Stephy (FR)</li>
                      <li>Jin & Sonja (FR / AT)</li>
                      <li>Jeff & Ghys (FR)</li>
                      <li>Sorin & Kathlen (GER)</li>
                      <li>Sani Groovemaster (CZE)</li>
                      <li>Gloire Musenga (FR)</li>
                      <li>George & Iva (GER)</li>
                      <li>Fajul (DE)</li>
                      <li>Donald Wilson & Claudia (CH / GER)</li>
                      <li>Maja (DE)</li>
                    </ul>
                  </div>
                  <div>
                    <p class="font-medium mb-2">DJs:</p>
                    <ul class="text-sm space-y-1">
                      <li>DJ Remcy</li>
                      <li>DJ Sorin</li>
                      <li>DJ Roberto</li>
                      <li>DJ Charley Raymdtc</li>
                      <li>DJ Saul</li>
                    </ul>
                  </div>
                </div>
              </div>

              <!-- Salsa Section -->
              <div class="bg-muted/20 rounded-lg p-4 my-6">
                <h4 class="font-semibold text-foreground mb-3">
                  🎺 Salsa Artists & DJs
                </h4>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div>
                    <p class="font-medium mb-2">Artists:</p>
                    <ul class="text-sm space-y-1">
                      <li>Peyman (GER)</li>
                      <li>Milaila (IT)</li>
                      <li>Joycce (GER)</li>
                      <li>Anzo & Bella (GER)</li>
                      <li>Shahin (GER)</li>
                    </ul>
                  </div>
                  <div>
                    <p class="font-medium mb-2">DJs:</p>
                    <ul class="text-sm space-y-1">
                      <li>DJ Mik & Jorge</li>
                      <li>Djane Elena</li>
                      <li>DJ Saul</li>
                    </ul>
                  </div>
                </div>
              </div>

              <!-- Bachata Section -->
              <div class="bg-muted/20 rounded-lg p-4 my-6">
                <h4 class="font-semibold text-foreground mb-3">
                  🎶 Bachata Artists & DJs
                </h4>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                  <div>
                    <p class="font-medium mb-2">Artists:</p>
                    <ul class="text-sm space-y-1">
                      <li>Alex & Lu (GER)</li>
                      <li>Johann & Anastasiia (GER)</li>
                      <li>Philipp & Anastasiia (GER)</li>
                      <li>Jermaine & Melina (GER)</li>
                      <li>Bruno & Sonja (GER)</li>
                      <li>Tobias & Sylvia (GER)</li>
                      <li>Erland & Larissa (GER)</li>
                    </ul>
                  </div>
                  <div>
                    <p class="font-medium mb-2">DJs:</p>
                    <ul class="text-sm space-y-1">
                      <li>DJ Tomquez</li>
                      <li>DJ Bullet</li>
                      <li>DJ Rob</li>
                    </ul>
                  </div>
                </div>
              </div>

              <!-- Our Concept -->
              <div class="bg-muted/20 rounded-lg p-4 my-6">
                <h4 class="font-semibold text-foreground mb-3">
                  🎯 Our Concept in Detail
                </h4>
                <div class="space-y-4">
                  <div>
                    <p class="font-medium">1. Quality</p>
                    <ul class="text-sm mt-2 space-y-1 ml-4">
                      <li>
                        • Top-notch dance school environment with optimal floor
                        and sound system
                      </li>
                      <li>• Internationally experienced teachers</li>
                      <li>
                        • Group coaching sessions with limited spots for
                        individual feedback
                      </li>
                    </ul>
                  </div>
                  <div>
                    <p class="font-medium">2. Social Atmosphere</p>
                    <ul class="text-sm mt-2 space-y-1 ml-4">
                      <li>
                        • Proven party concept from Austria - ETHOS powered by
                        Kizcare
                      </li>
                      <li>
                        • Teachers as role models fostering inclusive atmosphere
                      </li>
                      <li>
                        • Carefully selected social dancers with positive
                        mindset
                      </li>
                    </ul>
                  </div>
                  <div>
                    <p class="font-medium">3. Caring - Well-being</p>
                    <ul class="text-sm mt-2 space-y-1 ml-4">
                      <li>
                        • "Caring is Sharing" - focus on participant well-being
                      </li>
                      <li>
                        • Zero tolerance for discrimination - safe space for
                        everyone
                      </li>
                      <li>
                        • Refreshments and food available to keep participants
                        energized
                      </li>
                    </ul>
                  </div>
                </div>
              </div>

              <p class="text-sm italic">
                Name changes are possible for an additional fee of 15€ until
                September 31, 2025. Tickets will also be available at the door,
                but at higher prices.
              </p>
            </div>
          </div>

          <!-- Tags -->
          <div class="mb-8">
            <div class="flex flex-wrap gap-2">
              <Badge variant="outline" class="text-xs"># Kizomba</Badge>
              <Badge variant="outline" class="text-xs"># Salsa</Badge>
              <Badge variant="outline" class="text-xs"># Bachata</Badge>
              <Badge variant="outline" class="text-xs"># Dance Festival</Badge>
              <Badge variant="outline" class="text-xs"># Social Dancing</Badge>
            </div>
          </div>

          <!-- Location -->
          <div id="location">
            <h3 class="font-semibold text-foreground mb-4">Location</h3>
            <div class="bg-muted/30 rounded-lg p-4">
              <h4 class="font-medium text-foreground">
                Meet and Dance Tanzschule
              </h4>
              <p class="text-sm text-muted-foreground">
                Münchner Straße 87b, 85221 Dachau, Germany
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
            Organized By
          </h3>
          <div class="space-y-3">
            <div class="flex items-center gap-3">
              <div
                class="w-8 h-8 bg-red-500 rounded-full flex items-center justify-center"
              >
                <span class="text-white text-sm font-medium">D</span>
              </div>
              <span class="text-sm font-medium">DDF Organization Team</span>
            </div>
            <div class="flex items-center gap-3">
              <div
                class="w-8 h-8 bg-blue-500 rounded-full flex items-center justify-center"
              >
                <span class="text-white text-sm font-medium">M</span>
              </div>
              <span class="text-sm font-medium">Meet and Dance Tanzschule</span>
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

<script setup lang="ts">
const showSchedule = ref(false)
</script>
