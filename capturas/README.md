# ViceWave Studio

## Información del desarrollador

- **Nombre:** Brayan Garcia Ruiz
- **Clan:** Nakamoto
- **Cohorte:** 8
- **Repositorio:** https://github.com/IIBineyII/ViceWave_Studio
- **Sitio publicado:** https://iibineyii.github.io/ViceWave_Studio/

## Descripción del proyecto

ViceWave Studio es un estudio creativo ficticio dedicado al desarrollo de experiencias digitales para restaurantes, hoteles, clubes de playa y festivales.

El objetivo del proyecto es construir un sitio web responsive que permita conocer los servicios del estudio, visualizar proyectos de ejemplo y acceder a un formulario de contacto.

## Tecnologías utilizadas

- HTML5.
- CSS personalizado.
- Tailwind CSS 4.1.18 mediante Play CDN.
- Google Fonts.
- Git y GitHub.

El proyecto no utiliza JavaScript propio, frameworks adicionales ni requiere instalar dependencias.

## Páginas del sitio

### Inicio — index.html

Presenta la identidad de ViceWave Studio, sus principales servicios, métricas de demostración, proyectos ficticios y testimonios de ejemplo.

### Servicios — servicios.html

Presenta los cuatro servicios del estudio, sus alcances, beneficios y casos de ejemplo. También incluye las diferentes etapas del proceso de trabajo.

### Contacto — contacto.html

Contiene los datos ficticios del estudio, un formulario con cinco campos obligatorios y una sección de preguntas frecuentes.

El formulario utiliza las validaciones nativas de HTML y no realiza envíos reales de información.

## Cómo ejecutar el proyecto

1. Clonar o descargar el repositorio desde GitHub.
2. Abrir la carpeta del proyecto en Visual Studio Code.
3. Abrir el archivo index.html directamente en el navegador o mediante la extensión Live Server.
4. Navegar entre las tres páginas utilizando los enlaces del encabezado.

Es necesario contar con conexión a Internet para cargar Tailwind CSS y las fuentes de Google Fonts.

## Decisiones de diseño

### Maquetación con Grid

Utilicé CSS Grid mediante Tailwind para organizar las tarjetas de servicios, los proyectos, las métricas y el formulario.

Esto permite modificar la cantidad de columnas según el tamaño de la pantalla, manteniendo una distribución adaptable.

### Maquetación con Flexbox

Utilicé Flexbox para organizar el encabezado, los enlaces de navegación, los botones y el pie de página.

Esta decisión facilita la alineación y distribución de los elementos en pantallas móviles y de escritorio.

### Paleta de colores

Implementé la paleta proporcionada en el enunciado mediante variables CSS.

Utilicé prefers-color-scheme para adaptar automáticamente los colores al tema del sistema, evitando repetir estilos y manteniendo una identidad visual consistente en las tres páginas.

El magenta se utiliza principalmente en las acciones y textos destacados.

## Dificultades y soluciones

Una de las principales dificultades fue implementar elementos desplegables sin utilizar JavaScript propio.

Para solucionar este problema, consulté el funcionamiento de las etiquetas details y summary, las cuales permiten crear menús móviles y preguntas frecuentes desplegables utilizando únicamente HTML.

También aprendí sobre las etiquetas blockquote, figure y figcaption, relacionadas con la representación