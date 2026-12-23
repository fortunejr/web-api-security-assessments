# Web & API Penetration Testing Methodology

This document outlines the repeatable, manual testing workflow followed across every assessment in this portfolio, aligned with the **OWASP Web Security Testing Guide (WSTG)** and **OWASP API Security Top 10**.

---

## 1. Pre-Engagement & Scope Configuration
- Confirm written/platform authorization (PortSwigger Web Security Academy isolated labs).
- Verify Burp Suite proxy listener is bound strictly to loopback (`127.0.0.1:8080`).
- Use Burp's isolated built-in Chromium browser to prevent personal browsing data or cookies from contaminating test logs.
- Define strict **Target Scope** rules (e.g., `^.*\.web-security-academy\.net$`) and enable **Show only in-scope items** in Proxy HTTP History.

## 2. Reconnaissance & Application Mapping
- Interact with the application as a legitimate user with **Proxy Intercept off**.
- Review **Proxy → HTTP history** and **Target → Site map** to catalog:
  - Endpoints, HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`)
  - Input vectors (URL query parameters, path variables, JSON/form bodies, HTTP headers, cookies)
  - Authentication and session handling mechanisms
  - Baseline HTTP status codes and response lengths

## 3. Manual Hypothesis-Driven Probing (Burp Repeater)
- Send candidate requests from **HTTP history** to **Burp Repeater** (`Ctrl + R`).
- Always capture an **unmodified baseline** response first (status code, headers, byte length).
- Modify **one variable at a time** to test a concrete hypothesis (e.g., unbalanced vs. balanced SQL quotes, object ID swaps, method switching, parameter tampering).
- Compare responses scientifically by status code, headers, body differences, and byte length.

## 4. Non-Destructive Vulnerability Validation
- Confirm actual security impact using minimal, non-destructive proof-of-concept requests (e.g., read-only confirmation rather than destructive payloads).
- Reproduce findings cleanly to verify reliability.

## 5. Evidence Collection & Sanitization
- Capture clear, tightly cropped screenshots showing baseline, diagnostic probes, and validated impact.
- Sanitize sensitive values—especially session cookies (`Cookie: session=...`), authorization tokens, and personal desktop elements—before committing to Git.

## 6. Risk Rating & Professional Reporting
- Map each validated finding to **CWE** and **OWASP Top 10 / OWASP API Top 10**.
- Score severity honestly using **CVSS v3.1** based strictly on demonstrated impact.
- Provide concrete, developer-ready remediation guidance with secure code examples.
