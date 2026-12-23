# Vulnerability Risk Rating Framework

All findings documented in this portfolio are rated using the **Common Vulnerability Scoring System (CVSS v3.1)** Base Metrics, supplemented with real-world business context.

---

## Qualitative Severity Scale (CVSS v3.1)

| Severity | CVSS v3.1 Score Range | General Remediation Priority |
|---|---|---|
| **Critical** | `9.0 – 10.0` | Immediate remediation; active or trivial exploitation with severe systemic impact (e.g., unauthenticated RCE or full database/account takeover). |
| **High** | `7.0 – 8.9` | Urgent remediation; significant confidentiality, integrity, or availability impact (e.g., unauthenticated SQL injection, stored XSS, or high-impact broken access control). |
| **Medium** | `4.0 – 6.9` | Scheduled remediation; meaningful security weakness with partial impact, user interaction, or prerequisite privileges. |
| **Low** | `0.1 – 3.9` | Planned hardening; limited impact or high attack complexity. |
| **Informational** | `0.0` | Defense-in-depth observation with no direct exploitable impact. |

---

## Scoring Principles Used in This Portfolio

1. **Evidence-Based Scoring Only:** Metrics (`C`, `I`, `A`) reflect impact that was actually validated—never inflated or speculative worst-case scores without explanation.
2. **Transparent Vector Disclosure:** Every report includes the full CVSS v3.1 vector string (e.g., `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) and explains each metric choice.
3. **Standard Taxonomy Mapping:** Every finding is mapped to its corresponding **CWE** identifier and **OWASP Top 10 (2021)** or **OWASP API Security Top 10 (2023)** category.
4. **Business Context:** Technical scores are always paired with a plain-English **Business Impact** section so both engineers and non-technical stakeholders understand the risk.
