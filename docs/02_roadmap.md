# Product Roadmap — Innorobix CMMS
**Date:** 2026-05-16  
**Status:** Active — reviewed before each phase begins

---

## Guiding Principle

Ship the smallest thing that a real maintenance team can run their operation on. Every phase must deliver standalone value. No phase is a prerequisite that delivers nothing to the user.

**The order is not arbitrary.** Each phase is sequenced so the riskiest decisions are made earliest (schema, deployment, auth) before building on top of them. Features are added only after the foundation is trustworthy.

---

## Phase 0 — Foundation (Weeks 1–3)
*"Nothing is real until the bones are solid."*

This phase produces no visible features. It produces a running system that can be built on without rework.

### Deliverables
- Project repo structure (monorepo: `/backend`, `/frontend`, `/installer`, `/docs`)
- Docker Compose stack running locally: FastAPI + PostgreSQL + Redis + Nginx + React
- Database schema v1 (core tables only — see schema doc)
- Alembic migrations initialized, first migration applied
- JWT authentication system (register, login, refresh, logout)
- RBAC permission system (roles: Super Admin, Admin, Manager, Technician, Requester)
- Audit log table and middleware (every write auto-logged)
- Base API response envelope (`{ data, meta, error }`)
- React app scaffold with Tailwind + shadcn/ui
- Mobile-first layout shell (sidebar nav desktop, bottom nav mobile)
- Design system defined: colors, typography, spacing, status colors
- Windows installer scaffold (Inno Setup project, Docker bootstrap logic)
- First-time setup wizard (5-step web flow: org → admin account → network → email → license)
- CI pipeline (GitHub Actions: lint, test, build)

### Why This Phase Exists
Every shortcut taken here costs 10x to fix later. The audit trail, RBAC, and schema design must be correct before data exists. The installer and wizard must exist before the first customer can deploy.

### Exit Criteria
A developer (you) can run `docker-compose up` and reach a working login screen. The wizard completes and creates the first admin user. A second developer could join the project and understand the structure without asking questions.

---

## Phase 1 — MVP Core (Weeks 4–12)
*"The minimum a maintenance team can actually run on."*

After this phase, Innorobix CMMS can replace a spreadsheet or paper-based system for a small manufacturing team.

### Module: Asset Management
- Asset CRUD (create, edit, archive, view)
- Asset hierarchy (Site → Building → Area → Equipment — configurable depth)
- Asset fields: name, asset ID, serial number, manufacturer, model, category, location, install date, status, criticality
- Custom fields (JSONB) — admin configures from UI
- Asset status workflow: Active, Inactive, Under Maintenance, Retired (custom statuses in Phase 3)
- Asset photo upload (multiple images)
- Asset document attachments (PDFs, manuals)
- Asset history tab — all work orders linked to this asset
- QR code generation per asset (printable label, PNG/PDF)
- Asset list view with search, filter by site/category/status, sort

### Module: Work Orders
- Work order CRUD
- Fields: title, description, asset, assigned to (technician), priority (Critical/High/Medium/Low), status, due date, estimated hours, type (Corrective, Preventive, Inspection, Emergency)
- Work order status workflow: Open → In Progress → On Hold → Completed → Cancelled
- Status transitions logged with timestamp and user
- Time tracking: technician logs labor hours per work order
- Cost tracking: labor cost (rate × hours), parts cost, total cost
- Notes/comments thread on each work order
- Photo attachments on work orders
- Work order completion: requires notes + actual hours before closing
- Work order list view: filter by status/priority/technician/asset/date, sort
- Work order detail view (desktop: full page, mobile: stacked card layout)
- Email notification on: WO assignment, WO completion, WO overdue

### Module: Preventive Maintenance
- PM schedule CRUD
- Schedule types: fixed interval (every N days/weeks/months), fixed calendar (specific dates)
- PM schedule → auto-generates work orders on trigger date
- PM fields: name, asset, assigned to, interval, estimated hours, instructions/checklist
- Checklist items on PM (task list with pass/fail or checkbox)
- PM calendar view (monthly calendar showing upcoming PM work orders)
- PM compliance rate KPI (% of PMs completed on time)
- Overdue PM alert (highlighted in dashboard)

### Module: Dashboard
- KPI cards: Open WOs, Overdue WOs, PMs Due This Week, PM Compliance Rate (30-day)
- Recent work orders list (last 10, with status badges)
- Upcoming PMs list (next 14 days)
- Work order status breakdown (donut chart)
- Asset criticality breakdown

### Module: User Management
- User invite by email
- Roles: Super Admin, Admin, Manager, Technician, Requester
- Technician profile: name, email, phone, rate ($/hr)
- User activation/deactivation
- Password reset via email

### Module: Basic Reporting
- Work orders by status (date range)
- Work orders by technician (labor hours summary)
- PM compliance report
- CSV export on all reports
- PDF export on individual work orders

### Mobile PWA
- Technician view: My Work Orders (assigned to me, sorted by priority/due date)
- Open a WO: view details, add note, log time, change status, attach photo
- Asset QR scan → opens asset detail + create WO shortcut
- PM checklist completion on mobile
- Push notifications (WO assigned, WO overdue)
- PWA installable on Android and iOS home screen

### Exit Criteria
A maintenance team of 5–15 people can manage all their work orders and PMs without using a spreadsheet. A manager can see what's overdue, what's assigned, and what was completed this week. The system can be installed fresh on a Windows Server in under 30 minutes.

---

## Phase 2 — Operational Completeness (Weeks 13–22)
*"Everything a real maintenance operation needs day-to-day."*

After this phase, Innorobix CMMS is competitive with Limble's Standard plan and covers the full operational workflow.

### Module: Parts & Inventory
- Part/supply CRUD (name, part number, description, category, unit cost, quantity)
- Inventory per location (a part can have stock at multiple locations/stores)
- Parts used on work orders (deducted from inventory on WO completion)
- Low stock alerts (threshold per part, email notification)
- Inventory adjustment log (manual adds/removes with reason)
- Inventory cycle count (checklist for counting physical stock)
- Parts search on work order (add part, quantity, unit cost)
- Part attach to asset (recommended/spare parts list)

### Module: Purchase Orders
- PO creation: vendor, line items (parts + quantities + unit cost), expected delivery date
- PO status: Draft → Submitted → Partially Received → Received → Cancelled
- Receiving flow: confirm quantities received, auto-update inventory
- PO PDF generation
- PO list with filter by status/vendor/date

### Module: Vendors
- Vendor CRUD: name, contact, phone, email, address, category
- Vendor linked to POs and service work orders

### Module: Meter-Based PM
- Meter types per asset (hours, cycles, miles, units produced, etc.)
- Meter reading entry (manual input from technician)
- Meter-based PM: trigger work order when meter exceeds threshold
- Meter reading history per asset
- Future hook for automated meter readings from SCADA/PLC (Phase 4)

### Module: Work Request Portal
- Unique URL per organization: `http://[server]/request/[org-slug]`
- External (non-login) form: requester name, email, asset or location, description, photos
- Submitted requests appear in Maintenance Manager queue
- Manager approves → converts to work order (or rejects with reason)
- Requester gets email confirmation + status updates
- QR code for request portal (printable, post at equipment)

### Module: Checklists & Procedures
- Procedure templates: named list of steps with instructions, images, expected values
- Step types: text instruction, checkbox, pass/fail, numeric input (with min/max range), photo required, signature
- Attach procedure template to work order or PM
- Technician completes procedure steps inline in WO
- Procedure completion required before WO can be closed (configurable)
- Procedure results stored and reportable

### Module: Downtime Tracking
- Log downtime event on asset: start time, end time, reason/category
- Downtime categories: Breakdown, Planned Maintenance, Waiting on Parts, Waiting on Vendor, Operator Error
- Downtime linked to work order
- Asset availability % calculation
- Downtime summary report (by asset, by category, by time period)

### Module: Advanced Notifications
- Notification center (in-app bell icon, unread count)
- Configurable notification rules: who gets notified, on what events
- Events: WO created, WO assigned, WO overdue, PM due, PO received, low stock, WO commented
- Email digest option (immediate or daily summary)
- Push notifications (PWA)

### Exit Criteria
The system covers: assets, work orders, PMs, parts inventory, purchase orders, downtime tracking, procedures, and external work requests. A mid-size manufacturer (50–200 employees) can replace their existing CMMS or spreadsheet setup entirely.

---

## Phase 3 — Advanced Operations (Weeks 23–34)
*"Feature parity with Limble Premium and beyond."*

After this phase, Innorobix CMMS matches or exceeds the feature depth of both primary competitors.

### Advanced Work Orders
- Multi-asset work orders (one WO assigned to multiple assets, e.g. line shutdown rounds)
- Custom work order fields (admin-defined)
- Custom work order statuses (beyond default workflow)
- Custom approval workflows (WO requires manager approval before starting)
- E-signatures on WO completion (technician + supervisor)
- Failure codes (standardized reason codes for breakdowns — ISO 14224 taxonomy)
- Root cause analysis (RCA) form attached to failure work orders

### Advanced PM
- Nested PM scheduling (PM triggers sub-PM tasks at different intervals)
- Resource-based scheduling (check technician availability before scheduling)
- Condition-based triggers (PM triggered by sensor value threshold — hook for future SCADA)
- Floating vs. fixed intervals (floating = from last completion date; fixed = from schedule date)

### Advanced Assets
- Rotating assets (track a part that moves between equipment — e.g., spare pump)
- Asset criticality matrix (configurable Impact × Likelihood scoring)
- Custom asset statuses (beyond default Active/Inactive)
- Interactive image mapping (upload floor plan image, place asset pins)
- Asset depreciation tracking (purchase cost, depreciation method, current book value)
- Barcode scanning (in addition to QR)

### Multi-Site Management
- Sites as first-class objects (Site > Building > Area > Equipment hierarchy)
- Site-level permissions (a technician can be scoped to one or more sites)
- Cross-site reporting and dashboard
- Multi-site KPI comparison

### Advanced Reporting & Analytics
- Custom dashboard builder (drag-and-drop KPI widgets)
- MTBF (Mean Time Between Failures) per asset
- MTTR (Mean Time To Repair) per asset
- Wrench time analysis (productive vs. non-productive labor hours)
- Asset reliability report
- Parts consumption report (by asset, by category, by period)
- Parts forecasting (based on consumption history — simple moving average)
- Work order aging report (how long WOs sit in each status)
- Technician utilization report
- Itemized time & cost report
- Scheduled reports (auto-email PDF/CSV on schedule)
- Historical data export (full data dump, CSV/Excel)

### Workflow Automation
- Rule engine: IF [trigger] THEN [action]
- Triggers: WO overdue by N days, meter reading exceeds threshold, part below reorder point, asset has N failures in N days
- Actions: create WO, send notification, assign to user, change status, send email
- Automation log (history of triggered automations)

### Billing & Cost Management
- Budget tracking per site/department
- Actual vs. budgeted maintenance cost
- Cost center assignment on work orders
- Custom labor rate categories (standard, overtime, contractor)

### Exit Criteria
The system has full feature parity with Limble Premium+. A large manufacturer (500–1,000 employees, multi-site) can run their entire maintenance operation on Innorobix CMMS. Sales can close against any MaintainX or Limble deal.

---

## Phase 4 — Enterprise & Integrations (Weeks 35–50)
*"Scale, compliance, and connecting to the plant floor."*

### Enterprise Features
- SSO / LDAP / Active Directory authentication
- Advanced RBAC (custom roles, field-level permissions)
- Multi-tenancy (one server instance, multiple isolated organizations)
- API key management (for third-party integrations)
- Webhook system (POST to external URL on events)
- Full REST API with OpenAPI documentation (public)

### Compliance & Certification
- FDA 21 CFR Part 11 compliance package (electronic signatures, audit trail export, access controls)
- ISO 55000 asset management reporting
- ISO 9001 procedure control (controlled document versions, approval workflows)
- Compliance audit report generator

### Integrations
- Ignition SCADA integration (runtime hours, alarm-triggered WOs, meter readings from tags)
- ERP integration connectors (SAP, Oracle, generic REST)
- Data import tools (CSV/Excel import for assets, parts, work orders)
- Power BI / Tableau connector (ODBC or API)

### Exit Criteria
Enterprise customers can deploy with their existing identity systems and connect to plant-floor data. Innorobix can pursue regulated industry verticals (pharma, food, medical device manufacturing).

---

## Phase 5 — Intelligence & Native Mobile (Future)
*"Ahead of the market."*

### AI Features
- Predictive maintenance suggestions (based on failure history and sensor data)
- AI-generated procedure suggestions from asset/failure data
- Natural language work order creation ("pump 3 is leaking, create a WO")
- Anomaly detection on meter readings

### Native Mobile
- Native iOS app (Swift/SwiftUI)
- Native Android app (Kotlin/Jetpack Compose)
- Offline-capable with sync on reconnect
- Enhanced camera: guided photo capture, barcode/QR scanning without browser

---

## What Will NOT Be Built (Explicitly Deferred)

- Cloud-hosted SaaS version (on-prem first, cloud optional later)
- Offline mode (always-connected in v1–v3)
- Built-in video streaming or live camera feeds
- Full EAM (Enterprise Asset Management) — heavy capital project/lifecycle management
- HR/payroll integration
- Customer-facing portals (beyond work request URL)

---

## Roadmap Summary

| Phase | Name | Timeline | Key Outcome |
|-------|------|----------|-------------|
| 0 | Foundation | Weeks 1–3 | Running stack, auth, schema, installer scaffold |
| 1 | MVP Core | Weeks 4–12 | Assets, WOs, PMs, dashboard, mobile PWA |
| 2 | Operational Completeness | Weeks 13–22 | Inventory, POs, requests, procedures, downtime |
| 3 | Advanced Operations | Weeks 23–34 | Full parity with competitors, multi-site, analytics |
| 4 | Enterprise & Integrations | Weeks 35–50 | SSO, API, SCADA, compliance |
| 5 | Intelligence & Native Mobile | Future | AI, offline native apps |

---

## The Rule

Do not start the next phase until the current phase passes its exit criteria. No feature from Phase 2 ships in Phase 1 code. The temptation to add "just one more thing" is how good products become bad ones.
