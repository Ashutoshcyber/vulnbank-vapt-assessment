# Remediation Retesting & Closure Checklist

Use this template when verifying developer fixes prior to closing AppSec/VAPT findings.

## Pre-Retest Requirements
- [ ] Fix deployed to the target staging/pre-production environment (build/version noted).
- [ ] Developer summary explains root-cause change (not just WAF rule blocking).
- [ ] Relevant test accounts/roles confirmed active for AuthN/AuthZ testing.

## Verification Steps per Finding
- [ ] **VB-01 (SQLi):** Original failing auth input rejected with `401`; parameterized query confirmed.
- [ ] **VB-02 (IDOR):** Cross-user `GET/PUT/PATCH/DELETE` requests return `403`/`404` for both low-privilege and unauthenticated callers.
- [ ] **VB-03 (Upload/Traversal):** Disallowed extensions, spoofed MIME headers, and traversal filenames are rejected or neutralized; files stored outside executable paths.
- [ ] **VB-04 (AuthN/AuthZ):** Tampering with client-side cookies or role fields fails to elevate privileges.
- [ ] **VB-05 (XSS):** Untrusted markup renders inertly as encoded text; CSP header active.
- [ ] **VB-06 (Command Injection):** Input containing shell metacharacters fails strict validation with no command execution.

## Closure Record
- **Status Options:** `Open` | `In Remediation` | `Ready for Retest` | `Verified Closed` | `Risk Accepted`
- Capture fresh, redacted timestamped evidence after every retest before moving a ticket to `Verified Closed`.
