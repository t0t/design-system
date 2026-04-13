# Design System — Sergio Forés

Sistema de diseño modular. CSS vanilla con custom properties.

**Filosofía y decisiones:** `1-PILOTO/1-YO/documentos/principios-diseno-web.md`
**Guía de decisiones (cuándo usar qué):** `docs/guia-decisiones.md`
**Reglas operativas:** `.claude/rules/css.md` | `html.md` | `javascript.md`

---

## Estructura

```
css/
├── design-system.css  → importador principal (carga todo en orden)
├── tokens.css         → variables núcleo (FUENTE ÚNICA DE VERDAD)
├── typography.css     → sistema tipográfico 4 tamaños + display
├── layout.css         → grids, containers, responsive
├── components.css     → botones, cards, nav, forms, header, footer
└── utilities.css      → helpers atómicos
js/
├── claude-navigation.js
├── dropdown-component.js
└── main.js
```

## Uso

### Completo (recomendado)

```html
<link rel="stylesheet" href="css/design-system.css">
```

### Selectivo

```html
<!-- tokens siempre primero -->
<link rel="stylesheet" href="css/tokens.css">
<!-- después solo lo que necesites -->
<link rel="stylesheet" href="css/typography.css">
<link rel="stylesheet" href="css/layout.css">
```

### Solo variables (proyecto mínimo)

```html
<link rel="stylesheet" href="css/tokens.css">
<link rel="stylesheet" href="mi-proyecto.css">
```

### En otro proyecto (fuente única de verdad)

Copiar `css/tokens.css` al proyecto destino. Importarlo primero. Sobreescribir solo lo proyecto-específico:

```html
<link rel="stylesheet" href="css/tokens.css" />
<style>
  :root {
    /* Solo excepciones — el resto viene del DS */
    --font-family: var(--font-secondary);
    --font-size-display: clamp(2.5rem, 7.5vw, 6.5rem);
    --color-bg: #f0f0f0;
  }
</style>
```

Ejemplo real: `sergiofores.es` importa tokens.css y sobreescribe 6 variables.
Guía completa: `docs/guia-decisiones.md` § "Proyecto nuevo".

## Tokens rápidos

**Tipografía (4 base + display):** `--text-display` (hero/editorial), `--text-large`, `--text-medium`, `--text-base` (párrafos), `--text-small` (UI/labels)

**Aliases tipográficos (semánticos):** `--font-size-display` (= display), `--font-size-heading` (= medium), `--font-size-body` (= base)

**Peso (5 pesos):** `--font-weight-light` (200, display siempre), `--font-weight-normal` (400), `--font-weight-medium` (500, párrafos), `--font-weight-semibold` (600), `--font-weight-bold` (800)

**Letter spacing:** `--letter-spacing-tight`, `--letter-spacing-normal`, `--letter-spacing-wide`, `--letter-spacing-display` (0.35em, para uppercase display)

**Espaciado:** `--space-1` a `--space-24` (escala proporcional)

**Spacing fluido:** `--gap` (clamp 1.5rem-3.5rem), `--pad` (clamp 1.2rem-2.5rem)

**Colores marca:** `--color-yellow`, `--color-brand-a`, `--color-brand-b`, `--color-brand-c`

**Neutros:** `--color-white`, `--color-black`

**Colores UI:** `--accent-primary`, `--accent-secondary`, `--accent-warning`, `--accent-error`, `--accent-info`

**Colores semánticos:** `--color-text-primary`, `--color-text-secondary`, `--color-text-muted`, `--color-surface-primary`, `--color-surface-secondary`

**Aliases cromáticos (directos):** `--color-bg` (= surface-primary), `--color-fg` (= text-primary), `--color-dim` (= text-muted)

**Grises:** `--color-gray-50` a `--color-gray-900`

**Media:** `--aspect-ratio-square` (1/1), `--aspect-ratio-landscape` (16/9), `--aspect-ratio-reel` (9/16), `--object-fit-cover`, `--object-fit-contain`

Referencia completa de tokens en `css/tokens.css`.

## Componentes disponibles

**Botones:** `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--circular`, `.btn--cta-hero`, `.btn--back-to-top`
**Cards:** `.card`, `.card__header`, `.card__title`, `.card__body`, `.card__text`, `.card--warning`
**Header:** `.header-master`, `.header__brand`, `.header__nav`
**Scroll to top:** `.c-scroll-top`, `.c-scroll-top__text`, `.c-scroll-top__line`, `.c-scroll-top__icon`
**Slider:** `.c-slider`, `.c-slider__track`, `.c-slider__slide`, `.c-slider__prev`, `.c-slider__next` (translateX absoluto, JS mínimo)
**Fade scroll:** `.c-fade-scroll` (opacidad progresiva por scroll, JS con fórmula `1 - scrollY / threshold`)
**Formularios:** `.form`, `.form--constrained`, `.form__field`, `.form__label`, `.form__input`
**Dropdown:** `.dropdown`, `.dropdown__trigger`, `.dropdown__content`, `.dropdown__list`, `.dropdown__item`, `.dropdown__link` (CSS puro, `:focus-within`)
**Iconos:** `.icon`, `.icon--sm` (1.25em), `.icon--lg` (1.5em), `.icon--xl` (2em)
**Code windows:** `.c-code`, `.c-code__header`, `.c-code__dots`, `.c-code__title`, `.c-code__body` + syntax: `.c-code__keyword/string/comment/property/value/tag`
**Breathing grid:** `.o-grid--breathing` (55/45 asimétrico), `.o-grid__offset-top/bottom/left/right-sm/md/lg/xl`, `.o-grid__span-rows`, `.o-grid__full`
**Grids:** `.grid--responsive-phi`, `.grid--2-col`, `.grid--3-col`
**Containers:** `.o-container`, `.container-master`, `.container-master--compact`

## Checklist nuevo proyecto

1. Importar `tokens.css` (obligatorio, siempre primero)
2. Elegir módulos según necesidad
3. Verificar: solo 4 tamaños base + display especial
4. Verificar: sin valores hardcodeados (usar tokens)
5. Verificar: BEM en todas las clases
6. Test en móvil real
7. Lighthouse > 90

## Previsualización local

```bash
cd design-system
python3 -m http.server 8000
```

Después abrir en el navegador:
- `http://localhost:8000/` — index principal
- `http://localhost:8000/examples/ejemplo-modular.html`
- `http://localhost:8000/tests/demo-grid-system.html`
- `http://localhost:8000/tests/test-variables.html`

Alternativa más cómoda: extensión **Live Server** de VSCode — recarga automática al editar CSS.

## Estado y auditorías

Auditorías de abril 2026 en `docs/`:
- `audit-design-system-2026-04-07.md` — arquitectura, naming, tokens (72/100)
- `audit-accessibility-2026-04-07.md` — WCAG 2.1 AA sobre la paleta
- `audit-tech-debt-2026-04-07.md` — deuda priorizada y plan por fases
