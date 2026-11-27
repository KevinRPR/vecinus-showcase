# Vecinus · Caso de estudio técnico

[English](ENGINEERING.md) · [Presentación del producto](../README.es.md)

Vecinus combina un producto comercial de gestión de condominios con varias experiencias de acceso. Este caso de estudio explica decisiones que pueden compartirse públicamente mientras el código de las aplicaciones permanece privado.

## Responsabilidades del residente y de la administración

El residente inicia sesión, consulta los saldos de sus inmuebles, envía un reporte de pago con su comprobante y sigue su estado. La administración revisa ese reporte y lo concilia con los registros financieros.

Enviar un reporte correctamente no equivale a aprobar un pago. La interfaz debe comunicar esa diferencia y el backend conserva la responsabilidad de autorizar y validar las operaciones financieras.

## Arquitectura

```mermaid
flowchart LR
    Mobile[App Flutter] --> API[API de residentes]
    API --> DB[(PostgreSQL)]
    Portal[Portal de residentes] --> Web[Servicios de aplicación PHP]
    Admin[Administración] --> Web
    Web --> DB
    WhatsApp[Canal WhatsApp] --> Services[Servicios de mensajería configurados]
    Services --> DB
    Website[Página del producto] --> Enquiries[Solicitudes de demostración]
```

La app, la API, la página pública y los portales tienen puntos de entrada separados. Compartir repositorio ayuda a coordinar cambios, pero no fusiona sus procesos ni unifica automáticamente las sesiones.

| Capa | Responsabilidad |
| --- | --- |
| Flutter y Dart | Interacción del residente, preferencias locales y cola de reportes |
| PHP | API, portal y flujos administrativos |
| PostgreSQL | Estado de negocio compartido |
| Integraciones de mensajería | Notificaciones y flujos de WhatsApp configurados |

## Reportes de pago con conexiones interrumpidas

El residente puede perder la conexión después de pulsar enviar. Reintentar sin conservar el contexto genera dudas sobre si el primer envío llegó al servidor.

La cola móvil conserva la identidad de cada reporte entre intentos, además de su estado de reintento y la información del comprobante. La API recibe esa identidad para reconocer envíos repetidos. La autorización y el control de duplicados del lado del servidor siguen siendo indispensables; una cola local no garantiza por sí sola la corrección financiera.

Esta decisión requiere mantener y migrar estado local, pero facilita recuperar y explicar un envío interrumpido.

## Sesión y desbloqueo local

La persistencia, expiración y renovación de la sesión se gestionan aparte del desbloqueo por PIN o biometría. El desbloqueo facilita el acceso desde el dispositivo; el servidor sigue determinando la validez de la sesión y los permisos del residente.

Separar ambas responsabilidades facilita probar el comportamiento ante expiraciones y recuperaciones.

## Verificaciones realizadas sobre el código privado

| Comprobación | Alcance y límite |
| --- | --- |
| Análisis estático de Flutter | Sin incidencias reportadas en la base verificada |
| 91 pruebas Flutter | Pruebas unitarias y de widgets, incluido el recorrido sintético del residente |
| 534 archivos PHP | Comprobación de sintaxis de la aplicación; las librerías incluidas de terceros quedan fuera de esta cifra |
| 13 pruebas de configuración | Adaptadores de entorno y correo, sin abrir conexiones a la base de producción |
| Restauración aislada del esquema | Restauración estructural en PostgreSQL vacío, sin registros de clientes |
| Controles del código | Patrones de credenciales, archivos privados, enlaces firmados e IP públicas literales |

Son comprobaciones de desarrollo; no acreditan una prueba de penetración ni una aceptación integral en producción. Las compilaciones nativas, la entrega real de notificaciones, la autorización de pagos y los flujos administrativos necesitan sus propias verificaciones de entorno. El análisis automático de texto no certifica el contenido de imágenes o videos.

## Demostraciones públicas

Las vistas del propietario y de administración utilizan una base independiente con datos ficticios. Son de solo lectura; los envíos financieros y los cambios administrativos están deshabilitados. El código comercial y los datos operativos se mantienen privados.

## Límites del producto y de las entregas

La página comercial y las interfaces web forman parte de la presentación del producto. El cliente Flutter es una experiencia adicional para residentes; la identidad, firma y distribución en tiendas siguen siendo trabajo de release independiente.

## Presentación pública

Este repositorio contiene material visual seleccionado y explicaciones generales de ingeniería. No incluye código de las aplicaciones, esquema de base de datos, registros de clientes, configuración de producción ni el historial Git del producto.

[Contexto de las capturas](../media/README.md) · [Página del producto](https://vecinus.app/) · [Kevin Palencia](https://github.com/KevinRPR)
