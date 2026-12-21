# VB-04 to VB-06: AuthN/AuthZ, XSS & Command Injection Summary

Sanitized root-cause and remediation notes for additional findings documented during the VulnBank lab assessment.

## VB-04: AuthN/AuthZ & Client-Side Cookie Trust
- **Issue:** Privilege flags stored in unsigned client-side cookies allowed role state to be trusted without server-side verification.
- **Remediation:** Store authorization roles strictly server-side (or inside properly signed, short-lived server-verified tokens with `HttpOnly`, `Secure`, and `SameSite` attributes).

## VB-05: Reflected & Stored Cross-Site Scripting (XSS)
- **Issue:** Untrusted query parameters and user profile/comment inputs were rendered in HTML contexts without encoding.
- **Remediation:** Apply context-aware output encoding (HTML, attribute, JS), sanitize permitted rich text using a hardened allow-list library, and deploy a restrictive `Content-Security-Policy` header.

## VB-06: OS Command Injection Pattern
- **Issue:** Diagnostic/utility functionality passed user input into a shell execution context without strict separation between command and arguments.
- **Remediation:** Eliminate shell wrappers completely; invoke native language APIs or parameterized subprocess calls (`shell=False`) paired with strict input allow-lists (e.g., validated hostname/IP regex).
