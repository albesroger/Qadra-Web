<script setup>
const movimientos = [
  { tipo: "Entrada", detalle: "+24 · Arroz Extra 5 kg", color: "text-leaf" },
  { tipo: "Venta", detalle: "S/ 86.50 · 3 productos", color: "text-sky" },
  { tipo: "Salida", detalle: "−6 · Aceite Girasol 1 L", color: "text-amber" },
  { tipo: "Caja", detalle: "Turno abierto · S/ 300.00", color: "text-leaf" },
  { tipo: "Alerta", detalle: "Stock bajo · Leche Entera 1 L", color: "text-clay" },
  { tipo: "Ajuste", detalle: "−2 · Merma de almacén", color: "text-amber" },
];
</script>

<template>
  <div class="ticker relative overflow-hidden border-y border-ink bg-ink py-3.5 text-paper">
    <div class="ticker-track flex w-max">
      <div
        v-for="copia in 2"
        :key="copia"
        class="flex shrink-0 items-center"
        :aria-hidden="copia === 2 ? 'true' : undefined"
      >
        <div v-for="m in movimientos" :key="`${copia}-${m.tipo}-${m.detalle}`" class="flex items-center">
          <span class="flex items-center gap-2 whitespace-nowrap px-5 font-mono text-[11px] font-semibold uppercase tracking-[0.12em]">
            <span :class="['opacity-90', m.color]">●</span>
            <span :class="m.color">{{ m.tipo }}</span>
            <span class="text-paper/60">{{ m.detalle }}</span>
          </span>
          <span class="h-3 w-px bg-paper/15" aria-hidden="true"></span>
        </div>
      </div>
    </div>

    <!-- Degradados laterales -->
    <div class="pointer-events-none absolute inset-y-0 left-0 w-10 bg-gradient-to-r from-ink to-transparent" aria-hidden="true"></div>
    <div class="pointer-events-none absolute inset-y-0 right-0 w-10 bg-gradient-to-l from-ink to-transparent" aria-hidden="true"></div>
  </div>
</template>
