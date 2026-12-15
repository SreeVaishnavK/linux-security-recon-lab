# Linux Security Tools & Reconnaissance Lab

A beginner-controlled lab for practicing Linux fundamentals, passive reconnaissance, DNS/domain analysis, network enumeration, and authorized web application discovery.

> **Safety rule:** Only scan systems and applications you own or have explicit written permission to test. Never point tools at public or third-party targets. Replace example hosts below with your own lab targets.

## Learning objectives

- Use Linux files, directories, permissions, users, groups, and processes
- Distinguish passive reconnaissance from active reconnaissance
- Gather public DNS/domain information responsibly
- Enumerate services on an isolated lab host
- Capture and interpret traffic with Wireshark
- Discover web application behavior with OWASP ZAP and Burp Suite
- Record reproducible, evidence-based findings

## Lab setup

Use one of these isolated environments:

- Two local virtual machines on a host-only network
- Docker containers on an isolated Docker network
- A deliberately vulnerable application in a local lab

Example addresses are placeholders:

| Role | Example address |
| --- | --- |
| Target | `192.168.56.20` |
| Scanner | `192.168.56.10` |
| Web app | `http://192.168.56.20:8080` |

Confirm network isolation before starting:

```bash
ip addr
ip route
whoami
```

## Lab sequence

1. Complete [`labs/01-linux-fundamentals.md`](labs/01-linux-fundamentals.md).
2. Complete [`labs/02-passive-recon.md`](labs/02-passive-recon.md).
3. Complete [`labs/03-network-enumeration.md`](labs/03-network-enumeration.md).
4. Complete [`labs/04-traffic-analysis.md`](labs/04-traffic-analysis.md).
5. Complete [`labs/05-web-discovery.md`](labs/05-web-discovery.md).
6. Record work in [`templates/finding-template.md`](templates/finding-template.md).

## Tools

- Linux shell utilities
- `dig` or `nslookup`
- Nmap
- Wireshark or `tshark`
- Burp Suite Community Edition
- OWASP ZAP

## Evidence handling

Do not publish passwords, API keys, private IP ranges, or personal data. Redact screenshots and preserve timestamps and commands used. Store only evidence for your authorized target.

## Disclaimer

This repository is for educational use in authorized labs. The maintainers are not responsible for misuse.
