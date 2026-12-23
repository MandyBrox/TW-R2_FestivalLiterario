<script setup>
import { ref } from 'vue'

const diaSeleccionado = ref(0)

const dias = [
  {
    fecha: '16 ABRIL',
    nombre: 'VIERNES',
    actividades: [
      {
        hora: '17:00',
        titulo: 'Inauguración del festival',
        descripcion: 'Bienvenida y presentación de Fahrenheit 451.'
      },
      {
        hora: '18:00',
        titulo: 'Mundos de fantasía',
        descripcion: 'Encuentro sobre la creación de universos fantásticos.'
      },
      {
        hora: '19:30',
        titulo: 'La imaginación sin límites',
        descripcion: 'Mesa redonda de literatura fantástica y ciencia ficción.'
      }
    ]
  },
  {
    fecha: '17 ABRIL',
    nombre: 'SÁBADO',
    actividades: [
      {
        hora: '10:30',
        titulo: 'Escribir otros mundos',
        descripcion: 'Taller de escritura creativa.'
      },
      {
        hora: '12:00',
        titulo: 'El futuro ya está aquí',
        descripcion: 'Conversación sobre ciencia ficción y tecnología.'
      },
      {
        hora: '17:00',
        titulo: 'Amor entre páginas',
        descripcion: 'Encuentro sobre literatura romántica.'
      },
      {
        hora: '19:00',
        titulo: 'Voces de la fantasía',
        descripcion: 'Lectura y conversación literaria.'
      }
    ]
  },
  {
    fecha: '18 ABRIL',
    nombre: 'DOMINGO',
    actividades: [
      {
        hora: '10:30',
        titulo: 'Construir personajes',
        descripcion: 'Taller de creación de personajes literarios.'
      },
      {
        hora: '12:00',
        titulo: 'Historias que permanecen',
        descripcion: 'Encuentro sobre literatura y lectores.'
      },
      {
        hora: '13:30',
        titulo: 'Clausura del festival',
        descripcion: 'Despedida y cierre de Fahrenheit 451.'
      }
    ]
  }
]
</script>

<template>
  <section id="programacion" class="bg-stone-900 text-amber-50 py-20 px-6">

    <div class="max-w-6xl mx-auto">

      <h2 class="text-5xl md:text-6xl font-black text-center mb-12">
        PROGRAMACIÓN
      </h2>

      <!-- Botones para seleccionar el día -->
      <div class="flex flex-wrap justify-center gap-4 mb-12">

        <button
          v-for="(dia, indice) in dias"
          :key="dia.nombre"
          @click="diaSeleccionado = indice"
          :class="[
            'px-6 py-3 font-bold tracking-wider transition',
            diaSeleccionado === indice
              ? 'bg-orange-500 text-stone-950'
              : 'bg-stone-800 text-amber-50 hover:bg-stone-700'
          ]"
        >
          {{ dia.nombre }} · {{ dia.fecha }}
        </button>

      </div>

      <!-- Actividades del día seleccionado -->
      <div class="max-w-4xl mx-auto">

        <div
          v-for="actividad in dias[diaSeleccionado].actividades"
          :key="actividad.hora"
          class="grid grid-cols-1 md:grid-cols-[120px_1fr] gap-4 border-b border-stone-700 py-6"
        >

          <p class="text-orange-400 text-xl font-black">
            {{ actividad.hora }}
          </p>

          <div>
            <h3 class="text-xl md:text-2xl font-bold mb-2">
              {{ actividad.titulo }}
            </h3>

            <p class="text-stone-400">
              {{ actividad.descripcion }}
            </p>
          </div>

        </div>

      </div>

    </div>

  </section>
</template>