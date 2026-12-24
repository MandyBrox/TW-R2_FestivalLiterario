<template>
  <footer id="contacto" class="bg-stone-900 text-amber-50 px-6 py-12">

    <div class="max-w-7xl mx-auto">

      <div class="grid grid-cols-1 md:grid-cols-3 gap-10">

        <!-- Redes sociales -->
        <div>
          <h3 class="font-bold text-lg mb-4">SÍGUENOS</h3>

          <div class="flex items-center gap-6 text-2xl text-orange-400">

            <a
                href="#"
                aria-label="Instagram"
                class="hover:text-amber-50 transition"
            >
                <font-awesome-icon :icon="['fab', 'instagram']" />
            </a>

            <a
                href="#"
                aria-label="Facebook"
                class="hover:text-amber-50 transition"
            >
                <font-awesome-icon :icon="['fab', 'facebook']" />
            </a>

            <a
                href="#"
                aria-label="X"
                class="hover:text-amber-50 transition"
            >
                <font-awesome-icon :icon="['fab', 'x-twitter']" />
            </a>

            </div>

            <h3 class="font-bold text-lg mb-4 pt-8">CONTACTO</h3>

            <p class="text-stone-400 mb-2">hola@festivalfarenheit451.com</p>
        </div>

        <!-- Información -->
        <div>
          <h3 class="font-bold text-lg mb-4">EL FESTIVAL</h3>

          <p class="text-stone-400 mb-2">Recinto ferial El Cultural</p>
          <p class="text-stone-400 mb-2">Avenida de las ferias, 123</p>
          <p class="text-stone-400 mb-2">Córdoba, Andalucía</p>
          <p class="text-stone-400">16 - 18 abril 2027</p>
        </div>

        <!-- Contacto -->
        <div>
          <h3 class="font-bold text-lg mb-4">NO TE LO PIERDAS</h3>
          <div class="flex flex-col gap-3 text-stone-400">
            <a href="#cartel" class="hover:text-orange-400 transition">Cartel</a>
            <a href="#programacion" class="hover:text-orange-400 transition">Programación</a>
            <a href="#entradas" class="hover:text-orange-400 transition">Entradas</a>
          </div>
        </div>

      </div>

      <div class="border-t border-stone-800 mt-10 pt-6 text-center">
        <p class="text-stone-500 text-sm">
          © 2027 Fahrenheit 451 · Festival Literario
        </p>
      </div>

    </div>

  </footer>
</template>