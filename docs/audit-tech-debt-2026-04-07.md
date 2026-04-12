# Tech Debt Audit — Design System — 2026-04-07

> **Estado 2026-04-12:** Toda la deuda ejecutable fue resuelta en v3.0.0. legacy/, boilerplate/, .archive/ eliminados. --gray-1..5 y --space-*px eliminados. utilities.css limpio. Este documento es registro histórico del estado pre-consolidación.

Modo lectura. Ningún archivo del sistema fue modificado. Priorización: `(Impact + Risk) × (6 − Effort)`, escala 1–5.

## Inventario de deuda

### Code debt

| # | Item | I | R | E | Prio | Notas |
|---|---|---|---|---|---|---|
| C1 | `--gray-1..5` deprecated pero 55 refs activas en 11 archivos (incluye `index.html` y `components.css`) | 3 | 3 | 2 | **24** | Migración mecánica con sed + revisión visual |
| C2 | Tokens dimensionales pixel-nombrados `--space-60px/220px/250px/1600px` (54 usos) rompen la escala áurea | 4 | 3 | 4 | **14** | Requiere decidir mapeo por token y verificar visualmente cada uso |
| C3 | `utilities.css` (1138 líneas) inflado; previsible 30–50% helpers muertos | 3 | 2 | 2 | **20** | Grep de uso real contra HTML + borrar |
| C4 | `@media` con 24 breakpoints hardcoded ignorando `--bp-sm/md/lg/xl` definidos en tokens | 2 | 2 | 3 | **12** | CSS nativo no permite `var()` en media queries → decisión: PostCSS custom-media o documentar dualidad |
| C5 | Clases `.c-*` prometidas en README, **inexistentes** en CSS | 4 | 4 | 1 | **40** | O se borra la promesa (15 min) o se implementa capa (4h) |

### Architecture debt

| # | Item | I | R | E | Prio | Notas |
|---|---|---|---|---|---|---|
| A1 | `boilerplate/` es mini-fork con sus propias `variables-core.css`, `tokens.css`, `utilities.css` (y 36MB de `node_modules` versionado) | 4 | 4 | 3 | **24** | Decidir: ¿plantilla viva o basura? Si plantilla, debe *consumir* el sistema, no duplicarlo. Si basura, borrar |
| A2 | `legacy/main-system.css` deprecado sin fecha de muerte | 3 | 2 | 2 | **20** | ADR corto + eliminación |
| A3 | `.archive-old-design-system/` (552KB) conservado sin justificación documentada | 1 | 1 | 1 | **10** | Mover a git history y borrar del árbol |
| A4 | Separación no existe entre tokens **decorativos de marca** y tokens **funcionales texto-seguros** (ver audit-accessibility) | 5 | 5 | 2 | **40** | Refactor de tokens, no destructivo |

### Test debt

| # | Item | I | R | E | Prio | Notas |
|---|---|---|---|---|---|---|
| T1 | `tests/` son 3 demos HTML, no pruebas reales; no hay regresión visual ni snapshots | 3 | 2 | 4 | **10** | Para sistema personal, aceptable. Mínimo: showcase unificado como canario |
| T2 | Sin Lighthouse baseline registrado (README pide >90 pero no hay medición) | 2 | 2 | 2 | **16** | 10 min: correr Lighthouse y guardar baseline |

### Dependency debt

| # | Item | I | R | E | Prio | Notas |
|---|---|---|---|---|---|---|
| D1 | `boilerplate/node_modules` versionado en el árbol (36MB) | 3 | 3 | 1 | **30** | Añadir a `.gitignore` y borrar del directorio. Ahorro inmediato: 36MB |
| D2 | Sin `package.json` en la raíz — dependencias (Futura, Lucide icons) sin declarar | 2 | 1 | 2 | **12** | Opcional para sistema vanilla |

### Documentation debt

| # | Item | I | R | E | Prio | Notas |
|---|---|---|---|---|---|---|
| Doc1 | README promete API inexistente (`.c-btn`, `.c-card`) | 5 | 3 | 1 | **40** | Cubierto por C5 — misma acción |
| Doc2 | CHANGELOG congelado desde enero 2025; menciona `!important` que ya no existe | 2 | 2 | 1 | **20** | O se mantiene vivo o se elimina |
| Doc3 | No existe showcase/kitchen-sink unificado | 4 | 2 | 3 | **18** | Archivo nuevo, sin riesgo de regresión |
| Doc4 | Falta ADR de decisiones históricas (por qué CMY puro, por qué 3 tamaños, por qué escala áurea) | 2 | 1 | 2 | **12** | Conservar memoria a 6 meses |
| Doc5 | `docs/uxpin.md` sin contexto — ¿qué integra con UXPin? | 1 | 1 | 1 | **10** | Leer y decidir si vive |

### Infrastructure debt

| # | Item | I | R | E | Prio | Notas |
|---|---|---|---|---|---|---|
| I1 | Sin servidor local documentado para desarrollo (README no menciona cómo previsualizar) | 2 | 1 | 1 | **15** | 2 líneas en README + opcional script |
| I2 | Sin pipeline de build/minificación → 3950 líneas CSS servidas en crudo | 2 | 2 | 3 | **12** | Aceptable para personal; opcional `cssnano` o similar |

## Ranking consolidado (top 10)

| Prio | # | Acción | Esfuerzo |
|---|---|---|---|
| **40** | C5 / Doc1 | Reconciliar README con realidad (borrar promesa `.c-*` o implementarla) | 15 min / 4h |
| **40** | A4 | Separar tokens de marca vs. funcionales texto-seguros (ver audit-accessibility) | 1h |
| **30** | D1 | Borrar `boilerplate/node_modules` + añadir `.gitignore` | 10 min |
| **24** | C1 | Migrar 55 usos de `--gray-1..5` → `--color-gray-*` | 1h |
| **24** | A1 | Decidir destino de `boilerplate/` (consumir o borrar) | 30 min decisión + ejecución |
| **20** | C3 | Auditar y limpiar `utilities.css` | 1h |
| **20** | A2 | ADR muerte de `legacy/main-system.css` + eliminar | 30 min ADR + 15 min rm |
| **20** | Doc2 | Cerrar o reanimar CHANGELOG | 15 min |
| **18** | Doc3 | Showcase/kitchen-sink unificado | 2h |
| **16** | T2 | Lighthouse baseline | 10 min |

## Plan de ejecución por fases (propuesta)

**Fase 0 — limpieza rápida sin riesgo (1h total)**
- D1: borrar `node_modules` versionado (−36MB)
- Doc1/C5: borrar promesa `.c-*` del README (decisión honesta, la capa no existe)
- Doc2: cerrar CHANGELOG con entrada de abril 2026 o eliminarlo
- I1: añadir sección "Preview local" al README

**Fase 1 — canario visual (2h)**
- Doc3: construir `showcase.html` con todos los tokens y componentes aislados
- T2: Lighthouse baseline contra showcase y guardar score

**Fase 2 — deuda de tokens (3h)**
- A4 + accesibilidad: crear capa `--brand-*` + `--accent-*-text` AA-safe (no destructivo)
- C1: migrar `--gray-1..5` a `--color-gray-*` (mecánico, verificar con showcase)

**Fase 3 — limpieza estructural (2h)**
- A2: ADR + eliminar `legacy/`
- A3: eliminar `.archive-old-design-system/`
- C3: podar `utilities.css`
- A1: decidir `boilerplate/`

**Fase 4 — escala áurea (3h, más delicado)**
- C2: mapear `--space-60px/220px/250px/1600px` a escala áurea, uno por uno, verificando visualmente en el showcase

**Total estimado:** ~11h repartibles en sesiones de 1–3h. Cada fase es independiente y reversible.

## Lo que NO es deuda (no tocar)

- Sistema áureo base (`--space-1..24`, `--text-large/medium/small`)
- Capa semántica de color (`--color-text-primary`, `--color-surface-*`)
- Importador único (`design-system.css`)
- Disciplina de cero hex hardcodeados y cero `!important`
- BEM consistente
- `pageheader--dynamic` con scroll inversion (logro real de v2.1)
