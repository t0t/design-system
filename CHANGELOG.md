# Changelog - Design System Sergio Forés

## [v3.2.0] - 2026-04-13 — text-base + weight book + hero display

### Tipografía
- `--text-base: clamp(1rem, calc(0.92rem + 0.3vw), 1.2rem)` — tamaño de lectura para párrafos (ratio φ desde medium)
- `--font-weight-book: 300` — peso liviano para párrafos, legible sin ser grueso
- `<p>` usa `--text-base` + book (300); body/UI sigue en `--text-small` + normal (400)
- `--font-size-body` apunta a `--text-base` (antes apuntaba a `--text-small`)
- Sistema: 4 tamaños base (large → medium → base → small) + display especial
- Hero: `.hero-title-master` usa `--text-display` (antes `--text-large`)
- 5 pesos: light(200), book(300), normal(400), semibold(600), bold(800)

---

## [v3.1.0] - 2026-04-13 — Montserrat + paleta genérica + display

### Tipografía
- Montserrat como fuente principal (cargada desde Google Fonts, 5 pesos: 200, 300, 400, 600, 800)
- Futura eliminada — secundaria pasa a stack de sistema (Helvetica Neue, Avenir Next, Arial)
- `--text-display: clamp(2.5rem, 7.5vw, 6.5rem)` — tamaño especial para heros y contextos editoriales
- `--font-size-display` redirigido de `--text-large` a `--text-display`
- 5 pesos → 4 pesos: light(200), normal(400), semibold(600), bold(800). Medium(500) fusionado en semibold
- `--font-weight-medium` mantenido como alias legacy → apunta a semibold
- Regla de peso: light (200) solo para text-large o text-display, nunca para texto pequeño

### Paleta de colores
- Negro y blanco movidos de "Marca" a "Neutros" (blanco, negro, grises 50-900)
- Colores de marca renombrados a nombres genéricos (valores intercambiables sin renombrar):
  - `--color-brand-a: #ce704f` (antes cyan)
  - `--color-brand-b: #6cc1c0` (antes magenta)
  - `--color-brand-c: #7cee95` (nuevo, antes electric #0000FF)
- Aliases `--brand-a/b/c` añadidos (prefijo decorativo)
- Legacy aliases mantenidos: `--color-cyan` → brand-a, `--color-magenta` → brand-b, `--color-electric` → brand-c
- Paleta de marca: yellow + brand-a/b/c (4 colores, nombres genéricos)

### Correcciones
- `.c-code__body code`: añadido `border: none` (el borde base del `code` element sangraba sobre fondo oscuro)
- `.notification h4/h5/h6`: título reducido de `--text-medium` a `--text-small` con peso bold
- `.hero-subtitle-master`: peso cambiado de light a normal (light ilegible en text-medium)

### Documentación
- CHANGELOG, README, guia-decisiones, css.md actualizados
- Showcase y index.html reflejan los cambios

---

## [v3.0.0] - 2026-04-12 — Consolidación y síntesis

### Tokens nuevos
- `--font-secondary` (Montserrat) — segunda familia tipográfica del sistema
- Aliases tipográficos: `--font-size-display`, `--font-size-heading`, `--font-size-body`
- Alias peso: `--font-weight-regular`
- `--letter-spacing-display: 0.35em` para uppercase display
- Aliases cromáticos: `--color-bg`, `--color-fg`, `--color-dim`
- Spacing fluido: `--gap`, `--pad`
- Media: `--aspect-ratio-square/landscape/reel`, `--object-fit-cover/contain`
- Tokens semánticos para hacks dimensionales (reemplazan --space-*px)

### Componentes
- `.c-scroll-top` añadido a components.css (botón flotante con animación bounce-up)
- `.c-slider` — slider genérico (extraído de sergiofores `.c-pinto__slider`): track, slides, prev/next, translateX absoluto, cubic-bezier(0.16, 1, 0.3, 1)
- `.c-fade-scroll` — componente de opacidad progresiva vinculada al scroll (clase CSS + patrón JS documentado)
- `.o-grid--breathing` — grid editorial con respiración asimétrica (55/45, offsets áureos en 4 direcciones)
- Tokens offset: `--offset-sm/md/lg/xl` (9%, 14.6%, 23.6%, 38.2% — φ⁻⁵ a φ⁻²)
- 16 clases offset: 4 direcciones × 4 tamaños (top/bottom/left/right × sm/md/lg/xl)
- Features cards migradas de utilities.css a components.css (su lugar arquitectónico correcto)

### Limpieza
- utilities.css: 805 → 199 líneas (-75%), eliminada duplicación masiva
- Typography: 4 clases deprecated eliminadas (.text-base, .text-lg, .text-sm, .text-xl)
- `--gray-1..5` eliminados de tokens.css (cero usos reales tras muerte de legacy/boilerplate)
- `--space-60/220/250/1600px` eliminados de tokens.css (aliases deprecated, cero consumidores)
- Hacks dimensionales renombrados a tokens semánticos
- Residuos eliminados: `LIMPIEZA-MANUAL.md`, `docs/decision-pendiente-boilerplate.md`, `css/utilities.css.pre-cleanup`

### Eliminados
- `legacy/` eliminado (128 KB) — sistema CSS monolítico reemplazado por arquitectura modular
- `boilerplate/` eliminado (60 MB) — fork divergente con variables propias, nunca importaba tokens.css
- ADR-0002 ejecutado anticipadamente (grep confirmó cero dependencias externas)

### Consumo entre proyectos
- `tokens.css` como fuente única de verdad consumida por sergiofores.es (y futuros proyectos)
- Patrón documentado: copiar tokens.css → importar → sobreescribir solo excepciones
- sergiofores.es migrado: importa tokens.css, sobreescribe 6 variables, hereda todo lo demás
- `--letter-spacing-wide` → `--letter-spacing-display` en sergiofores (alineado con DS)

### Documentación
- Showcase ampliado: 32 secciones, incluye formularios, dropdowns, iconos, slider, breathing grid, code windows, grid positioning
- `docs/guia-decisiones.md` — manual "cuándo usar qué" + sección "Proyecto nuevo"
- `@layer` implementado en design-system.css — especificidad controlada por capas
- README.md actualizado: API real + sección consumo entre proyectos
- NORMAS (.claude/rules/css.md) sincronizadas: fuente única de verdad documentada
- ADR-0002: muerte programada de legacy/ y boilerplate/

---

## [auditoría] - 2026-04-07

### Estado del sistema
- Tres auditorías en modo lectura (design-system, accessibility, tech-debt) — informes en `docs/audit-*-2026-04-07.md`
- Puntuación design-system: 72/100. Arquitectura sólida, ejecución con grietas concretas
- Cero hex hardcodeados fuera de `tokens.css`, cero `!important` en todo el CSS

### Correcciones documentales (Fase 0)
- README: eliminada referencia a clases `.c-btn` / `.c-card` que no existen en el CSS
- README: añadida sección de previsualización local (python3 -m http.server)
- README: documenta ubicación de auditorías
- `.gitignore` creado (incluye `node_modules`, `.DS_Store`, backups locales)

### Ejecutado en Fases 1-3
- Fase 1: `showcase.html` creado (canario visual), `tokens.css` anotado (solo comentarios), `docs/preview-y-medicion.md`
- Fase 2a: añadidos `--brand-yellow/cyan/magenta` (alias) y `--accent-*-text` AA-safe (≥6:1 sobre blanco), `--accent-*-bright` aliases
- Fase 3: `utilities.css` limpio de 68 clases muertas (1138 → 805 líneas, −29%). Sección "Migración desde legacy" eliminada del README

### Decisiones
- 2026-04-08: `boilerplate/` se conserva. Decisión anulada por ADR-0002 (2026-04-12): eliminado.

### Pendiente (resuelto en v3.0.0)
- ~~Fase 2b: --gray-1..5~~ → eliminados (cero consumidores tras muerte legacy/boilerplate)
- ~~Fase 3 manual: rm legacy/ .archive/ boilerplate/~~ → ejecutado en ADR-0002
- ~~Fase 4: --space-*px~~ → eliminados (aliases deprecated, cero consumidores)

### Corrección histórica
- La nota de v2.1.0 sobre "!important apropiado" no se corresponde con el estado actual del CSS — no hay `!important` en ningún archivo del sistema. Posiblemente eliminados en limpiezas posteriores no registradas.

---

## [v2.1.0] - 2025-01-13

### 🚀 Sistema de Componentes Avanzado
- **PageHeader dinámico**: Implementado scroll-based color inversion con glassmorphism
- **Menu BEM modular**: Sistema completo con dropdowns y comportamiento móvil
- **Footer modular**: Arquitectura BEM con múltiples variantes (.footer--tall, .footer--light, .footer--accent)
- **Hero pixel perfect**: Implementado `100svh` para viewport real en dispositivos móviles

### 📱 Optimizaciones Responsive Críticas
- **Grid .grid--3-col**: Comportamiento mobile-first completo (1→2→3 columnas)
- **Mobile reset < 480px**: Layout unificado con `display: block !important`
- **Container system**: Eliminado `.section__container` redundante
- **Custom logo styles**: Integrados en sistema dinámico con `!important` apropiado

### 🎨 Design System Refinado
- **Codiseño con IA**: Enfoque en sistema atómico con consonancia matemática
- **Paleta inmutable**: Mantiene colores sagrados sin duplicación
- **Proporciones áureas**: Variables Utopia con progresión Fibonacci
- **Copy optimizado**: Footer simplificado con link inline a sergiofores.es

### 🐛 Fixes Técnicos
- **Viewport units**: Hero usa `100svh` + fallback `100vh` para compatibilidad
- **Color inversion**: Logo custom mantiene comportamiento dinámico
- **Footer grid**: Eliminado `.footer--grid` innecesario
- **Responsive breakpoints**: Mobile-first approach consistente

### 🧹 Limpieza de Código
- Eliminadas clases CSS redundantes
- Simplificado sistema de containers
- Mejorada documentación BEM inline
- Optimizada arquitectura modular

### 🔧 Archivos Modificados
- `css/components.css`: PageHeader, Menu, Footer completos
- `css/layout.css`: Grid responsive + mobile reset
- `css/tokens.css`, `css/typography.css`, `css/utilities.css`: Refinamientos
- `index.html`: Implementación completa del sistema
- `js/pageheader-scroll.js`: Nuevo - Comportamiento dinámico

---

## [v2.0.0] - 2025-01-12
### Arquitectura Base
- Sistema atómico inicial
- Paleta de colores sagrada
- Grid system con proporciones áureas
- Tipografía con 3 tamaños únicamente