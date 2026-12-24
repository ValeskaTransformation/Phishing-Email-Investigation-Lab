# Phishing-Email-Investigation-Lab

## Project Overview

This project demonstrates a simulated phishing email investigation from a SOC analyst perspective. The investigation focuses on identifying suspicious email indicators, analyzing lookalike domains, reviewing email authentication results, examining suspicious URLs, and mapping attacker behavior to the MITRE ATT&CK framework.

The goal is to demonstrate practical skills in phishing detection, threat analysis, incident documentation, and security response.

## Tools and Skills Demonstrated

### Tools
- GitHub – Project documentation and version control
- WHOIS – Domain registration research
- VirusTotal – URL and domain reputation research (planned; no live scan performed)
- MITRE ATT&CK – Adversary technique mapping

### Skills
- Phishing email analysis
- Lookalike domain identification
- SPF, DKIM, and DMARC analysis
- Suspicious URL investigation
- Incident severity assessment
- Account compromise response
- Security incident reporting

## Investigation Workflow

1. Reviewed the simulated phishing email and identified suspicious indicators.
2. Examined the sender address and identified a lookalike domain.
3. Reviewed simulated SPF, DKIM, and DMARC authentication results.
4. Examined the suspicious URL and documented safe investigation methods.
5. Mapped observed scenario behaviors to MITRE ATT&CK techniques.
6. Assessed incident severity and documented recommended response actions.
7. Prepared a final phishing incident report.

## Investigation Outcome

The simulated email contained multiple phishing indicators, including:
- A lookalike sender domain.
- Urgent language designed to pressure the recipient.
- A suspicious account verification URL.
- Simulated email authentication failures.
- Scenario evidence of potential credential compromise and unauthorized mailbox activity.

The investigation resulted in a high-priority incident assessment and recommendations for account protection, session revocation, mailbox auditing, and evidence preservation.
## Project Screenshots

The screenshots below document the phishing investigation process.

1. [Phishing Email Evidence](screenshots/01-phishing-email-evidence.png)
2. [Suspicious Domain Analysis](screenshots/02-suspicious-domain-analysis.png)
3. [Email Authentication Analysis](screenshots/03-email-authentication-analysis.png)
4. [URL Analysis](screenshots/04-url-analysis.png)
5. [MITRE ATT&CK Mapping](screenshots/05-mitre-attack-mapping.png)
6. [Final Phishing Incident Report](screenshots/06-final-phishing-incident-report.png)

## Disclaimer

This project uses a fictional phishing email and simulated investigation evidence for educational purposes. No real organization, employee account, or production system was targeted. No live phishing URL was visited, and no actual credential compromise was performed.
