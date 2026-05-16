# Innorobix CMMS

A standalone, on-premise Computerized Maintenance Management System built for manufacturing teams.

Deployed as a Windows installer. Runs as two native Windows services. Managed entirely through the browser.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.12 + FastAPI + SQLAlchemy + Alembic |
| Database | PostgreSQL 16 |
| Frontend | React 18 + Vite + Tailwind CSS + shadcn/ui |
| Deployment | Windows Service (pywin32) + Inno Setup installer |

---

## Project Structure

```
cmms-standalone/
├── backend/            Python / FastAPI application
│   ├── app/
│   │   ├── api/        Route handlers (versioned under v1/)
│   │   ├── core/       Config, database, security, middleware
│   │   ├── models/     SQLAlchemy ORM models
│   │   └── schemas/    Pydantic request/response schemas
│   ├── alembic/        Database migrations
│   ├── tests/          pytest test suite
│   └── pyproject.toml
├── frontend/           React + Vite PWA
│   └── src/
│       ├── api/        Axios client + endpoint functions
│       ├── components/ Shared UI components
│       ├── features/   Feature modules (assets, work-orders, etc.)
│       ├── layouts/    App shell, sidebar, mobile nav
│       ├── locales/    i18n translation files
│       └── pages/      Top-level route pages
├── installer/          Inno Setup project + bundling scripts
├── docs/               Architecture decisions and design documents
└── .gitlab-ci.yml      CI/CD pipeline
```

---

## Documentation

All architecture decisions are in `docs/`. Read these before writing code.

| Document | Contents |
|----------|----------|
| [00_discovery.md](docs/00_discovery.md) | Product brief, market positioning, deployment model |
| [01_tech_stack.md](docs/01_tech_stack.md) | Technology choices with rationale |
| [02_roadmap.md](docs/02_roadmap.md) | Phased product roadmap (Phase 0–5) |
| [03_org_hierarchy.md](docs/03_org_hierarchy.md) | Multi-site organizational structure and schema |
| [04_auth_architecture.md](docs/04_auth_architecture.md) | Authentication providers, RBAC, LDAP/OIDC phasing |
| [05_compliance_architecture.md](docs/05_compliance_architecture.md) | ISO 9001, ISO 55001, FDA 21 CFR Part 11 infrastructure |

---

## Development Setup

> Full setup instructions will be added in Phase 0 Step 3 (backend scaffold).

### Prerequisites
- Python 3.12
- Node.js 20 LTS + pnpm
- PostgreSQL 16 (local dev)
- uv (Python package manager)

### Quick Start (coming in Step 3)
```bash
# Backend
cd backend
uv sync
alembic upgrade head
uvicorn app.main:app --reload

# Frontend
cd frontend
pnpm install
pnpm dev
```

---

## Deployment

The production system runs as two Windows services on the customer's server:

- `InnorobixCMMS-DB` — PostgreSQL 16
- `InnorobixCMMS` — FastAPI application (Uvicorn + APScheduler)

Installed via `InnorobixCMMS-Setup.exe`. No Docker. No command line required from the customer.

---

## License

Proprietary — Innorobix Inc. All rights reserved.
