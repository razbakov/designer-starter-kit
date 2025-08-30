<template>
  <div v-if="showBanner" class="fixed bottom-4 right-4 z-50">
    <div
      class="bg-primary text-primary-foreground px-4 py-2 rounded-lg shadow-lg flex items-center space-x-2 max-w-sm"
    >
      <div class="flex-1">
        <p class="text-sm font-medium">🚧 Prototype Mode</p>
        <p class="text-xs opacity-90">This is a design system demo</p>
      </div>
      <Button
        variant="ghost"
        size="sm"
        class="text-primary-foreground hover:bg-primary-foreground/20 h-6 w-6 p-0"
        @click="hideBanner"
      >
        <svg
          class="h-3 w-3"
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
</template>

<script setup>
const showBanner = ref(true)

const hideBanner = () => {
  showBanner.value = false
}

// Auto-hide after 10 seconds
onMounted(() => {
  setTimeout(() => {
    showBanner.value = false
  }, 10000)
})
</script>
