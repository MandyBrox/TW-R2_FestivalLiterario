<script setup>
const entradas = [
  {
    nombre: 'ENTRADA DE DÍA',
    precio: 18,
    descripcion: 'Acceso a todas las actividades de una jornada.',
    ventajas: [
      'Acceso durante un día',
      'Charlas y encuentros',
      'Actividades del festival'
    ]
  },
  {
    nombre: 'ABONO COMPLETO',
    precio: 40,
    descripcion: 'Disfruta de los tres días de Fahrenheit 451.',
    ventajas: [
      'Acceso los tres días',
      'Todas las charlas y encuentros',
      'Talleres y actividades'
    ],
    destacado: true
  },
  {
    nombre: 'EXPERIENCIA VIP',
    precio: 65,
    descripcion: 'Vive el festival con ventajas exclusivas.',
    ventajas: [
      'Acceso los tres días',
      'Asientos reservados',
      'Pack de bienvenida',
      'Encuentro exclusivo'
    ]
  }
]
</script>

<template>
  <section id="entradas" class="bg-stone-950 text-amber-50 py-20 px-6">

    <div class="max-w-7xl mx-auto">

      <p class="text-orange-400 uppercase tracking-[0.3em] text-sm text-center mb-4">
        Forma parte de la historia
      </p>

      <h2 class="text-5xl md:text-6xl font-black text-center mb-16">
        ENTRADAS
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">

        <article
          v-for="entrada in entradas"
          :key="entrada.nombre"
          :class="[
            'border p-8 flex flex-col',
            entrada.destacado
              ? 'border-orange-500 bg-orange-950/40 scale-105'
              : 'border-stone-700 bg-stone-900'
          ]"
        >

          <p
            v-if="entrada.destacado"
            class="text-orange-400 text-sm font-bold tracking-widest mb-4"
          >
            RECOMENDADO
          </p>

          <h3 class="text-2xl font-black mb-4">
            {{ entrada.nombre }}
          </h3>

          <p class="text-5xl font-black text-orange-400 mb-6">
            {{ entrada.precio }} €
          </p>

          <p class="text-stone-300 mb-8">
            {{ entrada.descripcion }}
          </p>

          <ul class="flex flex-col gap-4 mb-8">
            <li
              v-for="ventaja in entrada.ventajas"
              :key="ventaja"
              class="flex items-start gap-3"
            >
              <span class="text-orange-400">✦</span>
              {{ ventaja }}
            </li>
          </ul>

          <button
            class="mt-auto w-full bg-orange-500 hover:bg-orange-400 text-stone-950 font-bold py-3 transition"
          >
            Seleccionar entrada
          </button>

        </article>

      </div>

    </div>

  </section>
</template>