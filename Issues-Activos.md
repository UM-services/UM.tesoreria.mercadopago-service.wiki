# Issues Activos - Servicio MercadoPago

## #63: Revertir actualización de Java a versión 24
**Creado:** 2025-06-01T15:34:50+00:00

**Labels:** documentation, dependencies, ci

Discrepancia en versión de Java\n\nEstado actual\n\nConfiguración\n- pom.xml: java.version=21\n- Dockerfile: eclipse-temurin:21-jre-alpine\n- Dockerfile.local: maven:3-eclipse-temurin-21-alpine\n- maven.yml: java-version: '21'\n\nDocumentación\n- README.md: Java 24 (incorrecto)\n- CHANGELOG.md: entrada sobre Java 24 (02d7435)\n\nCommits\n- 02d7435: build(java): update Java version to 24\n- 5d1d49d: Merge #62\n\nAcciones\n1. Confirmar versión correcta de Java\n2. Corregir documentación\n3. Actualizar CHANGELOG\n\nReferencias\n- Commit: 02d7435\n- PR: #62

---

