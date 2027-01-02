# Event-Driven Order Orchestration System

##  Live Showcase: [oos-engine.duckdns.org](https://oos-engine.duckdns.org)

**Deployed on AWS (EC2).** The server may sometimes be stopped to save cost. If the link does not open, please [contact me on GitHub](https://github.com/noohkhan7232) and I will start it again.

 **Source code (private repository):** [noohkhan7232/event-driven-order-orchestration-system](https://github.com/noohkhan7232/event-driven-order-orchestration-system). The link opens only for people who have been given access.

 **[Watch the Live Showcase video](https://www.linkedin.com/feed/update/urn:li:activity:7545110171019071488/)**

 **[Step-by-step walkthrough with screenshots](Complete%20Video%20Breakdown%20%26%20Run%20It%20Yourself/PROJECT_WALKTHROUGH.md)**

A seller workspace for independent stores: manage catalog and stock, follow orders through payment and fulfillment, and give buyers a private tracking link. The responsive Next.js dashboard includes owner integration settings, scoped API keys, signed webhooks, notifications and failed-job recovery. Platform administrators can search stores and suspend or reactivate them.

The Python 3.12/FastAPI backend uses PostgreSQL as its source of truth. A transactional outbox feeds RabbitMQ/Celery, while durable deduplication and state guards protect the order workflow, inventory releases and asynchronous refunds. Saga workers and integration workers consume separate queues.

> **Note:** This repository is a showcase. The source code and documentation is private and available on request (see [Request code access](#request-code-access)).

## What is this project?

Order Orchestration System takes an order from the moment it arrives to the moment it is delivered. It coordinates stock, payment, shipment and updates to the seller and buyer, using events and background workers.

## What problem does it solve?

| Problem | How this project handles it |
|---|---|
| The same order is submitted twice | Idempotency keys return the original order |
| The queue or a worker is down for a while | Events wait in the database outbox and are published later |
| A step fails halfway through | Retries, compensation (stock release, refund records) and failed-job replay |
| Buyers keep asking where their order is | A private tracking link with live updates |
| Other systems need to know about changes | Signed webhooks and scoped API keys |

## How is it different?

Compared with a basic CRUD order app:

| Basic order app | This project |
|---|---|
| Does everything inside one request | Accepts the order quickly and continues in background workers |
| Can lose an event if a service is down | Saves the event in the same transaction as the data |
| May repeat work when a message is redelivered | Deduplicates messages and guards state changes |
| Serves a single store | Keeps multiple stores isolated from each other |
| Needs a page refresh to see progress | Pushes live status updates |

## Screenshots

| Seller dashboard | Buyer tracking |
|---|---|
| ![Seller orders](assets/ss13.png) | ![Buyer tracking](assets/ss12.png) |

## Features

| Area | What you can do |
|---|---|
| Orders | Filter and search, watch live progress, inspect the timeline, create test orders, cancel, edit tracking and record shipment events |
| Catalog and inventory | Create, edit and archive products, create warehouses, inspect stock and record reasoned adjustments |
| Owner settings | Connect Razorpay, manage scoped show-once API keys, configure and replay signed webhooks, toggle notifications and recover failed jobs |
| Platform | Search and filter stores, suspend or reactivate them |
| Buyer tracking | Open a revocable anonymous link, see items and shipping updates, follow the carrier and receive live status changes |

## Architecture

```mermaid
flowchart TB
    subgraph Users
        Seller["Seller dashboard"]
        Buyer["Buyer tracking page"]
        Shop["External shop (API key)"]
    end

    subgraph Application
        Web["Next.js web app"]
        API["FastAPI service"]
    end

    subgraph Data
        DB[("PostgreSQL: data and outbox")]
        Redis[("Redis: rate limits")]
    end

    subgraph Processing["Event processing"]
        Relay["Outbox relay"]
        MQ{{"RabbitMQ"}}
        Saga["Saga workers: stock, payment, shipment"]
        Integrations["Integration workers: webhooks, notifications"]
        Scheduler["Scheduler"]
    end

    External["Seller webhooks, email, payment provider"]

    Seller --> Web
    Buyer --> Web
    Web --> API
    Shop --> API
    API --> DB
    API --> Redis
    DB --> Relay
    Relay --> MQ
    Scheduler --> MQ
    MQ --> Saga
    MQ --> Integrations
    Saga --> DB
    Integrations --> DB
    Integrations --> External
    Saga --> External
```

**How an order flows:** the API saves the order and its event together, the relay publishes the event to RabbitMQ, workers process each step and write the result back, and the dashboard and tracking page receive the new status live.

## Deployment on AWS

The application runs in production on a single AWS EC2 instance in the Sydney region (`ap-southeast-2`).

| Area | What was done |
|---|---|
| Compute | Ten containerized services run with Docker Compose on EC2 |
| Networking | Elastic IP with a custom domain; only ports 80 and 443 are published, and datastores are not exposed |
| HTTPS | Caddy obtains and serves the TLS certificate, with HSTS enabled |
| Instance hardening | IMDSv2 is required and no IAM role is attached to the instance |
| Secrets | Production secrets are generated on the server and kept out of the repository |
| Backups | Encrypted nightly database backups, with a restore test and copies kept off the server |
| Cost control | The instance is stopped when not in use |

## Engineering highlights

- **Transactional outbox:** events are saved in the same database transaction as the data, then published to the queue.
- **Saga workflow:** stock reservation, payment and shipment run as separate steps with compensation.
- **Safe retries:** durable deduplication and state guards protect against repeated messages.
- **Live updates:** Server-Sent Events, with polling as a fallback.
- **Security:** tenant isolation, httpOnly session cookie, scoped show-once API keys, signed webhooks.

## Order lifecycle

1. The API accepts an order and responds immediately (HTTP 202). Prices come from the catalog.
2. Workers reserve stock, handle payment and prepare the shipment.
3. The seller records *in transit* and *delivered*; a delivered Cash on Delivery order is marked collected.
4. Cancellation releases reserved stock and records any prepaid refund owed.

Repeating a request with the same idempotency key returns the same order instead of creating a duplicate.

## Seller webhooks

- Events: `order.created`, `order.status_changed`, `order.paid`, `order.shipped`, `order.delivered`, `order.failed`, `order.cancelled`, `payment.refunded`, `ping`
- Every request is signed with HMAC-SHA256 using a per-endpoint secret
- At-least-once delivery, exponential backoff with jitter, up to eight attempts, then dead-letter with manual replay
- Protection against server-side request forgery: HTTPS and public addresses only

## Public tracking and live updates

Each order has a private tracking link. It shows friendly status, timeline, item names, quantities and shipment details, but no buyer data or prices. Updates arrive over Server-Sent Events and resume after reconnecting. Old links can be revoked by rotating them.

## Security

- Tenant isolation, with role-based access for owners, staff, customers and platform admins
- Session token kept in an httpOnly cookie, with same-origin request checks
- Rate limiting on login, registration, payment callbacks and public tracking
- Provider and webhook secrets encrypted at rest

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python 3.12, FastAPI, SQLAlchemy, Pydantic |
| Data and messaging | PostgreSQL, RabbitMQ, Celery, Redis |
| Cloud | AWS EC2, Elastic IP |
| Operations | Docker Compose, Caddy, Prometheus, Grafana |

## Testing

The project has automated backend tests (pytest), frontend tests, and Playwright end-to-end scripts that run against the Docker stack.

## Request code access

The full source is available to recruiters, interviewers and collaborators. Open an issue in this repository or contact me on GitHub: [@noohkhan7232](https://github.com/noohkhan7232).

## Author

**NOOH KHAN**

© 2026 NOOH KHAN. All rights reserved.