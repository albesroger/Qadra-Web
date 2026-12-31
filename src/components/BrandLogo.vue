<script setup>
defineProps({
  /** "light" para fondos oscuros, "dark" para fondos claros */
  tone: {
    type: String,
    default: "dark",
  },
});
</script>

<template>
  <span class="inline-flex items-center gap-[0.22em] leading-none">
    <span
      :class="[
        'font-extrabold tracking-[-0.04em]',
        tone === 'light' ? 'text-white' : 'text-ink',
      ]"
      >QADRA</span
    >
    <svg
      class="h-[0.82em] w-[0.82em] shrink-0 text-sky"
      viewBox="0 0 24 24"
      fill="none"
      aria-hidden="true"
    >
      <path
        d="M4 12.8 9.6 18.4 20 5.6"
        stroke="currentColor"
        stroke-width="3.4"
        stroke-linecap="round"
        stroke-linejoin="round"
      />
    </svg>
  </span>
</template>
