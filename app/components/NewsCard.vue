<!-- components/NewsCard.vue -->
<script setup>
const props = defineProps({
  id: { type: [String, Number], default: 1 },
  variant: { type: String, default: 'image-full' }, // 'image-full' | 'image-side'
  publisher: { type: String, required: true },
  publisherLogo: { type: String, default: '' },      // image url for avatar (optional)
  publisherInitials: { type: String, default: '' },  // fallback avatar text
  publisherColor: { type: String, default: 'bg-slate-700' },
  followers: { type: String, default: '' },
  publisherType: { type: String, default: 'publisher' },
  verified: { type: Boolean, default: false },
  title: { type: String, required: true },
  body: { type: String, default: '' },
  imageUrl: { type: String, default: '' },
  location: { type: String, default: '' },
  time: { type: String, default: '' },
  likes: { type: [String, Number], default: '' },
  commentsCount: { type: [String, Number], default: 0 },
  linkable: { type: Boolean, default: true },
})
</script>

<template>
  <NuxtLink v-if="linkable" :to="`/news/${id}`"
    class="mb-6 block rounded-xl border border-slate-200 bg-slate-50/70 p-5 text-inherit no-underline shadow-sm transition hover:border-slate-300 hover:shadow-md">
    <!-- Publisher row -->
    <header class="mb-3 flex items-center gap-2.5">
      <div v-if="publisherLogo" class="h-9 w-9 shrink-0 overflow-hidden rounded-full ring-1 ring-slate-200">
        <img :src="publisherLogo" :alt="publisher" class="h-full w-full object-cover" />
      </div>
      <div v-else
        :class="['flex h-9 w-9 shrink-0 items-center justify-center rounded-full text-xs font-bold text-white', publisherColor]">
        {{ publisherInitials || publisher.slice(0, 2) }}
      </div>

      <div class="min-w-0 leading-tight">
        <div class="flex items-center gap-1">
          <span class="text-sm font-bold text-slate-900">{{ publisher }}</span>
          <!-- Verified badge -->
          <svg v-if="verified" viewBox="0 0 24 24" class="h-4 w-4 shrink-0" aria-label="Verified">
            <path fill="#f5b301"
              d="M12 2l2.4 1.8 3-.2 1 2.8 2.4 1.8-1 2.8 1 2.8-2.4 1.8-1 2.8-3-.2L12 22l-2.4-1.8-3 .2-1-2.8L3.2 16l1-2.8-1-2.8 2.4-1.8 1-2.8 3 .2L12 2z" />
            <path fill="#fff" d="M10.6 14.6l-2.1-2.1-1.2 1.2 3.3 3.3 5.9-5.9-1.2-1.2z" />
          </svg>
        </div>
        <div class="text-xs text-slate-500">
          {{ publisherType }}<template v-if="followers"> &middot; {{ followers }} followers</template>
        </div>
      </div>
    </header>

    <!-- Variant: text left, square image right -->
    <div v-if="variant === 'image-side'" class="flex gap-4">
      <div class="min-w-0 flex-1">
        <h2 class="text-xl font-extrabold leading-snug text-slate-900">{{ title }}</h2>
        <p v-if="body" class="mt-2 line-clamp-3 text-[15px] leading-relaxed text-slate-600">{{ body }}</p>
      </div>
      <div v-if="imageUrl" class="h-[125px] w-[125px] shrink-0 overflow-hidden rounded-lg sm:h-[135px] sm:w-[135px]">
        <img :src="imageUrl" :alt="title" class="h-full w-full object-cover" />
      </div>
    </div>

    <!-- Variant: full-width image on top -->
    <div v-else>
      <div v-if="imageUrl" class="mb-3 aspect-video w-full overflow-hidden rounded-lg">
        <img :src="imageUrl" :alt="title" class="h-full w-full object-cover" />
      </div>
      <h2 class="text-xl font-extrabold leading-snug text-slate-900 md:text-2xl">{{ title }}</h2>
      <p v-if="body" class="mt-2 line-clamp-3 text-[15px] leading-relaxed text-slate-600">{{ body }}</p>
    </div>

    <!-- Location / timestamp -->
    <div v-if="location || time" class="mt-3 flex items-center gap-1 text-sm text-slate-500">
      <svg v-if="location" viewBox="0 0 24 24" class="h-3.5 w-3.5 shrink-0" fill="none" stroke="currentColor"
        stroke-width="2">
        <path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z" stroke-linecap="round" stroke-linejoin="round" />
        <circle cx="12" cy="10" r="2.5" />
      </svg>
      <span>
        <template v-if="location">{{ location }} &middot; </template>{{ time }}
      </span>
    </div>

    <!-- Actions footer -->
    <footer class="mt-4 flex items-center justify-between">
      <div class="flex items-center gap-6 text-slate-600">
        <!-- Like -->
        <button class="flex items-center gap-1.5 text-sm font-medium hover:text-blue-600" @click.prevent.stop>
          <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8">
            <path
              d="M7 10v10H4a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1h3zm0 0l4.5-6.5a1.7 1.7 0 0 1 3 1.4L13.5 9H19a2 2 0 0 1 2 2.3l-1.2 7A2 2 0 0 1 17.8 20H7"
              stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span v-if="likes">{{ likes }}</span>
        </button>
        <!-- Comments -->
        <button class="flex items-center gap-1.5 text-sm font-medium hover:text-blue-600" @click.prevent.stop>
          <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8">
            <path d="M21 12a8 8 0 0 1-11.5 7.2L4 20l1-4.2A8 8 0 1 1 21 12z" stroke-linecap="round"
              stroke-linejoin="round" />
          </svg>
          <span>{{ commentsCount }}</span>
        </button>
        <!-- Share -->
        <button class="flex items-center gap-1.5 text-sm font-medium hover:text-blue-600" @click.prevent.stop>
          <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8">
            <path d="M4 12v7a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-7M16 6l-4-4-4 4M12 2v13" stroke-linecap="round"
              stroke-linejoin="round" />
          </svg>
          Share
        </button>
      </div>

      <!-- More options -->
      <button
        class="flex h-8 w-8 items-center justify-center rounded-full text-slate-400 hover:bg-slate-200 hover:text-slate-600"
        aria-label="More options" @click.prevent.stop>
        <svg viewBox="0 0 24 24" class="h-5 w-5" fill="currentColor">
          <circle cx="5" cy="12" r="1.6" />
          <circle cx="12" cy="12" r="1.6" />
          <circle cx="19" cy="12" r="1.6" />
        </svg>
      </button>
    </footer>
  </NuxtLink>

  <article v-else
    class="mb-6 rounded-xl border border-slate-200 bg-slate-50/70 p-5 shadow-sm">
    <!-- Publisher row -->
    <header class="mb-3 flex items-center gap-2.5">
      <div v-if="publisherLogo" class="h-9 w-9 shrink-0 overflow-hidden rounded-full ring-1 ring-slate-200">
        <img :src="publisherLogo" :alt="publisher" class="h-full w-full object-cover" />
      </div>
      <div v-else
        :class="['flex h-9 w-9 shrink-0 items-center justify-center rounded-full text-xs font-bold text-white', publisherColor]">
        {{ publisherInitials || publisher.slice(0, 2) }}
      </div>

      <div class="min-w-0 leading-tight">
        <div class="flex items-center gap-1">
          <span class="text-sm font-bold text-slate-900">{{ publisher }}</span>
          <!-- Verified badge -->
          <svg v-if="verified" viewBox="0 0 24 24" class="h-4 w-4 shrink-0" aria-label="Verified">
            <path fill="#f5b301"
              d="M12 2l2.4 1.8 3-.2 1 2.8 2.4 1.8-1 2.8 1 2.8-2.4 1.8-1 2.8-3-.2L12 22l-2.4-1.8-3 .2-1-2.8L3.2 16l1-2.8-1-2.8 2.4-1.8 1-2.8 3 .2L12 2z" />
            <path fill="#fff" d="M10.6 14.6l-2.1-2.1-1.2 1.2 3.3 3.3 5.9-5.9-1.2-1.2z" />
          </svg>
        </div>
        <div class="text-xs text-slate-500">
          {{ publisherType }}<template v-if="followers"> &middot; {{ followers }} followers</template>
        </div>
      </div>
    </header>

    <!-- Variant: text left, square image right -->
    <div v-if="variant === 'image-side'" class="flex gap-4">
      <div class="min-w-0 flex-1">
        <h2 class="text-xl font-extrabold leading-snug text-slate-900">{{ title }}</h2>
        <p v-if="body" class="mt-2 line-clamp-3 text-[15px] leading-relaxed text-slate-600">{{ body }}</p>
      </div>
      <div v-if="imageUrl" class="h-[125px] w-[125px] shrink-0 overflow-hidden rounded-lg sm:h-[135px] sm:w-[135px]">
        <img :src="imageUrl" :alt="title" class="h-full w-full object-cover" />
      </div>
    </div>

    <!-- Variant: full-width image on top -->
    <div v-else>
      <div v-if="imageUrl" class="mb-3 aspect-video w-full overflow-hidden rounded-lg">
        <img :src="imageUrl" :alt="title" class="h-full w-full object-cover" />
      </div>
      <h2 class="text-xl font-extrabold leading-snug text-slate-900 md:text-2xl">{{ title }}</h2>
      <p v-if="body" class="mt-2 line-clamp-3 text-[15px] leading-relaxed text-slate-600">{{ body }}</p>
    </div>

    <!-- Location / timestamp -->
    <div v-if="location || time" class="mt-3 flex items-center gap-1 text-sm text-slate-500">
      <svg v-if="location" viewBox="0 0 24 24" class="h-3.5 w-3.5 shrink-0" fill="none" stroke="currentColor"
        stroke-width="2">
        <path d="M12 21s7-6.3 7-11a7 7 0 1 0-14 0c0 4.7 7 11 7 11z" stroke-linecap="round" stroke-linejoin="round" />
        <circle cx="12" cy="10" r="2.5" />
      </svg>
      <span>
        <template v-if="location">{{ location }} &middot; </template>{{ time }}
      </span>
    </div>

    <!-- Actions footer -->
    <footer class="mt-4 flex items-center justify-between">
      <div class="flex items-center gap-6 text-slate-600">
        <!-- Like -->
        <button class="flex items-center gap-1.5 text-sm font-medium hover:text-blue-600">
          <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8">
            <path
              d="M7 10v10H4a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1h3zm0 0l4.5-6.5a1.7 1.7 0 0 1 3 1.4L13.5 9H19a2 2 0 0 1 2 2.3l-1.2 7A2 2 0 0 1 17.8 20H7"
              stroke-linecap="round" stroke-linejoin="round" />
          </svg>
          <span v-if="likes">{{ likes }}</span>
        </button>
        <!-- Comments -->
        <button class="flex items-center gap-1.5 text-sm font-medium hover:text-blue-600">
          <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8">
            <path d="M21 12a8 8 0 0 1-11.5 7.2L4 20l1-4.2A8 8 0 1 1 21 12z" stroke-linecap="round"
              stroke-linejoin="round" />
          </svg>
          <span>{{ commentsCount }}</span>
        </button>
        <!-- Share -->
        <button class="flex items-center gap-1.5 text-sm font-medium hover:text-blue-600">
          <svg viewBox="0 0 24 24" class="h-5 w-5" fill="none" stroke="currentColor" stroke-width="1.8">
            <path d="M4 12v7a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1v-7M16 6l-4-4-4 4M12 2v13" stroke-linecap="round"
              stroke-linejoin="round" />
          </svg>
          Share
        </button>
      </div>

      <!-- More options -->
      <button
        class="flex h-8 w-8 items-center justify-center rounded-full text-slate-400 hover:bg-slate-200 hover:text-slate-600"
        aria-label="More options">
        <svg viewBox="0 0 24 24" class="h-5 w-5" fill="currentColor">
          <circle cx="5" cy="12" r="1.6" />
          <circle cx="12" cy="12" r="1.6" />
          <circle cx="19" cy="12" r="1.6" />
        </svg>
      </button>
    </footer>
  </article>
</template>