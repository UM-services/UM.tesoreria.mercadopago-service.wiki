# Issues Activos - Servicio MercadoPago

## #41: Implementación de Seguridad para Endpoints de Swagger
**Creado:** 2025-04-12T19:12:39+00:00

**Labels:** enhancement

Issue: Implementación de Seguridad para Endpoints de Swagger

Descripción:
Se ha implementado una configuración de seguridad específica para proteger los endpoints de Swagger en la aplicación. Esta implementación asegura que solo los endpoints relacionados con la documentación de la API requieran autenticación, mientras que el resto de la aplicación permanece sin cambios.

Cambios realizados:
1. Se agregó la dependencia de Spring Security al proyecto
2. Se creó la clase SwaggerSecurityConfig con la siguiente configuración:
   - Protección específica para rutas /swagger-ui/** y /v3/api-docs/**
   - Autenticación básica HTTP
   - Usuario: tesoreria
   - Contraseña: tesoreria
   - Rol: ADMIN

Impacto:
- Los endpoints de Swagger ahora requieren autenticación
- El resto de la aplicación no se ve afectado
- Se mantiene la funcionalidad existente de todos los demás endpoints

Pruebas requeridas:
1. Verificar que se puede acceder a la interfaz de Swagger usando las credenciales
2. Confirmar que el resto de los endpoints de la aplicación funcionan sin autenticación
3. Validar que los intentos de acceso sin credenciales a Swagger son rechazados

Consideraciones de seguridad:
- Las credenciales están configuradas en memoria
- Se utiliza BCrypt para el hashing de contraseñas
- La autenticación básica HTTP está implementada de manera segura

Documentación:
- Se debe actualizar la documentación para incluir las credenciales de acceso a Swagger
- Se recomienda mantener un registro de las credenciales en un lugar seguro

Notas adicionales:
- La implementación utiliza las APIs más recientes de Spring Security 6.x
- Se ha evitado el uso de métodos deprecados
- La configuración es específica y no afecta al resto de la aplicación

---

