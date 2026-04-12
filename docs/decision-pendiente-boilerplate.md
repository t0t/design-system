# Decisión pendiente — Destino de `boilerplate/`

**Estado:** abierto, requiere decisión del propietario
**Fecha de planteamiento:** 2026-04-07

## Qué es `boilerplate/`

Subdirectorio dentro del design-system que contiene una **plantilla completa de proyecto web** lista para usar como punto de partida. Incluye:

```
boilerplate/
├── README.md            ← documenta "paleta sagrada" + reglas
├── package.json         ← Node project propio
├── package-lock.json
├── node_modules/        ← 36 MB (a borrar manualmente con rm -rf)
├── index.html           ← versión "current" de la plantilla
├── index-old-version.html
├── css/
│   ├── tokens.css       ← copia divergente del sistema
│   ├── variables-core.css   ← variables propias adicionales
│   ├── utilities.css    ← copia
│   ├── icons.css
│   └── ...
├── js/
├── assets/
├── scripts/
├── docs/
├── generate-icons.js    ← script Node para generar iconos
└── extract-lucide-icons.js
```

## El problema

`boilerplate/` **no consume** los CSS del sistema padre (`design-system/css/*.css`). Tiene **sus propias copias** divergentes:

- `boilerplate/css/tokens.css` — paralela a `design-system/css/tokens.css`, pueden divergir
- `boilerplate/css/variables-core.css` — variables que no existen en el sistema padre
- `boilerplate/css/utilities.css` — otra copia

Resultado: **dos fuentes de verdad** para los mismos tokens. Cuando se actualiza una, la otra queda atrás. La paleta del README de boilerplate menciona `--color-red: #FF0000` que **no existe** en el `tokens.css` actual del sistema (que usa `--color-magenta` en su lugar). Ya están desincronizados.

Además, `boilerplate/` introduce dependencias Node (`lucide` para iconos, scripts de extracción) que el sistema padre vanilla no necesita.

## Las tres opciones

### Opción A — Eliminar `boilerplate/` completo

**Pros:**
- Una sola fuente de verdad. Punto.
- −36 MB de `node_modules` versionados.
- −~600 KB de CSS/JS/HTML duplicado.
- Menos confusión sobre qué es vivo y qué es plantilla.

**Contras:**
- Pierdes el script de generación de iconos (`generate-icons.js`) si lo usabas.
- Si en algún momento usabas `boilerplate/index.html` como punto de partida real para nuevos proyectos, ya no lo tendrás.

**Pregunta clave:** ¿has usado `boilerplate/` para iniciar algún proyecto en los últimos 6 meses?
- Si **no** → Opción A es la correcta.
- Si **sí** → opciones B o C.

### Opción B — Refactor: que `boilerplate/` consuma el sistema padre

**Pros:**
- Boilerplate sigue existiendo como punto de partida útil.
- Una sola fuente de verdad: el sistema padre.

**Cómo:**
1. Borrar `boilerplate/css/tokens.css`, `variables-core.css`, `utilities.css`
2. Cambiar el `<link>` de `boilerplate/index.html` para apuntar a `../css/design-system.css`
3. Ajustar el README de boilerplate para reflejar el nuevo flujo

**Contras:**
- 1–2 horas de trabajo.
- Hay que verificar que ninguna variable que `boilerplate` usa se queda huérfana al borrar las copias.

**Cuándo elegirla:** cuando boilerplate sirve a un propósito real (iniciar proyectos) pero la duplicación es un problema.

### Opción C — Sacar `boilerplate/` del design-system

Mover `boilerplate/` a otra ubicación del CEREBRO-DIGITAL como proyecto independiente:

```
2-FRAGUA/design-system/      ← solo el sistema (CSS + JS + showcase)
2-FRAGUA/web-boilerplate/    ← la plantilla, separada
```

**Pros:**
- Cada cosa en su sitio. El design-system es solo el sistema; el boilerplate es un proyecto.
- Boilerplate puede consumir el design-system como dependencia (vía import relativo o symlink).

**Contras:**
- Reorganización de carpeta.
- Si Sergio tiene marcadores o memoria muscular sobre rutas, hay que actualizar.

**Cuándo elegirla:** la más limpia arquitectónicamente, pero la que más mueve cosas de sitio.

## Mi recomendación

**Opción A (eliminar)** salvo que hayas usado `boilerplate/` activamente en los últimos 6 meses. Justificación:

1. Llevas 15 meses sin tocar el CHANGELOG. Probablemente tampoco has tocado boilerplate en serio.
2. Cuando necesites un punto de partida para un nuevo proyecto, es más rápido copiar `index.html` + `showcase.html` + la carpeta `css/` del propio sistema, que mantener una plantilla separada que se desincroniza.
3. La duplicación ya **está causando deuda real** (la "paleta sagrada" del README de boilerplate tiene `--color-red` que no existe en el sistema padre).

Si la respuesta es "sí, lo uso", entonces **Opción B**, no C. La C es más limpia pero requiere más reorganización mental.

## Tu decisión

Marca una:

- [ ] **A** — eliminar boilerplate completo
- [ ] **B** — refactor para que consuma el sistema padre
- [ ] **C** — mover fuera del design-system
- [ ] **Esperar** — no decidir ahora, dejar como está

Una vez decidas, ejecuto los comandos correspondientes (con verificaciones previas y backup).
