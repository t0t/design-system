# Accessibility Audit — Paleta — 2026-04-07

**Estándar:** WCAG 2.1 AA · **Modo:** lectura, sin modificar archivos.
**Alcance de este informe:** contraste de color (criterios 1.4.3 texto / 1.4.11 UI). El resto de WCAG (teclado, ARIA, focus, tamaño táctil) requiere auditar `index.html` y se cubrirá en una pasada posterior si así lo decides.

## Umbrales WCAG AA

- **Texto normal (<18pt):** ratio ≥ **4.5:1**
- **Texto grande (≥18pt o ≥14pt bold):** ratio ≥ **3:1**
- **Componentes UI / iconos / bordes:** ratio ≥ **3:1**

## Resumen ejecutivo

| | |
|---|---|
| Total combinaciones evaluadas | 64 (16 colores × 4 fondos) |
| Críticos (color usado como texto que no pasa AA) | **5** |
| Mayores (color de marca inusable como texto en fondo claro) | **3** |
| Bordes/UI inválidos sobre blanco | **6** |

**Veredicto:** la paleta es **visualmente brutal y conceptualmente coherente**, pero **funcionalmente inutilizable como texto en fondos claros** para la mitad de los colores. No es un defecto del sistema áureo — es un choque entre la firma cromática (CMY puros) y la legibilidad. La solución no es matar los colores, es **separar tokens decorativos de tokens textuales**.

## Hallazgos críticos (texto)

| # | Token | Sobre | Ratio | Necesario | Estado | Severidad |
|---|---|---|---|---|---|---|
| 1 | `--accent-error` (#ff1744) | white | **3.85:1** | 4.5 | ❌ FAIL | 🔴 Crítico — *es el color que indica errores; si el mensaje de error no se lee, falla doblemente* |
| 2 | `--accent-info` (#2196f3) | white | **3.12:1** | 4.5 | ❌ FAIL | 🔴 Crítico |
| 3 | `--color-yellow` (#FFFF00) | white | **1.07:1** | 4.5 | ❌ FAIL CATASTRÓFICO | 🔴 Crítico |
| 4 | `--color-cyan` (#00FFFF) | white | **1.25:1** | 4.5 | ❌ FAIL CATASTRÓFICO | 🔴 Crítico |
| 5 | `--color-magenta` (#FF00FF) | white | **3.14:1** | 4.5 | ❌ FAIL (pasa solo como texto grande) | 🟡 Mayor |

## Hallazgos mayores (UI / bordes / iconos)

Umbral 3:1. Los siguientes colores tampoco pasan ni siquiera como **borde o icono** sobre blanco:

| Token | Ratio sobre white | UI mínimo 3:1 |
|---|---|---|
| `--color-yellow` | 1.07 | ❌ |
| `--color-cyan` | 1.25 | ❌ |
| `--accent-secondary` (turquesa #00bfa6) | 2.33 | ❌ |
| `--accent-warning` (ámbar #ffb300) | 1.79 | ❌ |
| `--accent-info` | 3.12 | ✅ por los pelos |
| `--accent-error` | 3.85 | ✅ |

Significa: un botón amarillo con borde amarillo sobre blanco **es invisible para una persona con baja visión**.

## Lo que sí funciona (no tocar)

| Token | Sobre white | OK como texto |
|---|---|---|
| `--color-text-primary` (gray-900) | 17.93 | ✅ excelente |
| `--color-text-secondary` (gray-600) | 7.49 | ✅ |
| `--color-text-muted` (gray-500) | 4.54 | ✅ por los pelos — vigilar |
| `--accent-primary` (azul #0055ff) | 5.61 | ✅ |
| `--color-black` | 21 | ✅ máximo |

Y sobre fondo oscuro (`--color-gray-900` / `--color-black`):
- Yellow (16.7), Cyan (14.3), Magenta (5.72), Amber (9.99), Turquoise (7.69) → **todos pasan AA holgadamente**.

**Lectura clave:** tu paleta de marca está **diseñada para fondos oscuros**, no para fondos claros. Es coherente con la estética CMY/RGB de pantalla. El problema es que el sistema actualmente sirve `--color-surface-primary: white` como fondo por defecto.

## La causa raíz

`tokens.css` mezcla dos universos en el mismo namespace:

1. **Colores de marca** (`--color-yellow/cyan/magenta`) → decorativos, fondos, hero, ilustración, gestos. **Nunca texto pequeño.**
2. **Colores funcionales** (`--accent-error/info/warning`) → tienen que comunicar estado **legible**.

Hoy ambos viven al mismo nivel y nada impide usarlos como texto. Un tokens system maduro **encodifica el uso permitido en el nombre**.

## Recomendación arquitectónica (propuesta — no aplicada)

Renombrar/ampliar tokens para que el nombre prevenga el mal uso:

```css
/* MARCA — solo decoración, fondos, gestos. Prohibido texto <24px */
--brand-yellow: #FFFF00;
--brand-cyan:   #00FFFF;
--brand-magenta:#FF00FF;

/* TEXTO/UI — versiones AA-safe sobre fondo claro */
--accent-error-text:   #c00020;   /* darker red, ~6:1 sobre white */
--accent-info-text:    #0d5fb3;   /* darker blue, ~6:1 */
--accent-warning-text: #8a4d00;   /* darker amber, ~7:1 */
--accent-success-text: #0a6b5e;   /* darker turquoise, ~6:1 */

/* Versiones brillantes para iconos sobre fondo OSCURO o como FILL */
--accent-error-bright: #ff1744;
--accent-info-bright:  #2196f3;
/* etc. */
```

Y aliasing semántico:

```css
--color-status-error: var(--accent-error-text);   /* default sobre white */
@media (prefers-color-scheme: dark) {
  --color-status-error: var(--accent-error-bright);
}
```

Esto preserva la firma cromática (los CMY puros siguen ahí, intactos) y **añade una capa de uso seguro** para texto. No es destructivo.

## Acciones priorizadas

| # | Acción | Esfuerzo | Riesgo | Por qué duele si no |
|---|---|---|---|---|
| 1 | Crear `--accent-*-text` AA-safe para error/info/warning/success | 30 min | Nulo (tokens nuevos, no cambian existentes) | Mensajes de error ilegibles |
| 2 | Renombrar `--color-yellow/cyan/magenta` → `--brand-yellow/cyan/magenta` y documentar prohibición textual | 1h (incluye actualizar referencias) | Bajo si se hace con grep | Falsa sensación de poder usarlos como texto |
| 3 | Auditar `index.html` y `components.css` buscando uso textual de tokens-marca | 30 min | Nulo (solo lectura) | Detectar fallos actuales |
| 4 | Añadir nota visible en `tokens.css` sobre qué tokens son seguros para texto | 10 min | Nulo | Memoria a 6 meses |
| 5 | (Pendiente futuro) Auditoría WCAG completa: focus visible, ARIA, teclado, alt | 2-3h | Nulo | Otros 50% de WCAG no cubiertos aquí |

**Una observación incómoda:** `--color-text-muted` (gray-500) sobre white pasa por **4.54:1** — apenas 0.04 por encima del umbral. Cualquier antialiasing del navegador o sub-pixel rendering puede hacerlo fallar en la práctica. Considerar bajar a `gray-600` (7.49) para `text-muted` y reservar gray-500 para UI no-textual.

## Lo que este audit NO cubre todavía

- Estados de focus visible (2.4.7)
- Orden de tabulación (2.4.3)
- Alt text en imágenes (1.1.1)
- Labels en formularios (3.3.2)
- Targets táctiles ≥44×44px (2.5.5)
- Zoom 200% sin romper layout
- Estructura semántica (landmarks, headings)

Estos requieren auditar el HTML real, no solo los tokens. Es trabajo de una segunda pasada si te interesa.
