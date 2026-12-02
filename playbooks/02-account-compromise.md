# Playbook 02: Account Compromise

| Field | Value |
|-------|-------|
| Version | 0.1 |
| Severity range | Medium → High (privileged account or data access) |

## 1. Trigger
- Impossible travel or anomalous sign-in alert
- MFA fatigue (many push prompts) or unexpected MFA method added
- User reports activity they did not do
- Credentials found in a leak or after phishing (see Playbook 01)

## 2. Triage
- [ ] Is it a privileged or service account?
- [ ] Was MFA satisfied? By which method?
- [ ] Any successful sign-in from unfamiliar IP, ASN, country, or user-agent?
- [ ] Any sensitive data access, mail rule changes, or new OAuth consents?

**Escalate to High** if the account is privileged, has data-export access, or shows persistence changes.

## 3. Investigation
| Data source | What to look for |
|-------------|------------------|
| IdP / sign-in logs | Source IPs, legacy-auth use, failed-then-success patterns, MFA results |
| Audit logs | New MFA device, password or recovery change, role or group change |
| Mailbox audit | Inbox rules, forwarding, deleted items, sent mail to unusual recipients |
| Cloud / SaaS logs | Downloads, sharing links, API tokens created |
| Endpoint | Infostealer indicators on the user's device (session cookie theft) |

Build a timeline: first suspicious event → last known good state.

## 4. Containment
- [ ] Disable or restrict the account if abuse is ongoing
- [ ] **Revoke all sessions and refresh tokens**
- [ ] Reset password, then re-register MFA after verifying the user's identity out of band
- [ ] Remove attacker MFA methods, app passwords, and OAuth consents
- [ ] Block attacker IPs where it makes sense

## 5. Eradication & Recovery
- [ ] Remove malicious rules, forwarding, delegates, and tokens
- [ ] Review what the attacker accessed; restore changed or deleted data
- [ ] Check the user's device for infostealers (Playbook 03)
- [ ] Re-enable the account with stronger controls (phishing-resistant MFA if available)

## 6. Post-incident
- [ ] Assess whether data exposure triggers notification requirements
- [ ] Add detections (legacy auth, new MFA method, risky sign-in followed by rule creation)
- [ ] Review conditional access and session lifetime settings

## 7. MITRE ATT&CK
| Tactic | Technique | ID |
|--------|-----------|----|
| Initial Access | Valid Accounts | T1078 |
| Credential Access | Multi-Factor Authentication Request Generation | T1621 |
| Persistence | Account Manipulation | T1098 |
| Collection | Email Collection | T1114 |

## 8. IOCs to collect
- Attacker IPs, ASNs, user-agents, session IDs
- Created rules, apps, tokens, and MFA devices (with timestamps)
