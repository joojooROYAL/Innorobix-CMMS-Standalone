# User Management & Authentication Architecture
**Date:** 2026-05-16
**Status:** Decided — schema extensions required in Phase 0

---

## The Two Principles That Drive Everything

**1. Authentication ≠ Authorization**
External identity systems (Active Directory, Azure AD, Okta) answer one question only: *"Is this person who they say they are?"* They never decide what that person can do inside the CMMS. Roles, permissions, and site access are always owned and managed by Innorobix CMMS, regardless of how the user authenticated. This means a customer's IT team can manage identities in AD while the maintenance manager controls CMMS access independently.

**2. Local auth is always available**
No matter what external provider is configured, the system emergency admin account (created during setup wizard) always authenticates locally. If a customer's AD server goes down, they are not locked out of their CMMS. This is non-negotiable.

---

## What Manufacturing Environments Actually Use

Based on research across manufacturing IT/OT environments:

| Method | Prevalence | Who uses it |
|--------|-----------|-------------|
| Local accounts (no external system) | Very high | Small/mid manufacturers, plants without IT dept |
| Microsoft Active Directory (LDAP) | Very high | Mid/large manufacturers — almost universal in corporate IT |
| Microsoft Entra ID (Azure AD) | High and growing | Manufacturers using Microsoft 365, hybrid environments |
| Okta / JumpCloud | Medium | Tech-forward manufacturers, multi-site orgs |
| SAML 2.0 SSO | Medium | Enterprise, regulated industries |
| RFID / Smart Card | Medium | Factory floor terminals, clean rooms, PPE environments |
| TOTP / MFA | Growing | Required by cyber insurance and frameworks (NIST, IEC 62443) |
| Biometrics | Low | Clean rooms, pharma, high-security |
| ZTNA / Zero Trust | Low but rising | Large enterprise, OT security teams |

**Our priority order:** Local → LDAP/AD → OIDC (Entra ID/Azure AD) → SAML → MFA/TOTP

---

## Architecture: Pluggable Authentication Providers

The system uses a provider abstraction. Every authentication attempt goes through an `AuthProvider` interface. The specific mechanism (local password check, LDAP bind, OIDC token exchange) is behind that interface. Adding a new provider in a future phase means implementing the interface — not touching the core auth flow.

```
Login Request
     │
     ▼
AuthManager
     │
     ├── tries configured provider(s) in order
     │        ├── LocalAuthProvider      (always available)
     │        ├── LDAPAuthProvider       (Phase 2)
     │        ├── OIDCAuthProvider       (Phase 3)
     │        └── SAMLAuthProvider       (Phase 4)
     │
     ▼
Internal User Record (our DB)
     │
     ▼
JWT issued (our tokens, always)
     │
     ▼
RBAC applied (our roles, always)
```

**Regardless of provider:** every authenticated session produces our own JWT, every user has an internal record in our `users` table, and every action is governed by our RBAC. The external provider is only consulted at the moment of login.

---

## Schema: Authentication Extension Points

These tables must exist from Phase 0 even though only LocalAuthProvider is implemented initially. Adding them later requires adding foreign keys to existing tables — painful. Adding them now costs nothing.

```sql
-- Configured authentication providers for this installation
-- One record per provider type the admin has configured
auth_providers
  id              UUID        PRIMARY KEY
  provider_type   VARCHAR     NOT NULL   -- 'local', 'ldap', 'oidc', 'saml'
  display_name    VARCHAR                -- "Company Active Directory", "Azure AD"
  is_enabled      BOOLEAN     DEFAULT true
  is_default      BOOLEAN     DEFAULT false   -- shown as primary login option
  allow_local_fallback BOOLEAN DEFAULT true   -- if this provider fails, try local
  config          JSONB                  -- encrypted provider-specific settings (see below)
  created_at      TIMESTAMPTZ DEFAULT now()
  updated_at      TIMESTAMPTZ

-- Links an internal user to their identity in an external system
-- A user can have identities across multiple providers
user_identities
  id              UUID        PRIMARY KEY
  user_id         UUID        → users.id
  provider_id     UUID        → auth_providers.id
  external_id     VARCHAR     -- AD GUID, OIDC 'sub' claim, SAML NameID
  external_email  VARCHAR     -- email as known to the external system
  last_login_at   TIMESTAMPTZ
  last_synced_at  TIMESTAMPTZ
  UNIQUE (provider_id, external_id)

-- Stores TOTP secrets for users who have MFA enabled (Phase 3)
user_mfa
  id              UUID        PRIMARY KEY
  user_id         UUID        → users.id UNIQUE
  totp_secret     VARCHAR     -- encrypted
  is_enabled      BOOLEAN     DEFAULT false
  enabled_at      TIMESTAMPTZ
  recovery_codes  JSONB       -- array of bcrypt-hashed one-time codes
```

---

## Provider Configurations (Stored in `auth_providers.config` JSONB — encrypted at rest)

### Local Provider
```json
{
  "min_password_length": 10,
  "require_uppercase": true,
  "require_number": true,
  "require_special_char": false,
  "password_expiry_days": 0,
  "max_login_attempts": 5,
  "lockout_minutes": 15
}
```

### LDAP / Active Directory Provider
```json
{
  "host": "ldap://dc01.company.local",
  "port": 389,
  "use_ssl": false,
  "use_tls": true,
  "bind_dn": "cn=cmms-svc,ou=service-accounts,dc=company,dc=local",
  "bind_password": "<encrypted>",
  "base_dn": "ou=employees,dc=company,dc=local",
  "user_search_filter": "(sAMAccountName={username})",
  "email_attribute": "mail",
  "name_attribute": "displayName",
  "timeout_seconds": 5,
  "auto_provision_users": true,
  "default_role": "technician"
}
```

### OIDC Provider (Azure AD / Entra ID / Okta / JumpCloud)
```json
{
  "client_id": "...",
  "client_secret": "<encrypted>",
  "authority": "https://login.microsoftonline.com/{tenant-id}/v2.0",
  "redirect_uri": "https://cmms.company.com/auth/oidc/callback",
  "scopes": ["openid", "profile", "email"],
  "auto_provision_users": true,
  "default_role": "technician"
}
```

### SAML Provider (Phase 4)
```json
{
  "idp_metadata_url": "https://company.okta.com/app/.../sso/saml/metadata",
  "sp_entity_id": "https://cmms.company.com",
  "assertion_consumer_url": "https://cmms.company.com/auth/saml/callback",
  "name_id_format": "emailAddress",
  "auto_provision_users": true,
  "default_role": "technician"
}
```

---

## How Each Provider Works

### Local Auth (Phase 0)
1. User enters email + password on login page
2. System looks up user in `users` table by email
3. Compares password against `bcrypt` hash
4. If match → issue JWT, log session
5. If fail → increment attempt counter, lock after threshold

**This is always available, even if other providers are configured.**

### LDAP / Active Directory (Phase 2)
1. User enters their AD username (or email) + AD password
2. System connects to configured LDAP server
3. Performs an authenticated bind: `ldap.bind(bind_dn, user_password)`
4. If bind succeeds → user authenticated
5. System queries LDAP for user attributes (displayName, mail, etc.)
6. Looks for matching record in `user_identities` by external ID
7. If not found AND `auto_provision_users = true` → creates internal `users` record with default role, creates `user_identity` link
8. Issues our JWT — LDAP is done, RBAC takes over
9. If LDAP server unreachable AND `allow_local_fallback = true` → try local auth

**Roles are NEVER synced from AD groups in Phase 2.** Admin assigns roles in CMMS. AD group → role mapping is a Phase 4 enterprise feature.

### OIDC / OAuth2 (Phase 3 — Azure AD, Okta, JumpCloud)
1. User clicks "Sign in with [Provider]" on login page
2. Browser redirected to IdP (Microsoft, Okta, etc.)
3. User authenticates at IdP (their normal SSO experience)
4. IdP redirects back to CMMS with authorization code
5. Backend exchanges code for ID token, validates it
6. Extracts `sub` (user ID), `email`, `name` from token claims
7. Matches to `user_identities` record, provisions if new
8. Issues our JWT

### SAML 2.0 (Phase 4)
Standard enterprise SSO flow via SAML assertions. Used by larger organizations with Okta, Azure AD, ADFS, Ping Identity, etc.

---

## User Provisioning: External Auth → Internal Record

When a user authenticates via an external provider for the first time, the system must decide what to do with them.

**Auto-provisioning ON (default for LDAP/OIDC):**
- A new `users` record is created automatically
- Assigned the `default_role` configured on the provider (typically `technician`)
- Assigned to no sites initially — a manager or admin must grant site access before the user can see any data
- User sees a "Waiting for access" screen on first login until a manager assigns their site

**Auto-provisioning OFF:**
- User must exist in `users` table before they can log in via external provider
- Admin pre-creates user accounts and links them (or uses a bulk import)
- More controlled but more admin overhead

**Recommendation for most customers:** Auto-provisioning ON with `default_role = requester` (lowest access level). Users become visible in Admin → Users as "Pending Access". Manager assigns site + role. This is the safest default.

---

## Fallback Rules

```
Priority order when multiple providers are configured:

1. Try the default/configured external provider (LDAP or OIDC)
2. If external provider is unreachable (timeout/connection error):
   → If allow_local_fallback = true AND user has a local password → try local
   → If allow_local_fallback = false → return "Authentication service unavailable"
3. Emergency admin account (created at setup) → ALWAYS local, ignores provider config
```

The emergency admin is protected: it cannot be converted to external-only auth, and it cannot be deleted. This prevents a misconfigured LDAP from locking everyone out.

---

## TOTP / MFA (Phase 3)

- Optional per user or enforced org-wide via Admin settings
- TOTP standard (RFC 6238) — compatible with Microsoft Authenticator, Google Authenticator, Authy, 1Password, etc.
- Flow: login with password → if MFA enabled → prompt for 6-digit code → verify against TOTP secret → issue JWT
- Recovery codes: 8 single-use codes generated at MFA setup (hashed with bcrypt)
- Admin can reset/disable MFA for a user (with audit log)
- Per-role enforcement: e.g., "Managers and above must use MFA"

---

## RFID / Smart Card (Phase 4+)

RFID badge authentication on factory floor terminals is a valid request. The approach:
- RFID readers send the card UID to the CMMS login endpoint
- Card UID is stored as an external_id in `user_identities` with provider_type = 'rfid'
- Admin maps a card UID to a user account via Admin UI (or bulk import)
- Typically combined with PIN for quasi-MFA (card + PIN)
- Does not require any external software — purely our own implementation

This is not in scope until Phase 4 but the schema supports it today (it's just another provider_type).

---

## Phased Delivery Plan

| Phase | What ships | What it enables |
|-------|-----------|-----------------|
| **Phase 0** | Schema for auth_providers + user_identities. Local auth only. | Fallback always works. Extension points in place. |
| **Phase 1** | Local auth fully hardened. Password policy settings in Admin UI. Session management (see active sessions, revoke). | Full local user management for small customers. |
| **Phase 2** | LDAP / Active Directory provider. Admin UI to configure + test connection. Auto-provisioning. Fallback logic. | Covers ~80% of mid/large manufacturing customers. |
| **Phase 3** | OIDC provider (Azure AD, Okta, JumpCloud). TOTP/MFA support. "Sign in with Microsoft" button. | Covers cloud-forward customers and MFA requirements. |
| **Phase 4** | SAML 2.0. AD group → CMMS role mapping. RFID/smart card. FIDO2/WebAuthn hardware tokens. | Full enterprise and regulated industry support. |

---

## Impact on Phase 0 Work

Phase 0 must include:

1. **Schema:** `auth_providers` and `user_identities` and `user_mfa` tables in the initial migration — even though only LocalAuthProvider is implemented
2. **Code:** `AuthProvider` abstract base class + `LocalAuthProvider` implementation
3. **Seed data:** Auto-create a "local" record in `auth_providers` table during setup wizard
4. **Config:** `allow_local_fallback` and `auto_provision_users` settings established

This adds less than 30 minutes to Phase 0 schema + migration work and prevents a painful migration later.

---

## What This Means for the Login Page

**Phase 0–1:** Single form — email + password. Clean, simple.

**Phase 2+:** If an LDAP or OIDC provider is configured AND `is_default = true`, the login page adapts:
- A "Sign in with [Provider Name]" primary button appears (for OIDC)
- OR a note saying "Use your company credentials" (for LDAP, same form but different backend)
- A small "Use local account" link below for emergency access
- Admin always sees the local login option regardless of provider settings

The customer's users never need to know what's happening behind the login page.

---

## Summary: What Each Type of Customer Gets

| Customer | Size | Auth setup | Experience |
|----------|------|-----------|------------|
| Small shop, no IT | 10–30 people | Local only | Admin creates accounts, sets passwords, done |
| Mid manufacturer, has AD | 50–500 people | LDAP/AD + local fallback | Staff log in with their Windows password. No separate CMMS accounts needed. |
| Enterprise, uses Microsoft 365 | 500+ people | Azure AD (OIDC) + local fallback | "Sign in with Microsoft" — staff use existing SSO credentials |
| Regulated industry | Any | OIDC or SAML + MFA enforced | Full compliance posture, MFA on all privileged roles |
| Factory floor kiosk | Any | RFID + PIN (Phase 4) | Tap badge, enter PIN, done — no typing on a grease-covered screen |
