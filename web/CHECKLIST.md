# Web Application Testing Checklist

Based on the **OWASP Web Security Testing Guide (WSTG) v4.2**, the latest stable release: all 97 test cases with their official IDs.

[← Back to index](../README.md) · [Report template](../templates/REPORT.md)

**Status:** `Pass` · `Issue` · `N/A` · blank = not tested. Record evidence or a finding ID in **Notes**.

## Information Gathering

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-INFO-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/01-Conduct_Search_Engine_Discovery_Reconnaissance_for_Information_Leakage.html) | Conduct Search Engine Discovery Reconnaissance for Information Leakage | Search engines and dorks for exposed configs, credentials, error content | | |
| [WSTG-INFO-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/02-Fingerprint_Web_Server.html) | Fingerprint Web Server | Server type and version from headers, header order, malformed requests | | |
| [WSTG-INFO-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/03-Review_Webserver_Metafiles_for_Information_Leakage.html) | Review Webserver Metafiles for Information Leakage | `robots.txt`, sitemap, `security.txt`, `<meta>` tags for leaked paths | | |
| [WSTG-INFO-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/04-Enumerate_Applications_on_Webserver.html) | Enumerate Applications on Webserver | Virtual hosts, subdomains, non-standard ports, extra apps on the host | | |
| [WSTG-INFO-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/05-Review_Webpage_Content_for_Information_Leakage.html) | Review Webpage Content for Information Leakage | Comments, metadata, JS bundles and source maps for secrets | | |
| [WSTG-INFO-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/06-Identify_Application_Entry_Points.html) | Identify Application Entry Points | Parameters, hidden fields, HTTP methods, headers, cookies | | |
| [WSTG-INFO-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/07-Map_Execution_Paths_Through_Application.html) | Map Execution Paths Through Application | Crawl the app and map user workflows per role | | |
| [WSTG-INFO-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework.html) | Fingerprint Web Application Framework | Framework/CMS from headers, cookies, file paths, source | | |
| [WSTG-INFO-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/09-Fingerprint_Web_Application.html) | Fingerprint Web Application | Application and version for known-vulnerability mapping | | |
| [WSTG-INFO-10](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/01-Information_Gathering/10-Map_Application_Architecture.html) | Map Application Architecture | WAF, reverse proxy, CDN, app server, data stores | | |

## Configuration and Deployment Management Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-CONF-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/01-Test_Network_Infrastructure_Configuration.html) | Test Network Infrastructure Configuration | Exposed backend services (DB, FTP, admin ports) and their hardening | | |
| [WSTG-CONF-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/02-Test_Application_Platform_Configuration.html) | Test Application Platform Configuration | Default content, sample apps, debug mode, logging, least privilege | | |
| [WSTG-CONF-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/03-Test_File_Extensions_Handling_for_Sensitive_Information.html) | Test File Extensions Handling for Sensitive Information | Sensitive extensions served (`.sql`, `.bak`, `.zip`, `.env`) | | |
| [WSTG-CONF-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/04-Review_Old_Backup_and_Unreferenced_Files_for_Sensitive_Information.html) | Review Old Backup and Unreferenced Files for Sensitive Information | Old, backup and unreferenced files, `.git` directory | | |
| [WSTG-CONF-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/05-Enumerate_Infrastructure_and_Application_Admin_Interfaces.html) | Enumerate Infrastructure and Application Admin Interfaces | Admin panels via enumeration, default paths, parameter tampering | | |
| [WSTG-CONF-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/06-Test_HTTP_Methods.html) | Test HTTP Methods | Unneeded methods, method override headers, XST | | |
| [WSTG-CONF-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/07-Test_HTTP_Strict_Transport_Security.html) | Test HTTP Strict Transport Security | `Strict-Transport-Security` with adequate `max-age` | | |
| [WSTG-CONF-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/08-Test_RIA_Cross_Domain_Policy.html) | Test RIA Cross Domain Policy | `crossdomain.xml` / `clientaccesspolicy.xml` permissions | | |
| [WSTG-CONF-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/09-Test_File_Permission.html) | Test File Permission | Permissions on web root, config and log files | | |
| [WSTG-CONF-10](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/10-Test_for_Subdomain_Takeover.html) | Test for Subdomain Takeover | Dangling DNS records pointing to unclaimed services | | |
| [WSTG-CONF-11](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/02-Configuration_and_Deployment_Management_Testing/11-Test_Cloud_Storage.html) | Test Cloud Storage | Public or writable buckets and blobs | | |

## Identity Management Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-IDNT-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/03-Identity_Management_Testing/01-Test_Role_Definitions.html) | Test Role Definitions | Role/permission matrix matches business rules | | |
| [WSTG-IDNT-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/03-Identity_Management_Testing/02-Test_User_Registration_Process.html) | Test User Registration Process | Self-registration validation, duplicate or privileged registration | | |
| [WSTG-IDNT-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/03-Identity_Management_Testing/03-Test_Account_Provisioning_Process.html) | Test Account Provisioning Process | Who can create, change and delete which account types | | |
| [WSTG-IDNT-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/03-Identity_Management_Testing/04-Testing_for_Account_Enumeration_and_Guessable_User_Account.html) | Testing for Account Enumeration and Guessable User Account | Response, status or timing differences on login, reset, sign-up | | |
| [WSTG-IDNT-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/03-Identity_Management_Testing/05-Testing_for_Weak_or_Unenforced_Username_Policy.html) | Testing for Weak or Unenforced Username Policy | Predictable username format | | |

## Authentication Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-ATHN-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/01-Testing_for_Credentials_Transported_over_an_Encrypted_Channel.html) | Testing for Credentials Transported over an Encrypted Channel | Credentials and tokens only over HTTPS | | |
| [WSTG-ATHN-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/02-Testing_for_Default_Credentials.html) | Testing for Default Credentials | Vendor and environment default accounts | | |
| [WSTG-ATHN-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/03-Testing_for_Weak_Lock_Out_Mechanism.html) | Testing for Weak Lock Out Mechanism | Brute-force, credential stuffing and OTP throttling, unlock process | | |
| [WSTG-ATHN-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/04-Testing_for_Bypassing_Authentication_Schema.html) | Testing for Bypassing Authentication Schema | Forced browsing, parameter tampering, skipped login or MFA steps | | |
| [WSTG-ATHN-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/05-Testing_for_Vulnerable_Remember_Password.html) | Testing for Vulnerable Remember Password | Persistent login token storage, lifetime, revocation | | |
| [WSTG-ATHN-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/06-Testing_for_Browser_Cache_Weaknesses.html) | Testing for Browser Cache Weaknesses | Sensitive pages cached or visible after logout | | |
| [WSTG-ATHN-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/07-Testing_for_Weak_Password_Policy.html) | Testing for Weak Password Policy | Length, breached-password blocking, composition and reuse rules | | |
| [WSTG-ATHN-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/08-Testing_for_Weak_Security_Question_Answer.html) | Testing for Weak Security Question Answer | Guessable or brute-forceable answers | | |
| [WSTG-ATHN-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/09-Testing_for_Weak_Password_Change_or_Reset_Functionalities.html) | Testing for Weak Password Change or Reset Functionalities | Token randomness, expiry, single use, host header poisoning | | |
| [WSTG-ATHN-10](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/04-Authentication_Testing/10-Testing_for_Weaker_Authentication_in_Alternative_Channel.html) | Testing for Weaker Authentication in Alternative Channel | Same strength on mobile, SSO, call center, legacy endpoints | | |

## Authorization Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-ATHZ-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/05-Authorization_Testing/01-Testing_Directory_Traversal_File_Include.html) | Testing Directory Traversal File Include | `../` sequences, encoding bypasses, LFI/RFI | | |
| [WSTG-ATHZ-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema.html) | Testing for Bypassing Authorization Schema | Unauthenticated and cross-role access to functions | | |
| [WSTG-ATHZ-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/05-Authorization_Testing/03-Testing_for_Privilege_Escalation.html) | Testing for Privilege Escalation | Role, group or tenant parameters that raise privilege | | |
| [WSTG-ATHZ-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References.html) | Testing for Insecure Direct Object References | Access other users' objects by changing identifiers | | |

## Session Management Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-SESS-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/01-Testing_for_Session_Management_Schema.html) | Testing for Session Management Schema | Token entropy, predictability, meaningful content | | |
| [WSTG-SESS-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes.html) | Testing for Cookies Attributes | `HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`, expiry | | |
| [WSTG-SESS-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/03-Testing_for_Session_Fixation.html) | Testing for Session Fixation | New session ID after authentication and privilege change | | |
| [WSTG-SESS-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/04-Testing_for_Exposed_Session_Variables.html) | Testing for Exposed Session Variables | Tokens in URLs, logs, referrers, caches | | |
| [WSTG-SESS-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/05-Testing_for_Cross_Site_Request_Forgery.html) | Testing for Cross Site Request Forgery | Anti-CSRF token validation, `SameSite` gaps | | |
| [WSTG-SESS-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/06-Testing_for_Logout_Functionality.html) | Testing for Logout Functionality | Server-side invalidation, SSO logout | | |
| [WSTG-SESS-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout.html) | Testing Session Timeout | Idle and absolute timeout enforced server-side | | |
| [WSTG-SESS-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/08-Testing_for_Session_Puzzling.html) | Testing for Session Puzzling | Same session variable reused across flows | | |
| [WSTG-SESS-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/06-Session_Management_Testing/09-Testing_for_Session_Hijacking.html) | Testing for Session Hijacking | Token theft via transport, XSS or fixation | | |

## Input Validation Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-INPV-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/01-Testing_for_Reflected_Cross_Site_Scripting.html) | Testing for Reflected Cross Site Scripting | Context-aware output encoding, CSP bypass | | |
| [WSTG-INPV-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/02-Testing_for_Stored_Cross_Site_Scripting.html) | Testing for Stored Cross Site Scripting | Persisted input rendered to other users or admins | | |
| [WSTG-INPV-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/03-Testing_for_HTTP_Verb_Tampering.html) | Testing for HTTP Verb Tampering | Method-based access control bypass | | |
| [WSTG-INPV-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/04-Testing_for_HTTP_Parameter_Pollution.html) | Testing for HTTP Parameter Pollution | Handling of duplicate parameters across layers | | |
| [WSTG-INPV-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection.html) | Testing for SQL Injection | Union, boolean, error, time-based and second-order; also NoSQL | | |
| [WSTG-INPV-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/06-Testing_for_LDAP_Injection.html) | Testing for LDAP Injection | LDAP filter metacharacters | | |
| [WSTG-INPV-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/07-Testing_for_XML_Injection.html) | Testing for XML Injection | XML metacharacters and XXE | | |
| [WSTG-INPV-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/08-Testing_for_SSI_Injection.html) | Testing for SSI Injection | Server-side include directives | | |
| [WSTG-INPV-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/09-Testing_for_XPath_Injection.html) | Testing for XPath Injection | XPath query manipulation | | |
| [WSTG-INPV-10](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/10-Testing_for_IMAP_SMTP_Injection.html) | Testing for IMAP SMTP Injection | Mail command and header injection | | |
| [WSTG-INPV-11](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11-Testing_for_Code_Injection.html) | Testing for Code Injection | Server-side code evaluation, unsafe includes | | |
| [WSTG-INPV-12](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/12-Testing_for_Command_Injection.html) | Testing for Command Injection | OS command execution through input and file names | | |
| [WSTG-INPV-13](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/13-Testing_for_Format_String_Injection.html) | Testing for Format String Injection | Format specifiers in input reaching native code | | |
| [WSTG-INPV-14](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/14-Testing_for_Incubated_Vulnerability.html) | Testing for Incubated Vulnerability | Payloads stored now and executed later | | |
| [WSTG-INPV-15](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/15-Testing_for_HTTP_Splitting_Smuggling.html) | Testing for HTTP Splitting Smuggling | Request smuggling (CL/TE, H2 downgrade), response splitting | | |
| [WSTG-INPV-16](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/16-Testing_for_HTTP_Incoming_Requests.html) | Testing for HTTP Incoming Requests | Intercept and review all requests reaching the server | | |
| [WSTG-INPV-17](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/17-Testing_for_Host_Header_Injection.html) | Testing for Host Header Injection | Reset poisoning, cache poisoning, routing abuse | | |
| [WSTG-INPV-18](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/18-Testing_for_Server-side_Template_Injection.html) | Testing for Server-side Template Injection | Template syntax evaluated server-side | | |
| [WSTG-INPV-19](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/19-Testing_for_Server-Side_Request_Forgery.html) | Testing for Server-Side Request Forgery | URL fetchers, webhooks, importers; cloud metadata access | | |

## Testing for Error Handling

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-ERRH-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/01-Testing_For_Improper_Error_Handling.html) | Testing for Improper Error Handling | Error messages leaking internals | | |
| [WSTG-ERRH-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/08-Testing_for_Error_Handling/02-Testing_for_Stack_Traces.html) | Testing for Stack Traces | Stack traces and debug pages on invalid input | | |

## Testing for Weak Cryptography

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-CRYP-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/01-Testing_for_Weak_Transport_Layer_Security.html) | Testing for Weak Transport Layer Security | Protocols, ciphers, certificate validity and chain | | |
| [WSTG-CRYP-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/02-Testing_for_Padding_Oracle.html) | Testing for Padding Oracle | Different errors or timing on invalid padding | | |
| [WSTG-CRYP-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/03-Testing_for_Sensitive_Information_Sent_via_Unencrypted_Channels.html) | Testing for Sensitive Information Sent via Unencrypted Channels | Credentials, tokens, PII in plaintext | | |
| [WSTG-CRYP-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/09-Testing_for_Weak_Cryptography/04-Testing_for_Weak_Encryption.html) | Testing for Weak Encryption | Weak algorithms, static keys or IVs, weak password hashing | | |

## Business Logic Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-BUSL-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/01-Test_Business_Logic_Data_Validation.html) | Test Business Logic Data Validation | Logically invalid values accepted (negative, overflow) | | |
| [WSTG-BUSL-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/02-Test_Ability_to_Forge_Requests.html) | Test Ability to Forge Requests | Forged hidden or workflow fields | | |
| [WSTG-BUSL-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/03-Test_Integrity_Checks.html) | Test Integrity Checks | Unauthorized modification of server-trusted data | | |
| [WSTG-BUSL-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/04-Test_for_Process_Timing.html) | Test for Process Timing | Race conditions and timing-based bypass | | |
| [WSTG-BUSL-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/05-Test_Number_of_Times_a_Function_Can_Be_Used_Limits.html) | Test Number of Times a Function Can Be Used Limits | Single-use actions replayed (coupons, transfers) | | |
| [WSTG-BUSL-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/06-Testing_for_the_Circumvention_of_Work_Flows.html) | Testing for the Circumvention of Work Flows | Skipped, repeated or reordered steps | | |
| [WSTG-BUSL-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/07-Test_Defenses_Against_Application_Misuse.html) | Test Defenses Against Application Misuse | Detection and response to abuse | | |
| [WSTG-BUSL-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/08-Test_Upload_of_Unexpected_File_Types.html) | Test Upload of Unexpected File Types | Type, extension and content validation | | |
| [WSTG-BUSL-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/10-Business_Logic_Testing/09-Test_Upload_of_Malicious_Files.html) | Test Upload of Malicious Files | Malware, web shells, archive and path tricks | | |

## Client-side Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-CLNT-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/01-Testing_for_DOM-based_Cross_Site_Scripting.html) | Testing for DOM-Based Cross Site Scripting | Sources to sinks in client JavaScript | | |
| [WSTG-CLNT-02](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/02-Testing_for_JavaScript_Execution.html) | Testing for JavaScript Execution | Attacker-controlled script execution in the client | | |
| [WSTG-CLNT-03](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/03-Testing_for_HTML_Injection.html) | Testing for HTML Injection | Markup injection without script | | |
| [WSTG-CLNT-04](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/04-Testing_for_Client-side_URL_Redirect.html) | Testing for Client-side URL Redirect | Open redirect from client code | | |
| [WSTG-CLNT-05](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/05-Testing_for_CSS_Injection.html) | Testing for CSS Injection | Style injection leading to data leakage | | |
| [WSTG-CLNT-06](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/06-Testing_for_Client-side_Resource_Manipulation.html) | Testing for Client-side Resource Manipulation | Externally controlled script, frame or resource URLs | | |
| [WSTG-CLNT-07](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/07-Testing_Cross_Origin_Resource_Sharing.html) | Testing Cross Origin Resource Sharing | `Origin` reflection, `null` origin, credentials | | |
| [WSTG-CLNT-08](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/08-Testing_for_Cross_Site_Flashing.html) | Testing for Cross Site Flashing | Legacy Flash content (normally N/A) | | |
| [WSTG-CLNT-09](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/09-Testing_for_Clickjacking.html) | Testing for Clickjacking | `frame-ancestors` / `X-Frame-Options` | | |
| [WSTG-CLNT-10](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/10-Testing_WebSockets.html) | Testing WebSockets | Origin check, authentication, message validation | | |
| [WSTG-CLNT-11](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/11-Testing_Web_Messaging.html) | Testing Web Messaging | `postMessage` origin and data validation | | |
| [WSTG-CLNT-12](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/12-Testing_Browser_Storage.html) | Testing Browser Storage | Sensitive data in local/session storage and IndexedDB | | |
| [WSTG-CLNT-13](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/11-Client-side_Testing/13-Testing_for_Cross_Site_Script_Inclusion.html) | Testing for Cross Site Script Inclusion | Sensitive data exposed through script includes or JSONP | | |

## API Testing

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| [WSTG-APIT-01](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/12-API_Testing/01-Testing_GraphQL.html) | Testing GraphQL | Introspection, depth and complexity limits, field authorization, batching | | |

## Additional checks

Not numbered in WSTG v4.2. Several are being added in the WSTG development version, whose IDs may still change, so none are cited here. Also reflects themes from the OWASP Top 10:2025.

| ID | Test | What to check | Status | Notes |
|---|---|---|---|---|
| — | JSON Web Tokens | `alg` confusion, signature and claim validation, expiry, revocation | | |
| — | OAuth 2.0 / OpenID Connect | `redirect_uri`, `state`, PKCE, token leakage, ID token validation | | |
| — | SAML | Signature wrapping, assertion replay, audience checks | | |
| — | Passkeys / WebAuthn and MFA | Origin and challenge validation, fallback and recovery bypass | | |
| — | Insecure deserialization | Untrusted objects deserialized server-side | | |
| — | Prototype pollution | Client and server-side JavaScript object pollution | | |
| — | Mass assignment | Extra properties bound to internal objects | | |
| — | Web cache poisoning and path confusion | Unkeyed inputs, cache/origin parsing differences | | |
| — | Content Security Policy | Missing or bypassable directives | | |
| — | Software supply chain | Outdated or vulnerable components, third-party scripts without integrity | | |
| — | Security logging and alerting | Test actions are logged and alerted (confirm with defenders) | | |

---

Test IDs and names © OWASP Foundation, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The "What to check" notes are this repository's own.
