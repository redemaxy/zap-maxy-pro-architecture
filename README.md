# Zap Maxy PRO — Architecture & Security Overview

**Live Showcase:** [https://zap.maxylocal.com/](https://zap.maxylocal.com/)  
**Author:** Phelipe Cristian Bento Araújo · [LinkedIn](https://www.linkedin.com/in/phelipe-cristian-bento-ara%C3%BAjo-64b427400/)

> **Portfolio Repository:** Public architecture documentation only. Proprietary application code, `.env` configurations, credentials, and client databases are kept strictly private in production.

---

## Overview

**Zap Maxy PRO** is a multi-tenant WhatsApp sales, customer support, and AI automation SaaS operating in 24/7 production. Each client environment runs with isolated data boundaries, dedicated PostgreSQL and Redis instances, real-time webhook ingestion, and strict anti-abuse controls.

## Architecture Diagram

```mermaid
flowchart LR
    Edge["Cloudflare Tunnel (Zero Open Ports)"] --> Proxy["Caddy Reverse Proxy"]
    Proxy --> App["Node.js / Express 5 App (Helmet + JWT + Rate Limit)"]
    App --> PG[("Dedicated PostgreSQL per Tenant")]
    App --> Redis[("Dedicated Redis Cache & Queues")]
    App <--> Engines["WhatsApp Engines (WAHA / Evolution API)"]
    Watchdog["Session Watchdog & Queue Guards"] --> App
```

## Key Engineering & Security Decisions

- **Tenant Isolation:** Each tenant stack maintains separate PostgreSQL and Redis instances, preventing cross-client data leaks and noisy-neighbor database contention.
- **API Hardening:** Built on Node.js and Express 5 with `helmet` security headers, `express-rate-limit`, `jsonwebtoken` (JWT) authentication, `bcryptjs` password hashing, and strict origin checks.
- **Safe Messaging & Queue Guards:** Time-window filtering (`isHistorical` guards) and idempotent send-intent tracking prevent accidental retroactive broadcasts after session reconnects or container restarts.
- **Database & I/O Optimization:** Connection pool sizing and composite indexing eliminate lock contention and unnecessary NVMe disk writes under continuous webhook traffic.

## Tech Stack

- **Backend:** Node.js, Express 5, `pg` (PostgreSQL), Redis
- **Security:** `helmet`, `express-rate-limit`, `jsonwebtoken`, `bcryptjs`, `cookie-parser`
- **Messaging & Infra:** WAHA, Evolution API, Docker Compose, Caddy, Cloudflare Tunnels
