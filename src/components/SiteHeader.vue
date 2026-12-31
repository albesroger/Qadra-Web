<script setup>
import { ref, watch, onBeforeUnmount } from "vue";
import BrandLogo from "./BrandLogo.vue";

const open = ref(false);

const links = [
  { label: "Características", href: "#caracteristicas" },
  { label: "Cómo funciona", href: "#como-funciona" },
  { label: "Precios", href: "#precios" },
  { label: "Contacto", href: "#contacto" },
];

const descargaUrl =
  "https://github.com/albesroger/Siatema-de-inventario/releases/latest";

function toggle() {
  open.value = !open.value;
}

function close() {
  open.value = false;
}

watch(open, (isOpen) => {
  document.body.style.overflow = isOpen ? "hidden" : "";
});

onBeforeUnmount(() => {
  document.body.style.overflow = "";
});
</script>

<template>
  <header
    class="sticky top-0 z-50 border-b border-ink/10 bg-paper/85 backdrop-blur-md"
  >
    <div
      class="mx-auto flex h-14 max-w-6xl items-center justify-between px-5 sm:h-16 lg:px-8"
    >
      <!-- Marca: wordmark blanco sobre chip pino -->
      <a
        href="#inicio"
        class="flex items-center"
        aria-label="Qadra — inicio"
        @click="close"
      >
        <BrandLogo tone="light" />
      </a>

      <!-- Navegación escritorio -->
      <nav class="hidden items-center gap-8 lg:flex" aria-label="Principal">
        <a
          v-for="link in links"
          :key="link.href"
          :href="link.href"
          class="text-sm font-semibold text-ink-soft transition hover:text-ink"
        >
          {{ link.label }}
        </a>
      </nav>

      <div class="flex items-center gap-2">
        <a
          :href="descargaUrl"
          target="_blank"
          rel="noopener"
          class="hidden items-center gap-2 rounded-xl bg-sky px-4 py-2.5 text-sm font-extrabold text-ink shadow-sm transition hover:bg-sky/85 sm:inline-flex"
        >
          Descargar
          <svg
            class="h-4 w-4"
            viewBox="0 0 20 20"
            fill="none"
            aria-hidden="true"
          >
            <path
              d="M10 3.5v9m0 0 3.4-3.4M10 12.5 6.6 9.1M4 15.5h12"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </a>

        <!-- Botón menú móvil -->
        <button
          type="button"
          class="inline-flex h-11 w-11 items-center justify-center rounded-xl border border-ink/10 bg-white/70 text-ink transition hover:bg-white lg:hidden"
          :aria-expanded="open"
          aria-controls="menu-movil"
          :aria-label="open ? 'Cerrar menú' : 'Abrir menú'"
          @click="toggle"
        >
          <svg
            v-if="!open"
            class="h-5 w-5"
            viewBox="0 0 20 20"
            fill="none"
            aria-hidden="true"
          >
            <path
              d="M3 5.5h14M3 10h14M3 14.5h14"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
            />
          </svg>
          <svg
            v-else
            class="h-5 w-5"
            viewBox="0 0 20 20"
            fill="none"
            aria-hidden="true"
          >
            <path
              d="M5 5l10 10M15 5 5 15"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
            />
          </svg>
        </button>
      </div>
    </div>

    <!-- Menú móvil -->
    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-if="open"
        id="menu-movil"
        class="absolute inset-x-0 top-full border-b border-ink/10 bg-paper px-5 pb-6 pt-2 shadow-[0_24px_40px_-24px_rgba(12,31,24,0.35)] lg:hidden"
      >
        <nav class="flex flex-col" aria-label="Principal móvil">
          <a
            v-for="link in links"
            :key="link.href"
            :href="link.href"
            class="border-b border-ink/10 py-4 text-base font-bold text-ink transition hover:text-pine"
            @click="close"
          >
            {{ link.label }}
          </a>
        </nav>
        <a
          :href="descargaUrl"
          target="_blank"
          rel="noopener"
          class="mt-5 flex w-full items-center justify-center gap-2 rounded-2xl bg-sky px-5 py-4 text-base font-extrabold text-ink shadow-sm transition hover:bg-sky/85"
          @click="close"
        >
          Descargar QADRA
          <svg
            class="h-5 w-5"
            viewBox="0 0 20 20"
            fill="none"
            aria-hidden="true"
          >
            <path
              d="M10 3.5v9m0 0 3.4-3.4M10 12.5 6.6 9.1M4 15.5h12"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </a>
        <p
          class="mt-3 text-center font-mono text-[11px] uppercase tracking-[0.14em] text-ink-soft"
        >
          Windows y macOS · Funciona sin internet
        </p>
      </div>
    </Transition>
  </header>
</template>
