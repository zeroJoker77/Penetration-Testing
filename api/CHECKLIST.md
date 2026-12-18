# API Penetration Testing Checklist (OWASP API Security Top 10)

A structured checklist for REST/GraphQL API security assessments, aligned with the **OWASP API Security Top 10 (2023)**.

## Authorization
| ID | Test | What to check |
|---|---|---|
| API1 | Broken Object Level Authorization (BOLA) | Can a user access another user's object by changing an ID? |
| API3 | Broken Object Property Level Authorization | Mass assignment, excessive data exposure via object properties |
| API5 | Broken Function Level Authorization | Can a lower-privilege role call admin-only endpoints? |

## Authentication
| ID | Test | What to check |
|---|---|---|
| API2 | Broken Authentication | Weak JWT validation, missing token expiry, credential stuffing resistance |
| API8 | Security Misconfiguration (Auth-related) | Default credentials, verbose auth error messages |

## Data & Resource Handling
| ID | Test | What to check |
|---|---|---|
| API3 | Excessive Data Exposure | Response payloads leaking unnecessary fields |
| API4 | Unrestricted Resource Consumption | Rate limiting, pagination limits, payload size limits |
| API6 | Unrestricted Access to Sensitive Business Flows | Automation abuse of sensitive flows (e.g. bulk purchases, account creation) |

## Server-Side Risks
| ID | Test | What to check |
|---|---|---|
| API7 | Server-Side Request Forgery (SSRF) | URL/webhook parameters fetching attacker-controlled resources |
| API9 | Improper Inventory Management | Shadow/deprecated API versions, undocumented endpoints |
| API10 | Unsafe Consumption of APIs | Trust boundaries with third-party/upstream APIs |

## General API Hygiene
| Test | What to check |
|---|---|
| Input Validation | Schema validation on all input fields (type, length, format) |
| Injection | SQL/NoSQL/command injection via API parameters |
| CORS Configuration | Overly permissive `Access-Control-Allow-Origin` |
| Versioning | Deprecated/legacy API versions still reachable |
| Error Handling | Stack traces or internal details in error responses |
| Transport Security | TLS enforced, no mixed HTTP/HTTPS endpoints |
| GraphQL-Specific | Introspection exposure, query depth/complexity limits, batching abuse |

## Reporting
| Item | Notes |
|---|---|
| Endpoint Inventory | Full list of tested endpoints and methods |
| Authorization Matrix | Role vs. endpoint access results |
| Findings | CVSS-scored with request/response evidence |
| Remediation | API-specific guidance (schema validation, rate limiting, RBAC) |

---

*Based on the OWASP API Security Top 10 (2023), licensed under Creative Commons. Tooling: Burp Suite, Postman/Insomnia, OWASP ZAP, Nuclei (API templates).*
