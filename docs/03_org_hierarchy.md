# Organizational Hierarchy & Multi-Site Architecture
**Date:** 2026-05-16
**Status:** Decided — schema must implement this in Phase 0

---

## The Core Question

Does Innorobix CMMS support:
- One parent organization with multiple plants in different locations?
- Separate inventory per location?
- Separate teams per location?

**Answer: Yes, fully.** The data model is built for this in Phase 0, even if the multi-site management UI ships in Phase 3.

---

## Organizational Hierarchy

```
Organization
└── Site  (Plant / Facility / Location)
    └── Building / Zone
        └── Area  (Production Line, Maintenance Bay)
            └── Asset  (individual equipment)
```

---

## Schema: Organizational Structure

```sql
organizations
  id, name, slug, industry, timezone, date_format, currency,
  language, locale, logo_url, settings, created_at

sites
  id, org_id, name, code, address, city, country,
  timezone, is_active, settings, created_at

locations  (self-referential — Buildings, Areas, Zones within a site)
  id, site_id, parent_id, name, type, code, is_active
```

---

## Schema: User ↔ Site Access

```sql
users
  id, org_id, email, full_name, phone, language, locale,
  labor_rate, is_active, is_org_admin, created_at

user_site_roles  (many-to-many: user ↔ site, role per site)
  id, user_id, site_id, role
  UNIQUE (user_id, site_id)

teams            (scoped to a site)
  id, site_id, name, description, is_active

team_members
  team_id, user_id
```

---

## Schema: Inventory Per Location

```sql
parts            (org-wide definitions)
  id, org_id, name, part_number, description, category,
  unit, unit_cost, manufacturer, vendor_id, is_active

part_inventory   (stock levels per site)
  id, part_id, site_id, storage_location,
  quantity, min_quantity, max_quantity
  UNIQUE (part_id, site_id, storage_location)

inventory_transactions  (every movement logged)
  id, part_id, site_id, transaction_type, quantity,
  reference_type, reference_id, notes, performed_by, performed_at
```

---

## Access Rules by Role

| Role | Site Access |
|------|-------------|
| Org Admin | All sites — full read/write |
| Site Manager | Assigned site(s) only — full read/write |
| Technician | Assigned site(s) — own WOs + assigned WOs |
| Requester | Assigned site(s) — submit requests only |

---

## Phase 0 vs Phase 3

| Concern | Schema | UI |
|---------|--------|----|
| Multi-site structure | Phase 0 | Phase 3 |
| Separate inventory per site | Phase 0 | Phase 2 |
| Separate teams per site | Phase 0 | Phase 1 |
| Cross-site reporting | Phase 0 | Phase 3 |

**In Phase 1**, the customer sees a single-site experience. The site_id is set automatically from the setup wizard. No multi-site UI complexity until Phase 3.
