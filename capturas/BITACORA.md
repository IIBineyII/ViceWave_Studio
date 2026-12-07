Bitácora de desarrollo — ViceWave Studio

Objetivo

Desarrollar un sitio web responsive para un estudio ficticio llamado ViceWave Studio, utilizando HTML5, CSS personalizado y Tailwind CSS mediante CDN.

Etapa 1 — Preparación del proyecto

Tiempo transcurrido: 30 min.

Para iniciar el desarrollo, tomé como referencia el esqueleto de algunos proyectos realizados anteriormente y almacenados en mi GitHub, como Rueda Libre.

Esto me permitió aprovechar conocimientos previos sobre la organización de archivos, la estructura de HTML, la distribución de secciones y el uso de Tailwind CSS.

Creé los archivos correspondientes a Inicio, Servicios, Contacto y la hoja de estilos compartida.


Etapa 2 — Configuración de estilos

Tiempo transcurrido: 30 min.

Implementé Tailwind CSS 4.1.18 mediante CDN y configuré las tipografías solicitadas en el enunciado.

Declaré la paleta de colores mediante variables CSS, utilizando prefers-color-scheme para que los colores cambien automáticamente según el tema del sistema.

Utilicé inteligencia artificial para resolver dudas sobre la conexión entre Tailwind y el CSS personalizado, además de agilizar la configuración.


Etapa 3 — Desarrollo de Inicio

Tiempo transcurrido: 20 min.

Desarrollé la estructura de la página de Inicio, incluyendo la portada, los servicios, las métricas, los proyectos y los testimonios.

Utilicé Grid para distribuir las tarjetas y Flexbox para organizar el encabezado y los enlaces.

Hice uso de la inteligencia artificial para agilizar la implementación, obtener ejemplos de código y conocer nuevas etiquetas semánticas de HTML.

Evidencia: [Enlace al commit y capturas de Inicio].

Etapa 4 — Desarrollo de Servicios

Tiempo transcurrido: 20 min.

Implementé las cuatro tarjetas correspondientes a los servicios de ViceWave Studio, incluyendo sus descripciones, alcance, beneficios y casos de ejemplo.

También agregué la sección del proceso de trabajo y el enlace que dirige al formulario de Contacto.

Utilicé Grid para adaptar la distribución de las tarjetas según el ancho de pantalla.

Evidencia: [Enlace al commit y capturas de Servicios].

Etapa 5 — Desarrollo de Contacto

Tiempo transcurrido: 20 min.

Implementé los datos ficticios de contacto, un formulario con cinco campos obligatorios y una sección de preguntas frecuentes.

Utilicé las validaciones nativas de HTML para comprobar los campos sin necesidad de implementar JavaScript.

Los campos no contienen el atributo name, para evitar que los datos ingresados aparezcan en la URL al comprobar el formulario.

Etapa 6 — Aprendizajes y uso de inteligencia artificial

Durante el desarrollo hice uso de ChatGPT para agilizar el proceso, resolver dudas y conocer etiquetas HTML que anteriormente desconocía.

Las principales etiquetas que aprendí fueron:

details: permite crear contenido desplegable sin utilizar JavaScript.

summary: permite abrir y cerrar el contenido de details.

blockquote: permite representar una cita o testimonio.

figure: permite agrupar contenido independiente, como una imagen o una cita.

figcaption: permite agregar una descripción o atribución al contenido de figure.

Utilicé details y summary para implementar el menú móvil y las preguntas frecuentes. También utilicé blockquote para representar los testimonios de Inicio.

Aunque aprendí sobre figure y figcaption, finalmente opté por una estructura más sencilla para los testimonios.

Etapa 7 — Pruebas y accesibilidad

Tiempo transcurrido: 20 min.

Se establecieron los siguientes escenarios de prueba:

Adaptación a diferentes tamaños de pantalla.

Navegación utilizando el teclado.

Funcionamiento del menú móvil.

Cambio entre modo claro y oscuro.

Validación del formulario.

Comprobación de enlaces entre páginas.

Validación del código HTML.

Evidencia: Carpeta capturas y enlaces a los commits correspondientes.

Etapa 8 — Estado final del proyecto

Tiempo transcurrido: 10 min.

El proyecto cuenta con las tres páginas solicitadas, una hoja de estilos compartida, una imagen costera, navegación entre páginas, temas claro y oscuro y un formulario con validación nativa.

Repositorio: https://github.com/IIBineyII/ViceWave_Studio

Sitio publicado: https://iibineyii.github.io/ViceWave_Studio/

Pendientes

Registrar los resultados de las pruebas responsive.

Verificar el contraste de los textos.

Validar los tres documentos HTML.

Completar las evidencias mediante capturas.

Corregir los detalles identificados durante la revisión.

Completar la documentación y el flujo de Git.

Conclusión

Este proyecto me permitió reforzar mis conocimientos sobre HTML, CSS y Tailwind CSS, además de conocer nuevas etiquetas semánticas y comprender cómo implementar funcionalidades desplegables y validaciones sin utilizar JavaScript.

La reutilización de estructuras de proyectos anteriores y el apoyo de la inteligencia artificial me permitieron agilizar el desarrollo y aprovechar mejor el tiempo disponible.