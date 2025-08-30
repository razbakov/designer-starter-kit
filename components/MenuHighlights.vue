<template>
  <section class="py-12 bg-muted/10">
    <div class="container px-4 md:px-6">
      <div class="text-center mb-8">
        <h2 class="text-3xl font-bold text-foreground mb-4">
          Authentische Kubanische Küche
        </h2>
        <p class="text-muted-foreground max-w-3xl mx-auto text-lg">
          Von traditioneller Ropa Vieja bis hin zu knusprigen Tostones – erlebe
          die vielfältigen Aromen der Karibik mit unseren handgemachten
          Spezialitäten.
        </p>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-8">
        <div
          v-for="category in menuCategories"
          :key="category.name"
          class="text-center"
        >
          <div class="text-4xl mb-2">{{ category.icon }}</div>
          <h3 class="font-semibold text-foreground mb-1">
            {{ category.name }}
          </h3>
          <p class="text-sm text-muted-foreground">
            {{ category.description }}
          </p>
        </div>
      </div>

      <div class="text-center">
        <NuxtLink to="/menu">
          <Button
            size="lg"
            class="bg-primary hover:bg-primary/90 text-lg px-8 py-3"
          >
            Speisekarte entdecken
          </Button>
        </NuxtLink>
        <p class="text-sm text-muted-foreground mt-2">
          Preise ab €8,90 • Täglich frisch zubereitet
        </p>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
interface MenuCategory {
  name: string
  description: string
  icon: string
}

const menuCategories: MenuCategory[] = [
  {
    name: 'Hauptgerichte',
    description: 'Ropa Vieja, Mojo Pork, Picadillo',
    icon: '🍖',
  },
  {
    name: 'Sandwiches',
    description: 'Cubano, Medianoche, Pan con Lechón',
    icon: '🥪',
  },
  {
    name: 'Beilagen',
    description: 'Tostones, Yuca, Schwarze Bohnen',
    icon: '🍌',
  },
  {
    name: 'Desserts',
    description: 'Tres Leches, Flan, Churros',
    icon: '🍰',
  },
]
</script>
