# Issues Activos - Servicio MercadoPago

## #68: Solución: error de tema personalizado en GitHub Pages y build manual de Jekyll
**Creado:** 2025-06-01T18:12:35+00:00

**Labels:** bug, documentation, enhancement, ci

## Problema resuelto: Error de tema personalizado en GitHub Pages

### Descripción
Se actualizó el workflow de GitHub Actions para construir el sitio Jekyll manualmente usando Ruby y las dependencias del Gemfile, en lugar de usar el action `actions/jekyll-build-pages@v1`. Esto soluciona el error de "The just-the-docs theme could not be found" y permite usar temas personalizados en la documentación generada automáticamente.

### Cambios realizados
- Se eliminó el paso que usaba `actions/jekyll-build-pages@v1`.
- Se agregó un paso para instalar dependencias Ruby y construir el sitio Jekyll manualmente.
- Se sube el contenido de `docs/_site` como artifact para GitHub Pages.

### Resultado esperado
- El workflow ahora genera y publica correctamente la documentación en GitHub Pages usando el tema personalizado `just-the-docs`.
- No se requiere intervención manual para el build o despliegue.

### Archivos modificados
- `.github/workflows/pages.yml`

### Labels sugeridos
- ci
- documentation
- bug
- enhancement 

---

