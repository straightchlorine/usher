---
title: "Usher architecture: Go API, React app, Worker"
description: "How Usher fits together: a Go API on PostgreSQL, a React single-page app and, in production, a Cloudflare Worker that proxies the API."
---

# Architecture

```mermaid
graph LR
    B[Browser] --> W[Web app]
    W -->|/api| A[Go API]
    A --> P[(PostgreSQL)]
```

## Components

**API.** A Go service with a REST interface for users, events, locations and reservations, authenticated with JWT. It listens on `8080`, runs as a non-root user from a distroless image and creates its schema on first start. The Swagger spec is `docs/swagger.yaml`.

**Database.** PostgreSQL. Compose runs `postgres:17-alpine`.

**Web app.** A React single-page app (React 19, react-router 7, axios). It calls the relative `/api`. In compose, nginx serves it and forwards `/api/` to `USHER_API_URL`.

## Production

The public demo runs the same two images, split in two:

- **Web.** A Cloudflare Worker serves the built app and proxies `/api/*` to the API. It rate-limits requests, caps body size and adds a shared-secret header, `X-Usher-Proxy-Key`.
- **API.** Runs on a small k3s cluster, deployed by Argo CD from the manifests in `k8s/`. With `PROXY_SHARED_SECRET` set, it refuses requests without that header, except `GET /api/health` and CORS preflights. A daily CronJob resets the demo data at 04:00 UTC.

## Data model

The schema is one embedded SQL file, `db/init/schema.sql`. The API applies it on first start, when the `events` table is missing.

- **locations** and **events.** A location is a stadium with an address, a country and a capacity. An event is a fixture at one location, with a date, a base price and a count of available tickets.
- **users, roles and permissions.** Every user has one of three roles: `UNREGISTERED`, `REGISTERED` or `ADMIN`. Roles map to permissions such as `VIEW_EVENTS`, `CREATE_RESERVATION` and `MANAGE_EVENTS`.
- **reservations and tickets.** A reservation groups the tickets one user books for one event. Each ticket has a price, a type (`STANDARD`, `STUDENT` with a 0.20 discount, `SENIOR` with a 0.15 discount) and a status (`RESERVED`, `SOLD`, `CANCELLED`).
- **token_blacklist.** Tokens of users who logged out, kept until they expire.

The schema also has `payment` and `payment_statuses` tables. No API route uses them: the demo takes no payments.

## How a booking works

`PUT /api/reservations` runs in one database transaction. It reads the event and checks that enough tickets are available. It then lowers the event's available count, creates the reservation as `PENDING` and inserts one ticket per requested seat at the base price minus the ticket type's discount. At the end it marks the reservation `CONFIRMED` and the tickets `SOLD`, then commits. If any step fails, the transaction rolls back and nothing is booked.

Cancelling a reservation (`POST /api/reservations/{id}/cancel`) also runs in a transaction, and locks the reservation row first.

## Authentication

`POST /api/login` returns a signed JWT. Protected routes need it as a bearer token, and the API checks it against `token_blacklist`, so a token stops working after `POST /api/logout`. Which role may call which route is listed on the [API page](api.md).

