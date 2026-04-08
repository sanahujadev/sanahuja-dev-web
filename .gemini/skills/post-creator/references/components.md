# Componentes MDX Disponibles

Utiliza estos componentes MDX para estructurar y enriquecer el contenido del blog. DEBEN importarse al inicio del archivo MDX si se van a utilizar.

## Componentes de Diseño y Estructura (Layout)

*   **`Split`**: Divide el contenido visualmente en dos columnas.
    *   *Uso común:* Contrastar ideas, texto junto a imagen, formato pregunta/respuesta.
    *   *Atributos:* `data-testid` (para testing), `ratio` (ej. "50-50", "40-60"), `reverse` (para invertir el orden de los slots).
    *   *Slots:* `left`, `right`.
*   **`BentoGrid`**: Contenedor para una cuadrícula estilo "Bento" de múltiples `BentoItem`.
    *   *Uso común:* Presentar servicios, características o puntos clave de forma muy visual.
    *   *Atributos:* `data-testid`.
*   **`BentoItem`**: Bloque individual dentro de un `BentoGrid`.
    *   *Uso común:* Destacar un aspecto específico de un servicio o producto.
    *   *Atributos:* `title` (título del bloque), `span` (ej. "2" para ocupar dos columnas, por defecto 1), `gradient` (atributo booleano que aplica un fondo degradado).
*   **`Accordion`**: Contenedor genérico para elementos desplegables. El componente Accordion por sí mismo renderiza la etiqueta de apertura y cierre para los elementos.
    *   *Uso común:* FAQs, explicaciones detalladas que pueden ocultarse por defecto para no saturar al lector.
    *   *Atributos:* `title` (el título del botón que despliega el contenido), `open` (atributo booleano que, si está presente, inicia abierto).
*   **`Heading`**: Renderiza etiquetas HTML de encabezado (`h2`, `h3`, etc.) con estilos predefinidos y consistentes.
    *   *Atributos:* `as` (ej. "h2", "h3"), `size` (ej. "md", "sm", "xs"), `class` (clases extra de tailwind), `gradient` (atributo booleano para aplicar un degradado de texto).
*   **`List`**: Renderiza listas ordenadas o desordenadas con estilos personalizados.
    *   *Atributos:* `type` (ej. "ordered", "unordered"), `variant` (ej. "check" para listas estilizadas con ticks verdes), `class` (clases extra).
*   **`ListItem`**: Elemento individual (`li`) dentro de un componente `List`.
    *   *Atributos:* `title` (título en negrita opcional que precede al contenido del elemento).

## Componentes de Utilidad y Estilo

*   **`Callout`**: Muestra información destacada, alertas o notas importantes dentro de un recuadro.
    *   *Uso común:* Énfasis, advertencias, consejos o llamadas a la acción (CTAs).
    *   *Atributos:* `type` (ej. "info" [azul], "success" [verde], "danger" [rojo], "warning" [amarillo]), `title` (título opcional del recuadro), `data-testid`.
*   **`OptimizedImage`**: Renderiza imágenes de forma optimizada utilizando directivas de Astro/Unpic. **OBLIGATORIO PARA TODAS LAS IMÁGENES DEL CONTENIDO**.
    *   *Atributos:* `imageName` (nombre del archivo base sin extensión o directorio, asumiendo que la imagen existe), `alt` (texto alternativo obligatorio para SEO), `basePath` (ej. "sanahujadev"), `width` (ancho base referencial), `height` (alto base referencial), `sizes` (directivas para responsive, ej. `(min-width: 1024px) 50vw, 100vw`), `class` (clases de utilidades CSS).