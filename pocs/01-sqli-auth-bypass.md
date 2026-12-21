# VB-01: SQL Injection in Authentication Flow

## Finding Metadata
- **Finding ID:** VB-01
- **Category:** Injection (OWASP Top 10 — A03)
- **Severity:** Critical
- **Component:** Login authentication endpoint (`/api/v1/auth/login`)
- **Validation Tooling:** Burp Suite Pro, SQLMap (authorized lab confirmation)

## Root Cause
Untrusted user input in the authentication form was concatenated directly into a raw SQL query string without parameterization, allowing malformed input to change the query's boolean logic and bypass credential verification.

## Business Impact
An unauthenticated actor could gain access to arbitrary user or privileged accounts without knowing valid credentials, compromising data confidentiality and account integrity.

## Defensive Remediation
1. **Use Parameterized Queries:** Replace string concatenation with prepared statements or an ORM that strictly binds inputs as typed parameters.
2. **Strict Input Validation:** Apply length caps and format allow-lists on usernames/emails before database lookup.
3. **Database Least Privilege:** Limit the application database role to strictly necessary tables and permissions.
4. **Account Controls:** Pair fixes with constant-time password hashing (Argon2id/bcrypt) and rate limiting.

## Retesting Verification Criteria
- Confirm identical query-altering inputs return a standard HTTP `401 Unauthorized` response with no session token issued.
- Review backend code or SQL logs to verify parameter binding is enforced across all authentication queries.
