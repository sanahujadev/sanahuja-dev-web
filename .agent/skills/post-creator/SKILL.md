---
name: post-creator
description: "Guía y workflow para la creación de nuevos artículos (posts) para el blog. Usa esta skill cuando el usuario pida 'crear un nuevo post', 'escribir un artículo para el blog' o cuando necesites estructurar el frontmatter, los tags SEO y los componentes MDX de una nueva entrada."
---

# Flujo de Creación de Posts del Blog

Cuando se te pida crear o redactar un nuevo post para el blog en `src/content/blog/`, DEBES seguir estrictamente las siguientes instrucciones para garantizar la consistencia, el SEO y el uso correcto de componentes.

## 1. Estructura de Frontmatter (Obligatorio)

Todos los posts DEBEN comenzar con un bloque YAML frontmatter rodeado por `---`.

### Campos Requeridos
*   **`title`** (String): El título principal del post.
*   **`description`** (String): Un resumen conciso para meta descripciones y redes sociales.
*   **`publishedAt`** (String): Fecha de publicación en formato `YYYY-MM-DD`.
*   **`lang`** (String): Idioma del post (`"en"` o `"es"`).
*   **`image`** (Object):
    *   **`url`** (String): Nombre del archivo de imagen (sin extensión ni ruta).
    *   **`alt`** (String): Texto alternativo descriptivo.
*   **`author`** (Object):
    *   **`name`** (String): Nombre completo (ej. `"José Sanahuja"`).
    *   **`role`** (String): Cargo (ej. `"Socio Digital"`).
    *   **`avatar`** (String): Nombre del archivo del avatar (ej. `"perfil-sin-fondo"`).
*   **`category`** (String): Categoría principal (ej. `"negocio"`, `"seo-local"`, `"wpo"`).
*   **`tags`** (Array of Strings): Palabras clave. (Ver sección de etiquetas más abajo).
*   **`seo`** (Object):
    *   **`metaTitle`** (String): Título SEO personalizado.
    *   **`metaDescription`** (String): Descripción SEO personalizada.

### Campos Opcionales
*   **`alternateUrl`** (String): Slug de la versión del post en el otro idioma (si existe). Muy importante para enlazar versiones EN/ES.

## 2. Gestión de Imágenes

Si el usuario no proporciona la imagen principal (`image.url`), DEBES:
1. Describir un prompt de generación de imagen para la IA "Nano Banana 2".
2. Pedir al usuario que genere, optimice y suba la imagen al CDN.
3. Asegurarte de usar siempre el componente `OptimizedImage` para las imágenes dentro del contenido del post.

## 3. Etiquetas (Tags)

Asigna una lista completa de `tags`.
*   **REGLA:** Intenta reutilizar siempre etiquetas que ya existen.
*   **REFERENCIA:** Lee el archivo [references/tags.md](references/tags.md) para ver la lista completa de etiquetas permitidas.
*   Si consideras que ninguna etiqueta existente encaja, pregunta al usuario si desea aprobar la creación de una nueva etiqueta. Si acepta, actualiza el archivo `references/tags.md` de esta skill y úsala en el post.

## 4. Componentes MDX

Para estructurar el contenido de forma rica y visual, utiliza los componentes de Astro/MDX del proyecto.
*   **REFERENCIA:** Lee el archivo [references/components.md](references/components.md) para ver todos los componentes disponibles, sus atributos y cuándo usarlos.

## 5. Nombrado de Archivos

Usa siempre un slug en minúsculas y separado por guiones para el nombre del archivo MDX. El slug debe reflejar el título principal. Ejemplo: `mi-nuevo-post-increible.mdx`.

## Ejemplo de Plantilla Base

```yaml
---
title: "Título del Nuevo Post"
description: "Descripción atractiva para el post."
publishedAt: "YYYY-MM-DD"
lang: "es"
author:
  name: "José Sanahuja"
  role: "Socio Digital"
  avatar: "perfil-sin-fondo"
image:
  url: "nombre-imagen"
  alt: "Descripción de la imagen"
category: "negocio"
tags: ["tag1", "tag2"]
seo:
  metaTitle: "Título SEO Personalizado"
  metaDescription: "Descripción meta para SEO."
alternateUrl: "slug-version-ingles"
---
import Split from '../../components/mdx/Split.astro';
import Callout from '../../components/mdx/Callout.astro';
import BentoGrid from '../../components/mdx/BentoGrid.astro';
import BentoItem from '../../components/mdx/BentoItem.astro';
import Accordion from '../../components/mdx/Accordion.astro';
import Heading from '../../components/mdx/Heading.astro';
import List from '../../components/mdx/List.astro';
import ListItem from '../../components/mdx/ListItem.astro';
import OptimizedImage from '../../components/ui/OptimizedImage.astro';

# El contenido empieza aquí...
```