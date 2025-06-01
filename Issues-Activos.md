# Issues Activos - Servicio MercadoPago

## #66: Actualización de documentación y configuración de Jekyll para GitHub Pages
**Creado:** 2025-06-01T16:54:42+00:00

**Labels:** documentation, enhancement, dependencies

## Cambios verificables en el repositorio

### Cambios en la documentación
- Actualización del `CHANGELOG.md` con fechas y cambios verificables de los commits
- Actualización del `README.md` con referencias a fuentes de información
- Adición de notas sobre el revert de Java 24 a 21 ([commit 38563b8](https://github.com/UM-services/UM.tesoreria.mercadopago-service/commit/38563b8))

### Cambios en la configuración de GitHub Pages
- Adición de configuración de Ruby para Jekyll en el workflow ([commit 614309b](https://github.com/UM-services/UM.tesoreria.mercadopago-service/commit/614309b))
- Actualización del proceso de build de Jekyll
- Configuración de dependencias de Ruby a través de Gemfile

### Cambios en el workflow
- Modificación de `.github/workflows/pages.yml` para incluir:
  - Configuración de Ruby 3.2
  - Cache de Bundler
  - Actualización del proceso de build de Jekyll

### Commits relevantes
- [`614309b`](https://github.com/UM-services/UM.tesoreria.mercadopago-service/commit/614309b): Merge PR #64 (revertir actualización de Java)
- [`38563b8`](https://github.com/UM-services/UM.tesoreria.mercadopago-service/commit/38563b8): revert(java): revert Java version from 24 to 21
- [`5d1d49d`](https://github.com/UM-services/UM.tesoreria.mercadopago-service/commit/5d1d49d): Merge PR #62 (actualización de Java y dependencias)

### Notas
- Los cambios en la documentación reflejan únicamente información verificable de los commits y `pom.xml`
- No se asumen razones o impactos no documentados
- Las fechas y versiones provienen directamente de los commits y archivos de configuración

### Archivos modificados
- `.github/workflows/pages.yml`
- `docs/_config.yml`
- `docs/Gemfile`
- `docs/assets/css/custom.scss`
- `CHANGELOG.md`
- `README.md`
- `.gitignore`

### Labels sugeridos
- `documentation`
- `dependencies`
- `enhancement`

### Milestone
No se puede determinar del contexto actual si estos cambios pertenecen a algún milestone específico.

### Referencias
- Issue #63: Revertir actualización de Java a versión 24
- Issue #62: Actualización de versión de Java y dependencias principales
- Issue #61: Actualización de versión de Java y dependencias principales
- Issue #59: Mejora en la configuración de métodos de pago y cuotas 

---

## #65: Actualización de documentación y configuración de Jekyll para GitHub Pages
**Creado:** 2025-06-01T16:51:27+00:00

**Labels:** documentation, enhancement, dependencies

## Cambios verificables en el repositorio\n\n### Cambios en la documentación\n- Actualización del CHANGELOG.md con fechas y cambios verificables de los commits\n- Actualización del README.md con referencias a fuentes de información\n- Adición de notas sobre el revert de Java 24 a 21 (commit 38563b8)\n\n### Cambios en la configuración de GitHub Pages\n- Adición de configuración de Ruby para Jekyll en el workflow (commit 614309b)\n- Actualización del proceso de build de Jekyll\n- Configuración de dependencias de Ruby a través de Gemfile\n\n### Cambios en el workflow\n- Modificación de .github/workflows/pages.yml para incluir:\n  - Configuración de Ruby 3.2\n  - Cache de Bundler\n  - Actualización del proceso de build de Jekyll\n\n### Commits relevantes\n- 614309b: Merge PR #64 (revertir actualización de Java)\n- 38563b8: revert(java): revert Java version from 24 to 21\n- 5d1d49d: Merge PR #62 (actualización de Java y dependencias)\n\n### Notas\n- Los cambios en la documentación reflejan únicamente información verificable de los commits y pom.xml\n- No se asumen razones o impactos no documentados\n- Las fechas y versiones provienen directamente de los commits y archivos de configuración\n\n### Archivos modificados\n- .github/workflows/pages.yml\n- docs/_config.yml\n- docs/Gemfile\n- docs/assets/css/custom.scss\n- CHANGELOG.md\n- README.md\n- .gitignore\n\n### Labels sugeridos\n- documentation\n- dependencies\n- enhancement\n\n### Milestone\nNo se puede determinar del contexto actual si estos cambios pertenecen a algún milestone específico.\n\n### Referencias\n- Issue #63: Revertir actualización de Java a versión 24\n- Issue #62: Actualización de versión de Java y dependencias principales\n- Issue #61: Actualización de versión de Java y dependencias principales\n- Issue #59: Mejora en la configuración de métodos de pago y cuotas

---

