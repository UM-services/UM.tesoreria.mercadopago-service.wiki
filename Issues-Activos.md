# Issues Activos - Servicio MercadoPago

## #35: Actualización de Dependencias y Exclusión de Tarjetas Prepagas
**Creado:** 2025-03-25T23:54:22+00:00

**Milestone:** Payment Process

**Labels:** enhancement, critical

# Actualización de Dependencias y Exclusión de Tarjetas Prepagas

## Cambios en Dependencias
- Spring Boot: 3.4.3 -> 3.4.4
- Spring Cloud: 2024.0.0 -> 2024.0.1
- Springdoc OpenAPI: 2.8.5 -> 2.8.6

## Cambios Funcionales
Se ha agregado la exclusión de tarjetas prepagas como método de pago en MercadoPago:
- Se agregó `prepaid_card` a la lista de tipos de pago excluidos en `PreferenceService`

## Motivación
- Mantener las dependencias actualizadas para aprovechar las últimas mejoras y correcciones de seguridad
- Prevenir pagos con tarjetas prepagas siguiendo las políticas de la universidad

## Impacto
- No se requieren cambios en la base de datos
- No hay cambios en la API
- Los usuarios no podrán utilizar tarjetas prepagas como método de pago

## Pruebas Necesarias
- Verificar que la integración con MercadoPago sigue funcionando correctamente
- Confirmar que las tarjetas prepagas están efectivamente bloqueadas
- Validar que los métodos de pago permitidos siguen funcionando

## Dependencias
- Requiere acceso al ambiente de pruebas de MercadoPago
- No hay dependencias con otros servicios

## Notas Adicionales
La actualización de las dependencias es compatible con la versión actual de Java 21.

---

