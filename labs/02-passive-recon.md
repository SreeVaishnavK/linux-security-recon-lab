# 02 - Passive Reconnaissance

## Objective

Understand passive reconnaissance and DNS/domain information gathering using a domain you own or a permitted training domain.

## Examples

Identify nameservers and DNS records:

```bash
dig example.com NS
dig example.com A
dig example.com MX
dig example.com TXT
```

Use WHOIS only for assets you are authorized to analyze:

```bash
whois example.com
```

## Record

- Domain name and data source
- Query date and time
- A, AAAA, MX, NS, and TXT observations
- Potential scope boundaries inferred from the records
- Any uncertainty or stale information

## Stop conditions

Do not continue to active testing until DNS ownership and target scope are confirmed.
