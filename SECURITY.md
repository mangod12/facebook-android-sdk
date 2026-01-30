# 🔒 Security Policy

## Our Commitment to Security

The Facebook Android SDK team takes security seriously. We're committed to protecting both developers and the millions of users who interact with apps built using our SDK. This document outlines how we handle security concerns and how you can help.

---

## 🚨 Reporting Security Vulnerabilities

### ⚠️ IMPORTANT: Do NOT Open Public Issues for Security Problems

**Why?** Public disclosure of security vulnerabilities:
- Alerts malicious actors before fixes are available
- Puts users at risk
- Delays responsible remediation

### ✅ How to Report Security Issues

Report all security vulnerabilities through **Meta's Whitehat Bug Bounty Program**:

📍 **[facebook.com/whitehat](https://www.facebook.com/whitehat)**

This secure channel ensures:
- Your report reaches our security team directly
- Confidential handling of sensitive details
- Potential eligibility for bug bounty rewards
- Proper tracking and timely response

---

## 📋 What to Include in Your Report

To help us investigate quickly, please provide:

1. **Description**: Clear explanation of the vulnerability
2. **Impact**: What could an attacker achieve?
3. **Reproduction Steps**: How can we reproduce the issue?
4. **SDK Version**: Which version(s) are affected?
5. **Environment**: Android version, device type, etc.
6. **Proof of Concept**: Code or screenshots (if safe to share)

### Example Report Format

```
VULNERABILITY: [Brief Title]

DESCRIPTION:
[What is the vulnerability?]

AFFECTED VERSION(S):
[e.g., facebook-android-sdk 15.0.0 - 15.2.0]

STEPS TO REPRODUCE:
1. [First step]
2. [Second step]
3. [Third step]

EXPECTED BEHAVIOR:
[What should happen]

ACTUAL BEHAVIOR:
[What happens instead]

IMPACT:
[What could an attacker do with this?]

ADDITIONAL NOTES:
[Any other relevant information]
```

---

## 🎯 Vulnerability Scope

### In Scope (Report These)

- Authentication bypass or token theft
- Unauthorized data access
- Cryptographic weaknesses
- Injection vulnerabilities
- Insecure data storage
- Man-in-the-middle vulnerabilities
- Permission escalation

### Out of Scope

- Denial of Service (DoS) attacks
- Social engineering attacks
- Physical device access attacks
- Issues requiring root/jailbreak
- Third-party library vulnerabilities (report to those maintainers)
- Theoretical attacks without proof of concept

---

## 🕐 Response Timeline

| Phase | Typical Timeframe |
|-------|-------------------|
| Initial Response | Within 48 hours |
| Triage & Assessment | 1-2 weeks |
| Fix Development | Varies by severity |
| Public Disclosure | After fix is released |

**Note:** Critical vulnerabilities receive expedited handling.

---

## 🏆 Bug Bounty Program

Eligible security reports may qualify for monetary rewards through Meta's Bug Bounty Program. Rewards are based on:

- Severity of the vulnerability
- Quality of the report
- Impact on users
- Novelty of the finding

**Learn More:** [facebook.com/whitehat](https://www.facebook.com/whitehat)

---

## 🛡️ Security Best Practices for SDK Users

While using the Facebook Android SDK, follow these guidelines:

### Do's ✅
- Keep the SDK updated to the latest version
- Store tokens securely (use SDK-provided caching)
- Validate all inputs before sending to Graph API
- Use HTTPS for all custom API calls
- Apply ProGuard/R8 rules in production builds

### Don'ts ❌
- Never log access tokens or client secrets
- Don't store sensitive data in plain text
- Avoid disabling SSL certificate verification
- Don't hardcode Facebook App IDs or secrets
- Never ignore token expiration checks

---

## 📚 Security Resources

| Resource | Description |
|----------|-------------|
| [Security Triage Guide](./SECURITY_TRIAGE.md) | Detailed SOC analyst assessment |
| [Developer Guide](./DEVELOPER_GUIDE.md) | Secure integration instructions |
| [Meta Platform Policies](https://developers.facebook.com/policy/) | Platform rules and requirements |
| [Privacy Policy](https://www.facebook.com/about/privacy/) | How Facebook handles data |

---

## 📞 Contact

**Security Issues Only:** [facebook.com/whitehat](https://www.facebook.com/whitehat)

**General SDK Support:** [GitHub Issues](https://github.com/facebook/facebook-android-sdk/issues)

---

*Your vigilance helps keep millions of users safe. Thank you for being a responsible member of our security community.*
