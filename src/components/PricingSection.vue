<script setup>
// Temporal: los botones de compra apuntan a las descargas hasta definir el medio de pago.
const descargaUrl =
  "https://github.com/albesroger/Siatema-de-inventario/releases/latest";

const beneficios = [
  "Todas las funciones de Qadra",
  "Funciona sin internet",
  "Tus datos, en tu equipo",
  "Windows y macOS",
];

const planes = [
  {
    id: "mensual",
    etiqueta: "Plan de 1 mes",
    precio: "$5",
    periodo: "USD / mes",
    nota: "Un mes completo de Qadra.",
    cta: "Elegir plan mensual",
    destacado: false,
    badge: null,
  },
  {
    id: "semestral",
    etiqueta: "Plan de 6 meses",
    precio: "$25",
    periodo: "USD / 6 meses",
    nota: "Sale a $4.17 al mes.",
    cta: "Elegir plan de 6 meses",
    destacado: true,
    badge: "Recomendado",
  },
  {
    id: "anual",
    etiqueta: "Plan de 1 año",
    precio: "$55",
    periodo: "USD / año",
    nota: "Sale a $4.58 al mes.",
    cta: "Elegir plan anual",
    destacado: false,
    badge: null,
  },
];
</script>

<template>
  <section id="precios" class="relative scroll-mt-20 bg-paper py-16 sm:py-20 lg:py-28">
    <div class="mx-auto max-w-6xl px-5 sm:px-6 lg:px-8">
      <!-- Encabezado -->
      <div class="max-w-2xl" v-reveal>
        <p class="inline-flex items-center gap-2.5 rounded-full border border-ink/10 bg-white/80 py-1.5 pl-3 pr-4">
          <span class="h-2 w-2 rounded-full bg-sky" aria-hidden="true"></span>
          <span class="tag-label text-ink-soft">Precios</span>
        </p>
        <h2
          class="mt-5 text-balance text-[2rem] font-extrabold leading-[1.02] tracking-[-0.04em] text-ink sm:text-5xl"
        >
          Un precio claro,
          <span class="marker-sky">sin sorpresas</span>.
        </h2>
        <p class="mt-4 max-w-xl text-base leading-relaxed text-ink-soft sm:mt-5 sm:text-lg">
          Empieza con 14 días gratis y después paga solo por el tiempo que elijas. Todos los planes incluyen Qadra completo.
        </p>
      </div>

      <!-- Prueba gratis -->
      <div
        v-reveal
        class="relative mt-10 overflow-hidden rounded-[28px] bg-pine-deep p-6 text-paper sm:mt-12 sm:p-8 lg:p-10"
      >
        <div class="bg-grid-dark pointer-events-none absolute inset-0 opacity-60" aria-hidden="true"></div>
        <div
          class="pointer-events-none absolute -right-16 -top-20 h-64 w-64 rounded-full bg-sky/25 blur-3xl"
          aria-hidden="true"
        ></div>

        <div class="relative flex flex-col gap-8 lg:flex-row lg:items-center lg:justify-between">
          <div class="max-w-xl">
            <p class="flex items-center gap-2.5">
              <span class="h-2 w-2 rounded-full bg-leaf" aria-hidden="true"></span>
              <span class="tag-label text-leaf">Prueba gratis</span>
            </p>
            <h3 class="mt-3 text-balance text-3xl font-extrabold leading-[1.05] tracking-[-0.035em] sm:text-4xl">
              Pruébalo 14 días antes de pagar.
            </h3>
            <p class="mt-3 max-w-lg text-[15px] leading-relaxed text-paper/70 sm:text-base">
              Descarga Qadra, usa todas las funciones y comprueba cómo se adapta a tu negocio. Después eliges el plan que más te convenga.
            </p>
          </div>

          <div class="flex flex-col items-start gap-5 sm:flex-row sm:items-center sm:justify-between lg:flex-col lg:items-end xl:flex-row">
            <p class="flex items-baseline gap-2.5">
              <span class="text-7xl font-extrabold leading-none tracking-[-0.05em] text-sky sm:text-8xl">14</span>
              <span class="tag-label leading-[1.5] text-paper/60">días<br />gratis</span>
            </p>
            <a
              :href="descargaUrl"
              target="_blank"
              rel="noopener"
              class="group inline-flex w-full shrink-0 items-center justify-center gap-2.5 rounded-2xl bg-sky px-6 py-4 text-base font-extrabold text-ink shadow-[0_14px_30px_-12px_rgba(88,192,240,0.9)] transition hover:-translate-y-0.5 hover:bg-sky/90 active:translate-y-0 sm:w-auto"
            >
              Empezar prueba gratis
              <svg class="h-5 w-5 transition group-hover:translate-y-0.5" viewBox="0 0 20 20" fill="none" aria-hidden="true">
                <path d="M10 3.5v9m0 0 3.4-3.4M10 12.5 6.6 9.1M4 15.5h12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </a>
          </div>
        </div>
      </div>

      <!-- Planes de pago -->
      <div class="mt-4 grid grid-cols-1 gap-4 sm:mt-5 sm:grid-cols-2 lg:grid-cols-3 lg:gap-5">
        <article
          v-for="(plan, i) in planes"
          :key="plan.id"
          v-reveal="i * 90"
          :class="[
            'relative flex flex-col overflow-hidden rounded-3xl border p-6 sm:p-7',
            plan.destacado
              ? 'border-white/10 bg-pine-deep text-paper sm:col-span-2 lg:col-span-1'
              : 'border-ink/10 bg-white text-ink',
          ]"
        >
          <template v-if="plan.destacado">
            <div class="bg-grid-dark pointer-events-none absolute inset-0 opacity-60" aria-hidden="true"></div>
            <div
              class="pointer-events-none absolute -right-16 -top-16 h-48 w-48 rounded-full bg-sky/25 blur-3xl"
              aria-hidden="true"
            ></div>
          </template>

          <div class="relative flex flex-1 flex-col">
            <div class="flex items-center justify-between gap-3">
              <p :class="['tag-label', plan.destacado ? 'text-paper/70' : 'text-ink-soft']">
                {{ plan.etiqueta }}
              </p>
              <span
                v-if="plan.badge"
                class="rounded-full bg-sky px-2.5 py-1 font-mono text-[10px] font-bold uppercase tracking-[0.12em] text-ink"
              >
                {{ plan.badge }}
              </span>
            </div>

            <p class="mt-5 flex items-baseline gap-2">
              <span class="text-5xl font-extrabold leading-none tracking-[-0.045em] sm:text-[3.4rem]">
                {{ plan.precio }}
              </span>
              <span :class="['font-mono text-[11px] font-semibold uppercase tracking-[0.12em]', plan.destacado ? 'text-paper/60' : 'text-ink-soft/70']">
                {{ plan.periodo }}
              </span>
            </p>
            <p :class="['mt-2.5 text-sm font-bold', plan.destacado ? 'text-sky' : 'text-pine']">
              {{ plan.nota }}
            </p>

            <ul
              :class="[
                'mt-5 space-y-2.5 border-t pt-5 text-sm',
                plan.destacado ? 'border-white/10 text-paper/80' : 'border-ink/10 text-ink-soft',
              ]"
            >
              <li v-for="beneficio in beneficios" :key="beneficio" class="flex items-start gap-2.5">
                <svg
                  :class="['mt-0.5 h-4 w-4 shrink-0', plan.destacado ? 'text-leaf' : 'text-pine']"
                  viewBox="0 0 20 20"
                  fill="none"
                  aria-hidden="true"
                >
                  <path d="M4.5 10.5 8.2 14l7.3-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
                <span>{{ beneficio }}</span>
              </li>
            </ul>

            <a
              :href="descargaUrl"
              target="_blank"
              rel="noopener"
              :class="[
                'mt-6 inline-flex w-full items-center justify-center gap-2 rounded-2xl px-5 py-3.5 text-sm font-extrabold transition',
                plan.destacado
                  ? 'bg-sky text-ink shadow-[0_14px_30px_-12px_rgba(88,192,240,0.9)] hover:-translate-y-0.5 hover:bg-sky/90 active:translate-y-0'
                  : 'border-2 border-ink/15 bg-white text-ink hover:border-ink/30 hover:bg-paper',
              ]"
            >
              {{ plan.cta }}
              <svg class="h-4 w-4" viewBox="0 0 20 20" fill="none" aria-hidden="true">
                <path d="M4 10h11m0 0-4-4m4 4-4 4" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </a>
          </div>
        </article>
      </div>

      <p class="mt-6 flex items-start gap-2 text-sm leading-relaxed text-ink-soft">
        <svg class="mt-0.5 h-4 w-4 shrink-0 text-pine" viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <circle cx="10" cy="10" r="7" stroke="currentColor" stroke-width="1.8" />
          <path d="M10 9v4.5M10 6.4v.2" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
        </svg>
        <span>Precios expresados en dólares estadounidenses (USD). La prueba gratuita dura 14 días y puedes empezar sin elegir un plan.</span>
      </p>
    </div>
  </section>
</template>
