# SaaS POS Platform

> **Scalable microservices-based Point of Sale platform** — architecture case study for a multi-tenant SaaS product.

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)]()
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)]()
[![Next.js](https://img.shields.io/badge/Next.js-000?style=flat-square&logo=next.js&logoColor=white)]()
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)]()

**Role:** Principal Software Engineer — architecture, team leadership, full-stack delivery  
**Organization:** Daniyal Technologies Ltd  
**Status:** Production system (private source) — this repo documents architecture and engineering decisions

---

## Overview

A cloud-native **SaaS POS platform** designed for retail and hospitality businesses. The system supports multi-store operations, inventory, sales, reporting, and role-based access — built as modular microservices for independent scaling and deployment.

---

## Architecture

```
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Admin Dashboard │     │   POS Terminal   │     │  Mobile / Tablet │
│    Next.js       │     │    Next.js       │     │    Next.js PWA   │
└────────┬─────────┘     └────────┬─────────┘     └────────┬─────────┘
         │                        │                        │
         └────────────────────────┼────────────────────────┘
                                  │ REST / GraphQL
                         ┌────────▼────────┐
                         │   API Gateway   │
                         │   NestJS        │
                         └────────┬────────┘
              ┌───────────────────┼───────────────────┐
              │                   │                   │
       ┌──────▼──────┐    ┌───────▼───────┐   ┌──────▼──────┐
       │ Auth Service│    │ Sales Service │   │ Inventory   │
       │ (JWT/RBAC)  │    │ Orders · POS  │   │ Service     │
       └──────┬──────┘    └───────┬───────┘   └──────┬──────┘
              │                   │                   │
              └───────────────────┼───────────────────┘
                                  │
                         ┌────────▼────────┐
                         │   PostgreSQL    │
                         │   (optimized)   │
                         └────────┬────────┘
                                  │
                         ┌────────▼────────┐
                         │  Redis · Queues │
                         └─────────────────┘
```

See [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) for service boundaries and design decisions.

---

## Tech stack

| Layer | Technologies |
|-------|-------------|
| **Backend** | TypeScript, NestJS, modular microservices, REST/GraphQL APIs |
| **Frontend** | Next.js, React, TypeScript, responsive POS UI |
| **Database** | PostgreSQL — query optimization, indexing, connection pooling |
| **Cache & Queues** | Redis, Bull/BullMQ for async jobs |
| **DevOps** | GitHub Actions CI/CD, Docker, automated deployments |
| **Practices** | TDD documents, architecture diagrams, code reviews, SOPs |

---

## Engineering highlights

| Area | What I delivered |
|------|-----------------|
| **Microservices design** | Modular services reducing deployment interdependencies by ~30% |
| **Technical leadership** | TDDs, architecture diagrams, cross-team alignment |
| **PostgreSQL performance** | Query optimization and schema design for high-throughput POS workloads |
| **CI/CD** | Automated pipelines for reliable, repeatable deployments |
| **Team management** | Mentoring, code reviews, engineering standards and SOPs |
| **Full-stack delivery** | End-to-end ownership from requirements to production |

---

## Service domains

| Service | Responsibility |
|---------|---------------|
| **Auth & RBAC** | Multi-tenant authentication, roles, permissions |
| **Sales / POS** | Orders, checkout, receipts, payment integration |
| **Inventory** | Stock levels, products, suppliers, low-stock alerts |
| **Reporting** | Sales analytics, dashboards, export |
| **Notifications** | Email/SMS alerts, async event processing |

---

## Why this repo is public

The production codebase is proprietary. This repository serves as a **technical case study** documenting the architecture, stack, and engineering scope for recruiters and collaborators.

---

## More projects

| Project | Description |
|---------|-------------|
| [Promise School Platform](https://github.com/abedin-joynal/promise-school-platform) | Gamified EdTech — NestJS + Next.js + React Native |
| [Remote Testing Platform](https://github.com/abedin-joynal/Remote-Testing-Platform) | IoT device QA @ Samsung R&D |
| [KGDCL Welfare Portal](https://github.com/abedin-joynal/kgdcl-welfare-portal) | Government welfare association portal |

---

## Contact

**Joynal Abedin Parag** — parag.cste@gmail.com  
[Portfolio](https://abedin-joynal.github.io) · [LinkedIn](https://linkedin.com/in/abedin-joynal) · [GitHub](https://github.com/abedin-joynal)
