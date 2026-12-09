# Prashant Maharana — Software Engineer

**Backend (Go, Java / Spring Boot) · Mobile (Flutter) · ~2 years · India**

[LinkedIn](https://www.linkedin.com/in/prashant-maharana-687279212) · [GitHub](https://github.com/prashant182002) · prashant182002@gmail.com

---

## Backend Work

### Sports For Life (SFL): Go microservices · Apr 2026 – Oct 2026

A sports platform (50K+ users) built as microservices behind a Go API gateway, deployed on AWS.

```
 apps / Web / Admin
          │
          ▼
  API Gateway (Go, Gin)  ── JWT check, permission check, scope headers, routing
          │
   ┌──────┼──────────────────┐
   ▼      ▼                  ▼
 Auth & Permission     Core business     Other Go services
 Service (Go)          service           (feature flags, player data)
          │
   MongoDB + Redis
```

**What I built**
- **Scoped RBAC system (Auth & Permission Service):**
  - Roles, permissions and user-role assignments in Go and MongoDB, scoped to resources (academy, venue, tournament, coaching center).
  - Each user's resolved permissions sit in a **Redis write-through cache**, so permission checks on every request are fast.
  - Every role or permission change is recorded in an **audit log**.
- **Auth flow for 50K+ users:**
  - **ES256-signed JWTs**, verified at the gateway.
  - **Rotating refresh tokens**, stored only as SHA-256 hashes.
  - **Per-device sessions**, and "log out from all devices" through a Redis session blacklist.
- **Multi-academy support, end to end:**
  - The gateway works out every academy a user can access from their scoped roles.
  - It injects **scope headers**, so downstream services filter data per tenant.
  - It keeps the old single-academy response, so older app versions don't break.
- **Deployment:** Docker images built by GitHub Actions, pushed to **AWS ECR** and run on **AWS ECS**.

**Design choices**
- **Gateway:** auth, rate limiting and security checks happen once at the gateway, not in every service.
- **Separate auth service:** only it holds the signing key, and the other services trust the gateway's headers.
- **Strangler pattern:** new features moved into Go services step by step, without rewriting the old backend.
- **Code layout:** router → handler → repository. Handlers never touch the database directly.

**Stack:** Go, Gin, MongoDB, Redis, JWT, Docker, AWS (ECS, ECR), GitHub Actions

### Zealthix Technologies: Java / Spring Boot microservices · Jan 2025 – Mar 2026

A multi-tenant health-benefits platform. Companies buy health plans for their employees, members book doctor visits, lab tests and pharmacy orders, and the platform works out coverage, takes payment and pays the providers.

**What I built**
- **Order Management Service (Java 17 / Spring Boot 3):**
  - Handles policies and members, bookings, claims, provider billing and payouts.
  - Runs on **PostgreSQL**, with **Flyway**-versioned schema migrations.
- **Rule-based eligibility and pricing engine.** For each item it checks every plan rule:
  - SKU coverage and per-transaction limits
  - waiting periods
  - spend caps and visit frequency
  - family-relation checks

  It then splits the cost into **deductible → wallet → copay** and picks the rule with the **lowest amount the member pays**.
- **Payment integration:**
  - **Razorpay and Cashfree** sit behind one pluggable gateway interface (strategy pattern), with per-tenant config.
  - A payment is verified server to server before the booking is created.
  - Cancellations are refunded automatically, and providers get **bank payouts**.
  - Retrying verification never creates a double booking, because the booking is upserted.
- **Event-driven sync:** consumes **appointment-status events from Azure Event Hubs** to keep bookings up to date, and calls other services through **OpenFeign** REST clients.
- **Shared platform work:** contributed to the shared Spring Boot library (per-tenant database routing, JWT authentication) and to the Account service's event-driven tenant onboarding.

**Stack:** Java 17, Spring Boot 3, JPA/Hibernate, PostgreSQL, Flyway, Azure Event Hubs, OpenFeign, JUnit, Docker

*The company code is private. I'm happy to walk through the design and code in an interview.*

---

## Open Source (Go)

| Project | Contribution | Status |
|---|---|---|
| [registrator](https://github.com/fayrus/registrator): registers Docker containers in Consul and etcd | [Fixed etcd server version detection](https://github.com/fayrus/registrator/pull/133), with tests | ✅ Merged, released in v9.2.28 |
| [JanusGate](https://github.com/alan-shabrandi/JanusGate): Go API gateway | [Per-route circuit breaker config](https://github.com/alan-shabrandi/JanusGate/pull/16), with tests | 🔄 In review |

---

## Live Apps (Flutter): 13+ shipped on the App Store and Google Play

| App | What it is | Links |
|---|---|---|
| **SFL** | Sports consumer app, 50K+ downloads, 4.9★ | [App Store](https://apps.apple.com/in/app/sfl-your-sport-your-journey/id6723897007) · [Play](https://play.google.com/store/apps/details?id=com.sportsforlife.sflapp&hl=en_IN) |
| **SFL Partner** | Academy management (sole owner) | [App Store](https://apps.apple.com/in/app/sfl-partner/id6761198071) · [Play](https://play.google.com/store/apps/details?id=com.sportsforlife.sfladmin&hl=en_IN) |
| **Zeal Health · ZealRx** | Healthcare apps | [Zeal Health](https://play.google.com/store/apps/details?id=com.zealthix.zeal&hl=en) · [ZealRx](https://play.google.com/store/apps/details?id=com.zealthix.zeal_rx&hl=en) |
| **KFuture · SwasthOPD · Carenova** | White-label clients on one shared platform | [KFuture](https://play.google.com/store/apps/details?id=com.kstar.kFuture&hl=en) · [SwasthOPD](https://play.google.com/store/apps/details?id=com.swasthopd.swasth_opd&hl=en) · [Carenova](https://play.google.com/store/apps/details?id=com.carenova.carenova&hl=en) |
| **Others** | Client apps (travel, tourism and more) | [Yatra](https://play.google.com/store/apps/details?id=com.yatra.base&hl=en) · [Rajasthan OBMS](https://play.google.com/store/apps/details?id=com.obms.tourist&hl=en) · [Botshot](https://play.google.com/store/apps/details?id=com.botshot.app&hl=en) · [IGX](https://play.google.com/store/apps/details?id=com.igx.android.app.prod&hl=en) · [YouMatter](https://play.google.com/store/apps/details?id=com.sudlife.youmatter.app.uat&hl=en) · [Happy Now](https://play.google.com/store/apps/details?id=com.applore.happnow&hl=en) |

---

## Problem Solving

**Codeforces Specialist** · **LeetCode Knight** · **CodeChef 4★**
