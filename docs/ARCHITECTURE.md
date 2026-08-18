# Architecture — SaaS POS Platform

## System context

Multi-tenant SaaS POS serving retail/hospitality clients. Each tenant (business) can operate multiple stores. Services communicate via REST/GraphQL through an API gateway pattern implemented in NestJS.

---

## Microservices boundaries

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                       │
│  Admin Dashboard │ POS Terminal UI │ Reports │ Mobile PWA   │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                      API Layer (NestJS)                      │
│  Auth Module │ Sales Module │ Inventory │ Reports │ Settings │
└────────────────────────────┬────────────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────────────┐
│                    Infrastructure Layer                      │
│  PostgreSQL │ Redis Cache │ Message Queues │ File Storage   │
└─────────────────────────────────────────────────────────────┘
```

### Why microservices (modular monolith first)

The platform started as a **modular NestJS monolith** with clear domain boundaries, enabling future extraction into independent services. This approach:

- Reduced deployment interdependencies by ~30%
- Allowed teams to work on sales vs inventory modules independently
- Kept operational complexity manageable for early-stage SaaS

---

## Multi-tenancy model

| Concern | Approach |
|---------|----------|
| **Tenant isolation** | Row-level tenant ID on all business tables |
| **Authentication** | JWT with tenant + role claims |
| **Authorization** | RBAC — admin, manager, cashier, viewer |
| **Data access** | Repository layer enforces tenant scope on every query |

---

## PostgreSQL optimization

Key strategies applied for POS workloads (high read/write during peak hours):

1. **Indexing** — composite indexes on `(tenant_id, store_id, created_at)` for order queries
2. **Connection pooling** — PgBouncer / pool config tuned for NestJS TypeORM
3. **Query analysis** — EXPLAIN ANALYZE on slow report queries; materialized views for dashboards
4. **Migrations** — version-controlled schema changes via TypeORM migrations
5. **Partitioning** — time-based partitioning considered for order history at scale

---

## CI/CD pipeline

```
Push to main → GitHub Actions → Lint + Test → Build Docker image → Deploy staging → Manual promote → Production
```

- **SOPs** documented for release, rollback, and incident response
- **Environment configs** separated (dev / staging / prod) via env vars
- **Database migrations** run as a deployment step with rollback plan

---

## Async processing

| Job type | Handler |
|----------|---------|
| Receipt email | Bull queue worker |
| Low-stock alerts | Scheduled cron + queue |
| Report generation | Background job with status polling |
| Audit logging | Event-driven, non-blocking |

---

## Security

- JWT access + refresh token rotation
- Input validation via class-validator DTOs
- Rate limiting on auth endpoints
- Secrets via environment variables (never committed)
- HTTPS everywhere in production

---

## Technical design documents (TDD)

For each major feature, TDDs included:

1. Problem statement and business requirements
2. Architecture diagram (C4 context + container level)
3. API contract (endpoints, payloads, error codes)
4. Database schema changes
5. Test plan and rollout strategy

This ensured alignment across frontend, backend, and QA before implementation.

---

## Author

**Joynal Abedin Parag** — Principal Software Engineer @ Daniyal Technologies Ltd  
[GitHub](https://github.com/abedin-joynal) · [Portfolio](https://abedin-joynal.github.io)
