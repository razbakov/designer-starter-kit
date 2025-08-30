<template>
  <header
    class="sticky top-0 z-50 w-full border-b border-border/40 bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60"
  >
    <div
      class="container flex h-24 max-w-screen-2xl items-center justify-between"
    >
      <!-- Logo Section -->
      <div class="flex items-center space-x-2">
        <NuxtLink to="/" class="flex items-center">
          <img src="/logo.png" alt="Asere Que Bola" class="h-20 w-auto" />
        </NuxtLink>
      </div>

      <!-- Desktop Navigation -->
      <nav class="hidden md:flex items-center space-x-6 text-sm font-medium">
        <NuxtLink
          to="/"
          class="transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
        >
          Home
        </NuxtLink>
        <NuxtLink
          to="/menu"
          class="transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
        >
          Menü
        </NuxtLink>
        <NuxtLink
          to="/about"
          class="transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
        >
          Über Uns
        </NuxtLink>
        <NuxtLink
          to="/locations"
          class="transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
        >
          Standorte
        </NuxtLink>
        <NuxtLink
          to="/events"
          class="transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
        >
          Events
        </NuxtLink>
        <NuxtLink
          to="/contact"
          class="transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
        >
          Kontakt
        </NuxtLink>
      </nav>

      <!-- Right Section with Theme Toggle -->
      <div class="flex items-center space-x-2">
        <ThemeToggle />

        <!-- Mobile Menu Button -->
        <Button
          variant="ghost"
          size="sm"
          class="md:hidden"
          @click="toggleMobileMenu"
        >
          <svg
            v-if="!isMobileMenuOpen"
            class="h-5 w-5"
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
          <svg
            v-else
            class="h-5 w-5"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        </Button>
      </div>
    </div>

    <!-- Mobile Navigation Menu -->
    <div
      v-if="isMobileMenuOpen"
      class="md:hidden border-t border-border/40 bg-background/95 backdrop-blur"
    >
      <nav class="container py-4 space-y-2">
        <NuxtLink
          to="/"
          class="block px-2 py-2 text-sm font-medium transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
          @click="closeMobileMenu"
        >
          Home
        </NuxtLink>
        <NuxtLink
          to="/menu"
          class="block px-2 py-2 text-sm font-medium transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
          @click="closeMobileMenu"
        >
          Menü
        </NuxtLink>
        <NuxtLink
          to="/about"
          class="block px-2 py-2 text-sm font-medium transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
          @click="closeMobileMenu"
        >
          Über Uns
        </NuxtLink>
        <NuxtLink
          to="/locations"
          class="block px-2 py-2 text-sm font-medium transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
          @click="closeMobileMenu"
        >
          Standorte
        </NuxtLink>
        <NuxtLink
          to="/events"
          class="block px-2 py-2 text-sm font-medium transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
          @click="closeMobileMenu"
        >
          Events
        </NuxtLink>
        <NuxtLink
          to="/contact"
          class="block px-2 py-2 text-sm font-medium transition-colors hover:text-foreground/80 text-foreground/60"
          active-class="text-foreground"
          @click="closeMobileMenu"
        >
          Kontakt
        </NuxtLink>
      </nav>
    </div>
  </header>
</template>

<script setup>
const isMobileMenuOpen = ref(false)

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Close mobile menu when route changes
watch(
  () => useRoute().path,
  () => {
    closeMobileMenu()
  }
)
</script>
