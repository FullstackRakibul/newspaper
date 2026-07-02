<!-- components/CommentItem.vue -->
<script setup>
defineProps({
  name: { type: String, required: true },
  initials: { type: String, default: '' },
  color: { type: String, default: 'bg-slate-500' },
  avatar: { type: String, default: '' },
  time: { type: String, default: '' },
  text: { type: String, default: '' },
  replyCount: { type: [String, Number], default: 0 },
  likes: { type: [String, Number], default: 0 },
  nested: { type: Boolean, default: false },
})
</script>

<template>
  <div :class="['flex gap-3', nested ? 'pl-8' : '']">
    <!-- Avatar -->
    <div v-if="avatar" class="h-8 w-8 shrink-0 overflow-hidden rounded-full">
      <img :src="avatar" :alt="name" class="h-full w-full object-cover" />
    </div>
    <div v-else
      :class="['flex h-8 w-8 shrink-0 items-center justify-center rounded-full text-sm font-bold text-white', color]">
      {{ initials || name.slice(0, 1) }}
    </div>

    <div class="min-w-0 flex-1">
      <!-- Header -->
      <div class="flex items-center gap-2">
        <span class="text-sm font-bold text-slate-900">{{ name }}</span>
        <span class="text-xs text-slate-400">{{ time }}</span>
      </div>

      <!-- Body -->
      <p class="mt-1 text-sm leading-relaxed text-slate-700">{{ text }}</p>

      <!-- Actions -->
      <div class="mt-2 flex items-center gap-5 text-xs text-slate-500">
        <!-- Reply -->
        <button class="flex items-center gap-1.5 hover:text-slate-800">
          <svg viewBox="0 0 24 24" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="1.8">
            <path d="M21 12a8 8 0 0 1-11.5 7.2L4 20l1-4.2A8 8 0 1 1 21 12z" stroke-linecap="round"
              stroke-linejoin="round" />
          </svg>
          Reply<template v-if="Number(replyCount) > 0">({{ replyCount }})</template>
        </button>
        <!-- Like (thumb) -->
        <button class="flex items-center gap-1.5 hover:text-blue-600">
          <svg viewBox="0 0 24 24" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="1.8">
            <path
              d="M7 10v10H4a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1h3zm0 0l4.5-6.5a1.7 1.7 0 0 1 3 1.4L13.5 9H19a2 2 0 0 1 2 2.3l-1.2 7A2 2 0 0 1 17.8 20H7"
              stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          {{ likes }}
        </button>
      </div>

      <!-- Nested replies slot -->
      <div v-if="$slots.replies" class="mt-4 space-y-4">
        <slot name="replies" />
        <button class="text-xs font-medium text-blue-600 hover:text-blue-700">More replies</button>
      </div>
    </div>
  </div>
</template>