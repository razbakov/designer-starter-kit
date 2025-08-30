<template>
  <div
    v-if="showConsent"
    class="fixed bottom-0 left-0 right-0 z-50 bg-background border-t border-border shadow-lg"
  >
    <div class="container py-4">
      <div
        class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4"
      >
        <div class="flex-1">
          <p class="text-sm text-foreground">
            We use cookies to enhance your experience. By continuing to visit
            this site you agree to our use of cookies.
          </p>
        </div>
        <div class="flex items-center space-x-2">
          <Button variant="outline" size="sm" @click="declineConsent">
            Decline
          </Button>
          <Button size="sm" @click="acceptConsent"> Accept </Button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const showConsent = ref(false)

const acceptConsent = () => {
  showConsent.value = false
  // Store consent in localStorage
  if (process.client) {
    localStorage.setItem('cookie-consent', 'accepted')
  }
}

const declineConsent = () => {
  showConsent.value = false
  // Store decline in localStorage
  if (process.client) {
    localStorage.setItem('cookie-consent', 'declined')
  }
}

onMounted(() => {
  // Check if consent has already been given
  if (process.client) {
    const consent = localStorage.getItem('cookie-consent')
    if (!consent) {
      // Show consent banner after a short delay
      setTimeout(() => {
        showConsent.value = true
      }, 2000)
    }
  }
})
</script>
