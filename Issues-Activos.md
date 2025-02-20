# Issues Activos - Servicio MercadoPago

## #28: Mejorar logs y actualizar dependencia SpringDoc OpenAPI
**Creado:** 2025-02-20T10:22:08+00:00

**Milestone:** Payment Process

**Labels:** documentation, enhancement

# Mejorar logs y actualizar dependencia SpringDoc OpenAPI

## Descripción
Se requieren dos mejoras:
1. Estandarizar los mensajes de log en PaymentService para mejor trazabilidad
2. Actualizar SpringDoc OpenAPI de 2.8.4 a 2.8.5

## Cambios en Logs
### Antes
```java
log.debug("Processing retrieveAndSavePayment");
log.debug("Processing processPaymentContext");
log.debug("Processing updateMercadoPagoContext");
log.debug("Antes");
log.debug("Después");
```

### Después
```java
log.debug("Processing PaymentService.retrieveAndSavePayment");
log.debug("Processing PaymentService.processPaymentContext");
log.debug("Processing PaymentService.updateMercadoPagoContext");
log.debug("PaymentService.updateMercadoPagoContext.before");
log.debug("PaymentService.updateMercadoPagoContext.after");
```

## Actualización de Dependencia
```xml
<dependency>
<groupId>org.springdoc</groupId>
<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
<version>2.8.5</version>
</dependency>
```

## Beneficios
- Mejor trazabilidad en los logs
- Identificación más clara del origen de los mensajes
- Actualización a última versión estable de SpringDoc
- Mantiene consistencia en el formato de logs

## Testing
- Verificar que los logs son claros y útiles para debugging
- Comprobar que la documentación OpenAPI sigue funcionando correctamente

## Labels
- enhancement
- logging
- dependencies

---

