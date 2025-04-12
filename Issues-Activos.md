# Issues Activos - Servicio MercadoPago

## #43: Externalización de credenciales de Swagger
**Creado:** 2025-04-12T19:43:48+00:00

**Milestone:** Payment Process

**Labels:** enhancement

Issue: Externalización de credenciales de Swagger

Descripción:
Se ha modificado la configuración de seguridad de Swagger para externalizar las credenciales, eliminando los valores hardcodeados y permitiendo su configuración a través de variables de entorno.

Cambios realizados:
1. Modificación de SwaggerSecurityConfig.java:
   - Agregado @Value para inyectar las propiedades de configuración
   - Reemplazo de valores hardcodeados por variables inyectadas
   - Actualización de las rutas de las propiedades a app.swagger.*

2. Actualización de bootstrap.yml:
   - Agregada sección app.swagger con propiedades:
     - username: ${APP_SWAGGER_USERNAME:tesoreria}
     - password: ${APP_SWAGGER_PASSWORD:tesoreria}
   - Mantenimiento de valores por defecto para compatibilidad

Impacto:
- Las credenciales ahora son configurables a través de variables de entorno
- Se mantiene la compatibilidad con valores por defecto
- No hay cambios en la funcionalidad de seguridad
- Mejora en la seguridad al evitar credenciales hardcodeadas

Pruebas requeridas:
1. Verificar que la aplicación inicia correctamente con valores por defecto
2. Confirmar que las credenciales pueden ser sobrescritas mediante variables de entorno
3. Validar que la autenticación de Swagger funciona con ambos casos

Consideraciones de seguridad:
- Las credenciales por defecto se mantienen por compatibilidad
- Se recomienda cambiar las credenciales en entornos de producción
- Las variables de entorno proporcionan una capa adicional de seguridad

Documentación:
- Actualizar documentación para incluir las nuevas variables de configuración
- Documentar el proceso de cambio de credenciales
- Mantener registro de las variables de entorno utilizadas

Notas adicionales:
- La implementación mantiene la compatibilidad con versiones anteriores
- Se utiliza el patrón de configuración existente en el proyecto
- Las variables siguen el estándar de nomenclatura del proyecto

---

