<script setup>
const telefonoVisible = "+53 55506056";
const whatsappUrl = `https://wa.me/5355506056?text=${encodeURIComponent(
  "Hola, quiero información sobre Qadra.",
)}`;
const telefonoUrl = "tel:+5355506056";
</script>

<template>
  <!-- Contacto por WhatsApp -->
  <section id="contacto">
    <div class="bg-paper pb-10 pt-2 sm:pb-12 lg:pb-12">
      <div class="mx-auto max-w-6xl px-5 sm:px-6 lg:px-8">
        <div
          class="grid items-center gap-8 lg:grid-cols-[1fr_0.95fr] lg:gap-12"
        >
          <div class="max-w-xl" v-reveal>
            <p
              class="inline-flex items-center gap-2.5 rounded-full border border-ink/10 bg-white/80 py-1.5 pl-3 pr-4"
            >
              <span
                class="h-2 w-2 rounded-full bg-leaf"
                aria-hidden="true"
              ></span>
              <span class="tag-label text-ink-soft">Contacto</span>
            </p>
            <h2
              class="mt-3 text-balance text-[2rem] font-extrabold leading-[1.02] tracking-[-0.04em] text-ink sm:text-5xl"
            >
              ¿Dudas? Hablemos por <span class="marker-sky">WhatsApp</span>.
            </h2>
            <p
              class="mt-4 max-w-lg text-base leading-relaxed text-ink-soft sm:mt-5 sm:text-lg"
            >
              Escríbenos al WhatsApp y te ayudamos con la descarga, los planes o
              cualquier pregunta sobre Qadra.
            </p>
          </div>

          <div
            v-reveal="120"
            class="relative overflow-hidden rounded-[28px] bg-pine-deep p-6 text-paper sm:p-8"
          >
            <div
              class="bg-grid-dark pointer-events-none absolute inset-0 opacity-60"
              aria-hidden="true"
            ></div>
            <div
              class="pointer-events-none absolute -right-16 -top-16 h-48 w-48 rounded-full bg-leaf/20 blur-3xl"
              aria-hidden="true"
            ></div>

            <div class="relative">
              <div class="flex items-center gap-4">
                <span
                  class="flex h-12 w-12 shrink-0 items-center justify-center rounded-2xl bg-leaf text-ink"
                  aria-hidden="true"
                >
                  <svg class="h-6 w-6" viewBox="0 0 24 24" fill="currentColor">
                    <path
                      d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413Z"
                    />
                  </svg>
                </span>
                <div>
                  <p class="tag-label text-leaf">WhatsApp</p>
                  <a
                    :href="whatsappUrl"
                    target="_blank"
                    rel="noopener"
                    :aria-label="`Escribir por WhatsApp al ${telefonoVisible}`"
                    class="mt-1 block text-[1.65rem] font-extrabold leading-none tracking-[-0.02em] tabular-nums transition hover:text-leaf sm:text-2xl"
                  >
                    {{ telefonoVisible }}
                  </a>
                </div>
              </div>

              <p
                class="mt-5 max-w-md text-[15px] leading-relaxed text-paper/70 sm:text-base"
              >
                Toca el botón y se abre WhatsApp con tu mensaje listo. También
                puedes llamarnos a este mismo número.
              </p>

              <div class="mt-6 flex flex-col gap-3 sm:flex-row">
                <a
                  :href="whatsappUrl"
                  target="_blank"
                  rel="noopener"
                  :aria-label="`Escribir por WhatsApp al ${telefonoVisible}`"
                  class="inline-flex flex-1 items-center justify-center gap-2.5 rounded-2xl bg-leaf px-5 py-3.5 text-base font-extrabold text-ink shadow-[0_14px_30px_-12px_rgba(77,190,118,0.9)] transition hover:-translate-y-0.5 hover:bg-leaf/90 active:translate-y-0"
                >
                  <svg
                    class="h-5 w-5 shrink-0"
                    viewBox="0 0 24 24"
                    fill="currentColor"
                    aria-hidden="true"
                  >
                    <path
                      d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413Z"
                    />
                  </svg>
                  WhatsApp
                </a>
                <a
                  :href="telefonoUrl"
                  :aria-label="`Llamar al ${telefonoVisible}`"
                  class="inline-flex flex-1 items-center justify-center gap-2.5 rounded-2xl border-2 border-white/20 bg-white/5 px-5 py-3.5 text-base font-bold text-paper transition hover:border-white/40 hover:bg-white/10"
                >
                  <svg
                    class="h-5 w-5 shrink-0"
                    viewBox="0 0 24 24"
                    fill="none"
                    aria-hidden="true"
                  >
                    <path
                      d="M2.25 6.75c0 8.284 6.716 15 15 15h2.25a2.25 2.25 0 0 0 2.25-2.25v-1.372c0-.516-.351-.966-.852-1.091l-4.423-1.106c-.44-.11-.902.055-1.173.417l-.97 1.293c-.282.376-.769.542-1.21.38a12.035 12.035 0 0 1-7.143-7.143c-.162-.441.004-.928.38-1.21l1.293-.97c.363-.271.527-.734.417-1.173L6.963 3.102a1.125 1.125 0 0 0-1.091-.852H4.5A2.25 2.25 0 0 0 2.25 4.5v2.25Z"
                      stroke="currentColor"
                      stroke-width="1.8"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    />
                  </svg>
                  Llamar ahora
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
