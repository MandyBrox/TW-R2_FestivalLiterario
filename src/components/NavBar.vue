<script setup>
import { ref } from 'vue'
import logo from '../assets/logoF451.webp'

const menuAbierto = ref(false)
</script>

<template>
  <nav class="bg-black text-white px-6 py-3">

    <div class="max-w-7xl mx-auto flex items-center justify-between">

      <!-- Logo -->
      <a href="#inicio">
        <img
          :src="logo"
          alt="Logo del festival literario Fahrenheit 451"
          class="w-16"
        />
      </a>

      <!-- Botón hamburguesa -->
      <button
        @click="menuAbierto = !menuAbierto"
        class="md:hidden text-3xl"
        aria-label="Abrir o cerrar navegación"
      >
        {{ menuAbierto ? '✕' : '☰' }}
      </button>

      <!-- Menú escritorio -->
      <ul class="hidden md:flex items-center gap-8">
        <li><a href="#inicio" class="hover:text-orange-400 transition">Inicio</a></li>
        <li><a href="#cartel" class="hover:text-orange-400 transition">Cartel</a></li>
        <li><a href="#programacion" class="hover:text-orange-400 transition">Programación</a></li>
        <li><a href="#entradas" class="hover:text-orange-400 transition">Entradas</a></li>
        <li><a href="#contacto" class="hover:text-orange-400 transition">Contacto</a></li>
      </ul>

    </div>

    <!-- Menú móvil -->
    <ul
      v-if="menuAbierto"
      class="md:hidden flex flex-col gap-4 py-5 text-center"
    >
      <li><a @click="menuAbierto = false" href="#inicio">Inicio</a></li>
      <li><a @click="menuAbierto = false" href="#cartel">Cartel</a></li>
      <li><a @click="menuAbierto = false" href="#programacion">Programación</a></li>
      <li><a @click="menuAbierto = false" href="#entradas">Entradas</a></li>
      <li><a @click="menuAbierto = false" href="#contacto">Contacto</a></li>
    </ul>

  </nav>
</template>