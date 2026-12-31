<script setup>
const cardBase = "relative flex flex-col overflow-hidden rounded-3xl border p-6 sm:p-7";
const tagBase = "tag-label flex items-center gap-2";
</script>

<template>
  <section id="caracteristicas" class="relative scroll-mt-20 bg-paper py-16 sm:py-20 lg:py-28">
    <div class="mx-auto max-w-6xl px-5 sm:px-6 lg:px-8">
      <!-- Encabezado de sección -->
      <div class="max-w-2xl" v-reveal>
        <p class="inline-flex items-center gap-2.5 rounded-full border border-ink/10 bg-white/80 py-1.5 pl-3 pr-4">
          <span class="h-2 w-2 rounded-full bg-sky" aria-hidden="true"></span>
          <span class="tag-label text-ink-soft">Características</span>
        </p>
        <h2
          class="mt-5 text-balance text-[2rem] font-extrabold leading-[1.02] tracking-[-0.04em] text-ink sm:text-5xl"
        >
          Todo lo que pasa en tu negocio, en
          <span class="marker-sky">un solo lugar</span>.
        </h2>
        <p class="mt-4 max-w-xl text-base leading-relaxed text-ink-soft sm:mt-5 sm:text-lg">
          Sin módulos sueltos ni hojas de cálculo paralelas. Qadra conecta lo que compras, lo que vendes y lo que te queda.
        </p>
      </div>

      <!-- Bento de características -->
      <div class="mt-10 grid grid-cols-1 gap-4 sm:mt-12 sm:grid-cols-2 lg:grid-cols-12 lg:gap-5">
        <!-- A · Ventas y caja -->
        <article
          v-reveal
          :class="[cardBase, 'border-white/10 bg-pine-deep text-paper sm:col-span-2 lg:col-span-7']"
        >
          <div class="bg-grid-dark pointer-events-none absolute inset-0 opacity-70" aria-hidden="true"></div>
          <div
            class="pointer-events-none absolute -right-16 -top-16 h-48 w-48 rounded-full bg-sky/25 blur-3xl"
            aria-hidden="true"
          ></div>

          <div class="relative flex flex-1 flex-col">
            <div class="flex items-center gap-3">
              <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-sky/20 text-sky">
                <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                  <path d="M6 3.5h12v17l-3-1.8-3 1.8-3-1.8-3 1.8v-17Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" />
                  <path d="M9 8.5h6M9 12h6M9 15.5h3" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
                </svg>
              </span>
              <p :class="[tagBase, 'text-sky']">Ventas y caja</p>
            </div>
            <h3 class="mt-4 max-w-md text-balance text-2xl font-extrabold leading-[1.08] tracking-[-0.03em] sm:text-3xl">
              Cobra rápido y cierra caja sin enredos.
            </h3>
            <p class="mt-3 max-w-lg text-[15px] leading-relaxed text-paper/70 sm:text-base">
              Registra cada venta con su método de pago y cuadra el turno al final del día. Qadra te muestra cuánto debería haber en caja y cuánto hay de verdad.
            </p>

            <!-- Mini cierre de caja -->
            <div class="mt-auto pt-6">
            <div class="rounded-2xl bg-white/[0.07] p-4 ring-1 ring-white/10 sm:p-5">
              <div class="flex items-center justify-between gap-3">
                <span class="font-mono text-[10px] font-semibold uppercase tracking-[0.16em] text-paper/50">Cierre de caja</span>
                <span class="rounded-full bg-white/10 px-2.5 py-1 font-mono text-[10px] font-semibold uppercase tracking-[0.1em] text-paper/70">Turno #24</span>
              </div>
              <dl class="mt-4 space-y-2.5 text-sm">
                <div class="flex items-center justify-between gap-4">
                  <dt class="text-paper/65">Efectivo esperado</dt>
                  <dd class="font-mono font-semibold tabular-nums text-paper">S/ 1,240.00</dd>
                </div>
                <div class="flex items-center justify-between gap-4">
                  <dt class="text-paper/65">Efectivo contado</dt>
                  <dd class="font-mono font-semibold tabular-nums text-paper">S/ 1,240.00</dd>
                </div>
                <div class="flex items-center justify-between gap-4 border-t border-white/10 pt-3">
                  <dt class="font-bold text-paper">Diferencia</dt>
                  <dd class="flex items-center gap-2">
                    <span class="font-mono font-bold tabular-nums text-paper">S/ 0.00</span>
                    <span class="inline-flex items-center gap-1 rounded-full bg-leaf/20 px-2.5 py-1 font-mono text-[10px] font-bold uppercase tracking-[0.08em] text-leaf">
                      <svg class="h-3 w-3" viewBox="0 0 20 20" fill="none" aria-hidden="true">
                        <path d="M4.5 10.5 8.2 14l7.3-8" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round" />
                      </svg>
                      Cuadra
                    </span>
                  </dd>
                </div>
              </dl>
            </div>
            </div>
          </div>
        </article>

        <!-- B · Alertas de stock -->
        <article
          v-reveal="80"
          :class="[cardBase, 'border-amber/30 bg-amber-soft sm:col-span-2 lg:col-span-5']"
        >
          <div class="flex items-center gap-3">
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-white/70 text-ink">
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M12 4.5 21 19.5H3L12 4.5Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" />
                <path d="M12 10v4.2" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
                <circle cx="12" cy="17" r="0.9" fill="currentColor" />
              </svg>
            </span>
            <p :class="[tagBase, 'text-ink-soft']">Alertas de stock</p>
          </div>
          <h3 class="mt-4 text-balance text-2xl font-extrabold leading-[1.08] tracking-[-0.03em] sm:text-[1.7rem]">
            Repón a tiempo, no cuando ya perdiste la venta.
          </h3>
          <p class="mt-3 text-[15px] leading-relaxed text-ink-soft sm:text-base">
            Qadra marca los productos que están por agotarse para que pidas reposición antes de quedarte sin stock.
          </p>

          <!-- Mini alerta de producto -->
          <div class="mt-auto pt-6">
          <div class="flex items-center justify-between gap-3 rounded-2xl border border-ink/10 bg-white p-3.5 sm:p-4">
            <div class="min-w-0">
              <p class="truncate text-sm font-bold text-ink">Aceite Girasol 1 L</p>
              <p class="mt-0.5 font-mono text-[11px] text-ink-soft/75">ALM-014 · quedan 6</p>
            </div>
            <span class="inline-flex shrink-0 items-center gap-1.5 rounded-full bg-amber-soft px-2.5 py-1.5 font-mono text-[10px] font-bold uppercase tracking-[0.08em] text-ink">
              <span class="h-1.5 w-1.5 rounded-full bg-amber" aria-hidden="true"></span>
              Stock bajo
            </span>
          </div>
          </div>
        </article>

        <!-- C · Movimientos -->
        <article v-reveal :class="[cardBase, 'border-ink/10 bg-white lg:col-span-4']">
          <div class="flex items-center gap-3">
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-leaf-soft text-pine">
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M8 5v14m0 0-3.5-3.5M8 19l3.5-3.5M16 19V5m0 0-3.5 3.5M16 5l3.5 3.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </span>
            <p :class="[tagBase, 'text-ink-soft']">Movimientos</p>
          </div>
          <h3 class="mt-4 text-balance text-xl font-extrabold leading-[1.12] tracking-[-0.025em] sm:text-2xl">
            Cada entrada y salida, registrada.
          </h3>
          <p class="mt-3 text-[15px] leading-relaxed text-ink-soft">
            Compras, salidas, mermas y ajustes. El stock se calcula solo y sabes quién movió qué y cuándo.
          </p>

          <ul class="mt-auto space-y-2 pt-6">
            <li class="flex items-center justify-between gap-3 rounded-xl bg-paper px-3 py-2.5">
              <span class="font-mono text-sm font-bold text-pine">+24</span>
              <span class="min-w-0 flex-1 truncate text-[13px] font-semibold text-ink">Entrada · Arroz Extra 5 kg</span>
            </li>
            <li class="flex items-center justify-between gap-3 rounded-xl bg-paper px-3 py-2.5">
              <span class="font-mono text-sm font-bold text-amber">−6</span>
              <span class="min-w-0 flex-1 truncate text-[13px] font-semibold text-ink">Salida · Aceite Girasol 1 L</span>
            </li>
            <li class="flex items-center justify-between gap-3 rounded-xl bg-paper px-3 py-2.5">
              <span class="font-mono text-sm font-bold text-clay">−2</span>
              <span class="min-w-0 flex-1 truncate text-[13px] font-semibold text-ink">Ajuste · Merma de almacén</span>
            </li>
          </ul>
        </article>

        <!-- D · Código de barras -->
        <article v-reveal="80" :class="[cardBase, 'border-ink/10 bg-white lg:col-span-4']">
          <div class="flex items-center gap-3">
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-sky-soft text-pine">
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M4 5v14M7.5 5v14M11 5v14M14.5 5v14M18 5v14M20.5 5v14" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
              </svg>
            </span>
            <p :class="[tagBase, 'text-ink-soft']">Código de barras</p>
          </div>
          <h3 class="mt-4 text-balance text-xl font-extrabold leading-[1.12] tracking-[-0.025em] sm:text-2xl">
            Busca y cobra por código de barras.
          </h3>
          <p class="mt-3 text-[15px] leading-relaxed text-ink-soft">
            Escanea o escribe el código y Qadra encuentra el producto al instante. Menos errores al digitar, ventas más rápidas.
          </p>

          <!-- Mini etiqueta con código -->
          <div class="mt-auto pt-6">
          <div class="flex items-center gap-4 rounded-2xl border border-dashed border-ink/20 bg-paper p-4">
            <svg class="h-11 w-24 shrink-0 text-ink" viewBox="0 0 96 44" fill="none" aria-hidden="true">
              <path
                d="M2 2v40M6 2v40M11 2v40M15 2v40M20 2v40M23 2v40M29 2v40M33 2v40M36 2v40M42 2v40M46 2v40M51 2v40M54 2v40M60 2v40M64 2v40M67 2v40M73 2v40M78 2v40M81 2v40M87 2v40M94 2v40"
                stroke="currentColor"
                stroke-width="2.4"
              />
            </svg>
            <div>
              <p class="font-mono text-[10px] font-semibold uppercase tracking-[0.14em] text-ink-soft/70">Código</p>
              <p class="mt-0.5 font-mono text-sm font-bold tracking-[0.08em] text-ink">7750123456789</p>
            </div>
          </div>
          </div>
        </article>

        <!-- E · Sin internet -->
        <article
          v-reveal="160"
          :class="[cardBase, 'border-sky/30 bg-sky-soft sm:col-span-2 lg:col-span-4']"
        >
          <div class="flex items-center gap-3">
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-white/70 text-pine">
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M3 3l18 18M8.5 13.7a5 5 0 0 1 5.4-1.2M5.2 10.4a10 10 0 0 1 3.6-2.1M11 6.1A10 10 0 0 1 18.8 8.6M15.4 12.2a5 5 0 0 1 2 1.5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
                <circle cx="12" cy="17.5" r="1.2" fill="currentColor" />
              </svg>
            </span>
            <p :class="[tagBase, 'text-ink-soft']">Sin internet</p>
          </div>
          <h3 class="mt-4 text-balance text-xl font-extrabold leading-[1.12] tracking-[-0.025em] sm:text-2xl">
            Funciona aunque se caiga la red.
          </h3>
          <p class="mt-3 text-[15px] leading-relaxed text-ink-soft">
            Qadra vive en tu computadora y tus datos se quedan contigo. Sin servidores externos, sin mensualidades y sin quedarte bloqueado.
          </p>

          <div class="mt-auto flex flex-wrap items-center gap-2 pt-6">
            <span class="inline-flex items-center gap-2 rounded-full border border-ink/10 bg-white px-3 py-2 text-xs font-bold text-ink">
              <span class="relative flex h-2 w-2" aria-hidden="true">
                <span class="pulse-dot absolute inline-flex h-full w-full rounded-full bg-leaf"></span>
                <span class="relative inline-flex h-2 w-2 rounded-full bg-leaf"></span>
              </span>
              Modo sin conexión activo
            </span>
            <span class="rounded-full border border-ink/10 bg-white/70 px-3 py-2 text-xs font-bold text-ink-soft">Windows</span>
            <span class="rounded-full border border-ink/10 bg-white/70 px-3 py-2 text-xs font-bold text-ink-soft">macOS</span>
          </div>
        </article>

        <!-- F · Usuarios y permisos -->
        <article v-reveal :class="[cardBase, 'border-ink/10 bg-white sm:col-span-2 lg:col-span-5']">
          <div class="flex items-center gap-3">
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-sky-soft text-pine">
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <circle cx="9" cy="8" r="3.2" stroke="currentColor" stroke-width="1.8" />
                <path d="M3.5 19.5c.7-3.2 2.8-5 5.5-5s4.8 1.8 5.5 5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
                <path d="M16 5.2a3 3 0 0 1 0 5.6M17.5 14.8c1.6.6 2.7 2 3 4.7" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
              </svg>
            </span>
            <p :class="[tagBase, 'text-ink-soft']">Usuarios y permisos</p>
          </div>
          <h3 class="mt-4 text-balance text-xl font-extrabold leading-[1.12] tracking-[-0.025em] sm:text-2xl">
            Cada quien ve solo lo que le toca.
          </h3>
          <p class="mt-3 text-[15px] leading-relaxed text-ink-soft">
            Crea cuentas para caja, almacén o administración y decide qué puede hacer cada una. Tú conservas el control.
          </p>

          <ul class="mt-auto grid gap-2 pt-6 sm:grid-cols-2">
            <li class="flex items-center gap-3 rounded-2xl bg-paper p-3">
              <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-pine font-mono text-[11px] font-bold text-paper">AD</span>
              <span class="min-w-0">
                <span class="block truncate text-[13px] font-bold text-ink">Administración</span>
                <span class="block font-mono text-[10px] uppercase tracking-[0.1em] text-ink-soft/75">Acceso total</span>
              </span>
            </li>
            <li class="flex items-center gap-3 rounded-2xl bg-paper p-3">
              <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-full bg-sky font-mono text-[11px] font-bold text-ink">CA</span>
              <span class="min-w-0">
                <span class="block truncate text-[13px] font-bold text-ink">Caja</span>
                <span class="block font-mono text-[10px] uppercase tracking-[0.1em] text-ink-soft/75">Ventas y caja</span>
              </span>
            </li>
          </ul>
        </article>

        <!-- G · Catálogo y proveedores -->
        <article v-reveal="80" :class="[cardBase, 'border-ink/10 bg-white sm:col-span-2 lg:col-span-7']">
          <div class="flex items-center gap-3">
            <span class="flex h-10 w-10 items-center justify-center rounded-xl bg-leaf-soft text-pine">
              <svg class="h-5 w-5" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M4 7.5 12 4l8 3.5v9L12 20l-8-3.5v-9Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" />
                <path d="M4 7.5 12 11l8-3.5M12 11v9" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" />
              </svg>
            </span>
            <p :class="[tagBase, 'text-ink-soft']">Catálogo y proveedores</p>
          </div>
          <h3 class="mt-4 text-balance text-xl font-extrabold leading-[1.12] tracking-[-0.025em] sm:text-2xl">
            Tu catálogo, ordenado como tú quieras.
          </h3>
          <p class="mt-3 max-w-lg text-[15px] leading-relaxed text-ink-soft">
            Agrupa productos por categoría, guarda a tus proveedores y encuentra cualquier cosa en segundos.
          </p>

          <div class="mt-auto flex flex-wrap gap-2 pt-6">
            <span class="rounded-full border border-ink/10 bg-paper px-3 py-2 text-xs font-bold text-ink">
              Abarrotes <span class="ml-1 font-mono text-[11px] font-semibold text-ink-soft/70">64</span>
            </span>
            <span class="rounded-full border border-ink/10 bg-paper px-3 py-2 text-xs font-bold text-ink">
              Bebidas <span class="ml-1 font-mono text-[11px] font-semibold text-ink-soft/70">27</span>
            </span>
            <span class="rounded-full border border-ink/10 bg-paper px-3 py-2 text-xs font-bold text-ink">
              Lácteos <span class="ml-1 font-mono text-[11px] font-semibold text-ink-soft/70">18</span>
            </span>
            <span class="rounded-full border border-ink/10 bg-paper px-3 py-2 text-xs font-bold text-ink">
              Limpieza <span class="ml-1 font-mono text-[11px] font-semibold text-ink-soft/70">12</span>
            </span>
          </div>

          <div class="mt-4 flex items-center justify-between gap-3 rounded-2xl border border-ink/10 bg-paper p-3.5">
            <div class="flex min-w-0 items-center gap-3">
              <span class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl bg-pine text-paper">
                <svg class="h-4 w-4" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                  <path d="M3 7h11v10H3V7Zm11 3h4l3 3v4h-7v-7Z" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" />
                  <circle cx="7" cy="17.5" r="1.8" fill="currentColor" />
                  <circle cx="17" cy="17.5" r="1.8" fill="currentColor" />
                </svg>
              </span>
              <div class="min-w-0">
                <p class="truncate text-[13px] font-bold text-ink">Distribuidora Andina</p>
                <p class="font-mono text-[10px] uppercase tracking-[0.1em] text-ink-soft/75">Proveedor · última compra hace 3 días</p>
              </div>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>
