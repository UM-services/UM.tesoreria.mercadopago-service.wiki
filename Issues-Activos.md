# Issues Activos - Servicio MercadoPago

## #59: Issue: Mejora en la configuración de métodos de pago y cuotas
**Creado:** 2025-05-26T23:50:44+00:00

**Labels:** documentation, enhancement, critical

# Issue: Mejora en la configuración de métodos de pago y cuotas

## Descripción
Se requiere mejorar la configuración de métodos de pago en el servicio de MercadoPago para manejar de manera más explícita las cuotas y los tipos de pago excluidos, asegurando una mejor consistencia en la configuración de pagos.

## Cambios Realizados

### Mejoras en la Configuración de Pagos
- Implementado manejo explícito de cuotas (installments) en la configuración de métodos de pago
- Agregado soporte para cuotas por defecto (defaultInstallments)
- Mejorada la configuración de tipos de pago excluidos
- Actualizada la documentación en CHANGELOG

### Detalles Técnicos
- Modificación en `PreferenceService.java`:
  - Agregado manejo explícito de `installments` y `defaultInstallments` como null cuando no se permiten tarjetas de crédito
  - Incluido `excludedPaymentTypes` en la configuración base de métodos de pago
  - Mejorada la consistencia en la construcción de `PreferencePaymentMethodsRequest`

## Impacto
- Mayor control sobre la configuración de cuotas
- Mejor manejo de tipos de pago excluidos
- Configuración más consistente de métodos de pago
- Mejor trazabilidad de la configuración de pagos

## Tipo de Cambio
- [x] Mejora
- [x] Bug fix

## Etiquetas
- enhancement
- payment-configuration
- bug-fix

## Relacionado con
- Issue #57 (Mejoras en logging y configuración de TipoChequera)

## Checklist
- [x] Código actualizado
- [x] Tests actualizados (si aplica)
- [x] Documentación actualizada
- [x] CHANGELOG actualizado

## Notas Adicionales
Los cambios implementados mejoran la robustez de la configuración de pagos, especialmente en lo relacionado con:
- Manejo de cuotas
- Exclusión de métodos de pago
- Consistencia en la configuración

## Criterios de Aceptación
- [ ] La configuración de cuotas debe ser explícita en todos los casos
- [ ] Los tipos de pago excluidos deben aplicarse consistentemente
- [ ] La documentación debe reflejar los cambios realizados
- [ ] No debe haber regresiones en la funcionalidad existente

---

