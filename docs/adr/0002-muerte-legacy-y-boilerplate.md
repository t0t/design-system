# ADR-0002: Muerte de legacy/ y boilerplate/

**Fecha:** 2026-04-12
**Estado:** Ejecutado (2026-04-12)
**Decisor:** Sergio Fores
**Antecedente:** ADR-0001 ya identificaba legacy/ como eliminable. Este ADR extiende la sentencia a boilerplate/ y cierra ambos de una vez.

## Contexto

Dos directorios muertos que siguen ocupando espacio y generando ruido:

**legacy/** -- Sistema CSS monolitico anterior (main-system.css, 57.7 KB + 2 scripts JS). Deprecado desde enero 2025. Su propio README lo dice: "no usar en nuevos proyectos". Cero archivos del design-system actual lo referencian. El sistema modular (tokens.css + typography + layout + components + utilities) lo reemplaza completamente.

**boilerplate/** -- Mini-fork del design-system con vida propia. Tiene su propio `variables-core.css` con `--gray-1` a `--gray-5` (deprecados en el sistema padre), su propio `--color-red: #FF0000` (el sistema padre usa `--color-magenta`), su propio `package.json`, sus propios `node_modules` (36 MB), y un `index.html` que carga CSS inline con un sistema de 5 variables (`--u`, `--r`, `--hue`, `--sat`, `--flow`) que no existe en el design-system consolidado. No importa `tokens.css` del sistema padre. Es una fuente de verdad paralela que ya divergio.

El design-system acaba de consolidarse: tokens unificados, utilities limpiados, showcase completo con 28 secciones. Mantener estos dos directorios es mantener dos cadaveres en la casa nueva.

## Decision

- **legacy/** -- Eliminar. El sistema modular lo reemplaza sin residuo. Cero dependencias rotas.
- **boilerplate/** -- Eliminar. Era un fork que duplicaba variables y no importaba el sistema. Si en el futuro se necesita un starter template, se crea uno nuevo que haga `@import` de `tokens.css` y use la arquitectura real, no una copia divergente.

## Consecuencias

**Se gana:**
- Una sola fuente de verdad para tokens, variables y componentes.
- ~37 MB menos en disco (36 MB de node_modules de boilerplate + ~700 KB de archivos legacy).
- Greps y auditorias futuras sin falsos positivos de archivos muertos.
- Eliminacion del riesgo de que alguien (o un agente IA) tome las variables de boilerplate como las canonicas.

**Se pierde:**
- El script `generate-icons.js` de boilerplate (si se necesita, se recupera del historial).
- La plantilla HTML de boilerplate como punto de partida rapido. En la practica, copiar `showcase.html` + `css/` del sistema consolidado es mejor punto de partida que una plantilla desincronizada.

**Si alguien necesita el codigo antiguo:** esta en el historial de git y en el backup local `2-FRAGUA/design-system.backup-20260407-235319/`.

## Ejecucion

**Fecha de muerte: 2026-04-12** (ejecutado anticipadamente — grep confirmó cero dependencias externas).

**Paso 1 -- Grep en todo el vault por referencias:**

```bash
cd /Users/a01234/CEREBRO-DIGITAL
grep -r "design-system/legacy" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null
grep -r "design-system/boilerplate" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null
grep -r "variables-core.css" . --include="*.html" --include="*.css" 2>/dev/null
```

Si devuelven algo fuera de los propios directorios condenados, investigar antes de borrar.

**Paso 2 -- Eliminar ambos directorios:**

```bash
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA/design-system
rm -rf legacy/
rm -rf boilerplate/
```

**Paso 3 -- Actualizar documentacion:**
- Eliminar menciones a legacy/ y boilerplate/ en `README.md` del design-system.
- Eliminar o archivar `docs/decision-pendiente-boilerplate.md` (la decision ya esta tomada aqui).
- Marcar ADR-0001 como ejecutado si legacy/ cae en este mismo acto.
- Entrada en `CHANGELOG.md` con la fecha real de ejecucion.
