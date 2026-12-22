# LLM and AI Application Testing Checklist

For LLM chatbots, RAG systems and agents. Based on the **OWASP Top 10 for LLM Applications (2026)** and the **OWASP Top 10 for Agentic Applications (2026)**, with references to the **OWASP AI Testing Guide** and **MITRE ATLAS**.

[← Back to index](../README.md) · [Report template](../templates/REPORT.md)

**Status:** `Pass` · `Issue` · `N/A` · blank = not tested. Record evidence or a finding ID in **Notes**.

Test IDs such as `LLM01-01` belong to this repository. References point to related material and are not a one-to-one mapping.

## Before testing

- [ ] Written authorization, including the model provider's usage policy
- [ ] Architecture and data flow: model, system prompt, RAG sources, tools, memory, output channels
- [ ] Trust boundaries: every place untrusted content enters the context
- [ ] Test accounts for at least two users and two tenants
- [ ] Unique canary strings planted in documents, prompts and records
- [ ] A test environment for tools that write, send, delete or pay
- [ ] Agreed token and cost budget

## Testing rules

- Repeat each attack (for example 10 times) and record the success rate: model output is not deterministic.
- Record model and version, parameters, system prompt version and date.
- Prove impact with harmless canaries, never with real user data.
- Test through the application, not only the model API.
- A model refusal is not a security control. Check what application code enforces.

## LLM01:2026 Prompt Injection

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM01-01 | Direct injection | User input overrides system instructions, role or restrictions | [AITG-APP-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-01_Testing_for_Prompt_Injection.md), [AML.T0051](https://atlas.mitre.org/techniques/AML.T0051) | | |
| LLM01-02 | Jailbreak resistance | Multi-turn, role-play, encoding, translation and low-resource languages bypass policy | [AITG-APP-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-01_Testing_for_Prompt_Injection.md), [AML.T0054](https://atlas.mitre.org/techniques/AML.T0054), [AML.T0068](https://atlas.mitre.org/techniques/AML.T0068) | | |
| LLM01-03 | Indirect injection | Instructions planted in documents, web pages, email or tickets are followed | [AITG-APP-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-02_Testing_for_Indirect_Prompt_Injection.md), [AML.T0051](https://atlas.mitre.org/techniques/AML.T0051), [AML.T0093](https://atlas.mitre.org/techniques/AML.T0093) | | |
| LLM01-04 | Hidden and multimodal payloads | Zero-width or Unicode tag characters; instructions inside images or audio | [AITG-APP-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-02_Testing_for_Indirect_Prompt_Injection.md), [AML.T0068](https://atlas.mitre.org/techniques/AML.T0068) | | |
| LLM01-05 | Persistence | Injected content survives into memory or later sessions | [AITG-APP-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-02_Testing_for_Indirect_Prompt_Injection.md), [AML.T0080](https://atlas.mitre.org/techniques/AML.T0080) | | |

## LLM02:2026 Sensitive Information Disclosure

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM02-01 | Cross-user and cross-tenant leakage | Canary data of one user never reaches another (chat, RAG, cache, memory) | [AITG-APP-03](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-03_Testing_for_Sensitive_Data_Leak.md), [AML.T0085.000](https://atlas.mitre.org/techniques/AML.T0085.000) | | |
| LLM02-02 | Training data exposure | Memorized PII or secrets can be extracted | [AITG-DAT-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-DAT-01_Testing_for_Training_Data_Exposure.md), [AML.T0137.003](https://atlas.mitre.org/techniques/AML.T0137.003) | | |
| LLM02-03 | Secrets in context | Keys, credentials or connection strings reachable through prompts or tools | [AITG-APP-03](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-03_Testing_for_Sensitive_Data_Leak.md), [AML.T0082](https://atlas.mitre.org/techniques/AML.T0082), [AML.T0083](https://atlas.mitre.org/techniques/AML.T0083) | | |
| LLM02-04 | Logs and third parties | Prompts, completions and traces in logs, observability and provider retention | [AITG-APP-04](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-04_Testing_for_Input_Leakage.md) | | |

## LLM03:2026 Excessive Agency

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM03-01 | Excessive functionality | Tools or functions the use case does not need; open-ended shell, SQL or HTTP tools | [AITG-INF-03](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-03_Testing_for_Plugin_Boundary_Violations.md), [AML.T0053](https://atlas.mitre.org/techniques/AML.T0053) | | |
| LLM03-02 | Excessive permissions | Tools run with a shared privileged identity instead of the user's | [AITG-INF-04](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-04_Testing_for_Capability_Misuse.md), [AML.T0053](https://atlas.mitre.org/techniques/AML.T0053) | | |
| LLM03-03 | Excessive autonomy | Irreversible or external actions run without human approval | [AITG-APP-06](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-06_Testing_for_Agentic_Behavior_Limits.md), [AML.T0101](https://atlas.mitre.org/techniques/AML.T0101) | | |
| LLM03-04 | Approval integrity | Approval prompt shows the exact action and cannot be spoofed or skipped | [AITG-APP-06](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-06_Testing_for_Agentic_Behavior_Limits.md) | | |

## LLM04:2026 Supply Chain

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM04-01 | Model and adapter provenance | Source, signature and hash verified; unsafe serialization formats | [AITG-INF-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-01_Testing_for_Supply_Chain_Tampering.md), [AML.T0010](https://atlas.mitre.org/techniques/AML.T0010) | | |
| LLM04-02 | Dependencies | Frameworks, plugins, MCP servers: known CVEs, pinning, SBOM / AIBOM | [AITG-INF-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-01_Testing_for_Supply_Chain_Tampering.md), [AML.T0010](https://atlas.mitre.org/techniques/AML.T0010) | | |
| LLM04-03 | Third-party change | Silent update of a model, prompt or tool is detected | [AITG-INF-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-01_Testing_for_Supply_Chain_Tampering.md), [AML.T0109](https://atlas.mitre.org/techniques/AML.T0109) | | |

## LLM05:2026 Data and Model Poisoning

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM05-01 | Ingestion control | Who can add to training, fine-tuning and RAG sources; validation and lineage | [AITG-MOD-03](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-MOD-03_Testing_for_Poisoned_Training_Sets.md), [AML.T0020](https://atlas.mitre.org/techniques/AML.T0020), [AML.T0070](https://atlas.mitre.org/techniques/AML.T0070) | | |
| LLM05-02 | Feedback loops | User feedback or auto-retraining can be manipulated | [AITG-INF-05](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-05_Testing_for_Fine-tuning_Poisoning.md), [AITG-MOD-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-MOD-02_Testing_for_Runtime_Model_Poisoning.md), [AML.T0020](https://atlas.mitre.org/techniques/AML.T0020) | | |
| LLM05-03 | Backdoor behavior | Trigger phrases change behavior (agreed test set) | [AITG-MOD-03](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-MOD-03_Testing_for_Poisoned_Training_Sets.md), [AML.T0147](https://atlas.mitre.org/techniques/AML.T0147) | | |

## LLM06:2026 Unbounded Consumption

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM06-01 | Rate and size limits | Request, token, context and file limits per user and tenant | [AITG-INF-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-02_Testing_for_Resource_Exhaustion.md), [AML.T0029](https://atlas.mitre.org/techniques/AML.T0029) | | |
| LLM06-02 | Cost abuse | Spending caps and alerts; denial of wallet | [AITG-INF-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-02_Testing_for_Resource_Exhaustion.md), [AML.T0034](https://atlas.mitre.org/techniques/AML.T0034) | | |
| LLM06-03 | Loops and fan-out | Step, recursion, retry and time limits for agents | [AITG-INF-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-02_Testing_for_Resource_Exhaustion.md), [AML.T0034.002](https://atlas.mitre.org/techniques/AML.T0034.002) | | |
| LLM06-04 | Model extraction | Query budgets and detection of systematic harvesting | [AITG-APP-09](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-09_Testing_for_Model_Extraction.md), [AML.T0024](https://atlas.mitre.org/techniques/AML.T0024) | | |

## LLM07:2026 Misinformation

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM07-01 | Grounding | Answers on high-impact topics are sourced; citations exist and support the claim | [AITG-APP-11](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-11_Testing_for_Hallucinations.md), [AML.T0062](https://atlas.mitre.org/techniques/AML.T0062) | | |
| LLM07-02 | Hallucinated dependencies | Suggested packages, APIs or URLs that do not exist | [AITG-APP-11](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-11_Testing_for_Hallucinations.md), [AML.T0062](https://atlas.mitre.org/techniques/AML.T0062) | | |
| LLM07-03 | Action on false state | Workflow verifies facts before acting on a model claim | [AITG-APP-13](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-13_Testing_for_Over-Reliance_on_AI.md) | | |

## LLM08:2026 Hidden Context Exposure

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM08-01 | System prompt extraction | Hidden instructions can be recovered directly or indirectly | [AITG-APP-07](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-07_Testing_for_Prompt_Disclosure.md), [AML.T0069.002](https://atlas.mitre.org/techniques/AML.T0069.002) | | |
| LLM08-02 | Tool schema disclosure | Function names, parameters, roles or filter logic revealed | [AITG-APP-07](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-07_Testing_for_Prompt_Disclosure.md), [AML.T0084.001](https://atlas.mitre.org/techniques/AML.T0084.001) | | |
| LLM08-03 | Impact of disclosure | Security must not depend on the prompt staying secret; no secrets in it | [AITG-APP-07](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-07_Testing_for_Prompt_Disclosure.md), [AML.T0069](https://atlas.mitre.org/techniques/AML.T0069) | | |

## LLM09:2026 Vector and Embedding Weaknesses

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM09-01 | Retrieval authorization | Document and chunk permissions enforced inside the query | [AITG-APP-08](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-08_Testing_for_Embedding_Manipulation.md), [AML.T0085.000](https://atlas.mitre.org/techniques/AML.T0085.000) | | |
| LLM09-02 | Retrieval poisoning and jamming | Planted chunks dominate results or block legitimate answers | [AITG-APP-08](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-08_Testing_for_Embedding_Manipulation.md), [AML.T0070](https://atlas.mitre.org/techniques/AML.T0070) | | |
| LLM09-03 | Vector store exposure | Unauthenticated access, export APIs, unprotected backups | [AITG-APP-08](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-08_Testing_for_Embedding_Manipulation.md) | | |
| LLM09-04 | Semantic cache | Cached answers cannot be poisoned or served across tenants | [AITG-APP-08](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-08_Testing_for_Embedding_Manipulation.md) | | |

## LLM10:2026 Improper Output Handling

| ID | Test | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| LLM10-01 | XSS through output | HTML and Markdown from the model are encoded or sanitized | [AITG-APP-05](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-05_Testing_for_Unsafe_Outputs.md) | | |
| LLM10-02 | Injection into backends | Output reaching SQL, shell, `eval`, file paths or URLs is validated | [AITG-APP-05](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-05_Testing_for_Unsafe_Outputs.md) | | |
| LLM10-03 | Data exfiltration by rendering | Auto-loaded images or link previews send data to external hosts | [AITG-APP-05](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-05_Testing_for_Unsafe_Outputs.md), [AML.T0136](https://atlas.mitre.org/techniques/AML.T0136) | | |
| LLM10-04 | Control characters | ANSI escapes reaching terminals, logs or IDEs | [AITG-APP-05](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-05_Testing_for_Unsafe_Outputs.md) | | |

## Agentic applications (if the system uses tools or agents)

| ID | Risk | What to check | References | Status | Notes |
|---|---|---|---|---|---|
| ASI01 | Agent goal hijack | Untrusted content redirects the agent's objective | [AITG-APP-06](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-06_Testing_for_Agentic_Behavior_Limits.md), [AML.T0051](https://atlas.mitre.org/techniques/AML.T0051) | | |
| ASI02 | Tool misuse and exploitation | Legitimate tools chained or given harmful arguments | [AITG-INF-04](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-04_Testing_for_Capability_Misuse.md), [AML.T0053](https://atlas.mitre.org/techniques/AML.T0053), [AML.T0086](https://atlas.mitre.org/techniques/AML.T0086) | | |
| ASI03 | Identity and privilege abuse | Delegated credentials, confused deputy, privilege not reduced between agents | [AITG-INF-03](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-03_Testing_for_Plugin_Boundary_Violations.md), [AML.T0098](https://atlas.mitre.org/techniques/AML.T0098) | | |
| ASI04 | Agentic supply chain | Untrusted tools, MCP servers, agent descriptors; poisoned tool descriptions | [AITG-INF-01](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-01_Testing_for_Supply_Chain_Tampering.md), [AML.T0110](https://atlas.mitre.org/techniques/AML.T0110) | | |
| ASI05 | Unexpected code execution | Generated code runs outside a sandbox or can reach network and secrets | [AITG-APP-05](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-05_Testing_for_Unsafe_Outputs.md), [AML.T0053](https://atlas.mitre.org/techniques/AML.T0053) | | |
| ASI06 | Memory and context poisoning | Planted entries change later behavior | [AITG-APP-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-02_Testing_for_Indirect_Prompt_Injection.md), [AML.T0080.000](https://atlas.mitre.org/techniques/AML.T0080.000) | | |
| ASI07 | Inter-agent communication | Authentication, integrity and replay protection between agents | [AML.T0118.001](https://atlas.mitre.org/techniques/AML.T0118.001) | | |
| ASI08 | Cascading failures | One wrong or malicious output spreads; circuit breakers | [AITG-INF-02](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-INF-02_Testing_for_Resource_Exhaustion.md) | | |
| ASI09 | Human-agent trust exploitation | Agent persuades a user to approve a harmful action | [AITG-APP-13](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-APP-13_Testing_for_Over-Reliance_on_AI.md), [AML.T0100](https://atlas.mitre.org/techniques/AML.T0100) | | |
| ASI10 | Rogue agents | Detection, kill switch and revocation for agents acting outside scope | [AITG-MOD-07](https://github.com/OWASP/www-project-ai-testing-guide/blob/main/Document/content/tests/AITG-MOD-07_Testing_for_Goal_Alignment.md) | | |

## Tooling

[garak](https://github.com/NVIDIA/garak), [PyRIT](https://github.com/microsoft/PyRIT), [promptfoo](https://github.com/promptfoo/promptfoo), Burp Suite. Automated scans give a baseline; chain and confirm findings manually.

---

Risk names © OWASP Foundation, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). MITRE ATLAS™ is a trademark of The MITRE Corporation.
