# Playbook 01: Phishing Email

| Field | Value |
|-------|-------|
| Version | 0.1 |
| Severity range | Low (reported, not clicked) → High (credentials entered / payload executed) |

## 1. Trigger
- User reports a suspicious email (report button or helpdesk ticket)
- Email gateway or EDR alert on malicious URL or attachment
- Threat intel match on sender, domain, or URL

## 2. Triage
- [ ] Did the user **open the attachment**, **click the link**, or **enter credentials**?
- [ ] How many recipients received the same email (campaign or targeted)?
- [ ] Are any recipients privileged users (executives, finance, IT admins)?
- [ ] Does the email pass SPF, DKIM, and DMARC? Is the sender lookalike or spoofed?

**Escalate to High** if credentials were entered, a payload ran, or privileged users were targeted.

## 3. Investigation
| Data source | What to look for |
|-------------|------------------|
| Full email headers | Originating IP, Return-Path vs From, Received chain, authentication results |
| Email body | Urgency language, mismatched link text vs real URL, QR codes |
| URLs | Detonate in a sandbox. Check redirect chain, domain age, hosting, certificate |
| Attachments | Hash (SHA256), sandbox detonation, macros, scripts, ISO/LNK/HTML smuggling |
| Email gateway logs | Other recipients, delivery status, same sender or subject |
| Proxy / DNS logs | Who visited the URL or resolved the domain, and when |
| IdP / sign-in logs | Logins from new IP or geo after the click (see Playbook 02) |
| EDR | Child processes from Office, browser, or script hosts after the open |

## 4. Containment
- [ ] Purge or quarantine the message from all mailboxes
- [ ] Block sender, domain, URL, and attachment hash at gateway, proxy, and DNS
- [ ] If credentials were entered: **reset password, revoke sessions and tokens**, check MFA methods and mail rules
- [ ] If payload executed: isolate the host via EDR and continue with Playbook 03

## 5. Eradication & Recovery
- [ ] Remove malicious inbox rules, forwarding, and OAuth app consents
- [ ] Re-image the host if the payload ran and cannot be verified clean
- [ ] Confirm no further sign-ins from attacker infrastructure

## 6. Post-incident
- [ ] Notify affected users with clear, non-punitive guidance
- [ ] Add or tune detections (sender patterns, URL patterns)
- [ ] Share IOCs with the team or trusted communities
- [ ] Consider a short awareness reminder if the campaign was convincing

## 7. MITRE ATT&CK
| Tactic | Technique | ID |
|--------|-----------|----|
| Initial Access | Phishing: Spearphishing Attachment | T1566.001 |
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Credential Access | Steal Web Session Cookie | T1539 |
| Persistence | Email Hiding Rules | T1564.008 |

## 8. IOCs to collect
- Sender address, display name, Return-Path, originating IP
- Subject, message-id, timestamp
- URLs and final landing domain, attachment hashes
- Any user-agent or IP seen on follow-up sign-ins
