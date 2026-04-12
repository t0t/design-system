# Auditoría de código muerto en `utilities.css` — 2026-04-07

## Método

1. Extraer todas las clases definidas en `css/utilities.css` (156 clases)
2. Buscar cada nombre de clase como token aislado en **todos** los archivos `.html`, `.js` y `.css` del sistema
3. Excluir `node_modules/`, `legacy/`, `.archive-old-design-system/`, `boilerplate/`
4. Marcar como "muerta" cualquier clase sin ninguna ocurrencia

## Resultado

| Métrica | Valor |
|---|---|
| Clases definidas | 156 |
| Clases con al menos 1 referencia | 88 |
| Clases sin ninguna referencia (candidatas a borrar) | **68 (44%)** |

## Las 68 clases muertas

### Grupo 1 — Helpers atómicos de margen/padding (40 clases)

Mini-escala de spacing 0/1/2/3 que nadie usa. El sistema ya tiene `--space-1..24` como tokens y nadie ha adoptado estos atajos.

```
.m1   .m2   .m3
.mb2
.ml0  .ml1  .ml2  .ml-auto
.mr0  .mr1  .mr2  .mr-auto
.mt0  .mt1  .mt2
.mx0  .mx1  .mx2  .mx-auto
.my0  .my1  .my2
.p1   .p2
.pb0  .pb1
.pl0  .pl1  .pl2
.pr0  .pr1  .pr2
.pt0  .pt1
.px0  .px1  .px2
.py0  .py1  .py2
```

**Recomendación:** borrar todo el grupo. Si en el futuro quieres helpers atómicos, mejor usar Tailwind o un set generado proceduralmente, no este parche manual.

### Grupo 2 — Componentes fantasma (showcase antiguo, 21 clases)

Componentes que vivían en una página de showcase anterior (probablemente borrada). Quedaron sus estilos huérfanos.

```
.breakpoints-showcase
.color-palette
.color-palette__group
.color-palette__items
.color-palette__title
.color-swatch__color
.color-swatch__info
.color-swatch__name
.color-swatch__value
.detail-space-demo
.essence-space-demo
.section-description-grid
.section-title-grid
.sistema-item
.sistema-svg
.sistema-text
.spacing-example-content
.spacing-example-content-inner
.spacing-example-section
.typography-group--highlighted
```

**Nota importante:** mi nuevo `showcase.html` define sus propias clases con nombres distintos (`.swatch`, `.swatch__color`, etc.) precisamente para no chocar con estas. Borrarlas no afecta al showcase nuevo.

**Recomendación:** borrar todas.

### Grupo 3 — Features ghost (6 clases)

Componente "features" entero sin uso:

```
.features__content
.features__cta
.features__image
.features__list
.features__list-content
.features__list-item
.features__text
```

**Recomendación:** borrar. Si en algún momento se usó, ya no.

### Grupo 4 — Huérfano suelto (1 clase)

```
.notification--warning
```

Modificador BEM sin clase base `.notification` definida. Roto desde el inicio.

**Recomendación:** borrar.

## Estimación de impacto

- **Líneas a eliminar:** estimado entre 350 y 500 líneas (de las 1138 actuales)
- **Reducción de `utilities.css`:** ~30–45%
- **Reducción de CSS total servido:** ~10–13%
- **Riesgo visual:** **cero**, porque ninguna de estas clases está siendo aplicada en ningún sitio. Es código que el navegador parsea y descarta.

## Procedimiento seguro de eliminación (Fase 3b)

**No automatizado.** Sugerido a hacer en una pasada dedicada con verificación visual:

1. Backup del archivo: `cp css/utilities.css css/utilities.css.pre-cleanup`
2. Para cada grupo (1, 2, 3, 4), eliminar las reglas correspondientes en una commit separada
3. Tras cada grupo:
   - Recargar `showcase.html` y `index.html` en el navegador
   - Comparación visual contra captura previa
4. Si algo se ve distinto, revertir el grupo y investigar (probable falso negativo de la auditoría — alguna clase añadida desde JS dinámicamente)
5. Ejecutar Lighthouse antes y después para confirmar mejora de Performance

## Casos a vigilar (falsos positivos potenciales)

Aunque el grep es exhaustivo, podría haber:
- **Clases añadidas desde JS** vía `classList.add('foo')` con `'foo'` armado por concatenación. El grep las habría visto como string literal, pero si el código construye el nombre `'m' + i` no.
- **Clases referenciadas por URL** desde el navegador (anclas `#section-title-grid`). Improbable.
- **Dependencias externas** (proyectos en otros directorios del CEREBRO-DIGITAL que carguen `utilities.css`). Verificar con grep antes:
  ```bash
  cd /Users/a01234/CEREBRO-DIGITAL
  grep -r "design-system/css/utilities" . --include="*.html" --include="*.js" 2>/dev/null
  ```

Si todo eso da limpio, la limpieza es segura.
