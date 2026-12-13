# Case Study: Stored Cross-Site Scripting (XSS) via SVG File Upload

## Overview
- **Vulnerability Type:** Stored Cross-Site Scripting (XSS) via File Upload
- **Target:** Cloud File Management Platform (Redacted)
- **Status:** Closed as Duplicate (Confirmed valid issue reported prior to submission)
- **Impact:** Script execution within file rendering context when previewed by shared users

---

## Summary
A stored Cross-Site Scripting (XSS) behavior was observed during file upload and preview testing on a cloud storage platform. Uploading an SVG graphic file containing active script elements and sharing it with another account resulted in script execution when the file was rendered in the browser.

---

## Technical Analysis & Reproduction Flow
1. **File Preparation:** An SVG vector file was prepared containing a basic graphic shape and an inline script element to test browser execution behavior upon rendering.
2. **Upload & Sharing:** The SVG file was uploaded through a controlled test account and shared with a secondary test account.
3. **Preview Execution:** Opening the shared file in the browser rendered the SVG markup and executed the embedded script within that view's context.

---

## Root Cause
Uploaded SVG files are XML-based documents capable of containing executable script tags or event handlers. If rendered directly without strict sanitization, content-type/disposition controls, or isolated sandboxing, browsers may interpret embedded scripts during file preview.

---

## Impact & Risk Considerations
- **Script Execution in Preview Context:** Active scripts inside untrusted SVG uploads can run when another user views the shared file.
- **Session & Data Exposure Risks:** Depending on cookie flags, domain isolation, and preview origin boundaries, script execution in a user session can pose data-exposure or unauthorized-action risks.

---

## Recommended Remediation
1. **Sanitize or Strip Active Content:** Parse and sanitize uploaded SVG markup on the server to remove script tags, event handlers, and unsafe references, or convert uploads to safe raster formats when appropriate.
2. **Enforce Safe Delivery & Isolation:** Serve user-uploaded files with strict `Content-Disposition` and `X-Content-Type-Options` headers, and isolate previews in sandboxed origins or separate domains.
3. **Apply Defense-in-Depth Headers:** Use a restrictive Content Security Policy (CSP) to limit inline script execution.

---

## Disclaimer
*All testing was performed on controlled test accounts within a bug bounty program. Target names, internal details, account identifiers, local network addresses, and ticket numbers are redacted for responsible disclosure.*
