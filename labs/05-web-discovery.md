# 05 - Web Application Discovery

## Objective

Use an intercepting proxy or DAST scanner only against a local application you control.

## OWASP ZAP baseline

Configure ZAP's proxy and target to the local lab URL. Use passive scanning first. Record any alerts and verify each result manually.

## Burp Suite

1. Configure your browser to use Burp's loopback proxy.
2. Browse only the authorized local application.
3. Inspect requests and responses in the HTTP history.
4. Use Repeater to test only benign input variations.

## Avoid

- Scanning third-party or public sites
- Brute force and credential attacks
- Automated active scans against unknown targets
- Treating an automated alert as confirmed truth

## Evidence

Record request method, path, parameter, observed response, screenshot, tool, timestamp, and scope.
