# Guía de decisiones — Design System Sergio Forés

Responde a "cuándo usar qué". No es referencia de API — es el manual de criterio.

---

## Tipografía

**Montserrat** es la fuente principal del sistema (cargada desde Google Fonts con 5 pesos: 200, 400, 500, 600, 800). La secundaria es un stack de sistema (Helvetica Neue, Avenir Next, Arial) para contextos que requieran contraste tipográfico.

**¿Cuándo --text-display vs --text-large vs --text-medium vs --text-base vs --text-small?**
display = hero, portada, contexto editorial dramático — herramienta especial, no tamaño regular. Siempre con peso light (200). large = H1, uno por página. medium = H2, H3, nav, blockquote. base = párrafos de lectura, el tamaño natural del texto corrido. small = UI, labels, captions, texto auxiliar. Los 4 tamaños base son la columna vertebral; display existe para romperla intencionadamente.

**¿Cuándo --font-weight-light (200)?**
Siempre con --text-display. Display es light por definición. Nunca en texto pequeño.

**¿Cuándo --font-weight-medium (500)?**
Para párrafos de lectura (`<p>`). El peso por defecto de `<p>` en el DS, con `letter-spacing: 0.01em`.

**¿Cuándo --font-weight-semibold vs --font-weight-bold?**
semibold (600) para títulos y headings. bold (800) para énfasis fuerte. normal (400) para UI general. medium (500) para párrafos.

**¿Cuándo usar los aliases (--font-size-display, --font-size-heading, --font-size-body)?**
`--font-size-display` apunta a `--text-display` (hero/editorial). `--font-size-heading` = medium. `--font-size-body` = base. Úsalos cuando el nombre semántico clarifica la intención.

---

## Color

**¿Cuándo color de marca (--color-yellow/brand-a/brand-b/brand-c) vs acento (--accent-*)?**
Marca = decoración, fondos, fills. Nombres genéricos (brand-a/b/c) para poder cambiar los valores sin renombrar variables. Acento = estados UI funcionales (error, success, warning, info).

**¿Cuándo --accent-error vs --accent-error-text?**
Las versiones `-text` son para texto legible sobre fondo claro (ratio ≥6:1). Las versiones brillantes (sin sufijo) son para fills, iconos grandes o elementos sobre fondo oscuro. Regla: si el color va sobre blanco o gris claro, usa la versión `-text`.

**¿Cuándo tokens semánticos (--color-text-primary, --color-surface-*) vs tokens directos?**
Semánticos el 90% del tiempo — comunican intención y facilitan el theming. Los directos (--color-bg, --color-fg, --color-dim) son atajos de los semánticos más frecuentes, válidos para uso rápido en componentes simples.

**¿Cuándo --brand-* vs --color-*?**
Son el mismo valor. Código nuevo: usar `--brand-*` (yellow, a, b, c) — el prefijo señala uso decorativo. Los nombres legacy (--color-cyan, --color-magenta, --color-electric) se mantienen como aliases por compatibilidad.

---

## Espaciado

**¿Cuándo --space-N vs --gap/--pad?**
`--gap` para gaps de grid. `--pad` para padding de contenedores. `--space-N` para todo lo demás: margins, paddings específicos, distancias entre elementos.

**¿Cuándo --space-card-padding vs un --space-N concreto?**
Los tokens semánticos dimensionales tienen casos concretos y fijos:
- `--space-card-padding` → padding interno de cards
- `--space-card-image` → dimensión de imagen en card
- `--space-grid-min` → minmax de grid responsivo phi
- `--space-container-max` → max-width del contenedor principal

Si el caso no encaja en ninguno de estos, usar `--space-N`. No forzar un token semántico en un contexto que no es el suyo.

---

## Offset (respiración asimétrica)

**¿Cuándo --offset-sm vs --offset-md vs --offset-lg vs --offset-xl?**
- `--offset-sm` (9%, φ⁻⁵): ruptura apenas perceptible, desplazamiento sutil que rompe la simetría sin declarar nada.
- `--offset-md` (14.6%, φ⁻⁴): desplazamiento suave, tensión ligera.
- `--offset-lg` (23.6%, φ⁻³): el estándar. Tensión clara, composición editorial. Empezar aquí cuando hay duda.
- `--offset-xl` (38.2%, φ⁻²): gesto editorial dramático. Solo cuando la composición lo sostiene.

En duda, empezar con `lg` — es el más cercano al patrón probado en sergiofores (margin-top ~30% en S1).

**¿Cuándo offset vertical vs horizontal?**
Vertical (top/bottom) para crear tensión asimétrica en el flujo de lectura. Horizontal (left/right) para desplazar un elemento dentro de su columna de grid. No intercambiarlos.

**¿Cuándo usar offset vs no usarlo?**
Solo en grids editoriales donde la simetría perfecta destruye la composición. Si el contenido es funcional — formularios, tablas, dashboards, listados — no usar offset. El offset es composición, no decoración.

---

## Grid

**¿Cuándo .grid--N-col (rígido) vs .o-grid--breathing (flexible)?**
Rígido para contenido uniforme: catálogos, galleries, feature cards donde los elementos tienen el mismo peso visual. Breathing para composición editorial donde los elementos tienen jerarquía visual distinta y necesitan respirar de forma desigual.

**¿Cuándo .grid--responsive-phi vs .grid--responsive?**
`phi` usa `--space-grid-min` (15.326rem, φ⁶) como valor minmax — es el default del sistema, con proporciones derivadas de la sección áurea. `responsive` es genérico sin opinión. Usar `phi` salvo que haya una necesidad específica que lo descarte.

**¿Cuándo .grid--responsive-compact (gap:0)?**
Cuando los elementos deben estar pegados: bandas de imágenes, mosaicos, cualquier layout donde el espacio entre elementos destruye el efecto visual buscado.

---

## Componentes

**¿Cuándo .btn--primary vs --secondary vs --ghost?**
`primary` = acción principal de la sección, una por bloque. `secondary` = acción complementaria. `ghost` = acción terciaria o cualquier botón sobre fondo oscuro donde el relleno compite con el fondo.

**¿Cuándo .card vs .features__card?**
`.card` = contenedor genérico con estructura header/body, uso libre. `.features__card` = card específica para grids de features con imagen, overlay y categoría — no reutilizar fuera de ese contexto.

**¿Cuándo .c-slider vs scroll nativo?**
`.c-slider` cuando quieres navegación controlada con prev/next explícito. Scroll nativo con `overflow-x` cuando el usuario debe poder explorar libremente sin controles. La diferencia es intencional: control vs exploración.

**¿Cuándo .c-fade-scroll?**
Solo en hero sections donde el contenido principal debe desvanecerse al hacer scroll. No abusar — si se aplica a más de un elemento por página, pierde el efecto y se convierte en ruido.

---

## Layout

**¿Cuándo .container-master vs .o-container?**
`.container-master` = contenedor del sistema con `max-width` definido por `--space-container-max`. `.o-container` = objeto layout genérico. Mismo propósito: usar `.container-master` dentro del DS porque nombra explícitamente su rol.

**¿Cuándo .section--spacing-sm vs -md vs -lg?**
`sm` entre secciones del mismo bloque temático. `md` entre secciones distintas. `lg` entre bloques principales de la página. La elección define el ritmo de lectura — no es arbitraria.

---

## Sombras

**¿Cuándo --shadow-xs vs -sm vs -base vs -lg vs -xl?**
- `xs`: elevación mínima — inputs, bordes sutiles, separaciones casi planas.
- `sm`: cards en reposo.
- `base`: cards en hover o elementos flotantes.
- `lg`: modales, dropdowns, elementos que flotan sobre la interfaz.
- `xl`: overlays, capas que cubren el contenido principal.

La escala es de elevación, no de énfasis. No usar `xl` para destacar algo — para eso está el color.

---

## Transiciones

**¿Cuándo --duration-fast vs -base vs -slow?**
- `fast` (0.15s): hovers, toggles, cambios de estado que deben sentirse inmediatos.
- `base` (0.2s): la mayoría de interacciones — el default cuando hay duda.
- `slow` (0.6s): transiciones de layout, slides, apariciones de elementos. Solo cuando la animación forma parte de la narrativa visual.

---

## Proyecto nuevo — cómo consumir el design system

**`tokens.css` es la fuente única de verdad.** Todo proyecto nuevo arranca copiando `tokens.css` a su carpeta `css/` e importándolo antes de cualquier otro CSS.

```html
<link rel="stylesheet" href="css/tokens.css" />
<style>
  :root {
    /* Solo lo que ESTE proyecto necesita distinto */
    --font-family: var(--font-secondary);        /* o --font-primary */
    --font-size-display: clamp(...);              /* si el proyecto necesita otro tamaño */
    --color-bg: #f0f0f0;                          /* si el fondo no es blanco */
  }
</style>
```

**Patrón:** importar todo → sobreescribir lo mínimo. El `:root` del proyecto declara **solo excepciones**, no redefine lo que ya existe.

**Lo que viene gratis** al importar `tokens.css`:
- Escala tipográfica (4 tamaños + display), familias, pesos, line-heights
- Colores de marca (yellow + brand-a/b/c), neutros (blanco, negro, grises 50-900), acentos (+ text-safe)
- Escala de espaciado áurea (--space-1..24), spacing fluido (--gap, --pad)
- Offsets para respiración asimétrica (--offset-sm/md/lg/xl)
- Shadows, transitions, border-radius, breakpoints, media tokens

**Lo que cada proyecto sobreescribe** (típico):
- `--font-family` — qué tipografía usa como principal
- `--font-size-display/heading/body` — si necesita tamaños distintos del default
- `--color-bg`, `--color-dim` — si el fondo o el muted son distintos del default
- Variables proyecto-específicas que no existen en el DS (ej: `--ease`)

**Ejemplo real:** sergiofores.es importa `tokens.css` y sobreescribe 6 variables (tamaños dramáticos de portfolio, fondo cálido, animación desactivada). Todo lo demás viene del DS.

**Sincronización:** cuando `tokens.css` cambie en el DS, copiar la versión actualizada a cada proyecto que lo consume. No hay build system ni CDN — es sync manual, consciente, uno a uno.

---

## Reglas duras

- 4 tamaños base (large/medium/base/small) + display especial. Si necesitas un 6º tamaño, el problema es de jerarquía.
- Si necesitas `!important`: la especificidad está mal resuelta. Corregir la especificidad.
- Si hardcodeas un valor numérico: buscar el token. Si no existe, crearlo en `tokens.css`. No hardcodear.
- Si un proyecto redefine un token que ya existe en `tokens.css` con el mismo valor: eliminar la redefinición. Si el valor es distinto: documentar por qué en un comentario.
