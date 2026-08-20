# SnapExMenu

### Commercial Restaurant SaaS Platform

A full-stack, multi-tenant restaurant operations platform combining:

**Digital Menus • Multi-Branch Management • RBAC • POS • Inventory • Analytics • Affiliate Management**

| | |
|---|---|
| **Status** | Commercial / Private Source |
| **Started** | July 2025 |
| **Development** | Actively evolving |
| **Repository** | Public engineering showcase |
| **Production source** | Private |

This repository documents the architecture, engineering decisions, and technical scope of a real commercial SaaS product that I designed, built, deployed, secured, and continue to develop as a solo engineer. The production codebase is private; this showcase exists to make the engineering behind it inspectable.

---

## Table of Contents

- [Project at a Glance](#project-at-a-glance)
- [Platform Capabilities](#platform-capabilities)
- [Product Story](#product-story)
- [Core Subsystems](#core-subsystems)
- [System Relationships](#system-relationships)
- [Architecture](#architecture)
- [Architecture Diagrams](#architecture-diagrams)
- [Product Interface](#product-interface)
- [UI / UX Engineering](#ui--ux-engineering)
- [Security](#security)
- [Deployment & Infrastructure](#deployment--infrastructure)
- [Data Design](#data-design)
- [Engineering Challenges & Decisions](#engineering-challenges--decisions)
- [Development Timeline](#development-timeline)
- [Current Status](#current-status)
- [Engineering Ownership](#engineering-ownership)
- [What This Project Demonstrates](#what-this-project-demonstrates)
- [Tech Stack](#tech-stack)
- [Why the Source Code Is Private](#why-the-source-code-is-private)

---

## Project at a Glance

| Area | Scope |
|---|---|
| Product | Multi-tenant Restaurant SaaS |
| Architecture | Modular full-stack SaaS, separation of concerns |
| Backend | Python / Django / Django REST Framework |
| Frontend | React / Next.js / TypeScript |
| Database | PostgreSQL |
| Infrastructure | Docker / Docker Compose / Nginx / Linux VPS / Cloudflare |
| Authorization | JWT + Scoped RBAC (branch / department / role / user) |
| UI/UX | Figma-driven design, responsive interfaces |
| Mobile | Android application in development |
| Status | Actively evolving |
| Source | Private (commercial product) |

---

## Platform Capabilities

- **Multi-Branch Management** — centralized administration across restaurant branches
- **RBAC & Scoped Permissions** — branch, department, role, and user-level access control
- **Digital Menu Platform** — 10+ customizable, responsive menu templates
- **POS & Order Management** — table, order, and kitchen workflow handling
- **Inventory & Ingredient Tracking** — automatic deduction, low-stock alerts
- **Analytics & Reporting** — daily/weekly/monthly sales insight at multiple levels
- **Affiliate & Referral Management** — marketer accounts, tracked conversions, commissions
- **Multiple Administration Panels** — scoped interfaces per operational domain
- **Security & Audit Logging** — authentication, authorization, and activity tracking
- **Android Application** — currently in development

---

## Product Story

SnapExMenu did not start as a finished platform — it evolved as a connected restaurant operating ecosystem, with each phase building on the data model and permission structure of the last:

```
Digital Menu
     ↓
Restaurant SaaS Foundation
     ↓
Multi-Branch Management
     ↓
Restaurant Operations (POS / Orders)
     ↓
Inventory Management
     ↓
Affiliate / Business Systems
     ↓
Production Deployment
     ↓
Multiple Administration Panels
     ↓
Android Application (in progress)
```

This progression matters architecturally: because branches, RBAC, and the core data model were established early, later systems — POS, inventory, affiliate management — were built as extensions of the same tenancy and permission model rather than as disconnected features bolted on afterward. The result is a platform where a single action (e.g. completing an order) can consistently ripple through inventory, analytics, and audit logs, because those systems were designed to share data from the start rather than being reconciled after the fact.

---

## Core Subsystems

### 1. Multi-Branch Management

**What it does:** Provides centralized administration for multiple restaurant branches under one account, with data separation between branches and configurable access at every organizational level.

**Why it exists:** Restaurants with more than one location need a way to manage shared settings (branding, subscription, notifications) centrally while keeping branch-specific data — orders, inventory, staff — properly isolated.

**Engineering considerations:** Branch isolation had to be enforced at the data-access layer, not just the UI, so that a user scoped to one branch cannot query or infer data belonging to another. The system was built so new branches, roles, and modules can be added without restructuring existing tenants.

**Connections:** Every other subsystem — menus, orders, inventory, analytics, affiliate tracking — is scoped through the branch hierarchy established here.

### 2. RBAC / Authorization

**What it does:** A scoped Role-Based Access Control system supporting permissions at the **branch, department, role, and individual user** level.

**Why it exists:** A multi-branch restaurant business has genuinely different access needs per person — an owner needs cross-branch visibility, a branch manager needs full access to one branch, and a cashier needs access to order entry only. A flat permission model can't represent this cleanly.

**Engineering considerations:** Permission checks needed to be resolvable consistently across every panel and API endpoint without duplicating authorization logic per module, which shaped the decision to centralize scope resolution rather than hand-roll checks per feature.

**Connections:** RBAC is the authorization backbone for every administration panel, every operational action, and the affiliate system's marketer-scoped permissions.

### 3. Digital Menu System

**What it does:** A library of **10+ responsive digital menu templates** with dynamic theming — custom colors, typography, branding, and layout — configurable entirely through the administration panel.

**Why it exists:** Restaurants need a distinct visual identity without requiring developer involvement for every branding change or seasonal update.

**Engineering considerations:** Templates share a common menu-rendering engine while allowing independent visual customization per restaurant, which required separating menu *content* (items, categories, pricing) from menu *presentation* (theme, layout, branding) at the data level.

**Connections:** Menu items feed directly into the POS/order system, so a change to pricing or availability in the menu system is immediately reflected in order-taking.

### 4. Restaurant Operations / POS

**What it does:** An integrated operational system covering point-of-sale, table management, order handling, kitchen order flow, invoice generation, and multiple payment methods.

**Why it exists:** Order-taking, kitchen fulfillment, and payment needed to function as one coherent workflow rather than separate tools, since inconsistencies between them directly affect a restaurant's ability to operate.

**Engineering considerations:** The system was designed around the operational chain described below, so that an order's downstream effects — inventory deduction, reporting, audit trail — happen consistently rather than being manually reconciled.

**Connections:** Directly drives inventory deduction and analytics; every order and payment is captured in the audit log.

### 5. Inventory Management

**What it does:** Ingredient-level inventory tracking with automatic deduction as orders are fulfilled, low-stock alerts, and reorder threshold management.

**Why it exists:** Menu items are made of ingredients, not tracked as standalone stock units — deducting inventory at the ingredient level (rather than per dish) gives restaurants an accurate picture of what's actually running low.

**Engineering considerations:** Automatic deduction required a reliable mapping between menu items and their constituent ingredients, and a way to keep that mapping in sync as menus change without breaking historical order data.

**Connections:** Consumes data from the order system, feeds stock-level data into analytics, and triggers alerts independent of the reporting cycle.

### 6. Affiliate / Marketing System

**What it does:** A referral and commission system for marketer accounts — unique referral links, conversion tracking, subscription attribution, and automatic commission calculation (percentage-based or fixed-value), followed by a review and approval workflow before payout.

**Why it exists:** Growth for a SaaS product benefits from a structured referral channel, but commission payouts need to be auditable and controlled rather than automatic and unreviewed.

**Engineering considerations:** The system had to attribute a subscription back to a specific referral reliably, calculate commission against the correct plan, and route the result through an approval step — meaning commission calculation and commission *payout* are deliberately separated in the workflow.

**Connections:** Reads subscription data to calculate commissions, and writes to the same financial activity/audit log used elsewhere in the platform.

### 7. Administration Panels

**What it does:** Multiple administration interfaces, each scoped to a distinct operational domain (branch/staff administration, menu and branding management, operations/POS, affiliate management), sharing one authentication and RBAC foundation.

**Why it exists:** Different operational roles need different tools — a branch manager's daily interface should not resemble an affiliate manager's dashboard, even though both sit on the same platform.

**Engineering considerations:** Splitting the platform into scoped panels while keeping a single source of truth for auth, permissions, and core settings required a consistent shared foundation beneath domain-specific UIs.

**Connections:** All panels authenticate and authorize through the same RBAC layer, and all log activity to the same audit system.

### 8. Analytics & Reporting

**What it does:** Sales analytics (daily, weekly, monthly) broken down at branch, user, and product level, built on top of order and inventory data.

**Why it exists:** Restaurant owners and managers need visibility into performance without manually cross-referencing order, payment, and stock records.

**Engineering considerations:** Because analytics is derived from the same operational data used for inventory deduction and audit logging, the reporting stays consistent with what actually happened operationally, rather than being maintained as a separate, potentially divergent dataset.

**Connections:** Consumes data from orders, payments, and inventory; scoped by the same branch/RBAC boundaries as everything else.

---

## System Relationships

**Operational hierarchy:**

```
Restaurant
    ↓
Branches
    ↓
Users / Roles / Permissions
    ↓
Menus / Orders / POS
    ↓
Inventory
    ↓
Analytics
    ↓
Audit Logs
```

**Business / affiliate flow:**

```
Marketer
    ↓
Referral
    ↓
Subscription
    ↓
Commission
    ↓
Review / Approval
```

These two flows intersect at the RBAC and audit layers: both operational and business actions are scoped by the same permission system and recorded in the same activity log, which is what allows the platform to be administered as one coherent product rather than a set of loosely related tools.

---

## Architecture

### Application Architecture

SnapExMenu follows a modular architecture inspired by separation-of-concerns principles: presentation, business logic, and data access are kept distinct across the platform's modules. Components — UI elements, permission checks, data models — are built to be reused across administration panels and menu templates rather than duplicated per feature.

### Backend Architecture

Built with **Python** and **Django**, using **Django REST Framework** to expose the platform's functionality as RESTful APIs. **JWT** handles authentication, with a custom RBAC layer enforcing authorization at the branch, department, role, and user scope. The backend is structured around business modules (branches, menus, orders, inventory, affiliate) that share a common authentication and permission core.

### Frontend Architecture

Built with **React** and **Next.js**, using **TypeScript** and **JavaScript**, styled with **Tailwind CSS**. Administration panels and customer-facing menu interfaces are built as distinct experiences — data-dense and workflow-oriented for administration, visual and brand-driven for menus — while sharing a common design system.

### Data Architecture

A multi-tenant relational data model in **PostgreSQL**, with branch- and account-level isolation enforced in the schema and query layer rather than handled ad hoc per view. Entities are structured to support the operational and business flows described above without duplicating data across modules.

### Infrastructure Architecture

Deployed on a **Linux VPS**, containerized with **Docker** and **Docker Compose**, behind **Nginx** as a reverse proxy, with **Cloudflare** providing DNS, CDN, and edge-level protection. Configuration is environment-based, keeping development and production settings separate.

### Authorization Architecture

Authorization is centralized rather than implemented per feature: a request is authenticated via JWT, then resolved against the RBAC layer at the appropriate scope (branch, department, role, or user) before an operation is permitted. This keeps permission logic consistent across administration panels, operational modules, and the affiliate system.

> **Scope note:** The architecture intentionally does not include microservices, container orchestration platforms (e.g. Kubernetes), managed cloud provider services, message queues, WebSockets, or CI/CD platforms. These are not part of the current implementation and are not claimed here.

---

## Architecture Diagrams

### High-Level Architecture

```mermaid
flowchart TD
    A[Client] --> B[Frontend - React / Next.js]
    B --> C[Django / DRF - API Layer]
    C --> D[Business Modules]
    D --> E[(PostgreSQL)]
```

### Authorization Flow

```mermaid
flowchart TD
    A[User] --> B[Authentication - JWT]
    B --> C[RBAC]
    C --> D[Scope Resolution - Branch / Department / Role / User]
    D --> E{Allowed?}
    E -->|Yes| F[Operation Executed]
    E -->|No| G[Access Denied]
```

### Operational Flow

```mermaid
flowchart LR
    A[Order] --> B[Payment]
    B --> C[Inventory Update]
    C --> D[Analytics]
    D --> E[Audit Log]
```

### Affiliate Flow

```mermaid
flowchart LR
    A[Referral] --> B[Conversion]
    B --> C[Subscription]
    C --> D[Commission]
    D --> E[Review / Approval]
```

### Deployment Architecture

```mermaid
flowchart TD
    A[Client] --> B[Cloudflare - DNS / CDN]
    B --> C[Nginx - Reverse Proxy]
    C --> D[Docker Containers]
    D --> E[Application - Django / Next.js]
    E --> F[(PostgreSQL)]
```

---

## Product Interface

UI/UX was treated as a first-class part of this product, not an afterthought layered on top of the backend. The sections below are structured to hold real product screenshots as they become available.

### Administration
<!-- Add screenshot here: assets/screenshots/admin-dashboard.png -->

### Restaurant Operations / POS
<!-- Add screenshot here: assets/screenshots/pos-operations.png -->

### Digital Menu Templates

![SnapExMenu — 10+ Responsive Menu Templates](assets/screenshots/menu-templates.png)

*10+ responsive menu templates with dynamic branding and theming.*

### Inventory Management
<!-- Add screenshot here: assets/screenshots/inventory.png -->

### Affiliate Management
<!-- Add screenshot here: assets/screenshots/affiliate-dashboard.png -->

### Multi-Branch Management
<!-- Add screenshot here: assets/screenshots/branch-management.png -->

> Screenshots are intentionally omitted from this showcase for now rather than fabricated. This section is structured so real product visuals can be added under `assets/screenshots/` without restructuring the README.

---

## UI / UX Engineering

UI/UX design was a substantial, hands-on part of this project, including time spent in **Figma** during the design process.

- **Information architecture** — structuring navigation and workflows across administration panels and customer-facing menus
- **Dashboard design** — data-dense, task-oriented layouts for staff performing daily operational work (orders, inventory, reporting)
- **Responsive design** — consistent behavior across desktop and mobile
- **Mobile-first customer menus** — the customer-facing menu experience was designed mobile-first, reflecting how customers actually access digital menus
- **Reusable UI patterns** — shared components across panels to keep the interface consistent as new panels and features were added
- **Visual consistency** — a coherent design language across otherwise very different interfaces (operational dashboards vs. brand-driven customer menus)
- **Multiple menu template designs** — 10+ distinct visual templates, each supporting independent branding customization

No public Figma file is linked here, as design files are part of the private project assets.

---

## Security

Security has been treated as an ongoing engineering responsibility rather than a one-time setup step.

- **JWT authentication** for verifying identity across the platform
- **RBAC authorization** enforced at branch, department, role, and user scope
- **Branch-level access boundaries**, preventing cross-branch data exposure
- **Department- and user-level permissions** for fine-grained control within a branch
- **Environment-based secrets management**, separating development and production configuration
- **Production configuration hardening** as part of the VPS deployment process
- **Audit logging** of sensitive and permission-relevant actions across the platform
- **Reduced attack surface** through deliberate configuration choices at the infrastructure and application layers
- **Ongoing security review** to identify and address vulnerabilities as the system evolves

This reflects realistic, ongoing security engineering for a live production system. No security certification, formal compliance status, penetration testing engagement, or claim of zero vulnerabilities is made — this is continuous hardening work, not a completed guarantee.

---

## Deployment & Infrastructure

SnapExMenu is deployed on a **Linux VPS**, containerized with **Docker** and **Docker Compose**, behind **Nginx** as a reverse proxy, with **Cloudflare** in front for DNS, CDN, and edge-level protection.

```
Cloudflare (DNS / CDN)
        ↓
Nginx (Reverse Proxy)
        ↓
Docker / Docker Compose
        ↓
Django / Next.js (Application)
        ↓
PostgreSQL
```

Deployment work included environment-based configuration management, static and media file handling, and server hardening as part of moving the system from development into a production-facing environment — this was a real deployment to a real server, not a theoretical infrastructure design.

---

## Data Design

The data model connects a broad set of business entities supporting the platform's operational and business workflows:

`Restaurants` · `Branches` · `Users` · `Roles` · `Permissions` · `Menus` · `Menu Items` · `Orders` · `Tables` · `Inventory` · `Ingredients` · `Marketers` · `Referrals` · `Subscriptions` · `Commissions` · `Activity Logs`

**Conceptual relationships:**

- **Restaurants → Branches → Users/Roles** establishes the multi-tenant hierarchy and where permissions are scoped.
- **Menus → Menu Items** are branch-scoped and drive the customer-facing experience and order-taking.
- **Orders → Tables → Inventory/Ingredients** form the operational transaction chain described earlier.
- **Marketers → Referrals → Subscriptions → Commissions** form the business/growth layer, attributing subscription revenue back to referral activity.
- **Activity Logs** attach across nearly all entities above, since most operations in the system are subject to audit tracking.

No schema diagram or database export is included, as the underlying schema is part of the private codebase.

---

## Engineering Challenges & Decisions

**Challenge:** Isolating data across multiple restaurant branches sharing one platform.
**Engineering Decision:** Enforce branch isolation at the data-access layer, not just the UI, with branch scope built into the query layer.
**Result / Benefit:** Users and roles scoped to one branch cannot access or infer another branch's data, even as new branches are added.

**Challenge:** Supporting genuinely different access needs across owners, managers, and staff.
**Engineering Decision:** A fine-grained RBAC system with permission scoping at branch, department, role, and user level, resolved through a centralized authorization layer.
**Result / Benefit:** Permission logic stays consistent across every panel and API endpoint instead of being reimplemented per feature.

**Challenge:** Letting restaurants maintain a distinct visual identity without developer involvement.
**Engineering Decision:** Separate menu content from menu presentation, supporting 10+ templates with independent theming, typography, and branding.
**Result / Benefit:** Visual customization happens entirely through the administration panel.

**Challenge:** Keeping orders, inventory, and reporting consistent with each other.
**Engineering Decision:** Build an integrated operational chain — order → payment → inventory deduction → analytics → audit — instead of isolated CRUD modules.
**Result / Benefit:** Reports and stock levels reflect what actually happened operationally, rather than being reconciled separately after the fact.

**Challenge:** Serving different operational roles (branch admin, POS operator, affiliate manager) without one monolithic interface.
**Engineering Decision:** Multiple scoped administration panels sharing one authentication and RBAC foundation.
**Result / Benefit:** Each role gets a focused interface while permissions and audit logging remain centrally consistent.

**Challenge:** Moving from development to a reliable production environment.
**Engineering Decision:** Containerized deployment with Docker/Docker Compose, Nginx as a reverse proxy, and environment-based configuration separation.
**Result / Benefit:** A real, working production deployment on a VPS, rather than a local-only project.

**Challenge:** Reducing security risk in a live, customer-facing system.
**Engineering Decision:** Ongoing production hardening, secrets separation, and audit logging, treated as continuous work rather than a one-time setup.
**Result / Benefit:** A security posture that improves over time as the platform evolves, rather than a static configuration set once at launch.

---

## Development Timeline

Project started **21 July 2025** — this is the only confirmed date. The phases below describe the platform's conceptual evolution; exact per-phase dates are not tracked publicly.

```
July 2025
    ↓
Product Foundation
    ↓
Administration (Multi-Branch, RBAC, Activity Tracking)
    ↓
Digital Menu Ecosystem (10+ Templates, Theming)
    ↓
Restaurant Operations (POS, Orders, Kitchen Workflow)
    ↓
Business Systems (Affiliate, Subscriptions, Commissions)
    ↓
Production Deployment (VPS, Docker, Nginx, Cloudflare)
    ↓
Multiple Administration Panels
    ↓
Current: Android Application Development
```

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

### Implemented

- Core multi-tenant SaaS platform
- Multi-branch administration
- RBAC / permission system (branch, department, role, user)
- Digital menu system with 10+ templates and dynamic theming
- POS, table management, order handling, and kitchen workflow
- Ingredient-level inventory tracking with automatic deduction
- Sales analytics and reporting (branch, user, product level)
- Affiliate / referral system with commission workflows
- Multiple administration panels
- Activity logs and audit tracking

### Production / Deployment

- Deployed to a Linux VPS
- Containerized with Docker and Docker Compose
- Nginx reverse proxy configuration
- Cloudflare DNS/CDN in front of the deployment
- Production-oriented security hardening

### Currently Evolving

- Continued improvements across existing administration panels
- Additional administrative capabilities
- **Android application** — in active development

---

## Engineering Ownership

The platform was designed and developed by me, across every layer of the product:

- Product and system architecture
- Backend engineering (Django / DRF)
- API design and development
- Database design and data modeling
- Frontend engineering (React / Next.js / TypeScript)
- UI/UX design, including Figma work
- Authentication and authorization (JWT + RBAC)
- Infrastructure setup and Docker-based deployment
- VPS configuration and server hardening
- Production troubleshooting
- Ongoing feature development and platform maintenance

---

## What This Project Demonstrates

- Full-stack engineering across backend, frontend, and infrastructure
- Multi-tenant SaaS architecture with real data isolation
- Design and implementation of a scoped RBAC system
- Relational data modeling for a system with many interconnected entities
- Business workflow engineering spanning operations (POS/inventory) and commercial logic (affiliate/commissions)
- REST API design and backend business logic
- UI/UX design, including structured use of Figma
- Real production deployment: Docker, Nginx, Cloudflare, VPS
- Security-conscious engineering as an ongoing practice, not an afterthought
- Product thinking — an interconnected ecosystem, not a set of disconnected features
- Long-term system evolution — a project actively maintained and extended over time, including a new mobile client currently in development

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
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

### Database
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

### Infrastructure
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_VPS-FCC624?style=flat&logo=linux&logoColor=black)

### Security
Role-Based Access Control (RBAC) · JWT Authentication · Audit Logging · Environment-Based Configuration

### Design
Figma · Responsive / Mobile-First UI Design

---

## Why the Source Code Is Private

SnapExMenu is a commercial, revenue-generating product, and its source code is intellectual property tied to an active business. Keeping it private is a standard decision for a commercial SaaS platform, not a lack of confidence in the underlying work.

This repository intentionally exposes:

- Architecture and system design
- Engineering decisions and trade-offs
- Technical scope and subsystem relationships
- Deployment approach
- Security principles and practices

without exposing proprietary implementation details or the production codebase.

---

<p align="center"><sub>This repository is a technical showcase. It does not contain the production source code of SnapExMenu.</sub></p>