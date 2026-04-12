# Limpieza manual pendiente — comandos para tu Mac

> Los siguientes comandos requieren que tú los ejecutes en tu Terminal porque
> el sandbox de Claude no tiene permisos para borrar archivos del sistema.
> Cada bloque es independiente. Puedes ejecutarlos por separado.

## 1. Verificación previa (1 minuto, solo lectura)

Antes de borrar nada, comprobar que ningún proyecto del CEREBRO-DIGITAL referencia las carpetas que vamos a eliminar:

```bash
cd /Users/a01234/CEREBRO-DIGITAL
grep -r "design-system/legacy" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null
grep -r ".archive-old-design-system" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null
grep -r "design-system/boilerplate" . --include="*.html" --include="*.css" --include="*.js" 2>/dev/null
```

**Si los tres comandos devuelven vacío** (o solo cosas dentro del propio design-system), puedes proceder con seguridad.

**Si alguno devuelve algo**, copia el resultado y dímelo antes de borrar.

## 2. Eliminar lo muerto (3 comandos, ~45 MB recuperados)

```bash
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA/design-system

# 36 MB — node_modules de boilerplate (no debería estar versionado)
rm -rf boilerplate/node_modules

# 552 KB — archivo arqueológico
rm -rf .archive-old-design-system

# 128 KB — sistema antiguo deprecado (cero referencias)
rm -rf legacy
```

## 3. `boilerplate/` — DECISIÓN: mantener

Sergio inspeccionó `boilerplate/` (2026-04-08) y decidió conservarlo: "es limpio y bien diseñado". Solo se borra su `node_modules` (paso 2), no la plantilla.

Pendiente futuro (no urgente): refactorizar para que consuma `tokens.css` del sistema padre en vez de su copia divergente.

## 4. Verificación posterior

```bash
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA/design-system
du -sh .
ls -la
```

Antes: 63 MB. Después de pasos 2 y 3: ~2 MB.

## 5. Test visual final

```bash
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA/design-system
python3 -m http.server 8000
```

Abrir en el navegador y verificar que todo sigue como antes:
- `http://localhost:8000/showcase.html`
- `http://localhost:8000/`
- `http://localhost:8000/examples/ejemplo-modular.html`

Si algo se ve raro, restauras desde el backup:

```bash
cd /Users/a01234/CEREBRO-DIGITAL/2-FRAGUA
rm -rf design-system
mv design-system.backup-20260407-235319 design-system
```

(Pero no debería ser necesario — todo lo borrado fue verificado como muerto.)
