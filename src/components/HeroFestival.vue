<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const cuentaAtras = ref({
  dias: 0,
  horas: 0,
  minutos: 0,
  segundos: 0
})

const fechaFestival = new Date('2027-04-16T17:00:00')

let intervalo

function actualizarCuentaAtras() {
  const ahora = new Date()
  const diferencia = fechaFestival - ahora

  if (diferencia <= 0) {
    cuentaAtras.value = {
      dias: 0,
      horas: 0,
      minutos: 0,
      segundos: 0
    }
    clearInterval(intervalo)
    return
  }

  cuentaAtras.value = {
    dias: Math.floor(diferencia / (1000 * 60 * 60 * 24)),
    horas: Math.floor((diferencia / (1000 * 60 * 60)) % 24),
    minutos: Math.floor((diferencia / (1000 * 60)) % 60),
    segundos: Math.floor((diferencia / 1000) % 60)
  }
}

onMounted(() => {
  actualizarCuentaAtras()
  intervalo = setInterval(actualizarCuentaAtras, 1000)
})

onUnmounted(() => {
  clearInterval(intervalo)
})
</script>

<template>
  <header class="min-h-screen bg-gradient-to-br from-stone-950 via-red-950 to-orange-700 text-amber-50 flex flex-col justify-center items-center text-center px-6 py-12">

    <p class="uppercase tracking-[0.4em] text-sm mb-6">
      Festival de literatura
    </p>

    <h1 class="text-6xl md:text-8xl lg:text-9xl font-black tracking-tight">
      FAHRENHEIT
      <span class="block text-orange-400">451</span>
    </h1>

    <p class="mt-6 text-lg font-semibold tracking-widest">
      16 - 18 ABRIL 2027 · CÓRDOBA
    </p>

    <div class="mt-10">
      <p class="uppercase tracking-[0.3em] text-sm mb-5 text-orange-200">
        El festival comienza en
      </p>

      <div class="grid grid-cols-4 gap-3 md:gap-6 max-w-xl mx-auto">

        <div class="bg-black/40 border border-orange-400/40 rounded-xl p-3 md:p-5">
          <span class="block text-3xl md:text-5xl font-bold">
            {{ String(cuentaAtras.dias).padStart(2, '0') }}
          </span>
          <span class="text-xs md:text-sm uppercase tracking-wider text-orange-200">
            Días
          </span>
        </div>

        <div class="bg-black/40 border border-orange-400/40 rounded-xl p-3 md:p-5">
          <span class="block text-3xl md:text-5xl font-bold">
            {{ String(cuentaAtras.horas).padStart(2, '0') }}
          </span>
          <span class="text-xs md:text-sm uppercase tracking-wider text-orange-200">
            Horas
          </span>
        </div>

        <div class="bg-black/40 border border-orange-400/40 rounded-xl p-3 md:p-5">
          <span class="block text-3xl md:text-5xl font-bold">
            {{ String(cuentaAtras.minutos).padStart(2, '0') }}
          </span>
          <span class="text-xs md:text-sm uppercase tracking-wider text-orange-200">
            Minutos
          </span>
        </div>

        <div class="bg-black/40 border border-orange-400/40 rounded-xl p-3 md:p-5">
          <span class="block text-3xl md:text-5xl font-bold">
            {{ String(cuentaAtras.segundos).padStart(2, '0') }}
          </span>
          <span class="text-xs md:text-sm uppercase tracking-wider text-orange-200">
            Segundos
          </span>
        </div>

      </div>
    </div>

  </header>
</template>