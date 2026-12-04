# Security Policy

## Supported Versions

Unless a repository specifies its own `SECURITY.md` or version support matrix, security updates are provided for:

| Version / Branch        | Supported |
| ----------------------- | --------- |
| Latest release          | Yes       |
| Default branch (`main`) | Yes       |
| Older releases          | No        |

We recommend staying on the latest release and keeping dependencies current.

---

## Reporting a Security Vulnerability

**Please do not open a public GitHub issue, pull request, or discussion for security vulnerabilities.**

Publicly disclosing an unpatched vulnerability puts users at risk. Please report suspected vulnerabilities privately through one of the channels below:

1. **GitHub Private Vulnerability Reporting (Preferred):** If enabled on the repository, navigate to the repository's **Security** tab → **Advisories** → **Report a vulnerability**.
2. **Email:** Send an encrypted or plain report to [princelv84@gmail.com](mailto:princelv84@gmail.com) with the subject line `[SECURITY] <repository-name>: <brief summary>`.

### What to Include

To help us reproduce, triage, and remediate the issue efficiently, please include:

- **Classification & Severity:** Vulnerability type (e.g., XSS, SQLi, auth bypass, SSRF, RCE, vulnerable dependency) and estimated severity.
- **Affected Scope:** Repository name, affected version/tag or commit SHA, and relevant files, endpoints, or configurations.
- **Reproduction Steps:** Clear, step-by-step instructions or a minimal proof of concept (PoC).
- **Impact Assessment:** What an attacker could achieve under realistic conditions.
- **Suggested Remediation (Optional):** Recommended patch or mitigation steps.

<details>
<summary>Optional Email Report Template</summary>

```markdown
Subject: [SECURITY] <repository-name>: Brief description

**Vulnerability Type:**
**Severity:** Critical / High / Medium / Low
**Affected Version / Commit:**
**Environment:**

**Summary & Impact:**

**Steps to Reproduce:**
1.
2.
3.

**Proof of Concept:**

**Suggested Mitigation (Optional):**
```

</details>

---

## Response & Disclosure Timeline

We strive to handle every good-faith report promptly and transparently:

| Stage | Target Timeline | Description |
| ----- | --------------- | ----------- |
| **Acknowledgment** | Within 72 hours | Confirm receipt of the report |
| **Triage** | Within 5 business days | Validate reproducibility and assess severity |
| **Remediation** | 1–4 weeks (severity-dependent) | Develop, test, and release a fix |
| **Coordinated Disclosure** | Up to 90 days | Publish advisory after a fix is released |

Critical vulnerabilities receive expedited priority. We coordinate disclosure timing with researchers and issue GitHub Security Advisories (and CVE requests where applicable) once a patch is available.

---

## Scope

### In Scope
- Authentication, authorization, and access-control bypasses
- Injection vulnerabilities (SQLi, XSS, command injection, template injection, SSRF, path traversal)
- Sensitive data exposure, hardcoded secrets, or cryptographic weaknesses
- Remote code execution (RCE) and privilege escalation
- Exploitable vulnerabilities in direct dependencies or insecure default configurations

### Out of Scope
- Volumetric denial-of-service (DoS) or spam/rate-limiting issues without demonstrated security impact
- Social engineering, phishing, or physical attacks
- Vulnerabilities exclusively in third-party platforms outside our control
- Self-XSS, theoretical issues, or automated scanner reports without a reproducible proof of concept
- Issues requiring already-compromised administrative or host-level access

---

## Safe Harbor & Recognition

When conducting security research in good faith—avoiding privacy violations, service disruption, data destruction, and premature public disclosure—we commit to:

- Investigating all legitimate reports and keeping you informed throughout remediation.
- Not pursuing legal action for good-faith security research aligned with this policy.
- Crediting you in the published security advisory or release notes (unless you prefer to remain anonymous).

*Note: Monetary bug bounties are not currently offered.*

---

## Security Hygiene for Contributors

- Never commit API keys, tokens, credentials, private keys, or `.env` files.
- Keep dependencies updated and review Dependabot or security alerts promptly.
- Validate and sanitize all untrusted inputs and apply least-privilege permissions in workflows and code.

---

*Last Updated: December 2026*
