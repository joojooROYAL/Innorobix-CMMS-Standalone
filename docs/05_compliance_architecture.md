# Compliance Infrastructure Architecture
**Date:** 2026-05-16
**Status:** Decided — Phase 0 schema requirements identified

---

## The Right Mental Model

The CMMS is not "ISO certified" and never will be — certifications belong to organizations, not software. What the CMMS does is serve as the **evidence system** that proves to an auditor that maintenance is being managed systematically, traceably, and in accordance with a standard.

When an ISO 55001 auditor walks into a plant, they ask: *"Show me your asset register. Show me the maintenance history for this pump. Show me who signed off on this work order. Show me that your PMs are being done on schedule."* Every one of those questions is answered by the CMMS — provided the CMMS was built to capture the right data in the right format.

**The CMMS does not make a company compliant. It makes compliance provable.**

---

## Standards Covered and What They Actually Require

### ISO 9001:2015 — Quality Management Systems
**Who needs it:** Any manufacturer that supplies to customers who require quality certification (automotive, aerospace, food, medical devices, industrial goods — virtually all of manufacturing).

**What it requires from the CMMS:**
- Equipment affecting product quality must have documented, scheduled maintenance — PM scheduling with compliance evidence
- Measurement and test equipment (gauges, scales, sensors) must be calibrated on schedule — calibration tracking
- Only qualified personnel perform work on critical equipment — personnel competence/certification records
- Procedures (SOPs) used must be the current approved version — document control with versioning
- Non-conformances (breakdowns that affected product quality) must be recorded and investigated — linked to failure codes and RCA
- All maintenance records retained for a defined period — data retention policy

**Audit evidence the CMMS must produce:**
- PM compliance report (% completed on time, overdue list)
- Calibration status report (what is due, what is overdue)
- Work order history for specific equipment (who did what, when, with what procedure)
- Technician qualification record (certified to work on this asset type)

---

### ISO 55001:2024 — Asset Management System
**Who needs it:** Asset-intensive manufacturers, utilities, mining, infrastructure, facilities. The 2024 revision significantly strengthened data and information requirements.

**What it requires from the CMMS:**
- Complete asset register with lifecycle data (acquisition date, expected life, condition, criticality)
- Full maintenance history per asset (all work orders, costs, downtime)
- Life cycle cost tracking (purchase, maintenance, downtime, disposal costs per asset)
- Asset condition monitoring and risk-based maintenance decisions
- Knowledge management — procedures, manuals, and technical documents linked to assets
- Failure data collected and analyzed (MTBF, MTTR, failure modes)
- Performance indicators demonstrating systematic maintenance (PM compliance, asset availability, maintenance cost vs. budget)
- Predictive and corrective action records

**Audit evidence the CMMS must produce:**
- Asset lifecycle report (full history from installation to present)
- Maintenance cost report by asset, by site, by period
- MTBF / MTTR per asset
- Asset criticality register
- Open risk register linked to assets

---

### ISO 14224:2016 — Reliability & Maintenance Data
**Who needs it:** Originally petroleum/gas, now broadly adopted across manufacturing, utilities, and any reliability-focused operation. Used for failure analysis and benchmarking.

**What it requires from the CMMS:**
- **Standardized equipment taxonomy** — assets classified using standard equipment categories (pumps, compressors, heat exchangers, valves, electrical, instrumentation, etc.)
- **Standardized failure codes** — failure mode, failure cause, and detection method using ISO 14224 taxonomy
- **Root cause analysis** — structured investigation linked to failure events
- **Maintenance action codes** — what was done (repair, replace, adjust, inspect)
- **Time data** — time to detect, time to mobilize, active repair time, administrative delay, logistic delay
- MTBF and MTTR calculable from collected data

**Audit evidence the CMMS must produce:**
- Failure history by equipment type with standardized codes
- MTBF/MTTR report per equipment class
- Failure mode frequency analysis
- RCA summary report

---

### FDA 21 CFR Part 11 — Electronic Records & Electronic Signatures
**Who needs it:** Pharmaceutical manufacturers, medical device manufacturers, food processors, biotech, nutraceuticals — any facility subject to FDA oversight. This is the strictest standard and sets the bar for all others.

**What it technically requires (exact regulatory requirements):**

#### Electronic Records (§11.10)
| Requirement | What It Means for the CMMS |
|-------------|---------------------------|
| Validation | System must be validated for its intended use (IQ/OQ/PQ documentation) |
| Audit trail | Computer-generated, automatic, time-stamped, tamper-evident. Captures who did what, when, and why. No user — including admin — can modify it. |
| Record protection | Electronic records must be protected from unauthorized access, alteration, destruction |
| Unique user accounts | No shared logins. Each user has a unique ID. Account sharing is a violation. |
| Access controls | Limit system access to authorized individuals only |
| Session controls | Automatic logoff after inactivity (configurable timeout) |
| Record retention | Records must be available and accessible throughout required retention period |
| Backup | System generates accurate and complete copies of records |

#### Electronic Signatures (§11.50, §11.70, §11.100)
| Requirement | What It Means for the CMMS |
|-------------|---------------------------|
| Two components | Every e-signature uses at least two distinct ID components (username + password re-entry) |
| Signature meaning | Each signature must capture: full name, date/time, and the meaning (e.g., "Approved", "Reviewed", "Completed by") |
| Bound to record | Signature is permanently and cryptographically linked to the record it was applied to — cannot be cut-and-pasted to another record |
| Non-repudiation | Signer cannot deny having signed — their identity is verified at signing time |

#### Computer System Validation (§11.10(a))
- Must have documented IQ (Installation Qualification), OQ (Operational Qualification), PQ (Performance Qualification)
- Innorobix provides the **validation support package** as part of Phase 4 — customers perform their own validation using our documentation

---

### ISO 45001:2018 — Occupational Health & Safety
**Who needs it:** Any manufacturer subject to workplace safety regulations (virtually all).

**What it requires from the CMMS:**
- Safety-critical equipment flagged and tracked separately
- Lockout/Tagout (LOTO) procedures linked to work orders
- Safety inspection records
- Incident and near-miss tracking
- Safety work orders visible to safety manager role

---

### ALCOA+ Principle (FDA Data Integrity Framework)
ALCOA+ is not a standard but a data integrity framework accepted by FDA, WHO, and EMA. Every data record must be:

| Principle | What It Means | How CMMS Implements It |
|-----------|--------------|----------------------|
| **A**ttributable | Every record linked to a specific user | `created_by`, `updated_by` on every table |
| **L**egible | Records must be readable for their full retention period | Database storage, not paper |
| **C**ontemporaneous | Recorded at the time of action, not later | `created_at` auto-generated server-side, not user-entered |
| **O**riginal | First record preserved; edits don't overwrite | Audit trail captures before/after; soft delete only |
| **A**ccurate | Data reflects what actually happened | Application validation; required fields enforcement |
| **C**omplete | No gaps in records | Required fields; completion controls on work orders |
| **C**onsistent | Consistent date/time format and timezone | TIMESTAMPTZ in UTC throughout |
| **E**nduring | Records available for full retention period | No hard delete; retention policy enforcement |
| **A**vailable | Accessible when needed | Exportable; reportable; offline backup |

---

## Infrastructure Requirements by Phase

### Phase 0 — Foundation (Must Be Built Now)

These are schema and architectural decisions that **cannot be added after data exists** without painful migration and risk to data integrity. They cost very little to add now and everything to add later.

#### 1. Soft Delete on ALL Business Tables

No business record is ever hard-deleted. Period.

```sql
-- Added to every business table
is_deleted       BOOLEAN      DEFAULT false
deleted_at       TIMESTAMPTZ
deleted_by       UUID         → users.id
deletion_reason  TEXT
```

Deleted records are hidden from all UI queries but remain in the database. This satisfies: ALCOA+ Enduring, FDA record retention, ISO 55001 history preservation, and audit trail completeness.

#### 2. Full Attribution on Every Table

```sql
-- Added to every business table
created_by       UUID         → users.id
updated_by       UUID         → users.id   -- updated on every write
```

Combined with `created_at` and `updated_at`, this satisfies ALCOA+ Attributable for every record.

#### 3. TIMESTAMPTZ Everywhere (Already Planned)

All timestamps stored as TIMESTAMPTZ (UTC). The display timezone is the organization or site timezone — applied at the UI layer. This ensures timestamps are unambiguous regardless of server location or DST changes.

#### 4. Immutable Audit Trail (Already Designed)

The `audit_log` table captures every INSERT, UPDATE, and DELETE. Additional requirement: the `reason_for_change` field should be capturable for regulated industries (21 CFR Part 11 requires it for record amendments).

```sql
-- Addition to audit_log
reason_for_change  TEXT    -- populated when user provides reason for edit in regulated context
```

#### 5. Electronic Signatures Table (Structure Only)

The table must exist from Phase 0 because work order completion will reference it. The UI implementation is Phase 2.

```sql
electronic_signatures
  id              UUID        PRIMARY KEY
  record_type     VARCHAR                  -- 'work_order', 'procedure_step', 'pm_completion'
  record_id       UUID                     -- the record being signed
  signed_by       UUID        → users.id
  signed_at       TIMESTAMPTZ DEFAULT now()
  meaning         VARCHAR                  -- 'completed_by', 'approved_by', 'reviewed_by'
  full_name       VARCHAR                  -- captured at signing time (not from user record)
  ip_address      VARCHAR
  auth_method     VARCHAR                  -- 'password_reentry', 'totp', 'pin'
  signature_hash  VARCHAR                  -- HMAC of (record_id + signed_by + signed_at + meaning)
  is_valid        BOOLEAN     DEFAULT true -- can be invalidated if record later voided
```

The `signature_hash` binds the signature cryptographically to the specific record — satisfying 21 CFR Part 11 §11.70 (signature permanently linked to record).

#### 6. Documents Table with Versioning (Structure Only)

Procedures and SOPs require version control. The table must exist so work orders and PM schedules can reference document versions. UI implementation is Phase 2.

```sql
documents
  id              UUID        PRIMARY KEY
  org_id          UUID        → organizations.id
  site_id         UUID        → sites.id   -- NULL = org-wide
  title           VARCHAR     NOT NULL
  document_number VARCHAR                  -- controlled doc number (e.g., SOP-MAINT-001)
  category        VARCHAR                  -- 'sop', 'procedure', 'manual', 'calibration', 'safety'
  parent_id       UUID        → documents.id  -- NULL for root version
  version         VARCHAR                  -- '1.0', '1.1', '2.0'
  status          VARCHAR                  -- 'draft', 'pending_approval', 'approved', 'superseded', 'retired'
  approved_by     UUID        → users.id
  approved_at     TIMESTAMPTZ
  effective_date  DATE
  review_date     DATE
  file_path       VARCHAR                  -- stored in media/ directory
  file_hash       VARCHAR                  -- SHA-256 of file content (tamper detection)
  created_by      UUID        → users.id
  created_at      TIMESTAMPTZ DEFAULT now()
  is_deleted      BOOLEAN     DEFAULT false
  deleted_at      TIMESTAMPTZ
  deleted_by      UUID        → users.id
```

Key behavior: when a document is revised, a new record is created (`parent_id` points to the previous version, old version gets status = 'superseded'). Work orders and PMs that reference the old version retain that reference — providing point-in-time document capture.

#### 7. Failure Codes Table (ISO 14224 Taxonomy — Seeded)

```sql
failure_codes
  id              UUID        PRIMARY KEY
  code            VARCHAR     UNIQUE       -- e.g., 'FC-MECH-001'
  category        VARCHAR                  -- 'failure_mode', 'failure_cause', 'detection_method', 'maintenance_action'
  parent_id       UUID        → failure_codes.id  -- hierarchical
  name            VARCHAR
  description     TEXT
  iso_14224_ref   VARCHAR                  -- reference to ISO 14224 taxonomy code
  is_active       BOOLEAN     DEFAULT true
  sort_order      INT
```

Seeded with the ISO 14224 standard taxonomy on installation. Customers can add custom codes, but standard codes cannot be deleted (only deactivated).

#### 8. User Qualifications / Certifications Table

```sql
user_qualifications
  id              UUID        PRIMARY KEY
  user_id         UUID        → users.id
  qualification   VARCHAR                  -- 'Electrical Safety', 'LOTO Certified', 'Forklift', etc.
  issued_by       VARCHAR                  -- certifying body
  issued_date     DATE
  expiry_date     DATE
  certificate_file VARCHAR                 -- file path
  created_by      UUID        → users.id
  created_at      TIMESTAMPTZ DEFAULT now()
```

Used to verify that only qualified technicians are assigned to work orders requiring specific certifications.

---

### Phase 1 — Compliance Features in MVP

These are **application features** that use the Phase 0 schema to deliver compliance-relevant functionality:

- Asset criticality classification (`critical`, `high`, `medium`, `low`) — column on `assets`
- Work order completion controls — required fields before status can move to `completed`
- PM compliance tracking — is_overdue flag, compliance rate KPI
- Basic compliance reports (PM compliance, overdue list, work order history per asset)
- Session timeout enforcement (configurable inactivity timeout in settings)
- Unique login enforcement (shared accounts rejected at DB level via unique email constraint)

---

### Phase 2 — Compliance Feature Depth

- **Document control UI** — upload, version, approve, link to assets and work orders
- **E-signatures on work order completion** — technician re-enters password to sign, supervisor can countersign
- **Calibration tracking** — dedicated work order type with calibration-specific fields (instrument ID, tolerance, as-found, as-left, pass/fail)
- **Personnel qualification enforcement** — work order assignment warns/blocks if assigned technician lacks required qualification
- **Failure codes on work orders** — technician selects failure mode + cause from ISO 14224 taxonomy when closing a corrective WO
- **Audit report export** — PDF package of all work orders for an asset within a date range (audit-ready format)

---

### Phase 3 — Advanced Compliance

- **Root cause analysis (RCA) form** — structured form linked to failure work orders (5-Why, Fishbone, or custom template)
- **Compliance dashboard** — PM compliance rate, calibration overdue count, open RCAs, qualification expiry alerts
- **Data retention policy** — configurable retention period per record type; records beyond retention flagged for review (never auto-deleted)
- **Non-conformance records** — formal NC linked to a work order/asset when a quality-affecting failure occurs

---

### Phase 4 — Full Regulatory Compliance Package

- **21 CFR Part 11 validation package** — IQ/OQ/PQ documentation templates, system description document, risk assessment; customer performs their own validation using Innorobix's validation support package
- **Audit export package** — one-click export of all records for a site, date range, and record type in a signed, tamper-evident PDF bundle
- **GAMP 5 documentation** — categorization of the system (Category 4 Configurable Software), validation lifecycle documentation
- **ISO 55001 audit export** — structured report mapping CMMS data to ISO 55001 clause requirements

---

## What Changes in Phase 0 Right Now

The following additions are required in the Phase 0 schema that were not previously specified:

| Addition | Tables Affected | Why Now |
|----------|----------------|---------|
| `is_deleted`, `deleted_at`, `deleted_by`, `deletion_reason` | ALL business tables | Cannot add soft-delete after data exists without data risk |
| `created_by`, `updated_by` | ALL business tables | ALCOA+ Attributable — every record must know who created and last updated it |
| `reason_for_change` in `audit_log` | `audit_log` | 21 CFR Part 11 amendment reason capture |
| `electronic_signatures` table | New table | Work orders will FK reference this; add now |
| `documents` table | New table | Assets and work orders will FK reference this; add now |
| `failure_codes` table | New table | Work orders will FK reference failure codes; add now |
| `user_qualifications` table | New table | Users will have qualifications; add now |

---

## The Compliance Posture at Each Phase

| Phase | Compliance Capability | Standards Partially Met |
|-------|-----------------------|------------------------|
| Phase 0 | Schema foundations, audit trail, soft delete, attribution | Foundations for all |
| Phase 1 | Asset criticality, PM compliance, session controls, unique accounts | ISO 9001 (partial), ISO 55001 (partial) |
| Phase 2 | E-signatures, document control, calibration, failure codes | ISO 9001, ISO 55001, ISO 14224 |
| Phase 3 | RCA, retention policy, compliance reports, non-conformance | ISO 9001 (strong), ISO 55001 (strong), ISO 14224 (strong) |
| Phase 4 | Validation package, 21 CFR Part 11 export, GAMP 5 docs | FDA 21 CFR Part 11, ISO 45001, full enterprise readiness |

---

## One Rule

Compliance infrastructure is built into the foundation and never bolted on afterward. A soft-delete column added to a table after 100,000 work orders exist is a migration risk and a data integrity question. A `created_by` column added after records were written is historically incomplete. These go in Phase 0, always.
