# Escenarios de Calidad

## ESC01 - Seguridad: Intentos fallidos de inicio de sesión

| ID:ESC01 | Seguridad | Versión | 2.0 |
|----------|-----------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario no autorizado o atacante. | Se realizan 5 intentos fallidos consecutivos de inicio de sesión sobre una misma cuenta en un periodo corto de tiempo. | Módulo de autenticación y control de acceso. | Sistema en producción. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema limita temporalmente nuevos intentos de autenticación y registra el evento de seguridad. | El intento debe quedar registrado y la política de espera o bloqueo temporal debe aplicarse inmediatamente después de alcanzar el límite establecido.

---

## ESC02 - Seguridad: Acceso no autorizado

| ID:ESC02 | Seguridad | Versión | 2.0 |
|----------|-----------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario autenticado sin permisos suficientes. | El usuario intenta acceder a mensajes, postulaciones, currículums o información privada perteneciente a otro usuario. | Módulo de autorización y control de acceso. | Sistema en producción. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema rechaza la solicitud y evita mostrar información privada. | Ningún dato protegido debe ser entregado al usuario no autorizado y el evento deberá registrarse cuando corresponda.

---

## ESC03 - Rendimiento: Búsquedas simultáneas

| ID:ESC03 | Rendimiento | Versión | 2.0 |
|----------|-------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Candidatos utilizando la plataforma. | Múltiples usuarios realizan búsquedas y aplican filtros de ofertas simultáneamente. | Módulo de búsqueda y base de datos PostgreSQL. | Sistema bajo carga elevada de consultas. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema procesa las búsquedas utilizando consultas optimizadas, índices y paginación. | Las búsquedas deben intentar devolver los resultados en menos de 1.5 segundos bajo las condiciones definidas para la prueba.

---

## ESC04 - Escalabilidad: Incremento de usuarios

| ID:ESC04 | Escalabilidad | Versión | 2.0 |
|----------|---------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Incremento de usuarios de la plataforma. | Aumenta significativamente la cantidad de usuarios concurrentes que utilizan funciones como inicio de sesión, búsquedas y postulaciones. | Servidor de aplicaciones y base de datos. | Pico inesperado de tráfico. |

**Respuesta** | **Medida de la Respuesta**
-- | --
La arquitectura permite aumentar los recursos disponibles o desplegar nuevas instancias del servidor de aplicaciones. | El sistema debe continuar funcionando sin pérdida de información y mantener tiempos de respuesta aceptables.

---

## ESC05 - Disponibilidad: Fallo de servidor

| ID:ESC05 | Disponibilidad | Versión | 2.0 |
|----------|----------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Fallo de infraestructura. | El servidor de aplicación o algún componente crítico deja de responder inesperadamente. | Infraestructura de aplicación, PostgreSQL y mecanismos de respaldo. | Sistema en producción. |

**Respuesta** | **Medida de la Respuesta**
-- | --
Se ejecuta el procedimiento de recuperación definido y se restablece el servicio utilizando los respaldos o infraestructura disponible. | El servicio debe recuperarse en menos de 30 minutos y debe evitarse la pérdida de información confirmada previamente.

---

## ESC06 - Usabilidad: Registro de usuario

| ID:ESC06 | Usabilidad | Versión | 2.0 |
|----------|------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario nuevo. | El usuario ingresa por primera vez y desea registrarse y seleccionar su rol. | Interfaz de registro y selección de rol. | Uso normal desde navegador web. |

**Respuesta** | **Medida de la Respuesta**
-- | --
La plataforma guía al usuario durante el registro, verificación de correo y selección del rol Candidato o Empresa. Si selecciona Empresa, se le dirige al registro de información empresarial para solicitar validación. | El proceso inicial de registro y selección de rol debería poder completarse en aproximadamente menos de 2 minutos sin requerir asistencia externa.

---

## ESC07 - Compatibilidad: Navegadores y dispositivos

| ID:ESC07 | Compatibilidad | Versión | 2.0 |
|----------|----------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Usuario de la plataforma. | El usuario accede desde distintos navegadores, computadores, tabletas o dispositivos móviles. | Interfaz HTML, CSS y JavaScript. | Chrome, Firefox, Edge y Safari en versiones recientes. |

**Respuesta** | **Medida de la Respuesta**
-- | --
La interfaz se adapta al tamaño del dispositivo y mantiene disponibles las funcionalidades principales. | Las funciones esenciales deben operar correctamente en los navegadores y dispositivos definidos como compatibles.

---

## ESC08 - Mantenibilidad: Nueva versión

| ID:ESC08 | Mantenibilidad | Versión | 2.0 |
|----------|----------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Equipo de desarrollo. | Se despliega una nueva versión de la aplicación o una modificación de la estructura de la base de datos. | Aplicación Django, migraciones y base de datos PostgreSQL. | Entorno de producción. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema aplica las migraciones necesarias y permite volver a la versión anterior en caso de detectar un error crítico. | El despliegue debe generar la menor interrupción posible y permitir la recuperación de la versión anterior cuando sea necesario.

---

## ESC09 - Rendimiento: Generación de currículum

| ID:ESC09 | Rendimiento | Versión | 2.0 |
|----------|-------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Candidato. | El candidato selecciona una plantilla y solicita generar o descargar su currículum. | Módulo de creación de currículum y generación de PDF. | Sistema en producción bajo condiciones normales. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema obtiene los datos del candidato, aplica la plantilla seleccionada y genera el archivo PDF. | El documento debe mantener correctamente el diseño y generarse idealmente en menos de 5 segundos.

---

## ESC10 - Interoperabilidad: LinkedIn no disponible

| ID:ESC10 | Interoperabilidad | Versión | 2.0 |
|----------|-------------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Candidato. | El candidato intenta importar información desde LinkedIn y el servicio externo no responde, rechaza la solicitud o no entrega determinados datos. | Módulo de integración con LinkedIn. | Sistema en producción con acceso a internet. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema informa que la información no pudo importarse y permite al candidato continuar completando su perfil manualmente. | Una falla de LinkedIn no debe impedir que el candidato acceda al resto de funcionalidades de la plataforma.

---

## ESC11 - Rendimiento: Exportación de postulantes

| ID:ESC11 | Rendimiento | Versión | 2.0 |
|----------|-------------|---------|-----|
| **Fuente** | **Estímulo** | **Artefacto** | **Ambiente** |
| Empresa o reclutador autorizado. | El usuario solicita exportar el listado de postulantes de una oferta en formato CSV o PDF. | Módulo de gestión de postulantes y exportación de información. | Sistema en producción bajo condiciones normales. |

**Respuesta** | **Medida de la Respuesta**
-- | --
El sistema genera el archivo utilizando exclusivamente la información que la empresa esté autorizada a consultar y respetando los filtros seleccionados. | La información exportada debe coincidir con los datos visibles en el sistema y la generación del archivo debería completarse en pocos segundos bajo condiciones normales.
