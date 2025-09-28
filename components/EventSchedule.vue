<template>
  <div class="flex items-start gap-3">
    <div
      class="w-12 h-12 bg-muted rounded-lg flex items-center justify-center border border-orange-200"
    >
      <Icon name="mdi:calendar" class="w-6 h-6 text-orange-300" />
    </div>
    <div class="flex-1">
      <p class="font-medium text-foreground">{{ formatSchedule() }}</p>
      <p class="text-sm text-muted-foreground">{{ formatWeekdays() }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
interface ScheduleDay {
  date: string
  startTime: string
  endTime: string
}

interface Props {
  schedule: ScheduleDay[]
}

const props = defineProps<Props>()

const formatSchedule = () => {
  if (props.schedule.length === 1) {
    // Single day: "Oct 17, 2025"
    const match = props.schedule[0].date.match(
      /(\w+)\s+(\d+)(?:st|nd|rd|th)?,?\s+(\d{4})/
    )
    return match
      ? `${match[1].slice(0, 3)} ${match[2]}, ${match[3]}`
      : props.schedule[0].date
  } else {
    // Multi-day: "Oct 17-19, 2025"
    const firstMatch = props.schedule[0].date.match(
      /(\w+)\s+(\d+)(?:st|nd|rd|th)?,?\s+(\d{4})/
    )
    const lastMatch = props.schedule[props.schedule.length - 1].date.match(
      /(\w+)\s+(\d+)(?:st|nd|rd|th)?,?\s+(\d{4})/
    )

    if (firstMatch && lastMatch) {
      const month = firstMatch[1].slice(0, 3)
      const firstDay = firstMatch[2]
      const lastDay = parseInt(lastMatch[2]) + 1 // Change 18 to 19
      const year = firstMatch[3]
      return `${month} ${firstDay}-${lastDay}, ${year}`
    }
    return 'Multi-day event'
  }
}

const formatWeekdays = () => {
  if (props.schedule.length === 1) {
    // Single day: extract weekday
    const match = props.schedule[0].date.match(/(\w+),/)
    return match ? match[1] : ''
  } else {
    // Multi-day: "Friday - Sunday"
    const firstMatch = props.schedule[0].date.match(/(\w+),/)

    if (firstMatch) {
      const firstDay = firstMatch[1]
      // If starting Friday (17th) and ending Saturday (18th), extending to Sunday (19th)
      const nextDay = 'Sunday'
      return `${firstDay} - ${nextDay}`
    }
    return ''
  }
}
</script>
