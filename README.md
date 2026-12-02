# 🛡️ Blue Team Playbooks

Generic, vendor-neutral incident response playbooks for defenders (SOC analysts, IR teams, security engineers).

> Everything here is **defensive** and **educational**. Playbooks are generic starting points: adapt them to your own environment, tooling, and policies. No real organizational data is included.

## Playbooks

| # | Playbook | Typical severity |
|---|----------|------------------|
| 01 | [Phishing Email](playbooks/01-phishing-email.md) | Low–High |
| 02 | [Account Compromise](playbooks/02-account-compromise.md) | Medium–High |
| 03 | [Malware Infection](playbooks/03-malware-infection.md) | Medium–High |
| 04 | [Ransomware](playbooks/04-ransomware.md) | Critical |
| 05 | [Brute Force / Credential Stuffing](playbooks/05-brute-force-credential-stuffing.md) | Low–Medium |

Want to add one? Copy [`templates/playbook-template.md`](templates/playbook-template.md).

## Structure of each playbook

Every playbook follows the lifecycle from NIST SP 800-61:

1. **Trigger**: what starts this playbook
2. **Triage**: quick questions to decide severity
3. **Investigation**: what to look at and where
4. **Containment**: stop the spread
5. **Eradication & Recovery**: clean up and restore
6. **Post-incident**: lessons learned, detections, reporting
7. **MITRE ATT&CK mapping** and **IOCs to collect**

## Repository layout

```
blue-team-playbooks/
├── README.md
├── LICENSE
├── playbooks/
│   ├── 01-phishing-email.md
│   ├── 02-account-compromise.md
│   ├── 03-malware-infection.md
│   ├── 04-ransomware.md
│   └── 05-brute-force-credential-stuffing.md
└── templates/
    └── playbook-template.md
```

## Roadmap

- [ ] Insider threat / data exfiltration
- [ ] Web application attack (SQLi, XSS, WAF alerts)
- [ ] DDoS
- [ ] Cloud account takeover
- [ ] Sigma rules linked to each playbook

## Disclaimer

Provided "as is", without warranty. Test every containment action in a safe environment before using it in production, and follow your organization's legal and compliance requirements.

## License

[MIT](LICENSE)
