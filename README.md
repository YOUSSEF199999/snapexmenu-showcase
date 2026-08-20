# SnapExMenu

### Commercial Restaurant SaaS Platform

A full-stack SaaS platform built to help restaurants manage digital menus, branches, staff, orders, inventory, analytics, subscriptions, and affiliate operations through a single unified ecosystem.

| | |
|---|---|
| **Status** | Commercial / Private Source |
| **Started** | July 2025 |
| **Development** | Actively ongoing |
| **This repository** | Public engineering showcase (no production source code) |

---

## About This Repository

**snapexmenu-showcase** is a portfolio repository documenting the architecture, engineering decisions, and technical scope of SnapExMenu — a commercial SaaS product I designed and built for the restaurant industry.

SnapExMenu's production codebase is private, as it powers a live commercial platform. This repository exists to give engineers and recruiters an accurate, honest view of the system's design and complexity without exposing proprietary code. Everything below describes real, implemented work — not a roadmap pitch.

---

## Table of Contents

- [What SnapExMenu Is](#what-snapexmenu-is)
- [System Overview](#system-overview)
- [Core Subsystems](#core-subsystems)
- [Architecture](#architecture)
- [Architecture Diagrams](#architecture-diagrams)
- [Security](#security)
- [Deployment & Infrastructure](#deployment--infrastructure)
- [API & Backend Engineering](#api--backend-engineering)
- [Data Design](#data-design)
- [UI / UX Engineering](#ui--ux-engineering)
- [Performance Considerations](#performance-considerations)
- [Tech Stack](#tech-stack)
- [Development Timeline](#development-timeline)
- [Current Status](#current-status)
- [Engineering Challenges & Decisions](#engineering-challenges--decisions)
- [Conceptual System Structure](#conceptual-system-structure)
- [What This Project Demonstrates](#what-this-project-demonstrates)
- [Why the Source Code Is Private](#why-the-source-code-is-private)

---

## What SnapExMenu Is

SnapExMenu is a multi-tenant SaaS platform that gives restaurants a complete digital operations layer: branded digital menus, branch and staff management, point-of-sale and order handling, inventory tracking, business analytics, and an affiliate/referral system for growth. It was designed as a connected ecosystem rather than a single-purpose QR-menu tool — the menu, the operations, and the business layer all share the same data model and administrative backbone.

I am the sole designer and developer of the platform: product architecture, backend systems, frontend interfaces, database design, deployment, and security hardening.

---

## System Overview

The platform is organized around a small number of interconnected systems that share a common permission model and data layer:

1. **Multi-branch management** — the organizational backbone
2. **RBAC / permission system** — access control across the whole platform
3. **Digital menu system** — the customer-facing product
4. **Restaurant operations / POS** — the operational core
5. **Affiliate / marketing system** — the growth and business layer

Each subsystem is described in detail below.

---

## Core Subsystems

### 1. Multi-Branch Management

A centralized administration layer supporting multiple restaurant branches under a single account, with data separation between branches and configurable access at every level.

- Centralized administration across branches
- Branch-level data separation
- User and role management
- Custom, branch-level, and department-level permissions
- User-level access control
- Centralized system and subscription settings
- Notification settings
- Activity logs and audit tracking

The system was architected so new branches, roles, users, and operational modules can be added without redesigning existing structures — an important constraint for a platform expected to grow across many independent restaurant accounts.

### 2. RBAC / Permission System

A flexible Role-Based Access Control system supporting permission scoping at multiple levels: **branch, department, role, and individual user**. This lets an account owner grant broad access to a manager while restricting a cashier to order entry, or give a branch-specific role no visibility into other branches at all.

The RBAC layer is paired with activity and audit tracking, so permission-sensitive actions across the platform can be reviewed after the fact — an important requirement for multi-user, multi-branch commercial deployments.

### 3. Digital Menu System

A library of **10+ responsive digital menu templates**, each customizable without developer involvement.

- Dynamic theming: custom colors, typography, and branding per restaurant
- Layout customization and multi-brand support
- Responsive, mobile-first design
- SEO and performance-oriented markup
- Template selection and configuration managed entirely through the administration panel

The goal was to let restaurant owners maintain a distinct visual identity across templates while keeping the underlying menu engine unified.

### 4. Restaurant Operations / POS

An integrated operational system connecting point-of-sale activity to the rest of the platform rather than treating each function as an isolated CRUD module:

- POS functionality with table and order management
- Kitchen order flow
- Invoice generation and multiple payment methods
- Ingredient-level inventory tracking with automatic deduction on order fulfillment
- Low-stock alerts and reorder threshold management
- Sales analytics (daily, weekly, monthly) at branch, user, and product level
- Activity logging across the operational flow

**The core operational relationship:**

```
Order → Payment → Inventory → Reporting → Audit
```

An order triggers a payment record, which triggers ingredient-level inventory deduction based on the items sold. Inventory changes feed into reporting (stock levels, low-stock alerts, sales trends), and every step — order creation, payment, inventory adjustment — is captured in the audit trail. This makes the operational data self-consistent: a manager reviewing today's sales report and a manager reviewing current stock levels are both looking at outputs of the same underlying transaction chain, not separately maintained numbers.

### 5. Affiliate / Marketing System

A referral and commission system built as a genuine business subsystem, not a bolt-on feature:

- Marketer accounts with custom, scoped permissions
- Unique referral links per marketer
- Conversion and subscription attribution tracking
- Automatic commission calculation, supporting both percentage-based and fixed-value commission plans
- Marketer dashboards showing earnings, subscription, and conversion statistics
- Financial activity logs
- A commission review and approval workflow before payout

This system connects marketing activity to real subscription outcomes: a referral link is tracked through to a paid subscription, a commission is calculated against the applicable plan, and that commission enters a review/approval workflow before being confirmed — giving the business a controlled, auditable path from referral to payout rather than an unmonitored auto-payout mechanism.

### 6. Administration Panels

The platform is composed of multiple administration interfaces, each scoped to a distinct operational responsibility (branch/staff administration, menu and branding management, operations/POS, affiliate management). The panels share the same authentication and RBAC foundation but present focused workflows for their domain.

This separation was a deliberate architectural choice:

- **Separation of responsibilities** — each panel exposes only what its workflow needs
- **Role-based access** — panel visibility and actions are governed by the same RBAC layer
- **Centralized configuration** — core settings remain consistent across panels
- **Auditability** — actions across panels are logged consistently
- **Scalability** — new panels can be added as new operational needs arise

---

## Architecture

### Design Principles

- Separation of concerns between presentation, business logic, and data layers
- Clean, modular structure favoring maintainability over premature optimization
- Reusable components across administration panels and menu templates
- Security-oriented design decisions at the authentication, authorization, and configuration layers
- A multi-tenant data model that isolates branch/account data while sharing a common codebase

### Backend

Built with **Python** and **Django**, using **Django REST Framework** for API design, **PostgreSQL** as the primary data store, **JWT** for authentication, and a custom RBAC layer for authorization. The data model is multi-tenant, with branch- and account-level isolation built into the schema and query layer rather than handled ad hoc per view.

### Frontend

Built with **React** and **Next.js**, using **TypeScript** and **JavaScript**, styled with **Tailwind CSS**. Interfaces are responsive by default across administration panels and customer-facing menus.

### Infrastructure

Deployed on a **VPS** using **Docker** and **Docker Compose** for containerized services, **Nginx** as a reverse proxy, and **Cloudflare** for CDN/DNS and edge protection. Configuration is environment-based, separating development from production settings.

> This section intentionally lists only technologies actually used in the project. No microservices, container orchestration platforms, managed cloud provider services, message queues, or real-time protocols are claimed, as none are part of the current implementation.

---

## Architecture Diagrams

### High-Level System Flow

```mermaid
flowchart TD
    A[Customer / Restaurant Staff] --> B[Frontend - React / Next.js]
    B --> C[Application / API Layer - Django REST Framework]
    C --> D[Business Modules]
    D --> E[(PostgreSQL Database)]
    C --> F[Infrastructure - Docker / Nginx / Cloudflare]
```

### Module Relationships

```mermaid
flowchart LR
    Auth[Authentication - JWT] --> RBAC[RBAC / Permissions]
    RBAC --> Branches[Multi-Branch Management]
    Branches --> Menus[Digital Menu System]
    Branches --> Orders[Orders / POS]
    Orders --> Inventory[Inventory Management]
    Orders --> Analytics[Sales Analytics]
    Inventory --> Analytics
    RBAC --> Affiliate[Affiliate / Marketing System]
    Affiliate --> Subscriptions[Subscriptions]
    Subscriptions --> Affiliate
    RBAC --> Audit[Activity / Audit Logs]
    Orders --> Audit
    Inventory --> Audit
    Affiliate --> Audit
```

### Deployment Flow

```mermaid
flowchart TD
    Client[Client Browser / Device] --> CF[Cloudflare - CDN / DNS]
    CF --> Nginx[Nginx - Reverse Proxy]
    Nginx --> App[Application Containers - Django / Next.js]
    App --> DB[(PostgreSQL - Persistent Data)]
```

---

## Security

The platform has been deployed to a VPS with production-oriented security practices rather than default configuration:

- Production hardening of the server and application configuration
- Environment variable separation between development and production secrets
- Authentication controls via JWT
- Authorization enforced through the RBAC layer at multiple scopes
- Access control aligned with branch, department, and role boundaries
- Audit logging of sensitive and permission-relevant actions
- Protection of sensitive configuration and credentials outside of source control
- Ongoing security review to identify and address vulnerabilities as the system evolves
- Deliberate reduction of attack surface at the infrastructure and application layers

This reflects realistic, ongoing security engineering for a production system — not a claim of exhaustive or certified security. No penetration testing certification or formal audit is claimed, and no system is described as fully secure.

---

## Deployment & Infrastructure

SnapExMenu runs on a **VPS**, containerized with **Docker** and **Docker Compose**, behind **Nginx** as a reverse proxy, with **Cloudflare** handling DNS, CDN, and edge-level protection.

```
Client
  ↓
Cloudflare (DNS / CDN / Edge Protection)
  ↓
Nginx (Reverse Proxy)
  ↓
Application Containers (Django + Next.js)
  ↓
PostgreSQL (Persistent Data)
```

Deployment work included environment-based configuration management, static/media file handling, and server hardening as part of moving the system from development to a production-facing environment.

---

## API & Backend Engineering

The backend is built as a set of RESTful services using Django REST Framework, covering:

- REST API design across the platform's business modules
- JWT-based authentication and RBAC-based authorization
- Data modeling for a multi-tenant, branch-isolated system
- Business logic connecting orders, payments, inventory, and reporting
- Input validation and structured error handling
- Relational data modeling across a large number of interconnected entities
- Activity logging integrated into the request/response lifecycle
- Coordination between independently developed modules (menus, operations, affiliate system) sharing a common auth/RBAC core

---

## Data Design

The data model connects a broad set of business entities that support the platform's operational workflows:

`Restaurants` · `Branches` · `Users` · `Roles` · `Permissions` · `Menus` · `Menu Items` · `Orders` · `Tables` · `Inventory` · `Ingredients` · `Marketers` · `Referrals` · `Subscriptions` · `Commissions` · `Activity Logs`

At a conceptual level:

- **Restaurants → Branches → Users/Roles** establishes the multi-tenant hierarchy and where permissions are scoped.
- **Menus → Menu Items** are branch-scoped and drive the customer-facing experience.
- **Orders → Tables → Inventory/Ingredients** capture the operational transaction chain described in the POS section.
- **Marketers → Referrals → Subscriptions → Commissions** capture the business/growth layer, attributing subscription revenue back to referral activity.
- **Activity Logs** attach across nearly all of the above, since most entities in the system are subject to audit tracking.

No public schema diagram is included, as the underlying database schema is part of the private codebase.

---

## UI / UX Engineering

UI/UX was a substantial part of this project, not an afterthought layered on top of the backend.

- End-to-end UI/UX design work, including time spent in **Figma** during the design process
- Information architecture across administration panels and customer-facing menus
- Consistent, reusable interface patterns across dashboards
- Responsive design across desktop and mobile, with mobile-first considerations for customer-facing menus
- Dashboard usability for staff performing day-to-day operational tasks (orders, inventory, reporting)
- Distinct design considerations for administrative workflows (data-dense, task-oriented) versus customer-facing menus (brand-driven, visual)

No public Figma file is linked here, as design files are part of the private project assets.

---

## Performance Considerations

Performance work has focused on practical, production-relevant areas rather than isolated benchmarking:

- Efficient database access patterns for a multi-tenant, relationally connected schema
- Responsive frontend interfaces across administration panels and menus
- Optimized static asset delivery via Nginx and Cloudflare
- Production server configuration for static/media file handling
- SEO-oriented considerations for customer-facing menu pages

No specific benchmark numbers, uptime percentages, or load test results are published, as no formal measurements are available to report accurately.

---

## Tech Stack

### Backend
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django%20REST%20Framework-A30000?style=flat)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

### Database
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

### Infrastructure
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)

### Security
Role-Based Access Control · JWT Authentication · Environment-Based Configuration · Audit Logging

### Design
Figma · Responsive / Mobile-First UI Design

---

## Development Timeline

Project started **21 July 2025**. Development has progressed through the following conceptual phases; exact per-phase dates are not tracked publicly, only the project start date is confirmed.

| Phase | Focus |
|---|---|
| **1. Product Foundation** | Core SaaS architecture, restaurant/menu foundation, initial backend and frontend systems |
| **2. Administration** | Multi-branch management, users and roles, permissions, activity tracking |
| **3. Digital Menu Ecosystem** | 10+ templates, dynamic theming, branding, responsive UX, SEO/performance |
| **4. Restaurant Operations** | POS, tables, orders, kitchen workflow, inventory, analytics |
| **5. Business Systems** | Affiliate/referral management, subscription tracking, commission workflows |
| **6. Production** | VPS deployment, Docker, Nginx, Cloudflare, security hardening |
| **7. Current Development** | Multiple administration panels, continued platform improvements, Android application development |

---

## Current Status

**Implemented and in production use:**

- Core SaaS platform and multi-tenant foundation
- Multi-branch administration
- RBAC / permission system
- Digital menu system with 10+ templates
- POS, order management, and inventory tracking
- Sales analytics and reporting
- Affiliate / referral system
- Production deployment on VPS with Docker, Nginx, and Cloudflare
- Security hardening for production use

**Currently evolving:**

- Continued platform improvements across existing administration panels
- Additional administrative capabilities
- Android application development

---

## Engineering Challenges & Decisions

**Challenge:** Supporting multiple branches with different access levels for different staff roles.
**Approach:** A fine-grained RBAC system with scoped access control at the branch, department, role, and user level, rather than a single flat permission set.

**Challenge:** Supporting distinct visual identities for different restaurants on a shared platform.
**Approach:** A dynamic theme and template architecture — 10+ templates with configurable colors, typography, and branding — so visual customization doesn't require per-restaurant custom code.

**Challenge:** Connecting restaurant operations so data stays consistent across orders, inventory, and reporting.
**Approach:** An integrated operational workflow where orders drive inventory deduction, and both feed the same reporting/audit layer, rather than maintaining separate, disconnected records for each.

**Challenge:** Maintaining reliability in a production, customer-facing environment.
**Approach:** Containerized deployment (Docker/Docker Compose), a reverse proxy (Nginx), environment-based configuration separation, and ongoing security hardening.

---

## Conceptual System Structure

> This is a conceptual representation of the platform's major systems — **not** the actual private source tree.

```
snapexmenu/
├── Web Applications
├── Administration
├── Authentication & Authorization
├── Restaurant Operations
├── Digital Menus
├── Inventory
├── Analytics
├── Affiliate System
├── APIs
├── Infrastructure
└── Security & Auditing
```

---

## What This Project Demonstrates

- Full-stack product development, from data model to deployed infrastructure
- Multi-tenant SaaS architecture with branch-level data isolation
- Design and implementation of a scoped RBAC system
- Business logic spanning operational (POS/inventory) and commercial (affiliate/commissions) domains
- REST API design and backend data modeling
- Frontend engineering with React/Next.js and responsive, reusable UI patterns
- UI/UX design work, including use of Figma in the design process
- Production deployment using Docker, Nginx, and Cloudflare
- Security-conscious configuration and ongoing hardening of a live system
- System modularity that allows new administration panels and features to be added over time
- Product thinking — building an interconnected ecosystem rather than a set of disconnected features

---

## Why the Source Code Is Private

SnapExMenu is a commercial, revenue-generating product, and its source code is intellectual property tied to an active business. Keeping it private is a standard and necessary decision for a commercial SaaS platform, not a lack of confidence in the work.

This repository exists instead to document the engineering behind the product: the architecture, the subsystems, the technology choices, and the decisions made while building it — so the work is inspectable and evaluable without exposing the codebase that powers a live commercial service.

---

<p align="center"><sub>This repository is a technical showcase. It does not contain the production source code of SnapExMenu.</sub></p>