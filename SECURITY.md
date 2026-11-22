# Security Policy

**GJRequests — Geometry Dash API Interaction Library**

Copyright © 2026 GDPlatform.

## 1. Supported Versions

Security updates are provided for actively maintained versions of GJRequests.

| Version | Security Support |
|---|---|
| Latest release | Supported |
| Previous releases | Best effort |
| Development builds | No guarantee |
| Deprecated versions | Not supported |

Please update to the latest available version before reporting a security issue.

## 2. Reporting a Vulnerability

We take security vulnerabilities seriously and appreciate responsible security research.

If you discover a security vulnerability in GJRequests, please report it privately.

**GitHub Security Advisories:**

https://github.com/GDPlatform/GJRequests/security/advisories/new

If private vulnerability reporting is unavailable, contact the maintainers through the repository to request a private reporting method.

### Include the following information:

- Vulnerability title and description.
- Affected version or commit.
- Severity and potential impact.
- Steps to reproduce the issue.
- Proof of concept (if applicable).
- Suggested mitigation (optional).

**Do not disclose exploitable vulnerability details publicly before coordinating with the maintainers.**

## 3. Responsible Disclosure

Security researchers are expected to:

- Avoid accessing other people's accounts or private information.
- Avoid disrupting Geometry Dash services.
- Avoid denial-of-service testing against production infrastructure.
- Avoid exploiting vulnerabilities beyond what is necessary to demonstrate their impact.
- Keep vulnerability reports confidential until coordinated disclosure.
- Respect applicable laws and third-party service policies.

Good-faith security research is appreciated.

## 4. Security Scope

The following areas are relevant to GJRequests security:

| Area | Security Considerations |
|---|---|
| Authentication | Account credentials and authentication data |
| API Requests | Request validation and endpoint handling |
| HTTP Responses | Response parsing and unexpected data |
| Data Encoding | Base64 and other encoding formats |
| Dependencies | Third-party package vulnerabilities |
| Error Handling | Sensitive information exposure |
| Network Security | HTTPS and secure communication |

## 5. Credentials and Sensitive Information

GJRequests may interact with Geometry Dash account-related functionality.

Users and developers should:

- Never hardcode account passwords into public source code.
- Never expose authentication credentials, session tokens, or sensitive account information.
- Avoid committing `.env` files containing secrets.
- Use environment variables or secure credential storage.
- Avoid logging sensitive authentication data.
- Revoke exposed credentials immediately.

GDPlatform will not request users to publish their passwords or authentication secrets in public issues.

## 6. API Abuse and Restrictions

GJRequests is intended for legitimate API interaction and development purposes.

Users must not use this library to:

- Spam or overload API endpoints.
- Perform unauthorized account operations.
- Bypass authentication or security restrictions.
- Exploit Geometry Dash server vulnerabilities.
- Circumvent rate limits or access controls.
- Interfere with third-party services.

API availability, restrictions, and security mechanisms are controlled by their respective service operators.

## 7. Third-Party Security

GJRequests interacts with third-party services and APIs.

GDPlatform cannot guarantee the security, availability, or integrity of external services, including Geometry Dash infrastructure.

Report vulnerabilities affecting third-party infrastructure directly to the respective service owners.

## 8. Security Updates

When a vulnerability is confirmed, maintainers may:

1. Investigate and assess its severity.
2. Develop an appropriate security fix.
3. Release an updated version when possible.
4. Publish relevant security information.
5. Recommend upgrading affected installations.

Security updates and announcements will be published through the GitHub repository.

## 9. Security Disclaimer

GJRequests is an independent project and is not affiliated with, endorsed by, sponsored by, or officially associated with RobTop Games AB.

Security reports concerning official Geometry Dash infrastructure should be directed to the appropriate service owner.

## 10. Contact

**Project:** GJRequests  
**Organization:** GDPlatform  
**Repository:** https://github.com/GDPlatform/GJRequests

Thank you for helping keep GJRequests and its users safer.

---

*Security is a shared responsibility. Please report vulnerabilities responsibly.*
