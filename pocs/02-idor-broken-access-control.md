# VB-02: Insecure Direct Object Reference (IDOR)

## Finding Metadata
- **Finding ID:** VB-02
- **Category:** Broken Access Control / AuthZ (OWASP Top 10 — A01)
- **Severity:** High
- **Component:** Account profile & transaction endpoints (`/api/v1/accounts/{id}`)
- **Validation Tooling:** Burp Suite Pro (dual-account authorization matrix testing)

## Root Cause
The endpoint relied solely on a client-supplied sequential account identifier without confirming on the server that the authenticated caller owned or had permission to access the requested record.

## Business Impact
Authenticated users could read or modify another customer's account information, breaking multi-tenant data isolation.

## Defensive Remediation
1. **Server-Side Ownership Enforcement:** Derive caller identity exclusively from the verified server session or signed JWT, then check ownership on every query (`WHERE id = ? AND owner_id = ?`).
2. **Centralized AuthZ Middleware:** Implement declarative role and policy checks in shared middleware instead of manual per-route checks.
3. **Non-Predictable Identifiers:** Prefer UUIDv4 or opaque random IDs alongside proper authorization (defense-in-depth, not as a standalone fix).
4. **Consistent Error Responses:** Return `403 Forbidden` or `404 Not Found` consistently to prevent identifier enumeration.

## Retesting Verification Criteria
- Test with at least two separate low-privilege accounts (User A requesting User B's resource ID).
- Verify all HTTP methods (`GET`, `PUT`, `PATCH`, `DELETE`) deny cross-account access consistently.
