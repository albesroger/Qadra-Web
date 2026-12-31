<script setup>
import AppMockup from "./AppMockup.vue";

const descargaUrl =
  "https://github.com/albesroger/Siatema-de-inventario/releases/latest";
</script>

<template>
  <section id="inicio" class="relative overflow-hidden">
    <!-- Cuadrícula tipo hoja de conteo, difuminada en los bordes -->
    <div
      class="bg-grid-paper pointer-events-none absolute inset-0 [mask-image:radial-gradient(ellipse_85%_75%_at_50%_35%,black_35%,transparent_100%)]"
      aria-hidden="true"
    ></div>
    <!-- Halo azul suave arriba a la derecha -->
    <div
      class="pointer-events-none absolute -right-24 -top-24 h-72 w-72 rounded-full bg-sky/25 blur-3xl"
      aria-hidden="true"
    ></div>

    <div
      class="relative mx-auto max-w-6xl px-5 pb-16 pt-10 sm:px-6 sm:pb-20 sm:pt-14 lg:grid lg:grid-cols-[1.05fr_0.95fr] lg:items-center lg:gap-14 lg:px-8 lg:pb-28 lg:pt-20"
    >
      <!-- Columna de texto -->
      <div class="mx-auto max-w-xl lg:mx-0">
        <p
          class="rise rise-1 inline-flex items-center gap-2.5 rounded-full border border-ink/10 bg-white/80 py-1.5 pl-3 pr-4"
        >
          <span class="relative flex h-2 w-2" aria-hidden="true">
            <span class="pulse-dot absolute inline-flex h-full w-full rounded-full bg-leaf"></span>
            <span class="relative inline-flex h-2 w-2 rounded-full bg-leaf"></span>
          </span>
          <span class="tag-label text-ink-soft">Inventario · Ventas · Caja</span>
        </p>

        <h1
          class="rise rise-2 mt-5 text-balance text-[2.65rem] font-extrabold leading-[0.98] tracking-[-0.045em] text-ink sm:mt-6 sm:text-6xl lg:text-[4.35rem]"
        >
          Tu inventario,<br />
          siempre <span class="marker-sky">cuadrado</span>.
        </h1>

        <p class="rise rise-3 mt-5 max-w-md text-base leading-relaxed text-ink-soft sm:mt-6 sm:text-lg">
          QADRA registra entradas, salidas, ventas y caja en segundos. Funciona sin internet, vive en tu computadora y te dice exactamente qué tienes y qué te falta.
        </p>

        <div class="rise rise-4 mt-7 flex flex-col gap-3 sm:mt-8 sm:flex-row sm:items-center">
          <a
            :href="descargaUrl"
            target="_blank"
            rel="noopener"
            class="group inline-flex items-center justify-center gap-2.5 rounded-2xl bg-sky px-6 py-4 text-base font-extrabold text-ink shadow-[0_14px_30px_-12px_rgba(88,192,240,0.9)] transition hover:-translate-y-0.5 hover:bg-sky/90 active:translate-y-0"
          >
            Descargar QADRA
            <svg class="h-5 w-5 transition group-hover:translate-y-0.5" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M10 3.5v9m0 0 3.4-3.4M10 12.5 6.6 9.1M4 15.5h12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
          </a>
          <a
            href="#caracteristicas"
            class="inline-flex items-center justify-center gap-2.5 rounded-2xl border-2 border-ink/15 bg-white/70 px-6 py-4 text-base font-bold text-ink transition hover:border-ink/30 hover:bg-white"
          >
            Ver cómo funciona
            <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4 10h11m0 0-4-4m4 4-4 4" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
          </a>
        </div>

        <ul class="rise rise-5 mt-6 flex flex-wrap gap-x-5 gap-y-2 text-[13px] font-semibold text-ink-soft sm:mt-7">
          <li class="flex items-center gap-1.5">
            <svg class="h-4 w-4 text-pine" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4.5 10.5 8.2 14l7.3-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            Windows y macOS
          </li>
          <li class="flex items-center gap-1.5">
            <svg class="h-4 w-4 text-pine" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4.5 10.5 8.2 14l7.3-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            Sin internet
          </li>
          <li class="flex items-center gap-1.5">
            <svg class="h-4 w-4 text-pine" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M4.5 10.5 8.2 14l7.3-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
            </svg>
            Listo en minutos
          </li>
        </ul>
      </div>

      <!-- Columna visual -->
      <div class="rise rise-4 pb-8">
        <AppMockup />
      </div>
    </div>
  </section>
</template>
