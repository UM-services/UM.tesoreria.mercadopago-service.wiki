# Issues Activos - Servicio MercadoPago

## #63: Revertir actualización de Java a versión 24
**Creado:** 2025-06-01T15:34:50+00:00

**Labels:** documentation, dependencies, ci

## Cambios detectados en el código\n\nSe detectó una discrepancia entre la versión de Java en el código y la documentación:\n\n### Cambios en archivos de configuración\n- En pom.xml: java.version está establecido en 21\n- En Dockerfile: usa eclipse-temurin:21-jre-alpine\n- En Dockerfile.local: usa maven:3-eclipse-temurin-21-alpine\n- En .github/workflows/maven.yml: configuración para JDK 21\n\n### Cambios en documentación\n- README.md: referencias a Java 24 (incorrecto)\n- CHANGELOG.md: entrada sobre actualización a Java 24 (commit 02d7435)\n\n### Commits relevantes\n- 02d7435: build(java): update Java version to 24 and related dependencies\n- 5d1d49d: Merge pull request #62\n\n### Notas\n- No se puede determinar la razón del cambio a Java 24 ni su reversión\n- No se puede determinar el impacto de estos cambios en el entorno de producción\n- Se requiere verificar si hay dependencias que requieran específicamente Java 24\n\n### Acciones necesarias\n1. Verificar la versión correcta de Java a utilizar\n2. Alinear la documentación con la configuración real\n3. Actualizar el CHANGELOG según corresponda\n\n### Labels sugeridos\n- dependencies\n- documentation\n- ci\n\n### Referencias\n- Commit: 02d7435\n- PR: #62

---

