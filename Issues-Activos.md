# Issues Activos - Servicio MercadoPago

## #72: Refactorización de CI/CD y Sistema de Documentación
**Creado:** 2025-07-20T23:14:35+00:00

**Labels:** documentation, dependencies, ci, refactor

### Descripción

Se ha realizado una refactorización integral del sistema de CI/CD y de la generación de documentación del proyecto. Adicionalmente, se han actualizado dependencias críticas y la versión de Java.

### Cambios Principales

- **Nuevo Sistema de Documentación:**
  - Se ha implementado un nuevo workflow en GitHub Actions (`.github/workflows/generate-docs.yml`) que genera automáticamente una página de documentación estática y moderna.
  - Esta nueva documentación incluye diagramas de arquitectura, secuencia, modelo de datos y despliegue, generados con Mermaid.js.
  - Se eliminó por completo el sistema de documentación anterior basado en Jekyll, junto con sus scripts de generación en Python y su configuración.

- **Mejoras en CI/CD:**
  - El workflow `maven.yml` ha sido actualizado para incluir un paso de análisis de código estático con **SonarCloud**.
  - Se ha optimizado la construcción de la imagen Docker utilizando un **build multi-etapa**, lo que reduce significativamente el tamaño de la imagen final y mejora la seguridad.
  - Se ha eliminado el workflow `pages.yml` que estaba asociado al sistema de Jekyll.

- **Actualización de Dependencias y Versión:**
  - El proyecto ha sido actualizado para utilizar **Java 24** (anteriormente Java 21).
  - La versión del proyecto ha sido incrementada a **0.1.0**.
  - Se actualizaron las siguientes dependencias principales:
    - **Spring Boot:** `3.5.0` -> `3.5.3`
    - **MercadoPago SDK:** `2.4.0` -> `2.5.0`
    - **SpringDoc OpenAPI:** `2.8.8` -> `2.8.9`

- **Limpieza de Código:**
  - Se eliminaron los archivos del wrapper de Maven (`mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties`), simplificando la estructura del proyecto.
  - Se eliminó el archivo `Dockerfile.local`.

### Commits Relevantes

Aunque los commits recientes no reflejan directamente estos cambios (probablemente por un rebase o squash), el contexto de los últimos commits (`2682cae`, `430d3ca`, `d36890c`) indica un trabajo previo sobre la documentación que ha sido completamente reemplazado por esta refactorización.

### Impacto

- **Mejora en la Calidad del Código:** La integración con SonarCloud permitirá un análisis continuo de la calidad y seguridad del código.
- **Eficiencia en Despliegue:** La nueva imagen Docker es más ligera y rápida de desplegar.
- **Documentación Centralizada y Automática:** La documentación ahora está centralizada, es más completa y se mantiene actualizada automáticamente con cada cambio en el repositorio.


---

