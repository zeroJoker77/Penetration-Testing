# Penetration Testing Checklists

Checklists and a report template for consistent, repeatable security assessments.
Originally built in 2019 during penetration testing engagements; refactored and published in 2026.

## Contents

| Checklist | Scope | Based on |
|---|---|---|
| [Web](web/CHECKLIST.md) | Web applications | OWASP WSTG v4.2 |
| [API](api/CHECKLIST.md) | REST and GraphQL | OWASP API Security Top 10 (2023) |
| [Mobile](mobile/CHECKLIST.md) | Android and iOS | OWASP MASVS v2.1 |
| [Network](network/CHECKLIST.md) | External, internal, AD, cloud identity, wireless | PTES, NIST SP 800-115, MITRE ATT&CK v20 |
| [LLM / AI](llm/CHECKLIST.md) | LLM apps, RAG, agents | OWASP Top 10 for LLM and Agentic Applications (2026), MITRE ATLAS |
| [Report template](templates/REPORT.md) | Findings and remediation | CVSS v4.0 |

## How to use

1. Get written authorization and agree on scope and rules of engagement.
2. Copy the relevant checklists into a **private** engagement folder.
3. Mark each item `Pass`, `Issue` or `N/A` and link evidence.
4. Report with the template, then retest after remediation.

## Limitations

A coverage baseline, not a substitute for manual analysis and creative testing. Standards change; see the [changelog](CHANGELOG.md) for the versions used.

## Authorized use only

Use this material only on systems you own or have written permission to test.

## License

Original content: [MIT](LICENSE). OWASP identifiers, names and control statements: © OWASP Foundation, CC BY-SA 4.0.
