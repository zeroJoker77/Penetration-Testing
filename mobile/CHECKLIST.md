# Mobile Application Testing Checklist (OWASP MASVS / MSTG)

A structured checklist for Android/iOS application security assessments, aligned with the **OWASP Mobile Application Security Testing Guide (MSTG)**. Each engagement gets a copy; items are tracked as Pass / Fail / N/A.

## Authentication & Session Management
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-AUTH-01/ARCH-02 | Auth Mechanism | Continuous server-side session/auth state validation |
| MSTG-AUTH-05/06 | Password Policy | Minimum length, complexity requirements |
| MSTG-AUTH-06 | Brute Force Protection | CAPTCHA, lockout, attempt throttling |
| MSTG-AUTH-02 | Session Management | Secure session handling across requests |
| MSTG-AUTH-07 | Session Expiry | Session timeout enforcement |
| MSTG-AUTH-04 | Logout Mechanism | Server + client session invalidation on logout |
| MSTG-AUTH-09/10 | Second Factor | 2FA implementation (OTP, hardware/software token, push) |
| MSTG-AUTH-03 | Token-Based Auth | Token structure and validation |
| MSTG-AUTH-01/03 | OAuth | Secure OAuth flow implementation |

## Cryptography
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-CRYPTO-04 | Unsafe Algorithms | No DES/3DES/RC2/RC4/Blowfish/MD4/MD5/SHA1 |
| MSTG-CRYPTO-01/02/03 | Crypto Implementation | Key length, key storage, IV, block mode, RNG quality |

## Code Quality
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-ARCH-02/PLATFORM-02 | Injection Flaws | SQL/XML injection via unvalidated input |
| MSTG-PLATFORM-02 | XSS (WebView) | Script injection via WebView components |
| MSTG-CODE-08 | Memory Handling | Buffer overflow, use-after-free, format string issues |

## Data Storage
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-STORAGE-1/2 | Local Data Storage | Encryption of sensitive data at rest |
| MSTG-PLATFORM-2 | Shared Storage Validation | Input validation on re-read shared data |
| MSTG-STORAGE-3 | Logging | No sensitive data in application logs |
| MSTG-STORAGE-4 | Third-Party Sharing | Minimal data shared with embedded SDKs |
| MSTG-STORAGE-5 | Keyboard Cache | Disabled for sensitive input fields |
| MSTG-STORAGE-6 | IPC Data Exposure | Content provider access control |
| MSTG-STORAGE-7 | UI Data Exposure | Masked sensitive fields (passwords, etc.) |
| MSTG-STORAGE-8 | Backup Exposure | `allowBackup` disabled for sensitive apps |
| MSTG-STORAGE-9 | Screenshot Exposure | `FLAG_SECURE` set to prevent background screenshots |
| MSTG-STORAGE-10 | Memory Exposure | Sensitive data cleared from RAM promptly |
| MSTG-STORAGE-11 | Device Security Policy | Lock screen, OS version, USB debugging, root checks |

## Cryptographic APIs
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-CRYPTO-01 | Symmetric Crypto | Proper key generation APIs (KeyGenerator, Keystore) |
| MSTG-CRYPTO-02/03/04 | Crypto Configuration | Correct use of MAC/MessageDigest/Signature classes |

## Network Communication
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-NETWORK-03 | End-to-End Encryption | Valid, non-expired, non-self-signed TLS cert |

## Platform APIs
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-PLATFORM-1 | App Permissions | Unused/excessive permission removal |
| MSTG-PLATFORM-2 | Intent/Fragment Injection | Validated inputs for exported components |
| MSTG-PLATFORM-2 | WebView Security | Whitelisted URLs, Safe Browsing API |
| MSTG-PLATFORM-3 | URL Schemes | Deep link / App link validation |
| MSTG-ARCH-1/7 | Instant App Configuration | No excessive privilege removal shortcuts |
| MSTG-PLATFORM-4 | IPC Data Leakage | Binders, Services, Content Providers, Intents |

## Configuration & Code
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-CODE-2/3/4 | Debuggable Flag | `android:debuggable=false` in release builds |
| MSTG-CODE-5 | Vulnerable Libraries | Third-party library versions up to date |

## Resilience (Anti-Reverse-Engineering)
| MSTG Ref | Test | What to check |
|---|---|---|
| MSTG-RESILIENCE-01 | Root/Jailbreak Detection | Response to rooted/jailbroken devices |
| MSTG-RESILIENCE-02 | Anti-Debugging | JDWP (Java) and ptrace-based (native) protections |
| MSTG-RESILIENCE-02 | File Integrity | Code and storage integrity checks (checksum/HMAC) |
| MSTG-RESILIENCE-04 | Reverse Engineering Tool Detection | Detection of Xposed, Frida, etc. |
| MSTG-RESILIENCE-05 | Emulator Detection | Fingerprint-based emulator checks |
| MSTG-RESILIENCE-06 | Runtime Integrity | Memory tampering detection |
| MSTG-RESILIENCE-09 | Obfuscation | ProGuard/code obfuscation on sensitive logic |
| MSTG-RESILIENCE-10 | Device Binding | Key binding to device via Keystore/AES-GCM |

---

*Based on the OWASP Mobile Application Security Testing Guide (MSTG), licensed under Creative Commons.*
