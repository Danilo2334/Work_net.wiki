# Requisitos No Funcionales

## Seguridad

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF01** | Autenticación y Autorización | El sistema debe implementar autenticación segura y control de acceso basado en roles. Los administradores deben utilizar autenticación de dos factores (2FA). Las sesiones deben gestionarse utilizando mecanismos seguros proporcionados por Django. |
| **RNF02** | Protección de Contraseñas | Las contraseñas nunca deben almacenarse en texto plano. Deben almacenarse utilizando mecanismos seguros de hashing proporcionados por Django. |
| **RNF03** | Protección de Datos y Restricción de Acceso | Los usuarios únicamente deben poder consultar información para la cual estén autorizados. Las postulaciones, mensajes, currículums y datos privados solo podrán ser visualizados por los usuarios involucrados o administradores autorizados. |
| **RNF04** | Seguridad de Archivos | Los archivos cargados por los usuarios deben validarse por tipo, extensión y tamaño. El sistema debe rechazar archivos que no cumplan las condiciones definidas. |

## Escalabilidad

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF05** | Escalabilidad Horizontal y Vertical | La arquitectura debe permitir aumentar los recursos del servidor o incorporar nuevas instancias cuando aumente la cantidad de usuarios. La aplicación debe poder adaptarse a mecanismos de balanceo de carga sin requerir un rediseño completo. |
| **RNF06** | Caché de Datos | El sistema podrá utilizar mecanismos de caché como Redis para reducir el tiempo de respuesta en consultas frecuentes. La caché no debe utilizarse como almacenamiento permanente de información crítica. |

## Rendimiento

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF07** | Tiempo de Respuesta | Las páginas principales deben responder en aproximadamente menos de 2 segundos bajo condiciones normales. Las búsquedas y filtros deben intentar devolver resultados en menos de 1.5 segundos. |
| **RNF08** | Optimización de Consultas | Las consultas frecuentes realizadas sobre PostgreSQL deben utilizar relaciones, índices y paginación apropiados para reducir tiempos de respuesta y evitar cuellos de botella. |

## Disponibilidad

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF09** | Disponibilidad y Recuperación | La plataforma debe tener como objetivo una disponibilidad mínima del 99.5%. En caso de un fallo grave, el servicio deberá poder recuperarse en menos de 30 minutos. |

## Usabilidad

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF10** | Interfaz Intuitiva | La interfaz debe permitir que un usuario nuevo pueda registrarse y seleccionar su rol en aproximadamente menos de 2 minutos. Un candidato con su perfil y currículum completos debe poder realizar una postulación mediante un flujo corto y sencillo. |

## Compatibilidad

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF11** | Compatibilidad con Navegadores y Dispositivos | La plataforma debe funcionar correctamente en versiones recientes de Chrome, Firefox, Edge y Safari. La interfaz debe ser responsiva y adaptarse a computadores, tabletas y dispositivos móviles. |

## Mantenibilidad

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF12** | Arquitectura Mantenible | La aplicación debe organizarse utilizando módulos o aplicaciones independientes de Django. Los cambios realizados sobre la estructura de PostgreSQL deben gestionarse mediante migraciones de Django. |
| **RNF13** | Políticas de Actualización | Las actualizaciones del sistema deben realizarse preferiblemente en horarios de bajo tráfico. El proceso de despliegue debe permitir regresar a una versión anterior en caso de errores críticos. |

## Integridad y Recuperación

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF14** | Copias de Seguridad | La información almacenada en PostgreSQL debe contar con mecanismos periódicos de respaldo. Debe existir un procedimiento que permita recuperar los datos ante una pérdida o fallo grave. |

## Generación de Documentos

| **ID** | **Requisito No Funcional** | **Descripción** |
|--------|-----------------------------|-----------------|
| **RNF15** | Generación de Currículum en PDF | El sistema debe generar el currículum respetando la plantilla seleccionada por el candidato. Bajo condiciones normales, la generación del documento debería completarse en menos de 5 segundos. |
