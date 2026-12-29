# Event-Driven Order Orchestration System

A multi-store order management platform. Sellers manage their catalog, stock and orders; buyers follow each delivery live through a private tracking link.

> **Note:** This repository is a showcase. The source code is private. Access is available on request (see [Request code access](#request-code-access)).

## Demo

- **Video:** _add your demo video link here_
- **Live app:** https://oos-engine.duckdns.org (online only during scheduled demos)

## Screenshots

| Seller dashboard | Buyer tracking |
|---|---|
| ![Seller orders](screenshots/orders-desktop.png) | ![Buyer tracking](screenshots/tracking-mobile.png) |

## Features

- **Orders:** search, filters, live status, timeline, cancellation and shipment updates
- **Catalog and inventory:** products, warehouses, stock reservation and adjustments
- **Buyer tracking:** revocable link, no login, live updates, no buyer personal data shown
- **Integrations:** scoped API keys, signed webhooks with retries and replay, notification settings
- **Recovery:** failed background jobs can be reviewed and replayed
- **Administration:** platform admin can suspend or reactivate stores

## Architecture

```mermaid
flowchart LR
    Seller[Seller] --> Web[Next.js]
    Buyer[Buyer] --> Web
    Web --> API[FastAPI]
    API --> DB[(PostgreSQL + outbox)]
    DB --> Relay[Outbox relay]
    Relay --> MQ[RabbitMQ]
    MQ --> Workers[Celery workers]
    Workers --> DB
    Workers --> External[Webhooks / email / payments]
```

## Engineering highlights

- **Transactional outbox:** events are saved in the same database transaction as the data, then published to the queue.
- **Saga workflow:** stock reservation, payment and shipment run as separate steps with compensation.
- **Safe retries:** durable deduplication and state guards protect against repeated messages.
- **Live updates:** Server-Sent Events, with polling as a fallback.
- **Security:** tenant isolation, httpOnly session cookie, scoped show-once API keys, signed webhooks.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python 3.12, FastAPI, SQLAlchemy, Pydantic |
| Data and messaging | PostgreSQL, RabbitMQ, Celery, Redis |
| Operations | Docker Compose, Prometheus, Grafana |

## Testing

The project has automated backend tests (pytest), frontend tests, and Playwright end-to-end scripts that run against the Docker stack.

## Current limitations

- The live demo uses Cash on Delivery and manual shipment updates.
- Razorpay is integrated in the backend, but there is no buyer checkout page yet and real payments are not verified.
- Email delivery is not enabled on the live demo.
- Reserved stock is not yet cleared when an order is delivered.

## Request code access

The full source is available to recruiters, interviewers and collaborators. Open an issue in this repository or contact me on GitHub: [@noohkhan7232](https://github.com/noohkhan7232).

## Author

**NOOH KHAN**

© 2026 NOOH KHAN. All rights reserved.