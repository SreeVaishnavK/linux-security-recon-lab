# 04 - Traffic Analysis

## Objective

Capture traffic between your lab scanner and target to correlate packets with known lab actions.

## Wireshark

1. Start capture on the lab network interface.
2. Generate a benign request to your lab target.
3. Stop capture.
4. Apply display filters such as:

```text
ip.addr == 192.168.56.20
tcp.port == 80
tcp.flags.syn == 1
```

## Example request

```bash
curl -I http://192.168.56.20:8080/
```

## Analyze

- TCP handshake packets
- HTTP request and response headers
- DNS activity, if applicable
- How packet evidence relates to Nmap or curl output

Redact sensitive values before saving or sharing captures.
