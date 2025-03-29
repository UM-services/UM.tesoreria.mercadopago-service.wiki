# Issues Activos - Servicio MercadoPago

## #37: Actualización de Documentación y Versiones
**Creado:** 2025-03-29T15:47:46+00:00

# Actualización de Documentación y Versiones

## Cambios en Documentación
- Actualización de versiones de dependencias en README.md
- Agregado de nueva variable de entorno `APP_SECRET_KEY`
- Nueva sección de Métodos de Pago en README.md

## Detalles de Cambios
### Versiones Actualizadas
- Spring Boot: 3.4.3 -> 3.4.4
- Spring Cloud: 2024.0.0 -> 2024.0.1
- Springdoc OpenAPI: Agregada versión específica 2.8.6

### Nueva Sección de Métodos de Pago
Se ha agregado una sección que detalla:
- Métodos de pago aceptados:
  - Transferencias bancarias
  - Pago en efectivo
- Métodos de pago excluidos:
  - Tarjetas de crédito
  - Tarjetas prepagas
  - Pagos con ticket

### Configuración
- Agregada nueva variable de entorno requerida:
  - `APP_SECRET_KEY`: Para validación de webhooks

## Motivación
- Mantener la documentación actualizada con las últimas versiones de dependencias
- Mejorar la claridad sobre los métodos de pago soportados
- Documentar todos los requisitos de configuración

## Impacto
- No hay cambios en la funcionalidad del servicio
- Mejora en la documentación para desarrolladores y operadores
- Mayor claridad en la configuración requerida

## Pruebas Necesarias
- Verificar que la documentación refleja correctamente las versiones actuales
- Confirmar que la nueva sección de métodos de pago es precisa
- Validar que todas las variables de entorno requeridas están documentadas

## Dependencias
- No hay dependencias con otros servicios
- Requiere verificación de la documentación de MercadoPago

## Notas Adicionales
Los cambios son puramente documentales y no afectan el funcionamiento del servicio.

---

