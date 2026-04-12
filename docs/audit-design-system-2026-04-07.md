# Design System Audit — 2026-04-07

> **Estado 2026-04-12:** Puntuación original 72/100. Las deficiencias identificadas fueron resueltas en v3.0.0 (showcase, @layer, limpieza tokens, muerte legacy/boilerplate). Este documento es registro histórico.

Modo lectura. Ningún archivo del sistema fue modificado.

## Resumen

| Métrica | Valor | Lectura |
|---|---|---|
| Líneas CSS totales | 3.950 | Razonable para sistema personal completo |
| `components.css` | 1.543 | OK |
| `utilities.css` | 1.138 | **Sospechoso** — más que componentes |
| Selectores en `components.css` | 185 | Alto pero no alarmante |
| Hex hardcodeados fuera de `tokens.css` | **0** | ✅ excelente |
| `!important` en todo el CSS | **0** | ✅ excelente (contradice CHANGELOG v2.1.0 que lo mencionaba — la nota está desactualizada) |
| Selectores con prefijo `.c-` | **0** | ❌ el README promete `.c-btn` y `.c-card` como nuevo estándar — **no existen** |
| Referencias a tokens deprecated `--gray-1..5` | 55 (en 11 archivos) | Deuda activa |
| Referencias a tokens dimensionales hack `--space-60px/220px/250px/1600px` | 54 (en 7 archivos) | Deuda activa |
| Breakpoints hardcoded en `@media` | 24 | No usan `--bp-sm/md/lg/xl` que están definidos |

**Puntuación global: 72/100.** Arquitectura sólida, ejecución con grietas concretas y reparables.

## Hallazgos por severidad

### 🔴 Críticos (el sistema miente)

1. **README documenta una API que no existe.**
   El README promete: *"legacy sin prefijo — nuevo código usar `.c-btn`"*. Grep en todo `css/`: **cero** clases con prefijo `.c-`. Las únicas menciones a `.c-btn`/`.c-card` están en el propio README.
   - **Por qué duele:** quien lea el README (incluido tú dentro de 6 meses) escribirá HTML con clases inexistentes.
   - **Decisión a tomar:** o (a) borrar la promesa del README, o (b) crear realmente la capa `.c-*`. La opción (a) es honesta y barata; (b) es trabajo serio.

2. **Tokens dimensionales hack en producción.**
   `--space-60px`, `--space-220px`, `--space-250px`, `--space-1600px` con comentarios tipo *"~58px = φ² + 1"*. Usados 54 veces. Esto rompe el sistema áureo escalar (`--space-1..24`) introduciendo magnitudes específicas con nombres físicos. Es exactamente la deuda que un design system existe para prevenir.
   - **Recomendación:** mapear cada uso a la escala áurea más cercana (`--space-12`, `--space-16`, `--space-20`, `--space-24`). Si alguno realmente no encaja, ampliar la escala (`--space-32`, `--space-40`) en vez de nombrar por píxeles.

### 🟡 Mayores

3. **Tokens deprecated todavía referenciados.** `--gray-1..5` marcados como deprecated en enero 2025; aparecen 55 veces, **incluso en `index.html` y `components.css`**. Llevan 15 meses agonizando. O se ejecuta la migración o se quita el "DEPRECATED".

4. **Breakpoints duplicados.** `tokens.css` define `--bp-sm/md/lg/xl` (640/768/1024/1280px) pero las 24 reglas `@media` del sistema usan literales hardcoded. CSS no permite `var()` dentro de `@media (min-width:)` directamente — solución real: definir como `@custom-media` (PostCSS) **o** documentar honestamente que los breakpoints están duplicados y mantener sincronía manual. Hoy ni una cosa ni la otra.

5. **`utilities.css` (1138 líneas) más grande que `components.css`.** Probabilidad alta de helpers muertos. Necesita auditoría de uso real (grep contra `index.html` + ejemplos). Ahorro estimado: 30–50% del archivo.

6. **Convivencia legacy sin fecha de muerte.** `legacy/main-system.css` + `.archive-old-design-system/` + clases `.btn` sin prefijo. Ninguna decisión arquitectónica registrada. **Acción sugerida:** ADR corto fechando la muerte (skill `engineering:architecture`).

### 🟢 Menores

7. **CHANGELOG congelado.** Última entrada enero 2025. 15 meses de cambios sin registrar. Si no se mantiene, mejor borrarlo que mentir.

8. **`boilerplate/`** contiene copias paralelas con sus propias variables (`variables-core.css`) y sus propios `--gray-1..5`. Es un mini-fork del sistema. Decidir: ¿es una plantilla viva o basura arqueológica? Si es plantilla, debe importar el sistema, no duplicarlo.

9. **Tres archivos de test (`tests/demo-*.html`, `test-variables.html`)** sin un kitchen-sink unificado. Falta showcase canónico.

## Lo que está bien (no tocar)

- **Cero hex hardcodeados** fuera de `tokens.css`. Disciplina real.
- **Cero `!important`.** Mejor de lo que el propio CHANGELOG cree.
- **Sistema áureo en escala base** (`--space-1..24`) coherente con `--text-large/medium/small`.
- **Capa semántica de color** (`--color-text-primary`, `--color-surface-*`) bien resuelta.
- **3 tamaños tipográficos únicos** mantenidos como regla.
- **Importador único** (`design-system.css`) limpio.

## Acciones priorizadas (propuesta — no ejecutadas)

| # | Acción | Riesgo | Esfuerzo | Ganancia |
|---|---|---|---|---|
| 1 | Reconciliar README con realidad (borrar promesa `.c-*` o crearla) | Bajo | 15 min (a) / 4h (b) | Honestidad |
| 2 | Migrar 55 usos de `--gray-1..5` → escala `--color-gray-*` | Medio | 1h | Limpieza tokens |
| 3 | Mapear `--space-60/220/250/1600px` a escala áurea | Medio-alto | 2h + verificación visual | Coherencia matemática |
| 4 | Auditar `utilities.css` y borrar muertos | Bajo (con grep) | 1h | -30/50% del archivo |
| 5 | ADR de muerte de legacy + ejecutar | Bajo | 30 min ADR + 1h ejecución | Decisión registrada |
| 6 | Kitchen-sink showcase (canario visual) | Nulo (archivo nuevo) | 2h | Iteración sin miedo |
| 7 | Decidir destino de `boilerplate/` | Bajo | 30 min decisión | Menos confusión |
| 8 | Limpiar/cerrar CHANGELOG | Nulo | 15 min | Documentación honesta |

**Orden recomendado de ejecución:** 6 → 1 → 4 → 2 → 3 → 5 → 7 → 8.
El showcase primero porque es el canario que detecta regresiones visuales del resto.
