<script setup>
const productos = [
  { nombre: "Arroz Extra 5 kg", sku: "ALM-001", stock: 42, estado: "Disponible", clase: "bg-leaf-soft text-pine" },
  { nombre: "Aceite Girasol 1 L", sku: "ALM-014", stock: 6, estado: "Stock bajo", clase: "bg-amber-soft text-ink" },
  { nombre: "Leche Entera 1 L", sku: "LAC-003", stock: 0, estado: "Agotado", clase: "bg-clay-soft text-ink" },
];
</script>

<template>
  <div class="relative mx-auto mt-12 w-full max-w-[420px] lg:mt-0 lg:max-w-none">
    <!-- Sombra/capa offset -->
    <div
      class="absolute inset-0 translate-x-2 translate-y-3 rounded-[28px] bg-pine/15 sm:translate-x-4 sm:translate-y-4"
      aria-hidden="true"
    ></div>

    <!-- Ventana de la app -->
    <div class="relative rounded-[26px] bg-pine-deep p-2.5 shadow-[0_36px_70px_-30px_rgba(12,31,24,0.6)] ring-1 ring-ink/10">
      <!-- Barra superior -->
      <div class="flex items-center gap-2 px-2 pb-2.5 pt-1.5">
        <span class="h-2.5 w-2.5 rounded-full bg-clay"></span>
        <span class="h-2.5 w-2.5 rounded-full bg-amber"></span>
        <span class="h-2.5 w-2.5 rounded-full bg-leaf"></span>
        <span class="ml-2 font-mono text-[10px] tracking-wide text-white/50">QADRA — Productos</span>
      </div>

      <!-- Pantalla -->
      <div class="rounded-[18px] bg-[#f7f9f5] p-3.5 pb-9 sm:p-4 sm:pb-8">
        <div class="flex items-center justify-between gap-2">
          <h3 class="text-lg font-extrabold tracking-tight text-ink">Productos</h3>
          <span class="rounded-full border border-ink/10 bg-white px-2.5 py-1 font-mono text-[9px] font-semibold uppercase tracking-[0.1em] text-ink-soft">
            Sucursal Centro
          </span>
        </div>

        <!-- KPIs -->
        <div class="mt-3 grid grid-cols-3 gap-2">
          <div class="rounded-xl border border-ink/8 bg-white p-2.5">
            <p class="font-mono text-[9px] font-semibold uppercase tracking-[0.1em] text-ink-soft/70">Ventas hoy</p>
            <p class="mt-1 text-base font-extrabold tracking-tight text-ink sm:text-lg">S/ 2,480</p>
          </div>
          <div class="rounded-xl border border-ink/8 bg-white p-2.5">
            <p class="font-mono text-[9px] font-semibold uppercase tracking-[0.1em] text-ink-soft/70">Productos</p>
            <p class="mt-1 text-base font-extrabold tracking-tight text-ink sm:text-lg">148</p>
          </div>
          <div class="rounded-xl border border-amber/30 bg-amber-soft/70 p-2.5">
            <p class="font-mono text-[9px] font-semibold uppercase tracking-[0.1em] text-ink-soft/80">Stock bajo</p>
            <p class="mt-1 text-base font-extrabold tracking-tight text-ink sm:text-lg">3</p>
          </div>
        </div>

        <!-- Lista -->
        <div class="mt-4 flex items-center justify-between px-1">
          <span class="font-mono text-[9px] font-semibold uppercase tracking-[0.14em] text-ink-soft/60">Producto</span>
          <span class="font-mono text-[9px] font-semibold uppercase tracking-[0.14em] text-ink-soft/60">Stock</span>
        </div>
        <ul class="mt-1.5 divide-y divide-ink/8">
          <li v-for="p in productos" :key="p.sku" class="flex items-center justify-between gap-3 py-2.5">
            <div class="min-w-0">
              <p class="truncate text-[13px] font-bold text-ink">{{ p.nombre }}</p>
              <p class="font-mono text-[10px] text-ink-soft/70">{{ p.sku }}</p>
            </div>
            <div class="flex shrink-0 items-center gap-2.5">
              <span class="w-6 text-right font-mono text-sm font-bold tabular-nums text-ink">{{ p.stock }}</span>
              <span :class="['w-[84px] rounded-full px-2 py-1 text-center font-mono text-[9px] font-semibold uppercase tracking-[0.06em]', p.clase]">
                {{ p.estado }}
              </span>
            </div>
          </li>
        </ul>
      </div>
    </div>

    <!-- Sticker superior -->
    <div
      class="absolute -top-3.5 left-4 -rotate-3 rounded-lg bg-leaf px-2.5 py-1.5 font-mono text-[10px] font-bold uppercase tracking-[0.14em] text-ink shadow-md sm:left-6"
    >
      Stock al día
    </div>

    <!-- Toast flotante -->
    <div
      class="float-soft absolute -bottom-6 right-0 flex items-center gap-3 rounded-2xl border border-ink/10 bg-white py-2.5 pl-2.5 pr-4 shadow-[0_20px_40px_-18px_rgba(12,31,24,0.5)] sm:-right-5"
    >
      <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-sky/25 text-pine">
        <svg class="h-5 w-5" viewBox="0 0 20 20" fill="none" aria-hidden="true">
          <path d="M4.5 10.5 8.2 14l7.3-8" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </span>
      <span>
        <span class="block text-xs font-extrabold text-ink">Venta registrada</span>
        <span class="block font-mono text-[10px] text-ink-soft">S/ 86.50 · 3 productos</span>
      </span>
    </div>
  </div>
</template>
