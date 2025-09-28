<template>
  <div class="bg-orange-50 border border-orange-200 rounded-lg p-4 mb-4">
    <div class="flex items-center gap-2 mb-2">
      <Icon name="mdi:clock-outline" class="w-5 h-5 text-orange-600" />
      <h4 class="font-semibold text-orange-800">Price Increase Alert</h4>
    </div>
    <p class="text-sm text-orange-700 mb-3">
      {{ message }}
    </p>
    <div class="flex items-center justify-center gap-4 text-center">
      <div class="bg-white rounded-lg px-3 py-2 border border-orange-200">
        <div class="text-lg font-bold text-orange-800">{{ days }}</div>
        <div class="text-xs text-orange-600">Days</div>
      </div>
      <div class="bg-white rounded-lg px-3 py-2 border border-orange-200">
        <div class="text-lg font-bold text-orange-800">{{ hours }}</div>
        <div class="text-xs text-orange-600">Hours</div>
      </div>
      <div class="bg-white rounded-lg px-3 py-2 border border-orange-200">
        <div class="text-lg font-bold text-orange-800">{{ minutes }}</div>
        <div class="text-xs text-orange-600">Minutes</div>
      </div>
      <div class="bg-white rounded-lg px-3 py-2 border border-orange-200">
        <div class="text-lg font-bold text-orange-800">{{ seconds }}</div>
        <div class="text-xs text-orange-600">Seconds</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  targetDate: string
  message?: string
}

const props = withDefaults(defineProps<Props>(), {
  message: 'Prices increase soon! Get your tickets now to save.',
})

const days = ref(0)
const hours = ref(0)
const minutes = ref(0)
const seconds = ref(0)

const updateCountdown = () => {
  const now = new Date().getTime()
  const target = new Date(props.targetDate).getTime()
  const difference = target - now

  // Debug logging
  console.log('Current time:', new Date(now))
  console.log('Target time:', new Date(target))
  console.log('Difference:', difference)

  if (difference > 0) {
    days.value = Math.floor(difference / (1000 * 60 * 60 * 24))
    hours.value = Math.floor(
      (difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)
    )
    minutes.value = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60))
    seconds.value = Math.floor((difference % (1000 * 60)) / 1000)
  } else {
    days.value = 0
    hours.value = 0
    minutes.value = 0
    seconds.value = 0
  }
}

let interval: ReturnType<typeof setInterval>

onMounted(() => {
  updateCountdown()
  interval = setInterval(updateCountdown, 1000)
})

onUnmounted(() => {
  if (interval) {
    clearInterval(interval)
  }
})
</script>
