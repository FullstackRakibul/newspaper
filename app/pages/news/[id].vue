<!-- pages/news/[id].vue -->
<script setup>
const route = useRoute()

// Minimal article store keyed by id (stands in for an API fetch).
const ARTICLES = {
  1: {
    id: 1,
    variant: 'image-full',
    publisher: 'NBC News',
    publisherInitials: 'NBC',
    publisherColor: 'bg-slate-800',
    publisherType: 'publisher',
    followers: '767.6K',
    verified: false,
    title: 'More people than thought may be at risk for red meat allergy caused by ticks',
    body: 'Far more people may be at risk for alpha-gal syndrome, the tick-borne illness that triggers an allergy to red meat, than previously thought. Nearly a quarter of adults in five states where lone star ticks are common could be affected.',
    imageUrl: 'https://picsum.photos/seed/tick-macro/1200/675',
    location: 'Kentucky',
    time: '1h',
    commentsCount: 2,
  },
  2: {
    id: 2,
    variant: 'image-full',
    publisher: 'Fox News',
    publisherInitials: 'FOX',
    publisherColor: 'bg-blue-900',
    publisherType: 'partner publisher',
    followers: '2.1M',
    verified: true,
    title: 'Country star Chris Janson says respecting the flag is the number one lesson he wants his kids to learn',
    body: 'Chris Janson and Steven Curtis Chapman are collaborating on a new rendition of "America the Beautiful" ahead of America\'s 250th anniversary celebration.',
    imageUrl: 'https://picsum.photos/seed/country-guitar/1200/675',
    time: '7h',
    commentsCount: 6,
  },
}

const article = computed(() => ARTICLES[route.params.id] || ARTICLES[1])

const sort = ref('hottest')

const comments = [
  { id: 1, name: 'Bastard Claws', initials: 'BC', color: 'bg-blue-900', time: '29m ago', text: "Gosh, it's barely safe to go outside anymore 🤯", likes: 1 },
  { id: 2, name: 'Sheila Jordan', initials: 'SJ', color: 'bg-rose-500', time: '4m ago', text: 'I just got diagnosed with it', likes: 0 },
]

useHead(() => ({ title: `${article.value.title} · NewsBreak` }))
</script>

<template>
  <div>
    <!-- Back link -->
    <NuxtLink to="/"
      class="mb-4 inline-flex items-center gap-1 text-sm font-medium text-slate-500 hover:text-slate-800">
      <svg viewBox="0 0 20 20" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M12 5l-5 5 5 5" stroke-linecap="round" stroke-linejoin="round" />
      </svg>
      Back to headlines
    </NuxtLink>

    <!-- Article card -->
    <NewsCard v-bind="article" :linkable="false" />

    <!-- Comments -->
    <section class="mt-8">
      <h3 class="mb-4 text-lg font-bold text-slate-900">Comments / {{ comments.length }}</h3>

      <!-- Input box -->
      <div class="relative mb-6 rounded-xl border border-slate-200 bg-slate-50 p-4">
        <textarea rows="3" placeholder="Login to write comments"
          class="w-full resize-none border-none bg-transparent text-sm text-slate-700 outline-none placeholder:text-slate-400 focus:ring-0"></textarea>
        <div class="flex justify-end">
          <button class="rounded-full bg-black px-5 py-2 text-xs font-semibold text-white hover:bg-slate-800">
            Response
          </button>
        </div>
      </div>

      <!-- Sorting tabs -->
      <div class="mb-6 flex items-center gap-2">
        <button
          :class="['rounded-full px-4 py-1.5 text-xs font-bold transition-colors', sort === 'hottest' ? 'bg-black text-white' : 'text-slate-500 hover:text-slate-800']"
          @click="sort = 'hottest'">Hottest</button>
        <button
          :class="['rounded-full px-4 py-1.5 text-xs font-bold transition-colors', sort === 'recent' ? 'bg-black text-white' : 'text-slate-500 hover:text-slate-800']"
          @click="sort = 'recent'">Most recent</button>
      </div>

      <!-- Comment list -->
      <ul class="space-y-6">
        <li v-for="c in comments" :key="c.id" class="flex gap-3">
          <div
            :class="['flex h-9 w-9 shrink-0 items-center justify-center rounded-full text-xs font-bold text-white', c.color]">
            {{ c.initials }}
          </div>
          <div class="min-w-0">
            <div class="mb-0.5 flex items-center gap-2">
              <span class="text-sm font-bold text-slate-900">{{ c.name }}</span>
              <span class="text-xs text-slate-400">{{ c.time }}</span>
            </div>
            <p class="text-sm leading-relaxed text-slate-700">{{ c.text }}</p>
            <div class="mt-2 flex items-center gap-5 text-xs text-slate-500">
              <button class="font-medium hover:text-slate-800">Reply</button>
              <button class="flex items-center gap-1 hover:text-blue-600">
                <svg viewBox="0 0 24 24" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="1.8">
                  <path
                    d="M7 10v10H4a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1h3zm0 0l4.5-6.5a1.7 1.7 0 0 1 3 1.4L13.5 9H19a2 2 0 0 1 2 2.3l-1.2 7A2 2 0 0 1 17.8 20H7"
                    stroke-linecap="round" stroke-linejoin="round" />
                </svg>
                {{ c.likes }}
              </button>
            </div>
          </div>
        </li>
      </ul>
    </section>
  </div>
</template>