# Vecinus · Engineering case study

[Español](ENGINEERING.es.md) · [Product overview](../README.md)

Vecinus combines a commercial condominium management product with several client experiences. This case study describes implementation choices that can be discussed publicly while the application source remains proprietary.

## Resident and administrator responsibilities

The resident workflow is: sign in, review property balances, submit a payment report with its receipt, then follow the report's status. The administrative workflow reviews that report and reconciles it with financial records.

A successful submission is not payment approval. The interface needs to communicate that distinction, while the backend owns authorization and financial validation.

## Architecture

```mermaid
flowchart LR
    Mobile[Flutter mobile app] --> API[Resident API]
    API --> DB[(PostgreSQL)]
    Portal[Resident web portal] --> Web[PHP application services]
    Admin[Administration] --> Web
    Web --> DB
    WhatsApp[WhatsApp channel] --> Services[Configured messaging services]
    Services --> DB
    Website[Public product website] --> Enquiries[Demo enquiries]
```

The mobile client, API, public website and portals have separate entry points. A shared repository helps coordinate changes, but does not merge their runtimes or automatically unify their sessions.

| Layer | Responsibility |
| --- | --- |
| Flutter and Dart | Resident interaction, local preferences and queued reporting |
| PHP | Resident API, portal and administrative workflows |
| PostgreSQL | Shared business state |
| Messaging integrations | Configured notification and WhatsApp workflows |

## Reporting payments over interrupted connections

A resident may lose connectivity after pressing submit. A simple retry can create uncertainty about whether the first request reached the server.

The mobile queue preserves each report's client identity across attempts. It also retains retry state and receipt information. The API receives that identity so repeated submissions can be recognized. Server-side authorization and duplicate handling remain essential; a client queue alone cannot guarantee financial correctness.

This adds local state and migration work, but makes interrupted submissions easier to recover and explain.

## Session lifecycle and local unlock

Session persistence, expiration and renewal are managed separately from PIN or biometric unlock. Local unlock provides convenience on the device; the server still determines whether a session is valid and what the resident can access.

Keeping these responsibilities separate makes expiration and recovery behavior easier to test.

## Verification performed on the private source

| Check | Scope and limit |
| --- | --- |
| Flutter static analysis | Completed without reported issues in the verified baseline |
| 91 Flutter tests | Unit and widget coverage, including the synthetic resident journey |
| 534 PHP files | Syntax checks on application code; bundled third-party libraries are outside this count |
| 13 configuration checks | Environment adapters and mail configuration, without opening a production database connection |
| Isolated schema restoration | Structural restoration into a fresh PostgreSQL instance, without customer records |
| Source checks | Credential patterns, sensitive tracked artifacts, signed URLs and public IP literals |

These are development checks, not a claim of a penetration test or a complete production acceptance test. Native device builds, live push delivery, payment authorization and all administrative workflows require their own environment checks. Automated text scanning cannot certify the contents of screenshots or video frames.

## Public demonstrations

The resident and administration previews use an independent database populated with synthetic data. They provide read-only views; financial submissions and administrative changes are disabled. The commercial product source and operational data remain private.

## Product and release boundaries

The commercial website and web interfaces are part of the product presentation. The Flutter client is an additional resident experience; native store identity, signing and distribution remain separate release work.

## Public presentation

This repository includes selected interface media and high-level engineering explanations. It contains no application source, database schema, customer records, production configuration or inherited product Git history.

[Interface and capture context](../media/README.md) · [Product website](https://vecinus.app/) · [Kevin Palencia](https://github.com/KevinRPR)
