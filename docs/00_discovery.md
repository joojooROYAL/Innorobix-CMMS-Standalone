# Discovery & Intake — Innorobix CMMS
**Date:** 2026-05-16  
**Status:** Active — source of truth for all product decisions

---

## What We Are Building

A **fully standalone, on-premise CMMS** (Computerized Maintenance Management System) product sold directly by Innorobix. It is not a module for Ignition or any other platform — it is a standalone product that competes head-to-head with MaintainX and Limble CMMS.

The prior "Ignition CMMS Module" framing is deprecated. Ignition/SCADA integration is a future Phase 4+ feature, not a foundation.

---

## Target Customer

**Primary vertical:** Manufacturing plants (small to large).  
**Secondary verticals (future):** Facilities management, fleet, hospitality, healthcare.

**Scale range:**
- Small: 10 employees, single site, 1–2 technicians
- Mid: 50–200 employees, 1–3 sites, 5–15 technicians
- Large: 500–1,000+ employees, multi-site, 20–100+ technicians

**Buyer personas:**
- Maintenance Manager / Reliability Engineer
- Operations VP / Plant Manager
- IT/Systems Administrator (for deployment)

**End users doing the actual work:**
- Maintenance Technicians (primary mobile users)
- Maintenance Supervisors/Managers (primary desktop users)
- Operators (submitting work requests)

---

## Deployment Model

- **On-premise** installation on a **Windows Server** (customer-managed virtual or physical server)
- Near-zero administration — customer IT staff should not need ongoing involvement after initial setup
- **Packaged Windows installer** — single .exe, no Docker, no command line
- All configuration done via the **web interface** — no config files edited by hand
- Web wizard covers: admin account creation, company setup, port/network config, email/notification setup, license activation
- Application runs as a **Windows service** (auto-starts on server reboot)

**Client access:**
- Managers/supervisors → desktop/laptop web browser
- Technicians → mobile browser (PWA — Progressive Web App)
- No app store required; PWA installs like a native app on Android/iOS

---

## Connectivity

- Always-connected model (no offline mode in v1)
- All clients connect to the on-premise server over local network or VPN
- No cloud dependency — fully air-gapped operation possible

---

## Frontend Strategy

- **PWA (Progressive Web App)** — single codebase, works on desktop and mobile browser
- Mobile-first design (technicians are the primary users on the floor)
- Future: native iOS/Android apps (Phase 5+)

---

## Team & Development

- **Solo developer** relying heavily on AI-assisted development
- Developer is comfortable with **Python** and has prior SQL Server experience
- Tech stack: Python + FastAPI + PostgreSQL + React (see `01_tech_stack.md`)
- Source control: GitLab (`cmms-standalone`)
- Development pace: as fast as possible to MVP

---

## Business Model

- **Pricing:** Two models offered:
  - One-time perpetual license
  - Annual subscription
- **Users:** Unlimited users per license — this is the core competitive differentiator
- **Sales:** Innorobix sells directly (no reseller/integrator channel in v1)
- No per-user gating — every plan includes the full team, unlimited seats

---

## Competitive Positioning

### Primary Competitors
- **MaintainX** — cloud-only, per-user pricing ($16–$115/user/month), strong mobile UX
- **Limble CMMS** — cloud-only, per-user pricing ($28–$69/user/month), minimum seat requirements

### Key Pain Points in the Market (Validated via Research)
1. **Per-user pricing is the #1 complaint** — a 50-person team costs $1,400–$6,000/month on competitors
2. **Poor/limited reporting** — MaintainX users specifically call out reporting as a weakness
3. **Mobile app bugs and slowness** — both platforms have inconsistency on mobile
4. **Minimum seat requirements** — Limble enforces minimum users, pricing out small teams
5. **Clunky customization** — fields you add can't be deleted (Limble)
6. **Cloud lock-in** — manufacturers with sensitive data or air-gapped environments cannot use cloud CMMS
7. **Hidden implementation costs** — $10,000–$40,000 in year-one setup costs on top of SaaS fees

### Innorobix's Differentiators
1. **Unlimited users, flat price** — the biggest single reason a manufacturer switches
2. **On-premise** — data stays on their server, air-gap capable, no internet dependency
3. **Simple deployment** — Windows installer, web wizard, near-zero IT involvement
4. **Affordable for any team size** — from 10 to 1,000 employees, same price
5. **Clean, modern UX** — mobile-first PWA that technicians actually want to use

---

## Open Questions

| # | Question | Status |
|---|----------|--------|
| 1 | Product name — "Innorobix CMMS" or a distinct product name? | Open |
| 2 | License enforcement mechanism — hardware key, server key, online activation? | Open |
| 3 | Update delivery — how do customers get software updates? | Open |
| 4 | Multi-tenancy — one install per customer, or can one server host multiple orgs? | Open |

---

## Rule

The system must be opinionated enough to work out of the box, flexible enough to fit any manufacturing maintenance workflow, and simple enough that a technician on the floor never has to think about the software — only the work.
