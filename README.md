# Wazuh SIEM/XDR Attack-Defend Lab

Hands-on lab using Wazuh, Kali Linux, and DVWA to simulate attacks mapped to MITRE ATT&CK, measure what a default Wazuh deployment detects, and verify automated response.

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.9-0079d3) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-4%20scenarios-c0392b) ![Active Response](https://img.shields.io/badge/Active%20Response-verified-2e7d32)

**Contents:** [Architecture](#architecture) · [Results](#results) · [Active Response](#active-response) · [Detection Gaps](#detection-gaps) · [Documentation](#documentation)

## Architecture

![Lab topology](architecture/topology.svg)

| Component | IP | Role | Details |
|---|---|---|---|
| Wazuh Server | 192.168.1.7 | SIEM/XDR | Debian, all-in-one: manager, indexer, dashboard |
| DVWA-target | 192.168.1.10 | Monitored target | Debian, Docker, DVWA, Wazuh agent |
| Kali Linux | 192.168.1.11 | Attacker | Nmap, Hydra, Ncrack, sqlmap |

Metasploitable2 was provisioned first but left out of the final attack chain: current Wazuh agent builds do not support its 32-bit architecture.

## Results

![Detection coverage](architecture/detection-coverage.svg)

| # | Scenario | MITRE ATT&CK | Default detection | Severity | Report | Runbook |
|---|---|---|---|---|---|---|
| 01 | Network reconnaissance (Nmap) | T1046 | Not detected | Low | [Report](scenarios/01-recon-nmap.md) | [Runbook](runbooks/01-recon.md) |
| 02 | SSH brute force | T1110.001 | Detected (rule 5760) | Critical (successful login) | [Report](scenarios/02-bruteforce-ssh.md) | [Runbook](runbooks/02-bruteforce.md) |
| 03 | SQL injection (DVWA) | T1190 | Not detected | High | [Report](scenarios/03-sql-injection.md) | [Runbook](runbooks/03-sql-injection.md) |
| 04 | File integrity monitoring | T1565.001 | Partial: tracked, not alerted | Low-Medium | [Report](scenarios/04-fim-detection.md) | [Runbook](runbooks/04-file-integrity-monitoring.md) |

**Key finding:** the default configuration caught the authentication attack, but raised no relevant alert for reconnaissance or SQL injection, and tracked a file change without alerting on it.

## Active Response

![Active Response flow](architecture/active-response.svg)

Configured in `ossec.conf` on the Wazuh server:

```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5760</rules_id>
  <timeout>600</timeout>
</active-response>
```

Verified: the attacker IP was added to `iptables` as `DROP`, and later `ssh` and `ping` attempts from Kali timed out. The block is set to expire after 600 seconds.

> **Limitation:** the response is bound to rule 5760 itself, with no failure threshold, so a single mistyped password can block a legitimate user. Thresholding is future work.

| Evidence | |
|---|---|
| ![Configuration](screenshots/scenario-02-active-response-config.png) | ![Hydra trigger](screenshots/scenario-02-active-response-hydra-trigger.png) |
| ![iptables block](screenshots/scenario-02-active-response-iptables-block.png) | ![Connection blocked](screenshots/scenario-02-active-response-connection-blocked.png) |

## Detection Gaps

| Gap | Current understanding | Next step |
|---|---|---|
| Port scanning | auditd rule was too broad; local Unix socket events drowned the signal | Try Suricata or Zeek, or narrow the auditd approach and retest |
| SQL injection | Apache logs were not collected | Make the container's Apache logs readable by the agent, then retest |
| FIM alerting | File appeared in Inventory but no event was found; cause not confirmed | Check rule 554 and the search time range, then retest |

Not yet measured: false positive rate, MTTD, and MTTR.

## Documentation

```
├── architecture/     # Diagrams
├── custom-rules/     # Custom rule attempts (local_rules.xml)
├── runbooks/         # Incident response runbooks
├── scenarios/        # Per-scenario reports with evidence
└── screenshots/      # Supporting evidence
```

- [Incident response index](runbooks/incident-response-runbooks.md)
- [Custom rules](custom-rules/README.md)
- [Project reflection](PROJECT-REFLECTION.md)

## Lessons Learned

- A deployed SIEM is not proof of coverage; each detection has to be tested.
- Without the right log source, there is nothing for a rule to match.
- Broad data collection creates noise that hides the signal.
- Detection and containment are separate steps, and both need verification.

## Tools

Wazuh 4.14.9, Kali Linux, DVWA (Docker), Nmap, Hydra, Ncrack, sqlmap, VirtualBox

## Ethics

All attacks were run against lab machines for learning. Test only systems you own or are authorized to test.

## Note on AI Assistance

This project was developed with AI assistance (Claude) for research, troubleshooting, and documentation structuring. All hands-on execution (running commands, interpreting results, debugging failures, and making operational decisions) was performed directly by the author.

## Author

Daffa Murtadha, D4 Rekayasa Keamanan Siber, Politeknik Negeri Batam. See [LICENSE](LICENSE).
