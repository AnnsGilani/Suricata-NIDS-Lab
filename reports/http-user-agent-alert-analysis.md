# HTTP User-Agent Alert Analysis

## Alert Name

SURICATA LAB Suspicious HTTP User-Agent Detected

## Rule Used

```suricata
alert http any any -> any any (msg:"SURICATA LAB Suspicious HTTP User-Agent Detected"; http.user_agent; content:"SuricataLabTest"; nocase; sid:1000002; rev:1;)
```

## Objective

The objective of this test was to verify that Suricata can inspect HTTP traffic and generate an alert when a custom or suspicious User-Agent value is detected.

## Test Method

Suricata was started in live packet capture mode on the active Wi-Fi adapter. A test HTTP request was generated using curl with a custom User-Agent.

```powershell
curl.exe -A "SuricataLabTest" http://example.com
```

## Alert Evidence

Suricata generated an alert in `fast.log` with the message:

```text
SURICATA LAB Suspicious HTTP User-Agent Detected
```

The structured alert in `eve.json` showed the following important fields:

| Field                | Value           |
| -------------------- | --------------- |
| Event Type           | alert           |
| Protocol             | TCP             |
| Application Protocol | HTTP            |
| Hostname             | example.com     |
| URL                  | /               |
| HTTP Method          | GET             |
| HTTP User-Agent      | SuricataLabTest |
| Destination Port     | 80              |
| Signature ID         | 1000002         |
| Severity             | 3               |

## Analysis

The alert was triggered because the HTTP request contained the User-Agent value `SuricataLabTest`. The custom Suricata rule inspected the HTTP User-Agent field and matched the configured content string.

This confirms that Suricata can inspect application-layer HTTP traffic, not just basic network protocols like ICMP. In a real SOC environment, User-Agent detection can help identify suspicious tools, automated scripts, scanners, malware, or unusual clients.

The alert is a true positive for this test because the traffic matched exactly what the rule was designed to detect. However, in a real environment, this alert would still need context before being considered malicious.

## Conclusion

The test confirmed that Suricata successfully detected a custom HTTP User-Agent value, generated an alert, and logged detailed HTTP metadata in both `fast.log` and `eve.json`.

This demonstrates Suricata’s ability to perform application-layer network detection and produce investigation-ready alert data.
