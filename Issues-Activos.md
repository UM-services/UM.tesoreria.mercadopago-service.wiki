# Issues Activos - Servicio MercadoPago

## #55: Actualización de dependencias y mejora en la búsqueda de configuración de tarjetas de crédito
**Creado:** 2025-05-21T23:14:47+00:00

**Milestone:** Payment Process

**Labels:** enhancement

# Actualización de dependencias y mejora en la búsqueda de configuración de tarjetas de crédito

## Descripción
Se han realizado actualizaciones importantes en las dependencias del proyecto y se ha mejorado la funcionalidad de búsqueda de configuración de tarjetas de crédito para soportar búsquedas más específicas.

## Cambios realizados

### Actualizaciones de dependencias
- Actualización de MercadoPago SDK Java de 2.2.0 a 2.4.0
- Actualización de Springdoc OpenAPI de 2.8.6 a 2.8.8

### Mejoras en la API
- Modificación del endpoint de TipoChequeraMercadoPagoCreditCard para soportar búsqueda por tipoChequeraId y alternativaId
- Reemplazo del endpoint `/tipoChequera/{tipoChequeraId}` por `/unique/{tipoChequeraId}/{alternativaId}`
- Actualización del servicio de preferencias para utilizar el nuevo endpoint

### Documentación
- Actualización de badges en README.md
- Actualización de CHANGELOG.md con los cambios realizados
- Documentación de endpoints deprecados

## Impacto
- Mejora en la precisión de la búsqueda de configuración de tarjetas de crédito al considerar tanto el tipo de chequera como la alternativa
- Actualización a versiones más recientes y estables de las dependencias
- Mantenimiento de la compatibilidad con versiones anteriores mediante documentación clara de endpoints deprecados

## Tipo de cambio
- [x] Actualización de dependencias
- [x] Mejora de funcionalidad
- [x] Documentación

## Etiquetas sugeridas
- enhancement
- dependencies
- api-change
- documentation

## Relacionado con
- Issue #53 (Mejora en el manejo de errores y configuración de pagos de MercadoPago)

---

