<template>
  <section class="py-12 bg-muted/10">
    <div class="container px-4 md:px-6">
      <div class="text-center mb-8">
        <h2 class="text-3xl font-bold text-foreground mb-4">
          Authentische Kubanische Küche
        </h2>
        <p class="text-muted-foreground max-w-3xl mx-auto text-lg">
          Von unserem Nationalgericht Ropa Vieja bis zu hausgemachten Empanadas
          – erlebe authentische kubanische Küche mit frischen Zutaten und
          traditionellen Rezepten.
        </p>
      </div>

      <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-6 mb-8">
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
    name: 'Picaderas',
    description: 'Empanadillas, Croquetas, Quipes, Yuca Rellena',
    icon: '🥟',
  },
  {
    name: 'Platos Fuertes',
    description: 'Ropa Vieja Bowl, Pollo Caribeño Bowl',
    icon: '🍖',
  },
  {
    name: 'Sandguiches',
    description: 'El Cubano, Havana Night, Asere Que Bola',
    icon: '🥪',
  },
  {
    name: 'Hamburguesas',
    description: 'Frita Cubana, La Vegetariana',
    icon: '🍔',
  },
  {
    name: 'Beilagen & Saucen',
    description: 'Maniok-Pommes, Mojo Cubano, Piñita',
    icon: '🍟',
  },
  {
    name: 'Postres',
    description: 'Tres Leches, Mini Churros Rellenos',
    icon: '🍰',
  },
]
</script>
