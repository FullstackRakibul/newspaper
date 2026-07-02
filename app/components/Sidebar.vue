<!-- components/Sidebar.vue -->
<script setup>
const localLinks = ['News', 'Trending', 'Posts', 'Crime Map', 'Gas', 'Events', 'See more']
const headlineLinks = ['Newsletter', 'Topics', 'Reactions']
</script>

<template>
  <div class="flex h-full flex-col overflow-y-auto px-5 pt-6 pb-5">
    <!-- Logo -->
    <NuxtLink to="/" class="mb-8 flex items-center gap-2 select-none">
      <!-- Red angular "N" mark -->
      <svg viewBox="0 0 32 32" class="h-7 w-7 shrink-0" aria-hidden="true">
        <path d="M6 26 L6 6 L11 6 L20 17 L20 6 L26 6 L26 26 L21 26 L12 15 L12 26 Z" fill="#f4361e" />
      </svg>
      <span class="text-[19px] font-extrabold tracking-tight leading-none">
        <span class="text-slate-900">NEWS</span><span class="text-slate-500">BREAK</span>
      </span>
    </NuxtLink>

    <!-- Location widget -->
    <div class="mb-5">
      <div class="flex items-start justify-between">
        <h2 class="text-2xl font-extrabold leading-tight text-slate-900">Mountain<br />View</h2>
        <button
          class="mt-1 flex h-6 w-6 shrink-0 items-center justify-center rounded-full text-slate-500 hover:bg-slate-100"
          aria-label="Change location">
          <svg viewBox="0 0 20 20" class="h-4 w-4" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M6 8l4 4 4-4" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </button>
      </div>
      <a href="#"
        class="mt-1 block text-sm font-medium text-slate-800 underline underline-offset-2 hover:text-slate-900">See all
        locations</a>
      <a href="#" class="mt-1.5 flex items-center gap-1.5 text-sm text-slate-500 hover:text-slate-700">
        Customize your news
        <span class="inline-block h-2 w-2 rounded-full bg-red-500"></span>
      </a>
    </div>

    <!-- Weather widget -->
    <div class="mb-5 flex items-center justify-between pr-6">
      <div class="leading-tight">
        <div class="text-sm text-slate-500">Sunny</div>
        <div class="text-lg font-extrabold text-slate-900">70&deg;F</div>
      </div>
      <svg viewBox="0 0 24 24" class="h-9 w-9" fill="none" stroke="#f5b301" stroke-width="2" stroke-linecap="round">
        <circle cx="12" cy="12" r="4" fill="#ffd43b" stroke="#f5b301" />
        <path
          d="M12 2v2M12 20v2M2 12h2M20 12h2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M19.1 4.9l-1.4 1.4M6.3 17.7l-1.4 1.4" />
      </svg>
    </div>

    <!-- Local nav -->
    <nav class="border-t border-slate-100 pt-4">
      <div class="mb-3 text-xs font-bold uppercase tracking-wider text-slate-400">Local</div>
      <ul class="space-y-3.5">
        <li v-for="link in localLinks" :key="link">
          <a href="#"
            :class="['block text-[15px] hover:text-slate-900', link === 'See more' ? 'font-bold text-slate-900' : 'font-medium text-slate-700']">{{
              link }}</a>
        </li>
      </ul>
    </nav>

    <!-- Headlines nav -->
    <nav class="mt-5 border-t border-slate-100 pt-4">
      <div class="mb-3 text-[15px] font-bold text-red-600">Headlines</div>
      <ul class="space-y-3.5">
        <li v-for="link in headlineLinks" :key="link">
          <a href="#" class="block text-[15px] font-medium text-slate-700 hover:text-slate-900">{{ link }}</a>
        </li>
      </ul>
    </nav>

    <!-- Sign In -->
    <button
      class="mt-8 w-full rounded-full bg-black px-4 py-3 text-sm font-semibold text-white transition-colors hover:bg-slate-800">
      Sign In
    </button>
  </div>
</template>