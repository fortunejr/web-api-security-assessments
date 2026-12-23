# Web & API Security Assessments Portfolio

A practical, hands-on cybersecurity portfolio documenting manual web application and API vulnerability assessments conducted in authorized training environments (**PortSwigger Web Security Academy**) using **Burp Suite Community Edition**.

> **Ethical Testing Notice:** All assessments in this repository were conducted strictly within authorized, isolated lab environments. Session tokens, cookies, and temporary lab identifiers are sanitized before publication.

---

## Objectives

- Develop practical manual web and API penetration-testing skills using **Burp Suite Proxy, Target Scope, and Repeater**.
- Understand raw HTTP/HTTPS traffic, query/body parameters, headers, cookies, and API behavior.
- Validate vulnerabilities scientifically without relying on automated scanners or blind payload spraying.
- Produce clear, evidence-backed vulnerability reports with honest CVSS v3.1 severity ratings and actionable developer remediations.

---

## Testing Environment & Tooling

- **Operating System:** Windows 11
- **Intercepting Proxy:** Burp Suite Community Edition (`v2026.12.4`)
- **Testing Browser:** Burp Suite Built-in Chromium
- **Target Platform:** PortSwigger Web Security Academy
- **Documentation:** Markdown reports + sanitized Burp/browser screenshot evidence

---

## Methodology & Risk Rating

- [Testing Methodology](./methodology/testing-methodology.md)
- [Risk Rating Framework (CVSS v3.1)](./methodology/risk-rating.md)

---

## Assessment Tracker

### Web Application Security

| # | Vulnerability Class | Status | Severity | Report |
|---|---|---|---|---|
| 01 | SQL Injection (`WHERE` Clause) | Completed | High (7.5) | [Report](./web-vulnerabilities/01-sql-injection/report.md) |
| 02 | Broken Access Control / IDOR | Planned | — | Pending |
| 03 | Authentication Vulnerabilities | Planned | — | Pending |
| 04 | Cross-Site Scripting (XSS) | Planned | — | Pending |
| 05 | File Upload Vulnerabilities | Planned | — | Pending |
| 06 | Server-Side Request Forgery (SSRF) | Planned | — | Pending |

### API Security

| # | Vulnerability Class | Status | Severity | Report |
|---|---|---|---|---|
| 01 | Broken Object Level Authorization (BOLA) | Planned | — | Pending |
| 02 | Broken Function Level Authorization (BFLA) | Planned | — | Pending |
| 03 | Mass Assignment | Planned | — | Pending |
| 04 | API Input Validation & Method Handling | Planned | — | Pending |

---

## Repository Structure

```text
web-api-security-assessments/
├── README.md
├── .gitignore
├── methodology/
│   ├── testing-methodology.md
│   └── risk-rating.md
├── screenshots/
├── web-vulnerabilities/
│   ├── 01-sql-injection/
│   │   ├── report.md
│   │   └── evidence/
│   ├── 02-broken-access-control/
│   ├── 03-authentication/
│   ├── 04-cross-site-scripting/
│   ├── 05-file-upload/
│   └── 06-server-side-request-forgery/
└── api-vulnerabilities/
    ├── 01-broken-object-level-authorization/
    ├── 02-broken-function-level-authorization/
    ├── 03-mass-assignment/
    └── 04-api-input-validation/
```
