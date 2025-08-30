<template>
  <footer class="border-t border-border bg-background">
    <div class="container py-8 md:py-12">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
        <!-- Logo and Description -->
        <div class="md:col-span-2">
          <div class="flex items-center space-x-2 mb-4">
            <img src="/logo.png" alt="Asere Que Bola" class="h-8 w-auto" />
            <span class="font-bold text-lg text-foreground"
              >Asere Que Bola</span
            >
          </div>
          <p class="text-muted-foreground text-sm max-w-md">
            Kubanisches Foodtruck in München - Erlebe den Geschmack der Karibik
            mit frischem, handgemachtem Streetfood.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h3 class="font-semibold text-foreground mb-4">Navigation</h3>
          <ul class="space-y-2 text-sm">
            <li>
              <NuxtLink
                to="/"
                class="text-muted-foreground hover:text-foreground transition-colors"
              >
                Home
              </NuxtLink>
            </li>
            <li>
              <NuxtLink
                to="/menu"
                class="text-muted-foreground hover:text-foreground transition-colors"
              >
                Menü
              </NuxtLink>
            </li>
            <li>
              <NuxtLink
                to="/about"
                class="text-muted-foreground hover:text-foreground transition-colors"
              >
                Über Uns
              </NuxtLink>
            </li>
            <li>
              <NuxtLink
                to="/locations"
                class="text-muted-foreground hover:text-foreground transition-colors"
              >
                Standorte
              </NuxtLink>
            </li>
          </ul>
        </div>

        <!-- Resources -->
        <div>
          <h3 class="font-semibold text-foreground mb-4">Kontakt</h3>
          <ul class="space-y-2 text-sm">
            <li class="text-muted-foreground">📧 kontakt@asere.de</li>
            <li class="text-muted-foreground">📱 +49 89 123 456 789</li>
            <li class="text-muted-foreground">📍 München, Deutschland</li>
            <li>
              <NuxtLink
                to="/contact"
                class="text-muted-foreground hover:text-foreground transition-colors"
              >
                Kontakt aufnehmen
              </NuxtLink>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom Section -->
      <div
        class="mt-8 pt-8 border-t border-border flex flex-col md:flex-row justify-between items-center"
      >
        <p class="text-sm text-muted-foreground">
          © {{ new Date().getFullYear() }} Asere Que Bola. All rights reserved.
        </p>
      </div>
    </div>
  </footer>
</template>
