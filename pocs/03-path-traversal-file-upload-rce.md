# VB-03: Path Traversal & Unrestricted File Upload Chaining

## Finding Metadata
- **Finding ID:** VB-03
- **Category:** Broken Access Control / Insecure File Handling (OWASP A01 / A04)
- **Severity:** Critical
- **Component:** Document upload endpoint (`/api/v1/documents/upload`)
- **Validation Tooling:** Burp Suite Pro

## Root Cause
Two weaknesses interacted to escalate risk:
1. Uploaded filenames were not canonicalized or stripped of traversal sequences, allowing control over the destination directory.
2. File extensions and binary content were not strictly allow-listed, and the destination directory was served by the web runtime with execution enabled.

## Business Impact
Chaining arbitrary file placement with unrestricted upload types allowed untrusted files to land in executable paths, exposing the host to Remote Code Execution (RCE) and full application compromise.

## Defensive Remediation
1. **Generate Server-Side Filenames:** Discard user-supplied filenames completely and store uploads under generated UUIDs; retain original display names safely in the database only.
2. **Canonical Path Check:** If local paths are unavoidable, resolve canonical paths and assert the target remains strictly inside the intended base directory.
3. **Strict File Allow-List & Magic Bytes:** Allow only explicitly required safe formats (e.g., `.pdf`, `.png`) and validate file signatures (magic bytes) rather than trusting `Content-Type` headers alone.
4. **Non-Executable Isolated Storage:** Store uploads in private object storage (e.g., private S3 bucket) or outside the web root with execution disabled and `Content-Disposition: attachment` on download.

## Retesting Verification Criteria
- Verify filenames containing path separators or traversal patterns are rejected or overwritten with UUIDs.
- Confirm disallowed file extensions/MIME types fail validation and uploaded files cannot execute server-side.
