<template>
  <div class="min-h-screen bg-background">
    <!-- Hero Section -->
    <section
      class="relative py-20 md:py-32 bg-gradient-to-br from-primary/20 via-primary/10 to-background overflow-hidden"
    >
      <div
        class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=1920&h=1080&fit=crop')] bg-cover bg-center opacity-5"
      ></div>
      <div class="relative container px-4 md:px-6">
        <div class="text-center max-w-4xl mx-auto">
          <div
            class="inline-flex items-center px-4 py-2 rounded-full bg-primary/10 text-primary text-sm font-medium mb-6"
          >
            🇨🇺 Authentisch Kubanisch
          </div>
          <h1
            class="text-5xl md:text-7xl font-bold text-foreground mb-6 leading-tight"
          >
            Unsere
            <span class="text-primary">Speisekarte</span>
          </h1>
          <p
            class="text-xl md:text-2xl text-muted-foreground max-w-3xl mx-auto leading-relaxed"
          >
            Von traditionellen Rezepten bis zu modernen Interpretationen -
            entdecke die vielfältigen Aromen der Karibik
          </p>
        </div>
      </div>
    </section>

    <!-- Menu Navigation -->
    <section
      class="py-4 bg-background/95 backdrop-blur-md sticky top-0 z-50 border-b border-border/50 shadow-sm"
    >
      <div class="container px-4 md:px-6">
        <!-- Category Filters -->
        <div class="flex flex-wrap justify-center gap-3">
          <Button
            variant="outline"
            size="sm"
            @click="setActiveFilter('all')"
            :class="[
              'rounded-full px-4 py-2 transition-all duration-200 font-medium text-sm',
              activeFilter === 'all'
                ? 'bg-primary text-primary-foreground shadow-lg scale-105 hover:bg-primary/90 hover:text-primary-foreground'
                : 'hover:bg-primary/10 hover:text-primary hover:scale-105',
            ]"
          >
            ✨ Alle
          </Button>
          <Button
            v-for="section in menuSections"
            :key="section.id"
            variant="outline"
            size="sm"
            @click="setActiveFilter(section.id)"
            :class="[
              'rounded-full px-4 py-2 transition-all duration-200 font-medium text-sm',
              activeFilter === section.id
                ? 'bg-primary text-primary-foreground shadow-lg scale-105 hover:bg-primary/90 hover:text-primary-foreground'
                : 'hover:bg-primary/10 hover:text-primary hover:scale-105',
            ]"
          >
            {{ section.icon }} {{ section.name }}
          </Button>
        </div>
      </div>
    </section>

    <!-- Menu Sections -->
    <div class="container px-4 md:px-6 py-16 space-y-20">
      <!-- Picaderas / Starters -->
      <section
        id="starters"
        v-show="shouldShowSection('starters')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🥟
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Picaderas
          </h2>
          <div class="text-lg text-muted-foreground mb-2">Vorspeisen</div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Kleine Köstlichkeiten zum Teilen - perfekt um die kubanischen Aromen
            zu entdecken
          </p>
        </div>

        <div class="grid gap-8 max-w-4xl mx-auto">
          <MenuItemCard
            title="Empanadillas Criollas"
            subtitle="Teigtaschen"
            description="Mit Schwarzem-Bohnenmus und Käse oder mit Hühnchen, Curry und Kokosnuss oder mit Pulled Pork"
            image="https://images.unsplash.com/photo-1601924994987-69e26d50dc26?w=400&h=300&fit=crop"
          />

          <MenuItemCard
            title="Croquetas A La Abuela"
            description="Bechamel Kroketten mit Spinat"
            image="https://images.unsplash.com/photo-1574484284002-952d92456975?w=400&h=300&fit=crop"
          />

          <MenuItemCard
            title="Quipes / Kipes"
            description="Hergestellt aus Bulgurweizen und gewürztem Hackfleisch"
            image="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400&h=300&fit=crop"
            info="Quipes sind eine köstliche Spezialität, die aus einer Mischung von Bulgur und gewürztem Hackfleisch hergestellt wird. Sie werden traditionell in Tropfenform geformt und knusprig gebraten serviert."
          />

          <MenuItemCard
            title="Yuca Rellena"
            subtitle="Maniok-Bällchen"
            description="Gefüllt mit Käse"
            image="https://images.unsplash.com/photo-1606491956689-2ea866880c84?w=400&h=300&fit=crop"
            info="Maniok hat einen vollen, kartoffel ähnlichen Geschmack und wird häufig in der kreolischen Küche verwendet. Maniok, auch bekannt als Cassava oder Yuca, ist eine vielseitige Wurzelknolle, die weltweit in vielen Kulturen geschätzt wird."
          />

          <MenuItemCard
            title="Papas Rellenas"
            subtitle="Kartoffelbällchen"
            description="Gefüllt mit Käse"
            image="https://images.unsplash.com/photo-1553909489-cd47e0ef937f?w=400&h=300&fit=crop"
          />
        </div>
      </section>

      <!-- Platos Fuertes / Main Dishes -->
      <section
        id="mains"
        v-show="shouldShowSection('mains')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🍖
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Platos Fuertes
          </h2>
          <div class="text-lg text-muted-foreground mb-2">Hauptspeisen</div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Herzhafte Hauptgerichte mit authentischen kubanischen Aromen - auf
            Wunsch auch vegetarisch
          </p>
        </div>

        <div class="grid gap-8 max-w-4xl mx-auto">
          <MenuItemCard
            title="Ropa Vieja Bowl"
            subtitle="Nationalgericht"
            description="Pulled Beef Cuban Style aus tiergerechter Haltung, serviert mit schwarzen Bohnen, Reis, frischem Salat und knusprigen Kochbananen-Chips"
            image="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400&h=300&fit=crop"
            badge="Nationalgericht"
            info="Ropa Vieja ist das Nationalgericht aus Kuba. Zartes Rindfleisch, in Sous-Vide gegart – eine innovative Kochtechnik, bei der das Fleisch vakuum versiegelt bei niedriger Temperatur über 10 Stunden schonend gegart wird. Anschließend wird das Fleisch in einer aromatischen Tomaten-Paprika-Sauce geschmort, verfeinert mit Knoblauch, Zwiebeln und traditionellen kubanischen Gewürzen."
          />

          <MenuItemCard
            title="Pollo Caribeño Bowl"
            description="Pulled Chicken Cuban Style aus tiergerechter Haltung, serviert mit Reis, frischem Salat und knusprigen Kochbananen-Chips"
            image="https://images.unsplash.com/photo-1504674900247-0877df9cc836?w=400&h=300&fit=crop"
          />
        </div>
      </section>

      <!-- Sandwiches -->
      <section
        id="sandwiches"
        v-show="shouldShowSection('sandwiches')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🥪
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Sandguiches
          </h2>
          <div class="text-lg text-muted-foreground mb-2">Sandwiches</div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Authentische kubanische Sandwiches mit knusprigen String Potatoes -
            perfekt für unterwegs oder als herzhafter Snack
          </p>
        </div>

        <div class="grid gap-8 max-w-4xl mx-auto">
          <MenuItemCard
            title="El Cubano"
            description="Pulled Pork Cuban Style mit Käse, Gurken und Salat, verfeinert mit Mojo-Cubano und Honig-Senf-Aioli, serviert auf Lobster-Roll-Brot"
            image="https://images.unsplash.com/photo-1619096252214-ef06c45683e3?w=400&h=300&fit=crop"
            info="Das Sandwich Cubano wird traditionell auf der Grillplatte gegrillt, wo durch das Brot außen knusprig wird, während die Füllung innen warm und schmelzend bleibt. Es vereint den herzhaften Geschmack des zarten Schweinefleischs, die Milde des geschmolzenen Käses, die erfrischende Säure der Gurken und die leichte Schärfe des Senfs zu einer perfekten Kombination."
          />

          <MenuItemCard
            title="Havana Night"
            description="Pulled Beef Cuban Style mit gebratenen, balsamico-karamellisierten Zwiebeln und Aioli, serviert auf geröstetem Zwiebel-Lobster-Roll-Brot"
            image="https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=400&h=300&fit=crop"
          />

          <MenuItemCard
            title="Asere Que Bola"
            description="Fried Chicken Cuban Style mit Käse, Salat und Tomaten, verfeinert mit Mango-Chili-Aioli, serviert auf einem Sesam-Lobster-Roll-Brot"
            image="https://images.unsplash.com/photo-1553909489-cd47e0ef937f?w=400&h=300&fit=crop"
          />
        </div>
      </section>

      <!-- Hamburgers -->
      <section
        id="burgers"
        v-show="shouldShowSection('burgers')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🍔
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Hamburguesas
          </h2>
          <div class="text-lg text-muted-foreground mb-2">Hamburger</div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Saftige Burger mit kubanischem Flair und knusprigen String Potatoes
            - von klassisch bis vegetarisch
          </p>
        </div>

        <div class="grid gap-8 max-w-4xl mx-auto">
          <MenuItemCard
            title="Frita Cubana"
            subtitle="Cuban Burger"
            description="Gewürzter Rindfleisch-Patty mit Käse, Salat, Gurken und Mojo Rojo"
            image="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400&h=300&fit=crop"
            info="Die Frita Cubana besteht aus einem saftigen Rinderhackfleisch-Patty, das mit einer Vielzahl von aromatischen Gewürzen zubereitet wird, darunter Kreuzkümmel, Paprika und Oregano. Diese Gewürze verleihen dem Patty einen intensiven und einzigartigen Geschmack, der typisch für die kubanische Küche ist."
          />

          <MenuItemCard
            title="La Vegetariana"
            description="Hausgemachter gegrillter Auberginen-Patty mit Käse, Salat, Gurken und schwarzem Bohnenmus"
            image="https://images.unsplash.com/photo-1525059696034-4967a729002e?w=400&h=300&fit=crop"
            badge="Vegetarisch"
          />
        </div>
      </section>

      <!-- Sides & Sauces -->
      <section
        id="sides"
        v-show="shouldShowSection('sides')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🍟
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Guarniciones & Salsas
          </h2>
          <div class="text-lg text-muted-foreground mb-2">
            Beilagen & Saucen
          </div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Perfekte Ergänzungen zu unseren Hauptgerichten - von knusprigen
            Beilagen bis zu hausgemachten Saucen
          </p>
        </div>

        <div class="grid md:grid-cols-2 gap-12 max-w-4xl mx-auto">
          <!-- Sides -->
          <div>
            <h3 class="text-2xl font-bold text-foreground mb-6">
              Guarniciones / Beilagen
            </h3>
            <div class="space-y-4">
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span class="font-medium">Crunch Pommes Frites</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span class="font-medium">Knusprige Maniok-Pommes</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span class="font-medium">Sweet-Chili-Kochbananen-Chips</span>
              </div>
            </div>
          </div>

          <!-- Sauces -->
          <div>
            <h3 class="text-2xl font-bold text-foreground mb-6">
              Salsas Caseras / Handmade Saucen
            </h3>
            <div class="space-y-4">
              <div class="py-2 border-b border-border">
                <div class="font-medium mb-1">Mango-Chili</div>
                <div class="text-sm text-muted-foreground">
                  Mango-Stücke, Honig, Sesamöl
                </div>
              </div>
              <div class="py-2 border-b border-border">
                <div class="font-medium mb-1">Salsa Verde</div>
                <div class="text-sm text-muted-foreground">
                  Mayonnaise, Koriander, Knoblauch, Frühlingszwiebeln
                </div>
              </div>
              <div class="py-2 border-b border-border">
                <div class="font-medium mb-1">Honig-Senf</div>
                <div class="text-sm text-muted-foreground">
                  Mayonnaise, Honig, Senf, Essig
                </div>
              </div>
              <div class="py-2 border-b border-border">
                <div class="font-medium mb-1">Mojo Cubano</div>
                <div class="text-sm text-muted-foreground">
                  Eingelegte Zwiebeln, Knoblauch, Bitter-Orange-Marinade –
                  typisch kubanisch
                </div>
              </div>
              <div class="py-2 border-b border-border">
                <div class="font-medium mb-1">Piñita</div>
                <div class="text-sm text-muted-foreground">
                  Ananas, Kokosmilch, Chili
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Desserts -->
      <section
        id="desserts"
        v-show="shouldShowSection('desserts')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🍰
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Postres
          </h2>
          <div class="text-lg text-muted-foreground mb-2">Desserts</div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Süße Verführungen aus der kubanischen Tradition - der perfekte
            Abschluss für dein kulinarisches Abenteuer
          </p>
        </div>

        <div class="grid gap-8 max-w-4xl mx-auto">
          <MenuItemCard
            title="Tres Leches"
            description="Piña Colada, hausgemachter Biskuit-Teig-Drink in Kokosmilch, verfeinert mit Vanille"
            image="https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=400&h=300&fit=crop"
          />

          <MenuItemCard
            title="Mini Churros Rellenos"
            description="Spritzgebäck mit Dulce de Leche"
            image="https://images.unsplash.com/photo-1549007994-cb92caebd54b?w=400&h=300&fit=crop"
          />
        </div>
      </section>

      <!-- Drinks -->
      <section
        id="drinks"
        v-show="shouldShowSection('drinks')"
        class="scroll-mt-32"
      >
        <div class="text-center mb-12">
          <div
            class="inline-flex items-center justify-center w-16 h-16 rounded-full bg-primary/10 text-primary text-2xl mb-4"
          >
            🥤
          </div>
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-4">
            Bebidas
          </h2>
          <div class="text-lg text-muted-foreground mb-2">Getränke</div>
          <p class="text-muted-foreground max-w-2xl mx-auto">
            Erfrischende Getränke und traditionelle kubanische Cocktails - von
            alkoholfrei bis zu klassischen Mojitos
          </p>
        </div>

        <div class="grid md:grid-cols-2 gap-12 max-w-4xl mx-auto">
          <!-- Non-Alcoholic -->
          <div>
            <h3 class="text-xl font-semibold text-foreground mb-4">
              Alkoholfrei
            </h3>
            <div class="space-y-3">
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Wasser</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Kaffee</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Coca Cola</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Apfelschorle</span>
              </div>
            </div>
          </div>

          <!-- Alcoholic -->
          <div>
            <h3 class="text-xl font-semibold text-foreground mb-4">
              Bebidas Alcoholicas
            </h3>
            <div class="space-y-3">
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Mojito</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Piña Colada</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Cuba Libre</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Bier</span>
              </div>
              <div
                class="flex justify-between items-center py-2 border-b border-border"
              >
                <span>Weinschorle / Wein</span>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>

    <!-- CTA Section -->
    <section
      class="relative py-24 bg-gradient-to-br from-primary via-primary to-primary/90 text-primary-foreground overflow-hidden"
    >
      <div
        class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?w=1920&h=1080&fit=crop')] bg-cover bg-center opacity-10"
      ></div>
      <div class="relative container px-4 md:px-6 text-center">
        <div class="max-w-3xl mx-auto">
          <div class="text-6xl mb-6">🇨🇺</div>
          <h2 class="text-4xl md:text-6xl font-bold mb-6 leading-tight">
            Bereit für ein kubanisches
            <span class="block text-primary-foreground/80">Abenteuer?</span>
          </h2>
          <p class="text-xl md:text-2xl mb-12 opacity-90 leading-relaxed">
            Besuche uns und erlebe die authentischen Aromen Kubas - frisch
            zubereitet mit Leidenschaft und Tradition
          </p>
          <div class="flex flex-col sm:flex-row gap-6 justify-center">
            <Button
              size="lg"
              variant="secondary"
              class="text-lg px-8 py-4 rounded-full"
            >
              📍 Standort finden
            </Button>
            <Button
              size="lg"
              variant="outline"
              class="text-lg px-8 py-4 rounded-full border-2 border-primary-foreground text-primary-foreground hover:bg-primary-foreground hover:text-primary transition-all duration-200"
            >
              🛒 Jetzt bestellen
            </Button>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
interface MenuSection {
  id: string
  name: string
  icon: string
}

const menuSections: MenuSection[] = [
  { id: 'starters', name: 'Vorspeisen', icon: '🥟' },
  { id: 'mains', name: 'Hauptspeisen', icon: '🍖' },
  { id: 'sandwiches', name: 'Sandwiches', icon: '🥪' },
  { id: 'burgers', name: 'Burger', icon: '🍔' },
  { id: 'sides', name: 'Beilagen', icon: '🍟' },
  { id: 'desserts', name: 'Desserts', icon: '🍰' },
  { id: 'drinks', name: 'Getränke', icon: '🥤' },
]

// Reactive state
const activeFilter = ref('all')

// Methods
const setActiveFilter = (filter: string) => {
  activeFilter.value = filter
}

const shouldShowSection = (sectionId: string) => {
  // If "all" is selected, show everything
  if (activeFilter.value === 'all') {
    return true
  }

  // Otherwise, only show the selected section
  return activeFilter.value === sectionId
}

// SEO Meta
useHead({
  title: 'Speisekarte - Asere Que Bola | Kubanisches Foodtruck München',
  meta: [
    {
      name: 'description',
      content:
        'Entdecke unsere authentische kubanische Speisekarte mit Ropa Vieja, Cubano Sandwiches, Empanadas und mehr. Frisch zubereitet in München.',
    },
  ],
})
</script>
