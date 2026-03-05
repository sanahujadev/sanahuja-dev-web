# Guía de Diseño para Posts (MDX)

Esta guía detalla los componentes visuales disponibles en `src/components/mdx/` para enriquecer los artículos del blog y páginas de contenido en MDX, así como la forma correcta de importarlos y utilizarlos.

## Importación de los componentes

Al inicio de cualquier archivo `.mdx`, debes importar los componentes que vayas a utilizar:

```mdx
import Split from '../../components/mdx/Split.astro';
import Callout from '../../components/mdx/Callout.astro';
import BentoGrid from '../../components/mdx/BentoGrid.astro';
import BentoItem from '../../components/mdx/BentoItem.astro';
import Accordion from '../../components/mdx/Accordion.astro';
import Heading from '../../components/mdx/Heading.astro';
import List from '../../components/mdx/List.astro';
import ListItem from '../../components/mdx/ListItem.astro';
```

---

## 1. Heading (Encabezados Premium)

El componente `Heading` permite crear títulos con mayor control sobre el tamaño y aplicar efectos visuales como gradientes y líneas decorativas.

**Propiedades (`Props`):**
- `as`: `"h1" | "h2" | "h3" | "h4" | "h5" | "h6"` (Obligatorio. Define la etiqueta semántica)
- `size`: `"xl" | "lg" | "md" | "sm" | "xs"` (Opcional. Por defecto `"md"`)
- `gradient`: `boolean` (Aplica un texto con gradiente y añade una línea inferior decorativa)
- `class`: `string` (Clases adicionales de Tailwind, ej. `"my-4"`)

**Ejemplo de uso:**
```mdx
<Heading as="h2" size="sm" class="my-4" gradient>
  El Problema: La "Web Tarjeta de Visita"
</Heading>
```

---

## 2. Split (Diseño a dos columnas)

Divide el contenido en dos columnas. Ideal para alternar texto e imágenes.

**Propiedades (`Props`):**
- `ratio`: `"50-50" | "40-60" | "60-40"` (Opcional. Por defecto `"50-50"`)
- `reverse`: `boolean` (Invierte el orden de las columnas en pantallas grandes. Útil para intercalar visualmente los contenidos a medida que se hace scroll)

**Ejemplo de uso:**
```mdx
<Split ratio="50-50">
  <div slot="left">
    <p>Contenido principal de la izquierda.</p>
  </div>
  <div slot="right">
    <!-- Generalmente una imagen u otro bloque -->
    <img src="..." alt="..." />
  </div>
</Split>
```

---

## 3. Callout (Cajas de aviso o destacadas)

Resalta información importante, consejos, advertencias o notas de éxito.

**Propiedades (`Props`):**
- `type`: `"info" | "warning" | "danger" | "success"` (Opcional. Por defecto `"info"`)
- `title`: `string` (Opcional. Título inicial en negrita junto al icono)

**Ejemplo de uso:**
```mdx
<Callout type="info" title="Cómo piensa Google realmente">
  **Google no posiciona 'webs', posiciona RESPUESTAS.**
  <br/>
  Su misión es recomendar al mejor experto sobre una temática...
</Callout>
```

---

## 4. BentoGrid y BentoItem (Cuadrículas asimétricas)

Utiliza un layout tipo "Bento" moderno para destacar características o puntos clave de forma atractiva. Todo `BentoItem` debe ir envuelto por un `BentoGrid`.

**Propiedades de `BentoItem`:**
- `title`: `string` (Opcional. Título de la tarjeta, aparece en negrita en la parte superior)
- `span`: `"1" | "2" | "3"` (Opcional. Columnas que ocupa en layout de escritorio. Por defecto `"1"`)
- `rowSpan`: `"1" | "2"` (Opcional. Filas que ocupa en layout de escritorio. Por defecto `"1"`)
- `gradient`: `boolean` (Opcional. Añade un sutil efecto de luz/gradiente interno al hacer hover)

**Ejemplo de uso:**
```mdx
<BentoGrid>
  <BentoItem title="📚 Profundidad Temática" span="2" gradient>
    Una URL para cada intención de búsqueda. No agrupes todo.
  </BentoItem>
  <BentoItem title="⚡ WPO 99 (Velocidad)">
    La velocidad es confianza y posicionamiento.
  </BentoItem>
</BentoGrid>
```

---

## 5. Accordion (Contenido Desplegable)

Crea elementos interactivos desplegables nativos (`<details>`). Ideales para FAQs, revelar información adicional o rebajar objeciones del lector.

**Propiedades (`Props`):**
- `title`: `string` (Obligatorio. El texto de la etiqueta superior siempre visible)
- `open`: `boolean` (Opcional. Si se define o se pasa como `open={true}` o simplemente `open`, el acordeón aparecerá abierto por defecto)

**Ejemplo de uso:**
```mdx
<Accordion title="¿Cuántas páginas necesito realmente?" open>
  **La regla de oro:** "Una URL por cada problema que resuelves".
</Accordion>
```
*Nota: Es recomendable envolver varios acordeones seguidos en un `<div data-testid="accordion-objeciones">` para facilitar pruebas e identificarlos, aunque no es un requisito estricto.*

---

## 6. List y ListItem (Listas avanzadas)

Listas personalizadas y enriquecidas estilísticamente (con viñetas corporativas o enumeraciones).

**Propiedades de `List`:**
- `type`: `"unordered" | "ordered"` (Opcional. Por defecto `"unordered"`. `"ordered"` aplica contadores CSS especiales)
- `variant`: `"default" | "check"` (Opcional. Preparado para futuras iteraciones de estilo, pej. iconos de 'check')

**Propiedades de `ListItem`:**
- `title`: `string` (Opcional. Un título en negrita al principio del ítem introduciendo el contenido)
- `slot="icon"`: (Opcional. Permite reemplazar el punto/icono por defecto por un SVG u otro HTML personalizado)

**Ejemplo de uso:**
```mdx
<List type="ordered" class="my-4 space-y-4">
  <ListItem>
    El usuario llega y pregunta: "Me duele la espalda al currar".
  </ListItem>
  <ListItem title="Tu competencia:">
    Tienen un artículo específico del que hablar detallando las causas y remedios.
  </ListItem>
</List>
```

---

### 💡 Consejos Finales para Escritores MDX

- **Espaciados:** Usa la directiva de clase `class="my-4"`, `class="mt-6"` o `class="mb-8"` (clases de utilidades de Tailwind) en componentes como `Heading`, `Split` o `List` para separar las diferentes secciones y darles aire (whitespace).
- **Saltos de línea y Markdown:** Dado que JSX (los componentes) y el Markdown estándar a veces entran en conflicto con el espaciado vertical, es útil (y totalmente válido) usar etiquetas HTML `<br/>` intercaladas para forzar un salto de línea en los flujos densos de texto de los posts.
- **Jerarquía Semántica:** Recuerda mantener un único `<h1>` (este suele venir heredado del componente principal/Layout del post o de su `frontmatter`) y utilizar `<Heading as="h2">` o `<Heading as="h3">` para la estructura y secciones internas del artículo, ayudando así al SEO.

---

## 🏷️ Inventario de Tags (Reutilización)

Para mantener un SEO limpio y evitar la fragmentación de categorías, utiliza preferentemente los tags ya existentes. Si necesitas uno nuevo, asegúrate de que no exista un sinónimo ya en uso.

### 🇪🇸 Tags en Español
- **Agricultura Digital**
- **B2B**
- **Comercio Local**
- **Crecimiento de Negocio**
- **Diseño Web**
- **Hosting Gestionado**
- **Polígono de Güímar**
- **Precios Web**
- **San Isidro**
- **SEO Local**
- **Seguridad**
- **Tenerife Sur**
- **WPO**

### 🇬🇧 Tags en Inglés
- **B2B**
- **Business Growth**
- **Digital Agriculture**
- **Güímar Industrial Park**
- **Local Business**
- **Local SEO**
- **Managed Hosting**
- **San Isidro**
- **South Tenerife**
- **Web Design**
- **Web Prices**
- **WPO**
- **Security**
