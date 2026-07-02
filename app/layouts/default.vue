<!-- layouts/default.vue -->
<script setup>
const menuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen w-full bg-white text-slate-900">
    <!-- Mobile top bar (only < lg) -->
    <div
      class="sticky top-0 z-30 flex items-center gap-3 border-b border-slate-200 bg-white/95 px-4 py-3 backdrop-blur lg:hidden">
      <button class="flex h-9 w-9 items-center justify-center rounded-md text-slate-700 hover:bg-slate-100"
        aria-label="Open menu" @click="menuOpen = true">
        <svg viewBox="0 0 24 24" class="h-6 w-6" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M4 6h16M4 12h16M4 18h16" stroke-linecap="round" />
        </svg>
      </button>
      <div class="flex items-center gap-2">
        <svg viewBox="0 0 32 32" class="h-6 w-6">
          <path d="M6 26 L6 6 L11 6 L20 17 L20 6 L26 6 L26 26 L21 26 L12 15 L12 26 Z" fill="#f4361e" />
        </svg>
        <span class="text-[17px] font-extrabold tracking-tight"><span class="text-slate-900">NEWS</span><span
            class="text-slate-500">BREAK</span></span>
      </div>
    </div>

    <!-- Mobile drawer overlay -->
    <div v-if="menuOpen" class="fixed inset-0 z-40 bg-black/40 lg:hidden" @click="menuOpen = false"></div>

    <div class="mx-auto flex w-full max-w-[1400px]">
      <!-- Left Sidebar -->
      <aside :class="[
        'fixed left-0 top-0 z-50 h-screen w-72 border-r border-slate-200 bg-white transition-transform duration-200 lg:sticky lg:z-10 lg:translate-x-0',
        menuOpen ? 'translate-x-0 shadow-2xl' : '-translate-x-full',
      ]">
        <Sidebar />
      </aside>

      <!-- Center: Main content -->
      <main class="min-w-0 flex-1 px-4 py-6 sm:px-8">
        <div class="mx-auto w-full max-w-[720px]">
          <slot />
        </div>
      </main>

      <!-- Right rail (hidden < xl) -->
      <aside class="hidden w-80 shrink-0 px-6 py-6 xl:block">
        <div class="sticky top-6">
          <RightRail />
        </div>
      </aside>
    </div>
  </div>
</template>