# Phishing Email Security Incident Report

## 1. Executive Summary

A simulated phishing email impersonating Microsoft 365 Security was investigated. The message used a deceptive sender domain and suspicious verification URL to convince an employee to submit account credentials.

The scenario subsequently included an unfamiliar successful login and an unauthorized mailbox forwarding rule.

The scenario represents a suspected phishing-led account compromise.

## 2. Incident Details

**Incident Type:** Phishing / Credential Compromise

**Impersonated Organization:** Microsoft 365

**Suspicious Sender:** security-alert@micros0ft-support.com

**Suspicious Domain:** micros0ft-support.com

**Suspicious URL:** https://micros0ft-support.com/verify

**Severity:** High

**Environment:** Simulated training scenario

## 3. Evidence and Findings

### Email Analysis
- Lookalike sender domain.
- Urgent account-suspension language.
- Request for immediate credential verification.
- Suspicious verification URL.

### Email Authentication
- SPF: FAIL (simulated)
- DKIM: FAIL (simulated)
- DMARC: FAIL (simulated)

### Account Activity
- Employee submitted credentials to the simulated phishing page.
- An unfamiliar IP successfully accessed the account.
- An unauthorized mailbox forwarding rule was created.

## 4. MITRE ATT&CK Mapping

- T1566.002 — Spearphishing Link
- T1078 — Valid Accounts
- T1114.003 — Email Forwarding Rule

## 5. Incident Response Recommendations

1. Reset the compromised account password.
2. Revoke active sessions and suspicious authentication tokens.
3. Verify MFA configuration.
4. Remove unauthorized mailbox forwarding rules.
5. Review Microsoft 365 Unified Audit Logs and sign-in logs.
6. Identify other recipients of the phishing email.
7. Block confirmed malicious domains through approved security controls.
8. Preserve evidence and document all response actions.

## 6. Conclusion

This simulated investigation demonstrates how a phishing email can lead to credential compromise and unauthorized mailbox activity.

The exercise provided hands-on practice with phishing identification, email authentication concepts, domain analysis, URL investigation, MITRE ATT&CK mapping, and incident response recommendations.

**Project Status:** Investigation documentation completed.
