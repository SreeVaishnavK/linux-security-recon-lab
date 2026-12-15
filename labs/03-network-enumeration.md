# 03 - Network Enumeration

## Objective

Enumerate one host in an isolated, authorized lab network.

## Scope check

Before running Nmap, verify that the target is your lab host:

```bash
TARGET=192.168.56.20
ping -c 2 "$TARGET"
```

A conservative host discovery and TCP service scan:

```bash
nmap -sn "$TARGET"
nmap -sV --top-ports 1000 "$TARGET"
```

Use a safe timing level for the lab:

```bash
nmap -sV -T3 --top-ports 100 -oN evidence/nmap.txt "$TARGET"
```

## Analyze

- Open, closed, and filtered ports
- Service names and product versions
- How much certainty the scan result provides
- Whether host discovery and service detection agree

Do not add intrusive scripts or destructive options in this beginner lab.
