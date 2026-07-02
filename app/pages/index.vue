<!-- pages/index.vue -->
<script setup>
// SSR-friendly static feed data. Swap `imageUrl` for real assets.
const articles = ref([
  {
    id: 1,
    variant: 'image-side',
    publisher: 'NBC News',
    publisherInitials: 'NBC',
    publisherColor: 'bg-slate-800',
    publisherType: 'publisher',
    followers: '767.6K',
    verified: false,
    title: 'More people than thought may be at risk for red meat allergy caused by ticks',
    body: 'Far more people may be at risk for alpha-gal syndrome, the tick-borne illness that triggers an allergy to red meat, than previously thought. Nearly a quarter of adults in five states where lone star ticks are common could be affected.',
    imageUrl: 'https://picsum.photos/seed/tick-macro/400/400',
    location: 'Kentucky',
    time: '1h',
    commentsCount: 2,
  },
  {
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
  {
    id: 3,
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
  {
    id: 4,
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
])


useHead({ title: 'Headlines · NewsPaper' })
</script>

<template>
  <div>
    <!-- Section header -->
    <div class="mb-4 border-b border-slate-200 pb-3">
      <h1 class="text-sm font-semibold uppercase tracking-wider text-slate-500">Headlines</h1>
    </div>

    <!-- Feed -->
    <NewsCard v-for="a in articles" :key="a.id" v-bind="a" />
  </div>
</template>