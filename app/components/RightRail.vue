<!-- components/RightRail.vue -->
<script setup>
// `variant` switches between the feed rail ("cities") and the article rail
// ("publisher" profile card + nearby location card).
defineProps({
  variant: { type: String, default: 'cities' }, // 'cities' | 'article'
})

const cities = [
  'Los Altos', 'Sunnyvale', 'Palo Alto', 'Stanford', 'Cupertino',
  'Santa Clara', 'Alviso', 'East Palo Alto', 'Menlo Park', 'San Jose',
]
</script>

<template>
  <!-- ARTICLE VARIANT ------------------------------------------------------ -->
  <div v-if="variant === 'article'" class="space-y-4">
    <!-- Widget A: Publisher profile card -->
    <div class="rounded-xl border border-slate-200 bg-white p-4">
      <div class="flex items-center gap-2">
        <div class="flex h-8 w-10 shrink-0 items-center justify-center rounded bg-white">
          <span class="text-lg font-black leading-none text-slate-900">AP</span>
          <span class="ml-0.5 block h-4 w-1 -skew-x-12 bg-red-600"></span>
        </div>
        <span class="text-[15px] font-bold text-slate-900">The Associated Press</span>
      </div>
      <div class="mt-2 text-sm text-slate-500">Website</div>
      <p class="mt-2 text-sm leading-relaxed text-slate-500">
        News from The Associated Press, the definitive source for independent
        journalism from every corner of the globe.
      </p>

      <div class="mt-4 flex gap-10 border-t border-slate-100 pt-4">
        <div>
          <div class="text-base font-bold text-slate-900">1.1M</div>
          <div class="text-sm text-slate-500">Posts</div>
        </div>
        <div>
          <div class="text-base font-bold text-slate-900">2.3M</div>
          <div class="text-sm text-slate-500">Followers</div>
        </div>
      </div>
    </div>

    <!-- Ad slot -->
    <div class="flex justify-center py-1">
      <span
        class="rounded border border-slate-200 px-2 py-0.5 text-[10px] uppercase tracking-wide text-slate-400">Ad</span>
    </div>

    <!-- Widget B: Nearby location card -->
    <div class="rounded-xl border border-slate-200 bg-white p-4">
      <div class="mb-3 border-b border-slate-100 pb-3 text-xs font-bold uppercase tracking-wider text-slate-500">
        Nearby Location
      </div>
      <div class="flex flex-wrap gap-2.5">
        <a v-for="city in cities" :key="city" href="#"
          class="inline-flex items-center gap-1 rounded-full bg-blue-100 px-3 py-1.5 text-sm font-medium text-blue-800 transition-colors hover:bg-blue-200">
          <svg viewBox="0 0 24 24" class="h-3.5 w-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z" stroke-linecap="round"
              stroke-linejoin="round" />
            <circle cx="12" cy="10" r="2.5" />
          </svg>
          {{ city }}
        </a>
      </div>
      <div class="mt-4 flex justify-center border-t border-slate-100 pt-3">
        <button class="inline-flex items-center gap-1 text-sm font-medium text-slate-700 hover:text-slate-900">
          See all locations
          <svg viewBox="0 0 20 20" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M8 5l4 5-4 5" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </button>
      </div>
    </div>
  </div>

  <!-- CITIES VARIANT (feed) ------------------------------------------------ -->
  <div v-else class="pt-2">
    <h3 class="mb-4 text-lg font-bold text-slate-900">Nearby Cities</h3>
    <div class="flex flex-wrap gap-2.5">
      <a v-for="city in cities" :key="city" href="#"
        class="inline-flex items-center gap-1 rounded-full bg-blue-100 px-3 py-1.5 text-sm font-medium text-blue-800 transition-colors hover:bg-blue-200">
        <svg viewBox="0 0 24 24" class="h-3.5 w-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z" stroke-linecap="round" stroke-linejoin="round" />
          <circle cx="12" cy="10" r="2.5" />
        </svg>
        {{ city }}
      </a>
    </div>
    <div class="mt-6 flex justify-center">
      <button class="inline-flex items-center gap-1 text-sm font-medium text-slate-700 hover:text-slate-900">
        See all locations
        <svg viewBox="0 0 20 20" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M8 5l4 5-4 5" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </button>
    </div>
  </div>
</template>