<p align="center"><img src="media/logo.png" alt="Vecinus" width="260"></p>

<h1 align="center">Vecinus</h1>
<p align="center">Condominium management across mobile, web and WhatsApp.</p>
<p align="center"><strong>Commercial product · Proprietary source</strong></p>

<p align="center"><a href="README.md"><img src="https://img.shields.io/badge/ENGLISH-5E8B7E?style=for-the-badge" alt="ENGLISH"></a> <a href="README.es.md"><img src="https://img.shields.io/badge/ESPA%C3%91OL-475569?style=for-the-badge" alt="ESPAÑOL"></a></p>

<p align="center">
  <a href="https://vecinus.app/"><img src="https://img.shields.io/badge/Website-5E8B7E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="media/whatsapp-demo.mp4"><img src="https://img.shields.io/badge/Product%20video-334155?style=for-the-badge" alt="Product video"></a>
  <a href="docs/ENGINEERING.md"><img src="https://img.shields.io/badge/Engineering-2088FF?style=for-the-badge" alt="Engineering"></a>
  <a href="https://portfolio-kevinpalencia.web.app"><img src="https://img.shields.io/badge/Portfolio-181717?style=for-the-badge" alt="Portfolio"></a>
</p>

<p align="center">
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"> <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
</p>

Vecinus is a commercial platform for condominium administration and resident self-service. It brings property balances, payment reports, receipts and community notifications into connected mobile and web experiences, with WhatsApp as an additional access channel.

This repository presents the product and its engineering. The application source is maintained privately.

## Explore the demos

<p align="center">
  <a href="https://vecinus.app/demo/resident/demo_access.php"><img src="https://img.shields.io/badge/Resident%20demo-5E8B7E?style=for-the-badge" alt="Resident demo"></a>
  <a href="https://vecinus.app/demo/admin/demo_access.php?scope=admin"><img src="https://img.shields.io/badge/Admin%20demo-334155?style=for-the-badge" alt="Admin demo"></a>
</p>

Read-only previews with synthetic data. No credentials are required. The interface is in Spanish; payment submission and administrative changes are disabled.

## Product preview

<table align="center">
  <tr>
    <th align="center">Flutter app · Sign in</th>
    <th align="center">WhatsApp · Resident queries</th>
  </tr>
  <tr>
    <td align="center" valign="middle" width="320"><p align="center"><a href="media/mobile-login.png"><img src="media/mobile-login.png" alt="Flutter app · Sign in" width="240"></a></p></td>
    <td align="center" valign="middle" width="320"><p align="center"><a href="media/whatsapp-preview.gif"><img src="media/whatsapp-preview.gif" alt="WhatsApp · Resident queries" width="240"></a></p></td>
  </tr>
</table>

<p align="center"><a href="media/whatsapp-demo.mp4">▶ Watch the short product video</a></p>

<table align="center">
  <tr>
    <th align="center">Public website</th>
    <th align="center">Administration · Sample dashboard</th>
  </tr>
  <tr>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/website.png"><img src="media/website.png" alt="Public website" width="440"></a></p></td>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/dashboard.png"><img src="media/dashboard.png" alt="Administration · Sample dashboard" width="440"></a></p></td>
  </tr>
</table>

<table align="center">
  <tr>
    <th align="center">Resident portal · Sign in</th>
    <th align="center">Administration · Sign in</th>
  </tr>
  <tr>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/resident-login.png"><img src="media/resident-login.png" alt="Resident portal · Sign in" width="440"></a></p></td>
    <td align="center" valign="middle" width="50%"><p align="center"><a href="media/admin-login.png"><img src="media/admin-login.png" alt="Administration · Sign in" width="440"></a></p></td>
  </tr>
</table>

<p align="center"><strong>Resident dashboard · Synthetic data</strong></p>
<p align="center"><a href="media/resident-dashboard.png"><img src="media/resident-dashboard.png" alt="Resident dashboard · Synthetic data" width="900"></a></p>

<p align="center"><strong>Administration · Budget notification</strong></p>
<p align="center"><a href="media/budget-preview.webp"><img src="media/budget-preview.webp" alt="Budget notification presentation" width="900"></a></p>

<sub>The two dashboard captures show the deployed read-only demos with synthetic data. Website and sign-in screens were rendered locally without production data. The budget image is presentation material; the WhatsApp recording uses “Residencias Demo”. Screenshots open at full size. <a href="media/README.md">Media context</a>.</sub>

## The problem

Condominium operations involve two different needs: residents want a clear view of what they owe and what happened to a payment, while administrators need a review process and a consistent financial record. Vecinus connects those workflows without treating a submitted payment report as an approved payment.

## Product areas

| Area | Purpose |
| --- | --- |
| Mobile application | Balances, payment reporting with receipts, report history and notifications |
| Resident portal | Web access to property information, balances and payment follow-up |
| Administration | Charges, payment review, reconciliation and monthly operating workflows |
| WhatsApp | Resident queries and guided access to configured services |
| Public website | Product information, plans and demonstration enquiries |

## Engineering focus

- **Reliable payment reporting:** queued mobile reports retain their identity across retries so the API can recognize repeated submissions.
- **Session lifecycle:** expiration and token renewal are handled separately from local PIN or biometric unlock.
- **Testable resident flows:** injected responses exercise sign-in → payments → report → history with synthetic data.
- **Shared business model:** separate mobile, API and web entry points work with a common PostgreSQL backend.
- **Delivery discipline:** the private project includes mobile tests, PHP checks, schema restoration and source credential scanning.

[Read the engineering case study →](docs/ENGINEERING.md)

## Scope and availability

Vecinus is a commercial product with ongoing development. This showcase documents selected interfaces and implementation decisions; it does not distribute the application, database schema or deployment configuration.

Mobile store distribution and full end-to-end validation of the web workflows remain separate release work. The screenshots demonstrate the interfaces and are not evidence of every production flow being validated.

Visit [vecinus.app](https://vecinus.app/) for product information.

## Kevin Palencia

[GitHub](https://github.com/KevinRPR) · [Portfolio](https://portfolio-kevinpalencia.web.app)

This showcase contains documentation and selected media. Application source is proprietary. [Content notice](NOTICE.md).
