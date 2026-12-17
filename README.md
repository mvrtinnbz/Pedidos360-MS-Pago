# Pedidos360-MS-Pago — Pagos, Webpay y antifraude

> **FullSport360 / Pedidos360** · Microservicio backend · Puerto predeterminado: **8087**

## Descripción

Gestiona el inicio y resultado de pagos, integra Webpay Plus en ambiente de integración, registra alertas de fraude y comunica resultados a MS-Orders.

Este repositorio forma parte de una arquitectura de microservicios de comercio electrónico. Documentación elaborada a partir del código incluido en la entrega del proyecto; no implica por sí sola que una instancia AWS esté actualmente desplegada.

## Tecnologías

- **Java 21** y **Spring Boot 4.1.2**.
- Spring Web y Spring Data JPA.
- MySQL.
- Microsoft Entra ID / JWT.
- RabbitMQ.
- Transbank Webpay Plus.

- **Maven** para construcción y **Dockerfile** para contenerización.

## Funcionalidades principales

Gestiona el inicio y resultado de pagos, integra Webpay Plus en ambiente de integración, registra alertas de fraude y comunica resultados a MS-Orders.

## API

Ruta base y contratos identificados en los controladores del repositorio:

| Método | Endpoint | Responsabilidad |
|---|---|---|
| `POST` | `/api/pagos/simulado` | Ejecutar flujo de pago simulado |
| `GET` | `/api/pagos` | Listar pagos |
| `GET` | `/api/pagos/mis-pagos` | Consultar pagos propios |
| `GET` | `/api/pagos/orden/{ordenId}` | Consultar pagos de una orden |
| `GET` | `/api/pagos/alertas` | Consultar alertas antifraude |
| `POST` | `/api/pagos/webpay/iniciar` | Iniciar una transacción Webpay |
| `GET / POST` | `/api/pagos/webpay/retorno` | Procesar retorno del proveedor de pagos |

> Para verificar formatos exactos de solicitud, respuesta y códigos HTTP, consultar los DTO y controladores correspondientes en `src/main/java/`. Las rutas pueden requerir autorización.

## Datos y persistencia

Entidades `Pago` y `AlertaFraude`, con repositorios JPA en MySQL.

## Comunicación con otros servicios

Consulta MS-Orders por HTTP para obtener la orden y su monto. Publica eventos de resultado de pago en RabbitMQ (`pago.aprobado`, `pago.rechazado`, `pago.bloqueado`) para su procesamiento por MS-Orders.

## Seguridad

El retorno `/api/pagos/webpay/retorno` está permitido sin JWT para atender la devolución del proveedor. Las demás rutas están protegidas según `SecurityConfig.java`.

## Arquitectura del código

```text
src/main/
├── java/          # Controladores, servicios, configuración e integraciones
└── resources/
    └── application.properties
pom.xml           # Dependencias y construcción Maven
Dockerfile        # Imagen de contenedor
```

Los paquetes específicos disponibles varían según el servicio; el repositorio contiene las implementaciones de negocio y comunicación mencionadas anteriormente.

## Configuración para despliegue en AWS

El proyecto incluye un `Dockerfile` y configuraciones en `application.properties` que pueden adaptarse a la infraestructura oficial. Para el despliegue es necesario proporcionar las direcciones de otros servicios, credenciales y conexiones externas según el entorno.

**Propiedades relevantes observadas en el proyecto:** `spring.datasource.url`, `spring.datasource.username`, `spring.datasource.password`, `spring.rabbitmq.host`, `spring.rabbitmq.port`, `spring.rabbitmq.username`, `spring.rabbitmq.password`, `antifraude.max-intentos`, `antifraude.ventana-segundos`, `pagos.hash-secreto`, `ordenes.api.url`, `webpay.return-url`, `frontend.url`.

- Gestionar contraseñas, tokens y secretos fuera del repositorio (por ejemplo, variables de entorno o un gestor de secretos).
- Utilizar direcciones accesibles desde la red de los microservicios para MySQL, RabbitMQ, Kafka u otros servicios que correspondan.
- Configurar correctamente IAM, permisos y conectividad para recursos de AWS cuando apliquen.
- Confirmar el despliegue en EC2 u otros servicios con evidencia operativa; el `Dockerfile` no demuestra por sí mismo que un servicio esté publicado.

**Nota:** no se incluyen valores de contraseñas, claves ni URLs privadas en este documento.

## Consideraciones y límites actuales

El código incluye una regla por cantidad de intentos dentro de una ventana temporal y respuesta `403` con estado `BLOQUEADO_FRAUDE` en el inicio de Webpay. La interfaz de error visible al usuario depende del frontend; la eficacia completa debe validarse mediante pruebas integradas.

## Mantenimiento

Mantener este README actualizado cuando cambien los endpoints, reglas de negocio, dependencias o arquitectura desplegada. Las pruebas de integración y la configuración operativa de AWS deben verificarse en cada entorno.
