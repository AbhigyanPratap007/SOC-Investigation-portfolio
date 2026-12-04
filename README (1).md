# SOC Alert Triage and Incident Investigation

This repository documents eight investigations I completed to develop my skills as an L1 SOC analyst. Six cases are from a guided Microsoft security training environment and two involve Linux authentication monitored through Wazuh.

My aim is to understand why an alert was raised, determine whether the activity is malicious or legitimate, and explain my decision using the evidence available.

## How I approach an alert

Following Amit Gupta's School of SOC approach, I ask myself:

1. What happened, and why did the alert trigger?
2. Could there be a legitimate explanation as well as a malicious one?
3. Which logs can help me test those explanations?
4. Did the activity succeed, and what happened afterwards?
5. Were other users or devices affected?
6. What can I confirm, what remains unknown, and should I close or escalate the alert?

## Completed investigations

| Case | Alert | Outcome |
| --- | --- | --- |
| 01 | Anonymous IP sign-in (first user) | True Positive – Other |
| 02 | Anonymous IP sign-in (second user) | True Positive – Other |
| 03 | SSH brute-force attempt | True Positive – attempted brute force |
| 04 | Successful SSH login | Legitimate administrative activity |
| 05 | Rare Process as a Service | Benign Positive – Confirmed Activity |
| 06 | DocuSign phishing (177) | True Positive – Phishing |
| 07 | Suspicious coupon email (199) | Closed – Classification Not set |
| 08 | Guest group membership (63) | Benign Positive – Other |

### Identity investigations (01–02)

An anonymous IP could indicate stolen credentials or simply a user connecting through a VPN. I checked Entra sign-in logs to establish whether authentication succeeded, whether the user was actively signing in and whether subsequent token requests belonged to the same session. The searches returned 130 and approximately 125 events respectively. I also reviewed device and MFA information, and in the second case checked for activity after sign-in. Both alerts were valid, but I could not establish who was behind the sign-ins. I did not classify either account as compromised.

### Linux authentication (03–04)

Repeated SSH failures raised the question of whether someone was guessing credentials and whether they eventually gained access. I checked the Linux authentication logs for invalid usernames and successful logins from the same IP. The failures supported a brute-force attempt, but no successful access from that source was found. In a separate alert, I compared a successful public-key login with my own known administrative activity. The account, source and timing matched, supporting a legitimate explanation.

### Endpoint investigation (05)

A rare process running as a service could indicate an attacker trying to maintain access, but legitimate software also runs as services. I investigated all four process types across six detections, checking file locations, parent and child processes, service changes and network connections. The activity was consistent with Windows, Azure and Office maintenance. One original parent process could not be identified, but the evidence reviewed supported a benign classification.

### Email investigations (06–07)

For the DocuSign email, I checked whether the sender really represented the claimed brand rather than trusting passing email authentication checks. The message timeline showed an administrative quarantine release followed by three Safe Links warning overrides. I then searched endpoint and identity logs to see whether the clicks led to compromise. No such evidence was found, but endpoint information was limited. I confirmed phishing, not account or device compromise.

For the coupon email, I considered both phishing and an authorised training exercise. I checked the actual link, related emails and click records. The link had no malicious verdict, no click was found and I could not verify a simulation. I left the classification unset rather than guessing.

### Guest access investigation (08)

I wanted to establish whether a privileged account was adding guests to an unexpected group or carrying out normal administration. A failed addition showed a duplicate-value error. Searching by the guest's object ID instead of the username revealed an earlier successful addition to the same group. I then reviewed related group activity and the Sentinel rule itself. The rule had no real group exclusions configured and included failed operations. This explained the alert, although individual business approval could not be verified.

## Tools used

- Microsoft Defender portal, Microsoft Sentinel, Microsoft Entra ID Protection and Defender for Office 365
- KQL and Advanced Hunting for sign-in, email, endpoint and audit log searches
- Wazuh, Linux authentication logs and VirusTotal

## Investigation reports

[Read the full case reports (PDF)](reports/SOC-Investigation-Portfolio.pdf) | [Available screenshots](screenshots/)

The reports explain the questions I asked, why I ran each check and how the results informed my decisions. These are learning investigations; recommended response actions are not presented as actions I performed. Names and private details are omitted. Screenshots for the remaining cases will be added when available.
