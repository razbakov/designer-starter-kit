<template>
  <div class="space-y-6">
    <!-- Schedule Header -->
    <div
      class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4"
    >
      <div>
        <h3 class="text-xl font-semibold text-foreground">Festival Schedule</h3>
        <p class="text-sm text-muted-foreground">
          Choose your workshops and plan your festival experience
        </p>
      </div>

      <!-- View Toggle -->
      <div class="flex bg-muted rounded-lg p-1">
        <button
          v-for="view in views"
          :key="view.id"
          @click="activeView = view.id"
          :class="[
            'px-3 py-1.5 text-sm font-medium rounded-md transition-all',
            activeView === view.id
              ? 'bg-background text-foreground shadow-sm'
              : 'text-muted-foreground hover:text-foreground',
          ]"
        >
          {{ view.label }}
        </button>
      </div>
    </div>

    <!-- Day Navigation -->
    <div class="flex gap-2 overflow-x-auto pb-2">
      <button
        v-for="day in festivalDays"
        :key="day.id"
        @click="activeDay = day.id"
        :class="[
          'flex-shrink-0 px-4 py-2 rounded-lg border transition-all',
          activeDay === day.id
            ? 'bg-primary text-primary-foreground border-primary'
            : 'bg-background text-foreground border-border hover:border-primary/50',
        ]"
      >
        <div class="text-center">
          <div class="text-sm font-medium">{{ day.name }}</div>
          <div class="text-xs opacity-80">{{ day.date }}</div>
        </div>
      </button>
    </div>

    <!-- Schedule Content -->
    <div class="min-h-[600px]">
      <!-- Timeline View -->
      <div v-if="activeView === 'timeline'" class="space-y-4">
        <div
          v-for="timeSlot in getScheduleForDay(activeDay)"
          :key="timeSlot.time"
          class="border-l-2 border-muted pl-4 relative"
        >
          <!-- Time Badge -->
          <div class="absolute -left-3 top-0">
            <div
              class="bg-background border border-border rounded-full px-2 py-1"
            >
              <span class="text-xs font-medium">{{ timeSlot.time }}</span>
            </div>
          </div>

          <!-- Sessions Grid -->
          <div
            class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3 mt-2"
          >
            <div
              v-for="session in timeSlot.sessions"
              :key="session.id"
              :class="[
                'p-4 rounded-lg border cursor-pointer transition-all hover:shadow-md',
                getSessionStyle(session.type),
                session.isBookmarked ? 'ring-2 ring-primary' : '',
              ]"
              @click="toggleBookmark(session)"
            >
              <!-- Session Header -->
              <div class="flex items-start justify-between mb-2">
                <div class="flex items-center gap-2">
                  <div
                    :class="[
                      'w-2 h-2 rounded-full',
                      getTypeColor(session.type),
                    ]"
                  ></div>
                  <span
                    class="text-xs font-medium text-muted-foreground uppercase tracking-wide"
                  >
                    {{ session.type }}
                  </span>
                </div>
                <div class="flex items-center gap-1">
                  <Icon
                    :name="
                      session.isBookmarked
                        ? 'mdi:bookmark'
                        : 'mdi:bookmark-outline'
                    "
                    class="w-4 h-4 text-primary"
                  />
                  <span class="text-xs text-muted-foreground">{{
                    session.attendees
                  }}</span>
                </div>
              </div>

              <!-- Session Content -->
              <h4 class="font-medium text-foreground mb-1">
                {{ session.title }}
              </h4>
              <p class="text-sm text-muted-foreground mb-2">
                {{ session.description }}
              </p>

              <!-- Session Meta -->
              <div class="flex items-center justify-between text-xs">
                <div class="flex items-center gap-2">
                  <span class="flex items-center gap-1">
                    <Icon name="mdi:account" class="w-3 h-3" />
                    {{ session.teacher }}
                  </span>
                  <span class="flex items-center gap-1">
                    <Icon name="mdi:map-marker" class="w-3 h-3" />
                    {{ session.room }}
                  </span>
                </div>
                <Badge
                  :variant="getDifficultyVariant(session.level)"
                  class="text-xs"
                >
                  {{ session.level }}
                </Badge>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- List View -->
      <div v-else-if="activeView === 'list'" class="space-y-2">
        <div
          v-for="session in getAllSessionsForDay(activeDay)"
          :key="session.id"
          :class="[
            'flex items-center gap-4 p-4 rounded-lg border cursor-pointer transition-all hover:shadow-md',
            session.isBookmarked ? 'ring-2 ring-primary' : '',
          ]"
          @click="toggleBookmark(session)"
        >
          <!-- Time -->
          <div class="flex-shrink-0 text-center">
            <div class="text-sm font-medium">{{ session.startTime }}</div>
            <div class="text-xs text-muted-foreground">
              {{ session.duration }}
            </div>
          </div>

          <!-- Type Indicator -->
          <div
            :class="['w-1 h-12 rounded-full', getTypeColor(session.type)]"
          ></div>

          <!-- Session Info -->
          <div class="flex-1 min-w-0">
            <div class="flex items-center gap-2 mb-1">
              <h4 class="font-medium text-foreground truncate">
                {{ session.title }}
              </h4>
              <Badge
                :variant="getDifficultyVariant(session.level)"
                class="text-xs"
              >
                {{ session.level }}
              </Badge>
            </div>
            <p class="text-sm text-muted-foreground mb-1">
              {{ session.teacher }} • {{ session.room }}
            </p>
            <p class="text-xs text-muted-foreground">
              {{ session.description }}
            </p>
          </div>

          <!-- Actions -->
          <div class="flex-shrink-0 flex items-center gap-2">
            <span class="text-xs text-muted-foreground">{{
              session.attendees
            }}</span>
            <Icon
              :name="
                session.isBookmarked ? 'mdi:bookmark' : 'mdi:bookmark-outline'
              "
              class="w-4 h-4 text-primary"
            />
          </div>
        </div>
      </div>

      <!-- Grid View -->
      <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <div
          v-for="session in getAllSessionsForDay(activeDay)"
          :key="session.id"
          :class="[
            'p-4 rounded-lg border cursor-pointer transition-all hover:shadow-md',
            getSessionStyle(session.type),
            session.isBookmarked ? 'ring-2 ring-primary' : '',
          ]"
          @click="toggleBookmark(session)"
        >
          <!-- Session Header -->
          <div class="flex items-start justify-between mb-3">
            <div class="flex items-center gap-2">
              <div
                :class="['w-3 h-3 rounded-full', getTypeColor(session.type)]"
              ></div>
              <span
                class="text-xs font-medium text-muted-foreground uppercase tracking-wide"
              >
                {{ session.type }}
              </span>
            </div>
            <Icon
              :name="
                session.isBookmarked ? 'mdi:bookmark' : 'mdi:bookmark-outline'
              "
              class="w-4 h-4 text-primary"
            />
          </div>

          <!-- Time -->
          <div class="text-sm font-medium text-foreground mb-2">
            {{ session.startTime }} - {{ session.endTime }}
          </div>

          <!-- Session Content -->
          <h4 class="font-medium text-foreground mb-2">{{ session.title }}</h4>
          <p class="text-sm text-muted-foreground mb-3">
            {{ session.description }}
          </p>

          <!-- Session Meta -->
          <div class="space-y-2">
            <div class="flex items-center justify-between text-xs">
              <span class="flex items-center gap-1">
                <Icon name="mdi:account" class="w-3 h-3" />
                {{ session.teacher }}
              </span>
              <Badge
                :variant="getDifficultyVariant(session.level)"
                class="text-xs"
              >
                {{ session.level }}
              </Badge>
            </div>
            <div
              class="flex items-center justify-between text-xs text-muted-foreground"
            >
              <span class="flex items-center gap-1">
                <Icon name="mdi:map-marker" class="w-3 h-3" />
                {{ session.room }}
              </span>
              <span>{{ session.attendees }} attending</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- My Schedule Summary -->
    <div
      v-if="bookmarkedSessions.length > 0"
      class="bg-muted/30 rounded-lg p-4"
    >
      <h4 class="font-medium text-foreground mb-2">
        My Schedule ({{ bookmarkedSessions.length }} sessions)
      </h4>
      <div class="flex flex-wrap gap-2">
        <Badge
          v-for="session in bookmarkedSessions.slice(0, 5)"
          :key="session.id"
          variant="secondary"
          class="text-xs"
        >
          {{ session.title }}
        </Badge>
        <Badge
          v-if="bookmarkedSessions.length > 5"
          variant="outline"
          class="text-xs"
        >
          +{{ bookmarkedSessions.length - 5 }} more
        </Badge>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Session {
  id: string
  title: string
  description: string
  teacher: string
  type: 'kizomba' | 'salsa' | 'bachata' | 'social' | 'party'
  level: 'Beginner' | 'Intermediate' | 'Advanced' | 'All Levels'
  room: string
  startTime: string
  endTime: string
  duration: string
  attendees: number
  isBookmarked: boolean
}

interface TimeSlot {
  time: string
  sessions: Session[]
}

const activeView = ref('timeline')
const activeDay = ref('friday')

const views = [
  { id: 'timeline', label: 'Timeline' },
  { id: 'list', label: 'List' },
  { id: 'grid', label: 'Grid' },
]

const festivalDays = [
  { id: 'friday', name: 'Friday', date: 'Oct 17' },
  { id: 'saturday', name: 'Saturday', date: 'Oct 18' },
]

// Sample schedule data
const scheduleData: Record<string, TimeSlot[]> = {
  friday: [
    {
      time: '18:00',
      sessions: [
        {
          id: 'f1',
          title: 'Kizomba Fundamentals',
          description: 'Learn the basic steps and connection',
          teacher: 'JP & Stephy',
          type: 'kizomba' as const,
          level: 'Beginner' as const,
          room: 'Studio A',
          startTime: '18:00',
          endTime: '19:30',
          duration: '90 min',
          attendees: 24,
          isBookmarked: false,
        },
        {
          id: 'f2',
          title: 'Salsa Styling',
          description: 'Add flair to your salsa dancing',
          teacher: 'Peyman',
          type: 'salsa' as const,
          level: 'Intermediate' as const,
          room: 'Studio B',
          startTime: '18:00',
          endTime: '19:30',
          duration: '90 min',
          attendees: 18,
          isBookmarked: false,
        },
      ],
    },
    {
      time: '20:00',
      sessions: [
        {
          id: 'f3',
          title: 'Bachata Sensual',
          description: 'Smooth and sensual bachata techniques',
          teacher: 'Alex & Lu',
          type: 'bachata' as const,
          level: 'Advanced' as const,
          room: 'Studio A',
          startTime: '20:00',
          endTime: '21:30',
          duration: '90 min',
          attendees: 32,
          isBookmarked: false,
        },
      ],
    },
    {
      time: '22:00',
      sessions: [
        {
          id: 'f4',
          title: 'Friday Night Social',
          description: 'Practice your moves in a social setting',
          teacher: 'DJ Remcy',
          type: 'social' as const,
          level: 'All Levels' as const,
          room: 'Main Hall',
          startTime: '22:00',
          endTime: '04:00',
          duration: '6 hours',
          attendees: 85,
          isBookmarked: false,
        },
      ],
    },
  ],
  saturday: [
    {
      time: '13:30',
      sessions: [
        {
          id: 's1',
          title: 'Kizomba Musicality',
          description: 'Dance to the rhythm and melody',
          teacher: 'Jin & Sonja',
          type: 'kizomba' as const,
          level: 'Intermediate' as const,
          room: 'Studio A',
          startTime: '13:30',
          endTime: '15:00',
          duration: '90 min',
          attendees: 28,
          isBookmarked: false,
        },
        {
          id: 's2',
          title: 'Salsa Partnerwork',
          description: 'Advanced turns and combinations',
          teacher: 'Milaila',
          type: 'salsa' as const,
          level: 'Advanced' as const,
          room: 'Studio B',
          startTime: '13:30',
          endTime: '15:00',
          duration: '90 min',
          attendees: 22,
          isBookmarked: false,
        },
      ],
    },
    {
      time: '15:30',
      sessions: [
        {
          id: 's3',
          title: 'Bachata Footwork',
          description: 'Master the basic and advanced steps',
          teacher: 'Johann & Anastasiia',
          type: 'bachata' as const,
          level: 'Beginner' as const,
          room: 'Studio A',
          startTime: '15:30',
          endTime: '17:00',
          duration: '90 min',
          attendees: 35,
          isBookmarked: false,
        },
      ],
    },
    {
      time: '23:00',
      sessions: [
        {
          id: 's4',
          title: 'Saturday Night Party',
          description: 'The main event - dance until dawn',
          teacher: 'Multiple DJs',
          type: 'party' as const,
          level: 'All Levels' as const,
          room: 'Main Hall',
          startTime: '23:00',
          endTime: '05:00',
          duration: '6 hours',
          attendees: 120,
          isBookmarked: false,
        },
      ],
    },
  ],
}

const getScheduleForDay = (day: string) => {
  return scheduleData[day as keyof typeof scheduleData] || []
}

const getAllSessionsForDay = (day: string) => {
  const daySchedule = getScheduleForDay(day)
  return daySchedule.flatMap((slot) => slot.sessions)
}

const bookmarkedSessions = computed(() => {
  const allSessions = Object.values(scheduleData)
    .flat()
    .flatMap((slot) => slot.sessions)
  return allSessions.filter((session) => session.isBookmarked)
})

const toggleBookmark = (session: Session) => {
  session.isBookmarked = !session.isBookmarked
}

const getSessionStyle = (type: string) => {
  const styles = {
    kizomba: 'bg-red-50 border-red-200 hover:bg-red-100',
    salsa: 'bg-orange-50 border-orange-200 hover:bg-orange-100',
    bachata: 'bg-purple-50 border-purple-200 hover:bg-purple-100',
    social: 'bg-blue-50 border-blue-200 hover:bg-blue-100',
    party: 'bg-green-50 border-green-200 hover:bg-green-100',
  }
  return styles[type as keyof typeof styles] || 'bg-muted/50'
}

const getTypeColor = (type: string) => {
  const colors = {
    kizomba: 'bg-red-500',
    salsa: 'bg-orange-500',
    bachata: 'bg-purple-500',
    social: 'bg-blue-500',
    party: 'bg-green-500',
  }
  return colors[type as keyof typeof colors] || 'bg-muted'
}

const getDifficultyVariant = (
  level: string
): 'secondary' | 'outline' | 'destructive' | 'default' => {
  const variants: Record<
    string,
    'secondary' | 'outline' | 'destructive' | 'default'
  > = {
    Beginner: 'secondary',
    Intermediate: 'default',
    Advanced: 'destructive',
    'All Levels': 'outline',
  }
  return variants[level] || 'outline'
}
</script>
