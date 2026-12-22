# API Testing Checklist

For REST and GraphQL APIs, based on the **OWASP API Security Top 10 (2023)**.

[← Back to index](../README.md) · [Report template](../templates/REPORT.md)

**Status:** `Pass` · `Issue` · `N/A` · blank = not tested. Record evidence or a finding ID in **Notes**.

## Before testing

- Collect the OpenAPI/GraphQL schema and compare it with observed traffic.
- Obtain at least two users per role (and per tenant) for authorization tests.

## OWASP API Security Top 10

| ID | Risk | What to check | Status | Notes |
|---|---|---|---|---|
| [API1:2023](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) | Broken Object Level Authorization | Access another user's or tenant's object by changing IDs, on every method | | |
| [API2:2023](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/) | Broken Authentication | JWT validation and expiry, token revocation, credential stuffing, reset and OTP flows | | |
| [API3:2023](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) | Broken Object Property Level Authorization | Excess properties returned; writable internal fields (mass assignment) | | |
| [API4:2023](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) | Unrestricted Resource Consumption | Rate limits, pagination, payload size, costly operations (SMS, email) | | |
| [API5:2023](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) | Broken Function Level Authorization | Low-privilege roles calling admin functions; method and path changes | | |
| [API6:2023](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/) | Unrestricted Access to Sensitive Business Flows | Automated abuse of purchases, sign-ups, transfers | | |
| [API7:2023](https://owasp.org/API-Security/editions/2023/en/0xa7-server-side-request-forgery/) | Server Side Request Forgery | URL, webhook and import parameters; internal and metadata endpoints | | |
| [API8:2023](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/) | Security Misconfiguration | CORS, TLS, verbose errors, unneeded methods, default credentials | | |
| [API9:2023](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) | Improper Inventory Management | Shadow, deprecated and debug endpoints; old versions; non-production hosts | | |
| [API10:2023](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/) | Unsafe Consumption of APIs | Validation of third-party responses, redirects, timeouts | | |

## General checks

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| G-01 | Schema validation | Type, length, format and unknown fields rejected | | |
| G-02 | Injection | SQL, NoSQL, command and template injection through parameters | | |
| G-03 | Content type handling | Unexpected content types, XXE, parser differences | | |
| G-04 | Error handling | No stack traces or internal details | | |
| G-05 | Logging | Authentication and authorization failures are logged | | |

## GraphQL

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| GQL-01 | Introspection and schema exposure | Introspection, field suggestions, IDE consoles | | |
| GQL-02 | Query cost | Depth, complexity, alias and batching limits | | |
| GQL-03 | Authorization | Enforced per resolver, field and mutation | | |

## Deliverables

- Endpoint inventory with methods tested
- Authorization matrix (role × endpoint)
- Findings with request/response evidence

Tooling: Burp Suite, Postman or Insomnia, OWASP ZAP, Nuclei.
