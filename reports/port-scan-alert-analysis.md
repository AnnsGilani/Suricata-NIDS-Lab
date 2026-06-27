# Possible TCP Port Scan Alert Analysis

## Alert Name

SURICATA LAB Possible TCP Port Scan Detected

## Rule Used

```suricata
alert tcp any any -> any any (msg:"SURICATA LAB Possible TCP Port Scan Detected"; flags:S; threshold:type both, track by_src, count 5, seconds 10; sid:1000003; rev:1;)
```

## Objective

The objective of this test was to verify that Suricata can detect scan-like TCP behavior by identifying multiple SYN connection attempts from the same source within a short time window.

## Test Method

Suricata was started in live packet capture mode on the active Wi-Fi adapter. A PowerShell script was used to generate multiple TCP connection attempts from the local machine to the local router.

```powershell
$target = "192.168.18.1"
$ports = 20,21,22,23,25,53,80,110,139,143,443,445,3389,8080,8443

foreach ($port in $ports) {
    $client = New-Object System.Net.Sockets.TcpClient
    try {
        $result = $client.BeginConnect($target, $port, $null, $null)
        Start-Sleep -Milliseconds 100
    } catch {}
    $client.Close()
}
```

## Alert Evidence

Suricata generated an alert in `fast.log` with the message:

```text
SURICATA LAB Possible TCP Port Scan Detected
```

The structured alert in `eve.json` showed the following important fields:

| Field            | Value         |
| ---------------- | ------------- |
| Event Type       | alert         |
| Source IP        | 192.168.18.53 |
| Source Port      | 62918         |
| Destination IP   | 192.168.18.1  |
| Destination Port | 53            |
| Protocol         | TCP           |
| Signature ID     | 1000003       |
| Severity         | 3             |
| Direction        | to_server     |

## Analysis

The alert was triggered because the local machine generated multiple TCP SYN connection attempts in a short period of time. The custom Suricata rule used the `flags:S` option to match TCP SYN packets and used thresholding to alert only when multiple matches occurred from the same source.

This behavior can indicate port scanning, which is commonly used during reconnaissance to identify open services on a target system. In this controlled lab, the traffic was intentionally generated for testing and was directed at the local router.

The alert is a true positive for the custom detection rule because the traffic matched the rule logic. However, in a real SOC environment, this alert would require additional investigation before being considered malicious. Analysts would review the source host, destination system, number of ports contacted, timing, asset ownership, and whether the activity was expected or authorized.

## Conclusion

The test confirmed that Suricata successfully detected scan-like TCP SYN behavior, generated an alert, and logged the event in both `fast.log` and `eve.json`.

This demonstrates Suricata’s ability to detect behavior-based network activity using custom rules and threshold conditions.
