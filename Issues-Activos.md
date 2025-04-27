# Issues Activos - Servicio MercadoPago

## #45: Implementación de configuración de tarjetas de crédito por tipo de chequera
**Creado:** 2025-04-27T00:49:01+00:00

**Milestone:** Payment Process

**Labels:** enhancement

# Implementación de configuración de tarjetas de crédito por tipo de chequera

## Descripción
Se ha implementado la funcionalidad para configurar y gestionar los métodos de pago con tarjetas de crédito a nivel de tipo de chequera. Esto permite una mayor flexibilidad en la configuración de pagos y una mejor integración con el sistema de MercadoPago.

## Cambios Realizados
- Agregado soporte para configuración de tarjetas de crédito por tipo de chequera
- Integración con TipoChequeraMercadoPagoCreditCard para gestión de métodos de pago
- Refactorización del servicio de preferencias para soportar la nueva configuración
- Eliminación del método checking_2024_11_12 del CheckingService
- Actualización de la documentación (README y CHANGELOG)

## Detalles Técnicos
- Nuevo cliente Feign: `TipoChequeraMercadoPagoCreditCardClient`
- Nuevo DTO: `TipoChequeraMercadoPagoCreditCardDto`
- Modificaciones en `PreferenceService`:
  - Integración con el nuevo cliente
  - Refactorización del método `createPaymentMethodsRequest`
  - Nuevo método `getTipoChequeraContext`
  - Actualización de la lógica de construcción de preferencias

## Configuración de Tarjetas de Crédito
La configuración permite:
- Habilitar/deshabilitar tarjetas de crédito por tipo de chequera
- Configurar el número máximo de cuotas
- Establecer el número de cuotas por defecto
- Definir el método de pago predeterminado

## Impacto
- Los métodos de pago ahora son configurables por tipo de chequera
- Se mantiene la compatibilidad con los métodos de pago existentes
- Se mejora la flexibilidad en la configuración de pagos

## Pruebas
- Verificar la creación de preferencias con diferentes configuraciones de tarjetas de crédito
- Validar la actualización de preferencias existentes
- Comprobar el comportamiento con tipos de chequera sin configuración de tarjetas de crédito

## Documentación
- Actualizado README.md con la nueva configuración de tarjetas de crédito
- Actualizado CHANGELOG.md con los cambios realizados

## Labels
- enhancement
- feature
- documentation

## Milestone
- v0.1.0

---

