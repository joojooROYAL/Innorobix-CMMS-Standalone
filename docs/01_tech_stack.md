# Tech Stack & Architecture Decisions — Innorobix CMMS
**Date:** 2026-05-16 (revised — Docker removed, dependencies trimmed)
**Status:** Decided — do not change without updating this document

---

## Decision Summary

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Backend API | Python + FastAPI | Developer comfort, sync-friendly, AI ecosystem |
| Database | PostgreSQL 16 | Superior to SQL Express; free, robust, JSON support |
| DB driver | psycopg2-binary | Standard sync PostgreSQL driver — simple, stable |
| ORM | SQLAlchemy 2.x (sync) | Pythonic, mature, no async complexity needed at CMMS scale |
| Migrations | Alembic | Tracks and applies schema changes in order |
| Config | pydantic-settings | Loads config.env into typed Python object |
| JWT | PyJWT | Standard, actively maintained JWT library |
| Passwords | bcrypt | Direct bcrypt hashing — no wrapper needed |
| Frontend | React 18 + Vite | Largest ecosystem, best AI tooling support |
| PWA | Vite PWA Plugin (Workbox) | Service worker, installable on mobile, push notifications |
| Styling | Tailwind CSS | Utility-first, fast, consistent mobile layout |
| Components | shadcn/ui | Copies component source into project — zero bundle cost |
| Routing | React Router v6 | Client-side routing for SPA |
| HTTP client | Axios | Clean interceptor pattern for token refresh |
| Real-time | FastAPI WebSockets | Native support, no extra infrastructure needed |
| Static files | FastAPI StaticFiles | Serves React build directly — no nginx needed |
| Background tasks | APScheduler | **Phase 1+** — PM scheduling, notifications (not in Phase 0) |
| Windows service | pywin32 (win32serviceutil) | Native Windows service registration — no alternative |
| Windows installer | Inno Setup | Free, mature, produces a standard signed .exe |
| File storage | Local filesystem | Simple, no external dependency |
| Email | SMTP (configurable) | Customer provides mail server or any SMTP relay |

**Removed from original plan:** Docker, nginx, Redis, Celery, asyncpg, python-jose, passlib — all eliminated.  
**Deferred to Phase 1:** APScheduler (not needed until PM scheduling is built).

---

## Why Sync SQLAlchemy, Not Async

Async SQLAlchemy requires `await` on every database call and more complex session management. It exists to serve thousands of concurrent connections — a use case that does not apply to a CMMS serving 10–200 users on a private network. FastAPI runs sync handlers in a thread pool automatically. The result is identical performance at CMMS scale with significantly simpler code.

---

## Deployment Architecture

Two native Windows services. Nothing else.

```
Windows Server
├── Service: InnorobixCMMS-DB    (PostgreSQL 16)
└── Service: InnorobixCMMS       (Python/FastAPI + APScheduler)
```

```
C:\InnorobixCMMS\
├── app\        ← Python application
├── frontend\   ← Compiled React build
├── python\     ← Embedded Python 3.12
├── postgres\   ← PostgreSQL data directory
├── media\      ← Uploads (photos, documents)
├── backups\    ← Scheduled DB backups
├── logs\       ← Application logs
└── config.env  ← All config (managed by UI)
```

---

## Windows Installer Flow

1. Customer runs `InnorobixCMMS-Setup.exe`
2. Installer silently extracts and configures everything
3. Registers and starts both Windows services
4. Opens browser to `http://localhost:8080` → First-Time Setup Wizard
5. Customer completes 5-step wizard entirely in the browser

**Total time from double-click to wizard: under 2 minutes. No command line. No IT expertise required.**

---

## Security Architecture

- HTTPS (self-signed cert by default; customer cert supported)
- JWT access tokens (15-min expiry) + refresh tokens (30-day, httpOnly cookie)
- RBAC: org_admin, manager, technician, requester
- bcrypt passwords (cost factor 12)
- Rate limiting on auth endpoints
- Full audit log (every write auto-logged)

---

## Technology Versions

**Backend (Phase 0):**

| Package | Version | Role |
|---------|---------|------|
| Python | 3.12 | Runtime |
| FastAPI | 0.115.x | Web framework |
| Uvicorn | 0.30.x | ASGI server |
| SQLAlchemy | 2.0.x (sync) | ORM |
| Alembic | 1.13.x | Migrations |
| psycopg2-binary | 2.9.x | PostgreSQL driver |
| pydantic-settings | 2.x | Config loading |
| PyJWT | 2.x | JWT tokens |
| bcrypt | 4.x | Password hashing |
| pywin32 | 306 | Windows service |
| PostgreSQL | 16.x | Database |

**Backend (Phase 1+):**

| Package | Version | Role |
|---------|---------|------|
| APScheduler | 3.10.x | PM scheduling, background jobs |

**Frontend:**

| Package | Version | Role |
|---------|---------|------|
| React | 18.x | UI framework |
| Vite | 5.x | Build tool |
| TypeScript | 5.x | Type safety |
| Tailwind CSS | 3.x | Styling |
| React Router | 6.x | Client routing |
| Axios | 1.x | HTTP client |
| vite-plugin-pwa | latest | PWA / service worker |
| shadcn/ui | latest | Component generator (zero bundle cost) |

**Tooling:**

| Tool | Role |
|------|------|
| Inno Setup 6.x | Windows installer |
| uv | Python package manager |
| pnpm | Frontend package manager |
| GitLab | Source control + CI/CD |

---

## What We Are NOT Building (v1)

- Docker or any container runtime
- Redis, Celery, or distributed task queue
- nginx
- Native iOS/Android app (PWA covers this)
- Offline mode
- Cloud-hosted SaaS
- SSO/LDAP (Phase 4+)
- Ignition/SCADA integration (Phase 4+)
- AI/ML features (Phase 5+)
