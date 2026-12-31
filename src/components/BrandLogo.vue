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
    <img src="/public/Logo.png" alt="logo" class="h-10 w-28">
  </span>
</template>
