# Issues Activos - Servicio MercadoPago

## #63: Revertir actualización de Java a versión 24
**Creado:** 2025-06-01T15:34:50+00:00

**Labels:** documentation, dependencies, ci

# Discrepancia en versión de Java

## Estado actual

### Configuración
- pom.xml: java.version=21
- Dockerfile: eclipse-temurin:21-jre-alpine
- Dockerfile.local: maven:3-eclipse-temurin-21-alpine
- maven.yml: java-version: '21'

### Documentación
- README.md: Java 24 (incorrecto)
- CHANGELOG.md: entrada sobre Java 24 (02d7435)

## Commits
- 02d7435: build(java): update Java version to 24
- 5d1d49d: Merge #62

## Acciones
1. Confirmar versión correcta de Java
2. Corregir documentación
3. Actualizar CHANGELOG

## Referencias
- Commit: 02d7435
- PR: #62 

---

