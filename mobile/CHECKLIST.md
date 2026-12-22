# Mobile Application Testing Checklist

For Android and iOS, based on **OWASP MASVS v2.1** (all 24 controls). For detailed test procedures see the [OWASP MASTG](https://mas.owasp.org/MASTG/).

[← Back to index](../README.md) · [Report template](../templates/REPORT.md)

**Status:** `Pass` · `Issue` · `N/A` · blank = not tested. Record evidence or a finding ID in **Notes**.

## Before testing

- Record platform, app version, build hash and test device OS.
- Test Android and iOS separately: keep one copy of this checklist per platform.
- Test the backend API with the [API checklist](../api/CHECKLIST.md).
- RESILIENCE controls are defense in depth; agree whether they are in scope.

## Storage

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-STORAGE-1](https://mas.owasp.org/MASVS/controls/MASVS-STORAGE-1/) | The app securely stores sensitive data. | Android Keystore / iOS Keychain used; no plaintext secrets in preferences, databases, files | | |
| [MASVS-STORAGE-2](https://mas.owasp.org/MASVS/controls/MASVS-STORAGE-2/) | The app prevents leakage of sensitive data. | Logs, backups, keyboard cache, screenshots and app switcher, clipboard, notifications, third-party SDKs | | |

## Cryptography

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-CRYPTO-1](https://mas.owasp.org/MASVS/controls/MASVS-CRYPTO-1/) | The app employs current strong cryptography and uses it according to industry best practices. | No DES/3DES/RC4/MD5/SHA-1 for security use; no ECB; random IVs/nonces; secure RNG | | |
| [MASVS-CRYPTO-2](https://mas.owasp.org/MASVS/controls/MASVS-CRYPTO-2/) | The app performs key management according to industry best practices. | Keys generated and held in hardware-backed stores where possible; no hardcoded keys | | |

## Authentication and Authorization

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-AUTH-1](https://mas.owasp.org/MASVS/controls/MASVS-AUTH-1/) | The app uses secure authentication and authorization protocols and follows the relevant best practices. | Server-side enforcement, password policy, brute-force protection, OAuth with PKCE, session expiry and logout | | |
| [MASVS-AUTH-2](https://mas.owasp.org/MASVS/controls/MASVS-AUTH-2/) | The app performs local authentication securely according to the platform best practices. | Biometrics bound to Keystore/Keychain keys, not a bypassable boolean | | |
| [MASVS-AUTH-3](https://mas.owasp.org/MASVS/controls/MASVS-AUTH-3/) | The app secures sensitive operations with additional authentication. | Step-up authentication or 2FA for high-risk operations | | |

## Network Communication

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-NETWORK-1](https://mas.owasp.org/MASVS/controls/MASVS-NETWORK-1/) | The app secures all network traffic according to the current best practices. | TLS with certificate and hostname validation; no cleartext traffic; ATS / Network Security Config | | |
| [MASVS-NETWORK-2](https://mas.owasp.org/MASVS/controls/MASVS-NETWORK-2/) | The app performs identity pinning for all remote endpoints under the developer's control. | Certificate or public key pinning for own endpoints; backup pins | | |

## Platform Interaction

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-PLATFORM-1](https://mas.owasp.org/MASVS/controls/MASVS-PLATFORM-1/) | The app uses IPC mechanisms securely. | Exported components, intents, content providers, deep links / universal links, URL schemes, extensions | | |
| [MASVS-PLATFORM-2](https://mas.owasp.org/MASVS/controls/MASVS-PLATFORM-2/) | The app uses WebViews securely. | JavaScript bridges, file access, untrusted URL loading, XSS in WebViews | | |
| [MASVS-PLATFORM-3](https://mas.owasp.org/MASVS/controls/MASVS-PLATFORM-3/) | The app uses the user interface securely. | Masked sensitive fields, screenshot protection (`FLAG_SECURE`), tapjacking | | |

## Code Quality

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-CODE-1](https://mas.owasp.org/MASVS/controls/MASVS-CODE-1/) | The app requires an up-to-date platform version. | Minimum OS / target SDK is current | | |
| [MASVS-CODE-2](https://mas.owasp.org/MASVS/controls/MASVS-CODE-2/) | The app has a mechanism for enforcing app updates. | Forced update mechanism works and is enforced server-side | | |
| [MASVS-CODE-3](https://mas.owasp.org/MASVS/controls/MASVS-CODE-3/) | The app only uses software components without known vulnerabilities. | Libraries and SDKs without known vulnerabilities; SBOM | | |
| [MASVS-CODE-4](https://mas.owasp.org/MASVS/controls/MASVS-CODE-4/) | The app validates and sanitizes all untrusted inputs. | Input from IPC, links, files, network and UI is validated; injection and memory safety | | |

## Resilience

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-RESILIENCE-1](https://mas.owasp.org/MASVS/controls/MASVS-RESILIENCE-1/) | The app validates the integrity of the platform. | Root/jailbreak and emulator detection, device or app attestation | | |
| [MASVS-RESILIENCE-2](https://mas.owasp.org/MASVS/controls/MASVS-RESILIENCE-2/) | The app implements anti-tampering mechanisms. | Signature and integrity checks, repackaging detection | | |
| [MASVS-RESILIENCE-3](https://mas.owasp.org/MASVS/controls/MASVS-RESILIENCE-3/) | The app implements anti-static analysis mechanisms. | Obfuscation; debug symbols and build flags removed | | |
| [MASVS-RESILIENCE-4](https://mas.owasp.org/MASVS/controls/MASVS-RESILIENCE-4/) | The app implements anti-dynamic analysis techniques. | Debugger and instrumentation (e.g. Frida) detection; release builds not debuggable | | |

## Privacy

| ID | Control | What to check | Status | Notes |
|---|---|---|---|---|
| [MASVS-PRIVACY-1](https://mas.owasp.org/MASVS/controls/MASVS-PRIVACY-1/) | The app minimizes access to sensitive data and resources. | Only necessary permissions and data | | |
| [MASVS-PRIVACY-2](https://mas.owasp.org/MASVS/controls/MASVS-PRIVACY-2/) | The app prevents identification of the user. | No unnecessary persistent identifiers or tracking | | |
| [MASVS-PRIVACY-3](https://mas.owasp.org/MASVS/controls/MASVS-PRIVACY-3/) | The app is transparent about data collection and usage. | Data collection matches privacy notice and store declarations | | |
| [MASVS-PRIVACY-4](https://mas.owasp.org/MASVS/controls/MASVS-PRIVACY-4/) | The app offers user control over their data. | User can view, delete and withdraw consent | | |

Tooling: MobSF, jadx, apktool, Frida, objection, Burp Suite.

---

Control IDs and statements © OWASP Foundation, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
