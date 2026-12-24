# FAHRENHEIT 451 – Festival Literario

## 1. Descripción del proyecto

FAHRENHEIT 451 es una página web diseñada como trabajo de clase para presentar un festival literario ficticio.

La temática del festival gira en torno a la literatura fantástica, romántica y de ciencia ficción. Su diseño está inspirado en los carteles de festivales musicales, dando protagonismo a los nombres de autores y a una estética visual basada en tonos oscuros, naranjas y rojos que hacen referencia también al fuego.

## 2. Tecnologías utilizadas

- **Vue 3:** desarrollo de la interfaz mediante componentes.
- **Vite:** entorno de desarrollo y compilación.
- **Tailwind CSS:** diseño y adaptación responsive mediante clases de utilidad.
- **Font Awesome:** incorporación de iconos de redes sociales.
- **JavaScript:** gestión de datos, interactividad y cuenta atrás.

## 3. Instalación y ejecución

Para ejecutar el proyecto localmente:

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/MandyBrox/TW-R2_FestivalLiterario
   ```
2. Entrar en la carpeta del proyecto:

   ```bash
   cd TW-R2_FestivalLiterario
   ```
3. Instalar las dependencias:

   ```bash
   npm install
   ```

4. Iniciar el servidor de desarrollo:

   ```bash
   npm run dev
   ```

5. Abrir en el navegador la dirección indicada por Vite, normalmente `http://localhost:5173/`.

## 4. Estructura del proyecto

```text
TW-R2_FestivalLiterario/
│
├── public/
├── src/
│   ├── assets/
│   │   └── logoF451.webp
│   │
│   ├── components/
│   │   ├── NavBar.vue
│   │   ├── HeroFestival.vue
│   │   ├── Cartel.vue
│   │   ├── Programacion.vue
│   │   ├── Entradas.vue
│   │   └── FooterFestival.vue
│   │
│   ├── App.vue
│   ├── main.js
│   └── style.css
│
├── index.html
├── package.json
└── vite.config.js
```

## 5. Componentes y funcionalidades

- **NavBar:** menú de navegación con enlaces a las diferentes secciones y menú hamburguesa para dispositivos móviles.
- **HeroFestival:** presentación principal del festival, con su nombre, fechas y cuenta atrás en tiempo real.
- **Cartel:** muestra los nombres de autores y autoras mediante un array de datos y `v-for`, con diferentes colores de texto.
- **Programacion:** presenta las actividades de los tres días del festival. Permite cambiar de jornada mediante botones y muestra las actividades correspondientes utilizando `ref` y `v-for`.
- **Entradas:** muestra tres modalidades de entrada con sus precios y ventajas. Utiliza `v-for` para generar las tarjetas y `v-if` para destacar la opción recomendada.
- **FooterFestival:** incluye información del festival, contacto, enlaces de navegación e iconos de redes sociales mediante Font Awesome.

## 6. Diseño responsive

La página está diseñada para adaptarse a diferentes tamaños de pantalla mediante las utilidades responsive de Tailwind CSS.

Se utilizan clases como `sm:`, `md:` y `lg:` para modificar la distribución, los tamaños y los espacios de los elementos según el dispositivo.

También se emplean Grid, Flexbox, utilidades `gap-*` y fondos degradados para organizar y dar estilo a las diferentes secciones.

## 7. Recursos y documentación

Durante el desarrollo se han consultado las siguientes documentaciones oficiales:

- [Vue.js](https://vuejs.org/guide/introduction.html)
- [Vite](https://vite.dev/guide/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Font Awesome](https://docs.fontawesome.com/)

Se ha utilizado ChatGPT como herramienta de apoyo para resolver dudas, comprender funcionalidades y generar algunos fragmentos de código, que posteriormente se han revisado, adaptado e integrado en el proyecto.