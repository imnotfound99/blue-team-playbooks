# Playbook 05: Brute Force / Credential Stuffing

| Field | Value |
|-------|-------|
| Version | 0.1 |
| Severity range | Low (failed attempts only) → High (successful logins) |

## 1. Trigger
- Spike in failed logins on an app, VPN, SSH, RDP, or IdP
- Many accounts targeted from a few IPs (password spraying) or many IPs against few accounts
- Account lockout surge
- Success after a long run of failures

## 2. Triage
- [ ] Is it **brute force** (one account, many passwords), **spraying** (many accounts, few passwords), or **credential stuffing** (leaked pairs)?
- [ ] Any **successful** authentication from the offending sources?
- [ ] Is the target internet-facing? Is MFA enforced?
- [ ] Are the sources known proxies, VPN exits, or botnet ranges?

**Escalate** if any success was seen, especially on privileged or MFA-exempt accounts (see Playbook 02).

## 3. Investigation
| Data source | What to look for |
|-------------|------------------|
| Auth logs | Failure rates per IP, per user, per user-agent; time patterns |
| WAF / reverse proxy | Login endpoint hits, bot signatures, headers |
| Threat intel | Source IP reputation, ASN, known credential-stuffing infrastructure |
| Account data | Targeted usernames: valid ones (enumeration) or from a leak |
| Post-login activity | What did a successful session do next? |

## 4. Containment
- [ ] Rate-limit or block offending IPs/ASNs at the edge
- [ ] Enable or enforce MFA on targeted services
- [ ] Force password reset for accounts with successful logins from suspicious sources
- [ ] Add CAPTCHA or progressive delays on the login endpoint
- [ ] Temporarily tighten lockout thresholds, balancing against denial-of-service on users

## 5. Eradication & Recovery
- [ ] Verify no persistence on any compromised account
- [ ] Check password reuse exposure; encourage a password manager
- [ ] Disable legacy authentication that bypasses MFA

## 6. Post-incident
- [ ] Add detections: spray patterns, impossible travel, success-after-failures
- [ ] Review exposure: which login surfaces are public, and do they need to be?
- [ ] Monitor breach feeds for the organization's domain

## 7. MITRE ATT&CK
| Tactic | Technique | ID |
|--------|-----------|----|
| Credential Access | Brute Force | T1110 |
| Credential Access | Password Spraying | T1110.003 |
| Credential Access | Credential Stuffing | T1110.004 |
| Initial Access | Valid Accounts | T1078 |

## 8. IOCs to collect
- Source IPs, ASNs, user-agents, targeted usernames
- Time window and volume of attempts; list of any successful logins
