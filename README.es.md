<p align="center"><img src="media/logo.png" alt="Vecinus" width="260"></p>

<h1 align="center">Vecinus</h1>
<p align="center">Gestión de condominios desde la app, la web y WhatsApp.</p>
<p align="center"><strong>Producto comercial · Código propietario</strong></p>

<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/ENGLISH-475569?style=for-the-badge" alt="ENGLISH"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/ESPA%C3%91OL-5E8B7E?style=for-the-badge" alt="ESPAÑOL"></a></p>

<p align="center">
  <a href="https://vecinus.app/"><img src="https://img.shields.io/badge/Sitio%20web-5E8B7E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Sitio web"></a>
  <a href="media/whatsapp-demo.mp4"><img src="https://img.shields.io/badge/Video%20del%20producto-334155?style=for-the-badge" alt="Video del producto"></a>
  <a href="docs/ENGINEERING.es.md"><img src="https://img.shields.io/badge/Ingenier%C3%ADa-2088FF?style=for-the-badge" alt="Ingeniería"></a>
  <a href="https://portfolio-kevinpalencia.web.app"><img src="https://img.shields.io/badge/Portafolio-181717?style=for-the-badge" alt="Portafolio"></a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"> <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
</p>

Vecinus es una plataforma comercial para la administración de condominios y el autoservicio de residentes. Conecta saldos de inmuebles, reportes de pago, comprobantes y notificaciones mediante experiencias móviles y web, con WhatsApp como canal adicional de consulta.

Este repositorio presenta el producto y su ingeniería. El código de las aplicaciones se mantiene privado.

## Explora las demos

<p align="center">
  <a href="https://vecinus.app/demo/resident/demo_access.php"><img src="https://img.shields.io/badge/Demo%20propietario-5E8B7E?style=for-the-badge" alt="Demo propietario"></a>
  <a href="https://vecinus.app/demo/admin/demo_access.php?scope=admin"><img src="https://img.shields.io/badge/Demo%20administraci%C3%B3n-334155?style=for-the-badge" alt="Demo administración"></a>
</p>

Vistas de solo lectura con datos ficticios, sin introducir credenciales. El envío de pagos y los cambios administrativos están deshabilitados.

## Vista del producto

<table align="center">
  <tr>
    <th align="center">App Flutter · Acceso</th>
    <th align="center">WhatsApp · Consultas</th>
  </tr>
  <tr>
    <td align="center" valign="middle" width="320"><p align="center"><a href="media/mobile-login.png"><img src="media/mobile-login.png" alt="App Flutter · Acceso" width="240"></a></p></td>
    <td align="center" valign="middle" width="320"><p align="center"><a href="media/whatsapp-preview.gif"><img src="media/whatsapp-preview.gif" alt="WhatsApp · Consultas" width="240"></a></p></td>
  </tr>
</table>

<p align="center"><a href="media/whatsapp-demo.mp4">▶ Ver el video breve del producto</a></p>

<table align="center">
  <tr>
    <th align="center">Página pública</th>
    <th align="center">Administración · Dashboard de muestra</th>
  </tr>
  <tr>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/website.png"><img src="media/website.png" alt="Página pública" width="440"></a></p></td>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/dashboard.png"><img src="media/dashboard.png" alt="Administración · Dashboard de muestra" width="440"></a></p></td>
  </tr>
</table>

<table align="center">
  <tr>
    <th align="center">Portal de residentes · Acceso</th>
    <th align="center">Administración · Acceso</th>
  </tr>
  <tr>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/resident-login.png"><img src="media/resident-login.png" alt="Portal de residentes · Acceso" width="440"></a></p></td>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/admin-login.png"><img src="media/admin-login.png" alt="Administración · Acceso" width="440"></a></p></td>
  </tr>
</table>

<p align="center"><strong>Dashboard del propietario · Datos ficticios</strong></p>
<p align="center"><a href="media/resident-dashboard.png"><img src="media/resident-dashboard.png" alt="Dashboard del propietario · Datos ficticios" width="900"></a></p>

<p align="center"><strong>Administración · Notificación de presupuesto</strong></p>
<p align="center"><a href="media/budget-preview.webp"><img src="media/budget-preview.webp" alt="Presentación de notificación de presupuesto" width="900"></a></p>

<sub>Las dos capturas de dashboards muestran las demos publicadas de solo lectura con datos ficticios. La web y las pantallas de acceso se renderizaron localmente sin datos de producción. La imagen de presupuesto es material de presentación; WhatsApp utiliza “Residencias Demo”. Las capturas se abren a tamaño completo. <a href="media/README.md">Contexto del material</a>.</sub>

## El problema

La operación de un condominio tiene dos necesidades distintas: el residente quiere entender cuánto debe y qué pasó con su pago; la administración necesita un proceso de revisión y registros financieros consistentes. Vecinus conecta ambos recorridos y mantiene separadas la presentación de un reporte y su aprobación.

## Áreas del producto

| Área | Propósito |
| --- | --- |
| Aplicación móvil | Saldos, reportes de pago con comprobantes, historial y notificaciones |
| Portal de residentes | Consulta web de inmuebles, saldos y seguimiento de pagos |
| Administración | Cobros, revisión de pagos, conciliación y operación mensual |
| WhatsApp | Consultas de residentes y acceso guiado a los servicios configurados |
| Página pública | Información del producto, planes y solicitudes de demostración |

## Trabajo de ingeniería

- **Reportes de pago con reintentos:** los reportes en cola conservan su identidad entre intentos para que la API pueda reconocer reenvíos.
- **Ciclo de sesión:** la expiración y renovación de tokens se gestionan aparte del desbloqueo local por PIN o biometría.
- **Recorridos verificables:** las respuestas inyectadas permiten probar acceso → pagos → reporte → historial con datos sintéticos.
- **Modelo de negocio compartido:** la app, la API y los portales tienen puntos de entrada distintos y utilizan un backend PostgreSQL común.
- **Disciplina de entrega:** el proyecto privado incluye pruebas móviles, comprobaciones PHP, restauración del esquema y detección de credenciales en el código.

[Leer el caso de estudio técnico →](docs/ENGINEERING.es.md)

## Alcance y disponibilidad

Vecinus es un producto comercial en desarrollo continuo. Este showcase documenta interfaces y decisiones de implementación; no distribuye las aplicaciones, el esquema de la base de datos ni la configuración de despliegue.

La distribución móvil en tiendas y la validación integral de los flujos web siguen siendo trabajo de release independiente. Las capturas muestran las interfaces y no acreditan que todos los recorridos de producción estén validados.

Visita [vecinus.app](https://vecinus.app/) para conocer el producto.

## Kevin Palencia

[GitHub](https://github.com/KevinRPR) · [Portafolio](https://portfolio-kevinpalencia.web.app)

Este showcase contiene documentación y material visual seleccionado. El código de las aplicaciones es propietario. [Nota sobre el contenido](NOTICE.md).
