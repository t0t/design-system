# Previsualización local y medición de rendimiento

## Arrancar el servidor

Desde la raíz del design-system:

```bash
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA/design-system
python3 -m http.server 8000
```

Parar el servidor: `Ctrl+C`.

Alternativas más cómodas:
- **Live Server** (extensión VSCode) — recarga automática al editar CSS.
- **`npx serve .`** si tienes Node instalado.

## Rutas para abrir

| URL | Qué es |
|---|---|
| `http://localhost:8000/showcase.html` | **Kitchen sink — canario visual del sistema.** Abrir primero. |
| `http://localhost:8000/` | `index.html` — página principal del sitio de Sergio |
| `http://localhost:8000/examples/ejemplo-modular.html` | Ejemplo de uso modular |
| `http://localhost:8000/tests/demo-grid-system.html` | Demo del grid |
| `http://localhost:8000/tests/test-variables.html` | Test de variables CSS |

## Lighthouse — baseline de rendimiento

El README del sistema pide Lighthouse > 90. Para medirlo:

### Opción 1 — Chrome DevTools (manual, 30 seg)

1. Abrir la URL en Chrome
2. `Cmd + Option + I` → pestaña **Lighthouse**
3. Marcar: Performance, Accessibility, Best Practices, SEO
4. Modo: Desktop o Mobile (probar ambos)
5. **Analyze page load**

Guardar el resultado con **Export → Save as HTML** en `docs/lighthouse/`.

### Opción 2 — CLI (reproducible)

```bash
# Instalar una vez
npm install -g lighthouse

# Medir showcase
lighthouse http://localhost:8000/showcase.html \
  --output html \
  --output-path docs/lighthouse/showcase-$(date +%Y%m%d).html \
  --chrome-flags="--headless"

# Medir index principal
lighthouse http://localhost:8000/ \
  --output html \
  --output-path docs/lighthouse/index-$(date +%Y%m%d).html \
  --chrome-flags="--headless"
```

### Qué apuntar como baseline

Crear `docs/lighthouse/baseline.md` y registrar:

```
Fecha: 2026-04-XX
Página: showcase.html
  Performance:    XX
  Accessibility:  XX  ← el que más vigilar
  Best Practices: XX
  SEO:            XX
```

Repetir la medición tras cada fase del plan y comparar. Si **Accessibility** sube, la Fase 2 funcionó. Si **Performance** no empeora, la Fase 3 (limpieza de `utilities.css`) fue beneficiosa.

## Uso del showcase como canario

**Flujo recomendado antes de cualquier cambio en el CSS:**

1. Arrancar `python3 -m http.server 8000`
2. Abrir `showcase.html`
3. Captura de pantalla del estado actual
4. Aplicar el cambio
5. Recargar (`Cmd+R`)
6. Comparar con la captura anterior
7. Si **algo se ve distinto y no era lo esperado**, el cambio introdujo regresión → revertir

El showcase expone:
- Los 3 tamaños tipográficos
- Los 5 colores de marca (sobre blanco Y sobre negro)
- Los 10 niveles de gris
- Los 5 colores de acento funcional con aviso de contraste
- La escala de espaciado completa como barras visuales
- Botones en todas sus variantes
- Cards en estado normal y warning
- Sombras y radios

Si un cambio en tokens rompe, por ejemplo, el botón primario, aquí se ve al instante.
