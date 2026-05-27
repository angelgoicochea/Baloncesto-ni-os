# 🤾‍♂️ ¡Aprende Balonmano! — Infografía Interactiva

Este proyecto es una **infografía web interactiva** diseñada específicamente para niños, con el objetivo de enseñar los fundamentos básicos del balonmano de una manera visual, animada y divertida.

## 🚀 Características Principales

* **Diseño Responsivo:** Adaptado para dispositivos móviles y escritorio utilizando un enfoque *mobile-first*.
* **Interactividad:**
    * **Cubo 3D:** Un elemento giratorio interactivo para resaltar el objetivo del juego.
    * **Tarjetas Dinámicas:** Efectos de *hover* avanzados (animaciones, transformaciones y cambios de cursor) para resaltar los datos clave.
    * **Quiz Educativo:** Un componente de preguntas y respuestas con retroalimentación inmediata para evaluar lo aprendido.
* **Capacidad Offline (PWA):** La aplicación incluye un *Manifest* y un *Service Worker* inyectados dinámicamente, lo que permite instalarla en el dispositivo para acceder a ella sin conexión a internet.
* **Accesibilidad y Estética:** Uso de fuentes legibles (*Baloo 2* y *Nunito*) y colores vibrantes pensados para el público infantil.

## 🛠️ Tecnologías Utilizadas

* **HTML5:** Estructura semántica del contenido.
* **CSS3:** Estilos avanzados, animaciones (`keyframe`), flexbox, grid, y transformaciones 3D.
* **JavaScript (Vanilla):** Lógica del quiz, registro de *Service Worker* y manejo del evento `beforeinstallprompt` para la PWA.
* **SVG:** Gráficos vectoriales optimizados para el diagrama de la cancha y el icono del portero.

## 📝 Estructura del Proyecto

```text
index.html    # Archivo único que contiene estructura, estilos y scripts