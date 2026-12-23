# MITRE ATT&CK Technique Mapping

## Project: Phishing Email Investigation

### 1. Spearphishing Link
**Technique ID:** T1566.002

**Description:** An attacker sends a targeted email containing a malicious link to trick a user into visiting a fraudulent website.

**Scenario Evidence:** Simulated Microsoft 365 phishing email containing a suspicious verification URL.

### 2. Email Forwarding Rule
**Technique ID:** T1114.003

**Description:** An attacker creates an email forwarding rule to collect messages from a compromised mailbox.

**Scenario Evidence:** The simulated investigation scenario includes discovery of an unauthorized forwarding rule.

### 3. Credential Access
**Technique:** Valid Accounts  
**Technique ID:** T1078

**Description:** An attacker uses legitimate account credentials to gain unauthorized access.

**Scenario Evidence:** The employee submits credentials to a simulated phishing page, followed by an unfamiliar successful login.

## Analyst Assessment

The scenario demonstrates how phishing can lead to credential compromise and unauthorized mailbox access.

The techniques above represent behaviors in the simulated scenario. They do not establish attribution to a specific threat actor.

## Framework Reference

MITRE ATT&CK: https://attack.mitre.org/
