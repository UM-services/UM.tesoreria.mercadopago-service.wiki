# Issues Activos - Servicio MercadoPago

## #30: Mejorar mensajes de log para mejor trazabilidad de pagos
**Creado:** 2025-02-21T10:45:19+00:00

**Milestone:** Fix & Clean

**Labels:** documentation, enhancement

# Mejorar mensajes de log para mejor trazabilidad de pagos

## Descripción
Se necesita mejorar los mensajes de log en el método `retrieveAndSavePayment` para facilitar el seguimiento y debugging de pagos específicos.

## Cambios Necesarios

### En retrieveAndSavePayment:
```diff
log.debug("Processing PaymentService.retrieveAndSavePayment");
log.debug("Processing PaymentService.retrieveAndSavePayment for {}", dataId);
```

### En el bloque catch:
```diff
log.error("Error getting payment: {}", e.getMessage());
log.debug("Error getting payment for {}: {}", dataId, e.getMessage());
```

## Motivación
- Facilitar el seguimiento de pagos específicos incluyendo el ID en los logs
- Cambiar nivel de log de error a debug para errores esperados
- Mejorar la capacidad de debugging en producción
- Mantener consistencia en el formato de logs

## Beneficios
- Mejor trazabilidad de pagos individuales
- Logs más informativos y específicos
- Reducción de ruido en logs de error
- Facilita el diagnóstico de problemas

## Testing
- Verificar que los nuevos mensajes de log incluyen el ID del pago
- Comprobar que los errores se registran correctamente en nivel debug
- Validar la consistencia del formato de logs

## Labels
- enhancement
- logging
- debugging

---

