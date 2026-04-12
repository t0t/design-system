# ADR 0001 — Eliminación de `legacy/` y `.archive-old-design-system/`

**Fecha:** 2026-04-07
**Estado:** Aceptado, pendiente de ejecución manual por el propietario
**Decisor:** Sergio Forés

## Contexto

El design-system arrastra dos directorios sin uso en código:

1. **`legacy/main-system.css`** y archivos asociados (`sergio-interactions.js`, `validate-claude-compliance.js`). Documentado como deprecado en enero 2025. Tamaño: ~128 KB.
2. **`.archive-old-design-system/`** — copia completa del sistema en versión anterior, conservada como backup local. Tamaño: ~552 KB.

Verificación con `grep` recursivo en el árbol del design-system (excluyendo `node_modules` y los propios archivos legacy/archive):

- **`legacy/main-system.css` no aparece referenciado por ningún `<link>`, `@import` o `<script>` en `index.html`, `showcase.html`, `examples/`, `tests/` ni en ningún CSS del sistema.**
- **`.archive-old-design-system/` no aparece referenciado por ningún archivo en producción.**

Las únicas menciones a estos directorios están en:
- Auditorías de abril 2026 (`docs/audit-*.md`) — descriptivas, no carga real.
- `legacy/README.md` — autoreferencial.
- `README.md` raíz (sección "Migración desde legacy") — consejo histórico, no import activo.
- `CHANGELOG.md` — entrada de Fase 3 mencionando esta limpieza.

## Decisión

**Eliminar** ambos directorios del árbol del design-system:

```
design-system/legacy/
design-system/.archive-old-design-system/
```

Y eliminar la sección "Migración desde legacy" de `README.md`, ya que pierde sentido cuando el directorio referenciado deja de existir.

**Antes de borrar:**
- El backup completo del sistema en `2-FRAGUA/design-system.backup-20260407-235319/` contiene ambos directorios. Si se necesita recuperar algo, está ahí.
- Si el proyecto está bajo control de versiones (git), también vive en el historial.

## Justificación

1. **Cero impacto en producción.** Ningún archivo activo depende de ellos.
2. **Reducción de ruido cognitivo.** Cada vez que se abre el directorio, ambos confunden sobre qué es vivo y qué es muerto.
3. **Reducción de superficie de búsqueda.** Greps y auditorías futuras dejan de tener falsos positivos.
4. **Memoria histórica preservada en otros lugares:** backup local + git + audits que documentan que existieron.

## Consecuencias

**Positivas:**
- Estructura del directorio más limpia (~680 KB recuperados, +cognitive overhead)
- Auditorías futuras más rápidas y precisas
- README más coherente (sin secciones huérfanas)

**Negativas / a vigilar:**
- Si en algún momento se descubre que algún archivo externo al design-system (por ejemplo, un proyecto antiguo en otro directorio del CEREBRO-DIGITAL) cargaba `legacy/main-system.css` por ruta absoluta, ese proyecto se romperá.
  - **Mitigación:** búsqueda previa recomendada (ver "Comandos de ejecución" más abajo).
- Pérdida de consulta rápida del estilo antiguo. Mitigada por el backup.

## Comandos de ejecución (manuales)

Ejecutar desde el Mac del propietario (no desde el sandbox de Claude):

```bash
# 1. Verificación previa: ¿algún proyecto del CEREBRO-DIGITAL referencia legacy?
cd /Users/a01234/CEREBRO-DIGITAL
grep -r "design-system/legacy" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null
grep -r ".archive-old-design-system" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null

# Si los dos comandos NO devuelven nada (excepto los del propio design-system), seguir.
# Si devuelven algo, NO borrar — investigar primero.

# 2. Borrar los directorios
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA/design-system
rm -rf legacy/
rm -rf .archive-old-design-system/

# 3. Verificar tamaño recuperado
du -sh .
```

## Acciones de seguimiento (Claude las hará automáticamente tras tu confirmación)

- [ ] Eliminar sección "Migración desde legacy" de `README.md`
- [ ] Añadir entrada al `CHANGELOG.md` documentando la fecha real de ejecución
- [ ] Marcar este ADR como "Ejecutado" con la fecha
