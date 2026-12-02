# Playbook 04: Ransomware

| Field | Value |
|-------|-------|
| Version | 0.1 |
| Severity | **Critical**: involve management, legal, and communications early |

## 1. Trigger
- Mass file encryption or renamed file extensions
- Ransom note on endpoints or shares
- EDR alert for shadow-copy deletion, mass file modification, or backup tampering
- Reports of inaccessible files or applications

## 2. Triage
- [ ] Which systems and shares are affected? Is encryption **still spreading**?
- [ ] Are backups intact and offline or immutable?
- [ ] Is there evidence of **data theft** before encryption (double extortion)?
- [ ] Which business-critical services are down?

Declare a major incident and open a dedicated communication channel (out-of-band if the primary one may be compromised).

## 3. Investigation
| Data source | What to look for |
|-------------|------------------|
| EDR / endpoint | Patient-zero host, encryptor process, parent chain |
| Authentication logs | Compromised accounts, domain admin use, new accounts |
| Network | Large outbound transfers, remote admin tools, lateral movement (SMB, RDP, WinRM) |
| Backup systems | Deleted or altered jobs and snapshots |
| Ransom note | Group name, contact method (do not engage without leadership and legal) |

Identify the **entry point** (exposed RDP/VPN, phishing, vulnerable edge device, stolen credentials).

## 4. Containment
- [ ] **Isolate affected hosts and segments immediately** (network or EDR isolation)
- [ ] Disable compromised accounts; reset privileged credentials (including krbtgt where applicable)
- [ ] Protect backups: disconnect and verify they are unaffected
- [ ] Block known IOCs; restrict remote access paths used by the attacker
- [ ] Preserve evidence: memory, logs, and a sample of the encryptor for analysis

## 5. Eradication & Recovery
- [ ] Rebuild affected systems from clean media; do not trust in-place cleanup
- [ ] Restore data from verified-clean backups, prioritizing critical services
- [ ] Patch the entry vector and close exposed services
- [ ] Reintroduce systems in stages with enhanced monitoring

## 6. Post-incident
- [ ] Legal and regulatory notification assessment (data theft, personal data)
- [ ] Lessons learned: detection gaps, backup design, segmentation, privileged access
- [ ] Exercise this playbook at least yearly (tabletop)

## 7. MITRE ATT&CK
| Tactic | Technique | ID |
|--------|-----------|----|
| Impact | Data Encrypted for Impact | T1486 |
| Impact | Inhibit System Recovery | T1490 |
| Lateral Movement | Remote Services | T1021 |
| Exfiltration | Exfiltration Over Web Service | T1567 |
| Defense Evasion | Impair Defenses | T1562 |

## 8. IOCs to collect
- Encryptor hash and name, ransom note text, file extension
- Attacker IPs and domains, remote tools used
- Accounts and hosts involved, timestamps of first encryption

## Notes
Decisions about ransom payment belong to executive leadership with legal counsel. This playbook does not recommend payment.
