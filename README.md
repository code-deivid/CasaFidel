<p align="center">
  <a href="https://casa-fidel-san-vitero.vercel.app/">
    <img src="./public/logos/casa-fidel-monograma-refinado.svg" alt="Monograma CF de Casa Fidel" width="100" />
  </a>
</p>

<h1 align="center">Casa Fidel</h1>

<p align="center"><strong>El sabor de Aliste, a fuego lento.</strong></p>

<p align="center">Una experiencia digital para <strong>Restaurante Casa Fidel</strong>, en San Vitero (Zamora): tradición gastronómica, una historia que comienza en <strong>1955</strong> y una carta pensada para consultarse cómodamente desde cualquier dispositivo.</p>

<p align="center">
  <a href="https://casa-fidel-san-vitero.vercel.app/"><img alt="Ver la web" src="https://img.shields.io/badge/VER_LA_WEB-640E0F?style=for-the-badge&logo=vercel&logoColor=white" /></a>
</p>

<p align="center">
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue_3-42B883?style=flat-square&logo=vuedotjs&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" />
  <img alt="SCSS" src="https://img.shields.io/badge/SCSS-CC6699?style=flat-square&logo=sass&logoColor=white" />
  <img alt="Vue I18n" src="https://img.shields.io/badge/Vue_I18n-4_idiomas-640E0F?style=flat-square" />
</p>

---

<p align="center">
  <a href="https://casa-fidel-san-vitero.vercel.app/">
    <img src="./public/images/fotos/fachada-1200.webp" alt="Fachada del Restaurante Casa Fidel en San Vitero" width="860" />
  </a>
</p>
<p align="center"><sub>Casa Fidel · Calle Llamas, 40 · San Vitero, Zamora</sub></p>

## Sobre el proyecto

Casa Fidel es un restaurante de cocina tradicional alistana cuya historia se remonta a **1955**. Esta landing page traslada su identidad a una experiencia web **editorial, luminosa y accesible**, respetando el monograma «CF», el color granate de la marca y la importancia de la ternera alistana.

El objetivo es sencillo: que cualquier visitante pueda **conocer la casa, consultar la carta y llamar para reservar**, sin complicaciones.

### Lo que ofrece la web

| Experiencia | Detalle |
| :-- | :-- |
| **Cuatro idiomas** | Español, inglés, portugués y francés con Vue I18n y preferencia persistente. |
| **Carta digital** | Categorías y precios organizados, con navegación activa en móvil y contenido traducido. |
| **Historia y fotografías** | Un recorrido desde 1955 y una galería accesible de los espacios del restaurante. |
| **Reservas directas** | Llamada telefónica desde los principales puntos de la web. |
| **Visítanos** | Dirección, enlace a Google Maps y horarios semanales. |
| **Tío Pedro** | Presentación de la carnicería y embutidos vinculados al restaurante. |
| **Responsive y accesibilidad** | Diseño mobile-first, navegación por teclado y compatibilidad con movimiento reducido. |
| **Rendimiento** | Fotografías WebP con `srcset` y carga diferida cuando corresponde. |

## Dirección visual

Una propuesta inspirada en la carta original del restaurante: **fondos de blanco cálido y marfil, tipografía editorial y acentos granate**.

| Elemento | Elección |
| :-- | :-- |
| **Color de marca** | `#640E0F` |
| **Fondos** | `#FAF9F6` · `#F5F0E8` |
| **Texto** | `#26211F` |
| **Titulares** | Gloock |
| **Carta y precios** | Antonio Variable |
| **Texto de lectura** | DM Sans Variable |

El sistema visual y sus decisiones están documentados en [`DESIGN.md`](./DESIGN.md).

## Tecnologías

- **Vue 3** con Composition API y `<script setup lang="ts">`.
- **TypeScript** para tipar los datos y la lógica.
- **Vite** para desarrollo y compilación.
- **SCSS** para los estilos y tokens de diseño.
- **Vue I18n** para la internacionalización.
- **Fontsource** para servir las tipografías desde el proyecto.

Es una landing estática: **sin backend, sin base de datos y sin frameworks CSS**.

## Puesta en marcha

**Requisitos:** Node.js y npm compatibles con las versiones declaradas en [`package.json`](./package.json). Para regenerar fotografías, también se necesita **FFmpeg** instalado.

```bash
# Instalar dependencias
npm ci

# Arrancar el entorno de desarrollo
npm run dev
```

Abre **http://localhost:5173** en el navegador.

### Comandos disponibles

| Comando | Función |
| :-- | :-- |
| `npm run dev` | Inicia Vite en desarrollo. |
| `npm run typecheck` | Comprueba los tipos de Vue y TypeScript. |
| `npm run lint` | Analiza el código con ESLint. |
| `npm run build` | Comprueba tipos y genera `dist/`. |
| `npm run preview` | Sirve localmente la compilación de producción. |
| `npm run images` | Regenera tamaños WebP a partir de las fotografías originales mediante FFmpeg. |

## Estructura del proyecto

<details>
<summary><strong>Ver árbol de carpetas</strong></summary>

```text
CasaFidel/
├── public/
│   ├── images/
│   │   ├── fotos/                 # Versiones WebP optimizadas
│   │   └── restaurante/           # Fotografías originales de trabajo
│   └── logos/                    # Logotipos SVG de Casa Fidel
├── scripts/
│   └── optimizar-imagenes.mjs    # Generación de tamaños WebP
├── src/
│   ├── components/
│   │   ├── ui/                    # Enlaces, banderas, precios e imágenes
│   │   ├── SiteHeader.vue
│   │   ├── HeroSection.vue
│   │   ├── HistorySection.vue
│   │   ├── HistoryCarousel.vue
│   │   ├── MenuSection.vue
│   │   ├── TioPedroSection.vue
│   │   ├── VisitSection.vue
│   │   └── SiteFooter.vue
│   ├── data/                       # Carta, horarios, imágenes y contacto
│   ├── i18n/
│   │   └── locales/               # es.ts, en.ts, pt.ts y fr.ts
│   ├── styles/                     # SCSS global, tokens y mixins
│   ├── App.vue                     # Composición de la página
│   └── main.ts                     # Punto de entrada Vue
├── DESIGN.md                       # Sistema visual
├── PRODUCT.md                      # Contexto y requisitos del producto
├── index.html
├── package.json
└── vite.config.ts
```

</details>

### ¿Dónde se cambia cada cosa?

| Si quieres cambiar… | Edita… |
| :-- | :-- |
| Teléfono, dirección, redes o enlaces | `src/data/site.ts` |
| Precios, orden o categorías de platos | `src/data/menu.ts` |
| Horarios | `src/data/hours.ts` |
| Fotografías y orden del carrusel | `src/data/images.ts` |
| Textos en cada idioma | `src/i18n/locales/` |
| Colores, tipografías y espaciados | `src/styles/_tokens.scss` |
| Navegación o menú móvil | `src/components/SiteHeader.vue` |
| Apariencia y lógica del carrusel | `src/components/HistoryCarousel.vue` |

<details>
<summary><strong>Cómo añadir una fotografía nueva</strong></summary>

1. Coloca el archivo original en `public/images/restaurante/`.
2. Regístralo en `scripts/optimizar-imagenes.mjs`.
3. Ejecuta `npm run images` para generar las variantes WebP en `public/images/fotos/`.
4. Añade la imagen y sus tamaños a `src/data/images.ts`.
5. Añade su texto alternativo en los cuatro archivos de `src/i18n/locales/`.

`ResponsiveImage.vue` utiliza `srcset` y `sizes` para que el navegador elija el tamaño apropiado. Los originales de trabajo se excluyen del **build de producción** desde `vite.config.ts`.

</details>

<details>
<summary><strong>Cómo añadir o traducir un plato</strong></summary>

1. Añade el identificador, el precio y sus propiedades en `src/data/menu.ts`.
2. Incorpora el nombre y, si existe, la descripción en `src/i18n/locales/es.ts`.
3. Añade las mismas claves en `en.ts`, `pt.ts` y `fr.ts`.
4. Ejecuta `npm run typecheck` y revisa visualmente la carta.

Los precios no se duplican en cada idioma: se formatean según la configuración regional mediante `Intl.NumberFormat`.

</details>

## Internacionalización y accesibilidad

La web utiliza **Vue I18n** con cuatro idiomas y cambia los contenidos sin recargar la página. La preferencia se guarda en el navegador; también se actualizan `html[lang]`, el título y los metadatos de descripción.

La experiencia incluye enlaces accesibles, navegación mediante teclado, una carta con categorías visibles durante el desplazamiento móvil y un carrusel **sin reproducción automática** para evitar movimiento no solicitado.

El proyecto se ha desarrollado con **WCAG 2.2 AA como objetivo de accesibilidad**; esto no constituye una certificación formal.

## Despliegue

La aplicación está desplegada en **Vercel**:

**[casa-fidel-san-vitero.vercel.app](https://casa-fidel-san-vitero.vercel.app/)**

Para un despliegue estático, la configuración esencial es:

```text
Build command:  npm run build
Output folder:  dist
```

Las fotografías que utiliza la web se sirven desde `public/images/fotos/`, y Vite las copia a la versión de producción.

## Pendiente antes de considerar definitiva la web

- [ ] Confirmar que los precios de la carta siguen vigentes.
- [ ] Aclarar la denominación de «solomillo francés» para revisar su traducción.
- [ ] Revisar lingüísticamente los textos en inglés, portugués y francés.
- [ ] Configurar el dominio definitivo en `src/data/site.ts` cuando corresponda.
- [ ] Preparar una imagen Open Graph si se quiere una vista previa personalizada al compartir la URL.

## Contacto y enlaces

**Restaurante Casa Fidel** · Calle Llamas, 40, 49523 San Vitero, Zamora

**Teléfono:** [980 681 471](tel:+34980681471)  
**Instagram:** [@restaurantecasafidel](https://www.instagram.com/restaurantecasafidel/)  
**Facebook:** [Restaurante Casa Fidel](https://www.facebook.com/restaurantecasafidel)  
**Tío Pedro:** [embutidostiopedro.es](https://embutidostiopedro.es/)

---

<div align="center">
  <img src="./public/logos/casa-fidel-monograma-refinado.svg" alt="Casa Fidel" width="48" />
  <p><strong>Casa Fidel · Desde 1955</strong><br />San Vitero · Aliste · Zamora</p>
</div>
