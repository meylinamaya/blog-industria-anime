# Manual de Construcción: Blog Industria del Anime

## Arquitectura de Alto Nivel
El sistema es una aplicación web estática de una sola capa.
- **Frontend:** Estructura semántica en HTML5 y estilos avanzados en CSS3.
- **Diseño:** Uso de capas `rgba` para efectos de transparencia sobre fondos fijos.
- **Organización:** Documentación integrada en el repositorio mediante Markdown.

## Cómo correr los Tests
Para verificar que el software funciona correctamente:
1. **Test de Carga:** Abrir `index.html` y verificar que el fondo de pantalla cargue desde el enlace externo.
2. **Test de Responsividad:** Redimensionar la ventana del navegador; el contenedor debe ajustarse a 850px o al ancho de la pantalla.
3. **Validación:** Pasar el código por el validador de la W3C para asegurar que no hay etiquetas mal cerradas.