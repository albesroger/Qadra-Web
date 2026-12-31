<script setup>
import BrandLogo from "./BrandLogo.vue";

const telefonoVisible = "+53 55506056";
const whatsappUrl = `https://wa.me/5355506056?text=${encodeURIComponent(
  "Hola, quiero información sobre QADRA.",
)}`;

const anio = new Date().getFullYear();

const links = [
  { label: "Inicio", href: "#inicio" },
  { label: "Características", href: "#caracteristicas" },
  { label: "Cómo funciona", href: "#como-funciona" },
  { label: "Precios", href: "#precios" },
];
</script>

<template>
  <footer id="contacto" class="scroll-mt-18">
    <!-- Pie de página -->
    <div class="relative overflow-hidden bg-pine-deep text-paper">
      <div
        class="bg-grid-dark pointer-events-none absolute inset-0 opacity-50"
        aria-hidden="true"
      ></div>

      <div class="relative mx-auto max-w-6xl px-5 py-12 sm:px-6 lg:px-8">
        <div class="grid gap-10 md:grid-cols-[1.4fr_1fr_1fr]">
          <div>
            <a
              href="#inicio"
              aria-label="Qadra — inicio"
              class="inline-block text-[21px] transition hover:opacity-85"
            >
              <BrandLogo tone="light" />
            </a>
            <p class="mt-4 max-w-sm text-sm leading-relaxed text-paper/65">
              El sistema de inventario de escritorio que registra entradas,
              salidas, ventas y caja en un solo lugar. Funciona sin internet.
            </p>
          </div>

          <nav aria-label="Pie de página">
            <p class="tag-label text-paper/50">Navegación</p>
            <ul class="mt-4 space-y-3">
              <li v-for="link in links" :key="link.href">
                <a
                  :href="link.href"
                  class="text-sm font-semibold text-paper/80 transition hover:text-paper"
                >
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </nav>

          <div>
            <p class="tag-label text-paper/50">Contacto</p>
            <a
              :href="whatsappUrl"
              target="_blank"
              rel="noopener"
              :aria-label="`Escribir por WhatsApp al ${telefonoVisible}`"
              class="group mt-4 flex items-center gap-3"
            >
              <span
                class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-leaf text-ink transition group-hover:bg-leaf/85"
                aria-hidden="true"
              >
                <svg class="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
                  <path
                    d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413Z"
                  />
                </svg>
              </span>
              <span>
                <span class="block text-sm font-bold text-paper">WhatsApp</span>
                <span
                  class="mt-0.5 block font-mono text-sm font-semibold tabular-nums text-paper/70 transition group-hover:text-paper"
                >
                  {{ telefonoVisible }}
                </span>
              </span>
            </a>
          </div>
        </div>

        <div
          class="mt-10 flex flex-col gap-2 border-t border-white/10 pt-6 text-[13px] text-paper/55 sm:flex-row sm:items-center sm:justify-between"
        >
          <p>© {{ anio }} QADRA. Todos los derechos reservados.</p>
          <p
            class="font-mono text-[11px] uppercase tracking-[0.14em] text-paper/45"
          >
            Windows y macOS · Funciona sin internet
          </p>
        </div>
      </div>
    </div>
  </footer>
</template>
