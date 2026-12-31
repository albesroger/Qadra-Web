<script setup>
const descargaUrl =
  "https://github.com/albesroger/Siatema-de-inventario/releases/latest";

const pasos = [
  {
    numero: "01",
    etiqueta: "Instalación",
    titulo: "Instala Qadra en tu computadora.",
    texto:
      "Descarga el instalador, ábrelo y listo. Sin servidores ni configuraciones complicadas: tus datos se guardan en tu propio equipo.",
    detalles: ["Windows", "macOS", "Listo en minutos"],
  },
  {
    numero: "02",
    etiqueta: "Puesta en marcha",
    titulo: "Carga tu catálogo a tu ritmo.",
    texto:
      "Agrega tus productos, categorías y proveedores. Empieza con lo esencial y completa el resto sobre la marcha.",
    detalles: ["Productos", "Categorías", "Proveedores"],
  },
  {
    numero: "03",
    etiqueta: "Día a día",
    titulo: "Vende, cobra y controla tu stock.",
    texto:
      "Registra ventas, entradas y salidas. Abre y cierra caja, revisa movimientos y deja que el stock se mantenga al día solo.",
    detalles: ["Ventas y caja", "Movimientos", "Stock al día"],
  },
];
</script>

<template>
  <section
    id="como-funciona"
    class="relative scroll-mt-20 overflow-hidden bg-pine-deep py-16 text-paper sm:py-20 lg:py-28"
  >
    <!-- Fondo -->
    <div class="bg-grid-dark pointer-events-none absolute inset-0 opacity-60" aria-hidden="true"></div>
    <div
      class="pointer-events-none absolute -left-24 top-10 h-72 w-72 rounded-full bg-sky/15 blur-3xl"
      aria-hidden="true"
    ></div>
    <div
      class="pointer-events-none absolute -right-20 bottom-0 h-72 w-72 rounded-full bg-leaf/10 blur-3xl"
      aria-hidden="true"
    ></div>

    <div class="relative mx-auto max-w-6xl px-5 sm:px-6 lg:px-8">
      <!-- Encabezado -->
      <div class="max-w-2xl" v-reveal>
        <p class="inline-flex items-center gap-2.5 rounded-full border border-white/15 bg-white/5 py-1.5 pl-3 pr-4">
          <span class="h-2 w-2 rounded-full bg-sky" aria-hidden="true"></span>
          <span class="tag-label text-paper/70">Cómo funciona</span>
        </p>
        <h2
          class="mt-5 text-balance text-[2rem] font-extrabold leading-[1.02] tracking-[-0.04em] sm:text-5xl"
        >
          De cero a tu inventario bajo control, en
          <span class="text-sky">tres pasos</span>.
        </h2>
        <p class="mt-4 max-w-xl text-base leading-relaxed text-paper/70 sm:mt-5 sm:text-lg">
          Nada de instalaciones eternas ni capacitaciones de una semana. Empieza a usar Qadra el mismo día que lo descargas.
        </p>
      </div>

      <!-- Pasos -->
      <ol class="relative mt-12 grid gap-10 sm:mt-14 lg:grid-cols-3 lg:gap-8">
        <li
          v-for="(paso, i) in pasos"
          :key="paso.numero"
          v-reveal="i * 120"
          class="relative pl-20 lg:pl-0"
        >
          <!-- Conectores: vertical en móvil/tablet, horizontal en escritorio -->
          <template v-if="i < pasos.length - 1">
            <div
              class="pointer-events-none absolute left-7 top-14 h-[calc(100%+2.5rem)] border-l-2 border-dashed border-white/20 lg:hidden"
              aria-hidden="true"
            ></div>
            <div
              class="pointer-events-none absolute left-16 right-[-2rem] top-7 hidden border-t-2 border-dashed border-white/20 lg:block"
              aria-hidden="true"
            ></div>
          </template>

          <!-- Número -->
          <div class="absolute left-0 top-0 lg:static">
            <span
              class="relative z-10 flex h-14 w-14 items-center justify-center rounded-2xl bg-sky font-mono text-base font-bold tabular-nums text-ink shadow-[0_14px_30px_-12px_rgba(88,192,240,0.8)]"
            >
              {{ paso.numero }}
            </span>
          </div>

          <div class="lg:mt-7">
            <p class="tag-label text-paper/50">{{ paso.etiqueta }}</p>
            <h3 class="mt-2.5 text-balance text-2xl font-extrabold leading-[1.1] tracking-[-0.03em] sm:text-[1.7rem]">
              {{ paso.titulo }}
            </h3>
            <p class="mt-3 max-w-md text-[15px] leading-relaxed text-paper/70 sm:text-base">
              {{ paso.texto }}
            </p>

            <ul class="mt-5 flex flex-wrap gap-2">
              <li
                v-for="detalle in paso.detalles"
                :key="detalle"
                class="rounded-full border border-white/15 bg-white/[0.06] px-3 py-1.5 text-xs font-bold text-paper/85"
              >
                {{ detalle }}
              </li>
            </ul>
          </div>
        </li>
      </ol>

      <!-- CTA final -->
      <div class="mt-12 flex flex-col items-start gap-4 sm:mt-16 sm:flex-row sm:items-center sm:justify-between" v-reveal>
        <p class="max-w-md text-balance text-lg font-bold leading-snug tracking-[-0.01em] sm:text-xl">
          ¿Listo para tener tu inventario cuadrado?
        </p>
        <a
          :href="descargaUrl"
          target="_blank"
          rel="noopener"
          class="group inline-flex w-full shrink-0 items-center justify-center gap-2.5 rounded-2xl bg-sky px-6 py-4 text-base font-extrabold text-ink shadow-[0_14px_30px_-12px_rgba(88,192,240,0.9)] transition hover:-translate-y-0.5 hover:bg-sky/90 active:translate-y-0 sm:w-auto"
        >
          Descargar Qadra
          <svg class="h-5 w-5 transition group-hover:translate-y-0.5" viewBox="0 0 20 20" fill="none" aria-hidden="true">
            <path d="M10 3.5v9m0 0 3.4-3.4M10 12.5 6.6 9.1M4 15.5h12" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>
