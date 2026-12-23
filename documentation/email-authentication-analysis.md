# Email Authentication Analysis

## Investigation Scope

This analysis reviews simulated email authentication results for the suspected Microsoft 365 phishing message.

## Authentication Results

| Authentication Method | Result | Explanation |
|---|---|---|
| SPF | FAIL | Sending server did not pass SPF validation. |
| DKIM | FAIL | Email signature verification failed. |
| DMARC | FAIL | Email failed DMARC alignment and policy evaluation. |

## Analyst Findings

All three simulated authentication checks failed.

These results increase suspicion that the message may be impersonating the claimed sender.

## Correlation With Other Evidence

The authentication failures support other suspicious indicators:

- Lookalike sender domain: `micros0ft-support.com`
- Suspicious verification URL.
- Urgent account-suspension language.
- Request for immediate credential verification.

## SOC Analyst Assessment

The email should be treated as suspicious and escalated for further investigation.

Authentication failures alone do not prove malicious intent. Additional validation of the original message headers and sending infrastructure would be required.

## Evidence Note

These authentication results are simulated for this training lab. They are not results extracted from a real email message.
