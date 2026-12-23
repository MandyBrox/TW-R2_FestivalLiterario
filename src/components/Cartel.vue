<script setup>
const participantes = [
  'Leigh Bardugo',
  'Brandon Sanderson',
  'Susanna Clarke',
  'Javier Negrete',
  'Rebecca Yarros',
  'Pierce Brown',
  'N. K. Jemisin',
  'Paula Gallego',
  'Patrick Rothfuss',
  'Victoria Álvarez',
  'Ursula K. Le Guin',
  'Elísabet Benavent',
  'Arantxa Comes',
  'Marie Baviera',
  'Shannon Chakraborty',
  'Alix E. Harrow',
  'Joe Abercrombie',
  'Clara Duarte'
]
</script>

<template>
  <section id="cartel" class="bg-stone-950 text-amber-50 py-20 px-6">
    <div class="max-w-7xl mx-auto">

      <h2 class="text-4xl md:text-6xl font-black text-center mb-12">
        AUTORES CONFIRMADOS
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-x-6 gap-y-5 items-center">

        <span
          v-for="(participante, indice) in participantes"
          :key="participante"
          :class="[
            'font-black uppercase leading-tight text-center',
            indice % 4 === 0 ? 'text-2xl md:text-4xl text-amber-50' :
            indice % 4 === 1 ? 'text-2xl md:text-4xl text-orange-400' :
            indice % 4 === 2 ? 'text-2xl md:text-4xl text-red-500' :
            'text-xl md:text-4xl text-amber-200'
          ]"
        >
          {{ participante }}
        </span>

      </div>

    </div>
  </section>
</template>