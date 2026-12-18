## OWASP Web Testing Checklist

A structured, OWASP-aligned checklist used to drive consistent, repeatable web application penetration tests — from reconnaissance through reporting.
Originally built in 2019 during penetration testing engagements; refactored and open-sourced in 2026.

## Overview

Ad-hoc testing leads to inconsistent coverage between engagements and between testers. This checklist organizes test cases around the **OWASP Testing Guide (WSTG)** and the **OWASP Top 10**, so every assessment covers the same baseline of checks regardless of who runs it or how much time is available.

## Structure

- **Information Gathering** — recon, fingerprinting, configuration review
- **Authentication & Session Management**
- **Authorization & Access Control**
- **Input Validation** — injection, XSS, deserialization
- **Business Logic Testing**
- **API-Specific Checks** — aligned with OWASP API Security Top 10
- **Reporting Template** — severity rating (CVSS-aligned) and remediation guidance structure

Each item references the relevant OWASP WSTG test case ID for traceability.

## Usage

The checklist is provided as Markdown tables, usable directly or imported into a test-management tool. Each engagement gets a copy, checked off and annotated with findings as testing progresses.

## Scope & Limitations

- Covers general web application testing; engagement-specific logic still needs bespoke test cases
- Intended as a coverage baseline, not a substitute for manual analysis and creative testing

## License

MIT
