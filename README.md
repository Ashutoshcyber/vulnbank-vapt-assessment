# VulnBank Web Application Security Assessment (VAPT)

Structured, defensive documentation of a continuous Web Application Security Assessment conducted against the **VulnBank** lab application. Covers OWASP Top 10 risk categories, AuthN/AuthZ flaws, CVSS scoring methodology, developer remediation steps, and fix verification/retesting workflows.

## Directory Tree
```text
vulnbank-vapt-assessment/
|-- .gitignore
|-- LICENSE
|-- README.md
|-- checklists/
|   `-- retest_verification_checklist.md
|-- evidence/
|   `-- README.md
|-- pocs/
|   |-- 01-sqli-auth-bypass.md
|   |-- 02-idor-broken-access-control.md
|   |-- 03-path-traversal-file-upload-rce.md
|   `-- 04-authn-authz-xss-command-injection-summary.md
`-- report/
    |-- README.md
    `-- remediation_and_retesting_tracker.csv
```

## Key Findings Overview
*(High-level summary — sanitized for public portfolio sharing; add exact lab CVSS vector strings and redacted screenshots locally inside `evidence/` and `report/`.)*

| ID | Finding Category | OWASP Mapping | Severity | Retest Status | Primary Remediation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VB-01 | SQL Injection (Authentication Flow) | A03: Injection | Critical | Pending Retest | Parameterized queries / prepared statements |
| VB-02 | IDOR / Broken Object-Level AuthZ | A01: Broken Access Control | High | Pending Retest | Server-side session ownership enforcement |
| VB-03 | Path Traversal & File Upload Chaining | A01 / A04: Insecure Design | Critical | Pending Retest | UUID filenames, allow-list validation, isolated storage |
| VB-04 | AuthN/AuthZ & Client-Cookie Trust | A01 / A07: Auth Failures | High | Pending Retest | Server-side session/RBAC checks & signed tokens |
| VB-05 | Cross-Site Scripting (Reflected/Stored) | A03: Injection | Medium–High | Pending Retest | Context-aware output encoding & CSP |
| VB-06 | OS Command Injection Pattern | A03: Injection | Critical | Pending Retest | Avoid shell invocation; use safe typed APIs |

## Assessment Lifecycle
1. **Scoping & Manual Discovery:** Endpoint mapping and traffic inspection via Burp Suite Pro.
2. **Manual Validation:** Separating true positives from false positives across Web and REST API flows.
3. **Prioritization & Reporting:** Assigning severity using business impact and CVSS v3.1 principles.
4. **Developer Remediation:** Providing concrete code-level fix guidance for engineering teams.
5. **Retesting & Closure:** Verifying patched endpoints using `checklists/retest_verification_checklist.md`.

*Ethical Disclaimer: All testing referenced here was conducted strictly against an authorized, isolated training lab (`VulnBank`). No real user data or production systems were targeted.*
