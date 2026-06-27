# Demo Steps

This file documents how the Suricata NIDS lab was tested.

## 1. Test Suricata Configuration

```powershell
& "C:\Program Files\Suricata\suricata.exe" -T `
-c "C:\Users\PC\Desktop\Suricata-NIDS-Lab\suricata.yaml" `
-S "C:\Users\PC\Desktop\Suricata-NIDS-Lab\custom-rules\local.rules"
```

Expected result:

```text
Configuration provided was successfully loaded
```

## 2. Start Suricata Live Capture

```powershell
& "C:\Program Files\Suricata\suricata.exe" `
-c "C:\Users\PC\Desktop\Suricata-NIDS-Lab\suricata.yaml" `
-S "C:\Users\PC\Desktop\Suricata-NIDS-Lab\custom-rules\local.rules" `
--pcap=192.168.18.53 `
-l "C:\SuricataLogs"
```

## 3. ICMP Ping Detection Test

Generate ICMP traffic:

```powershell
ping -4 google.com
```

Verify alert:

```powershell
Get-Content "C:\SuricataLogs\fast.log"
```

Search structured EVE output:

```powershell
Get-Content "C:\SuricataLogs\eve.json" |
Select-String "SURICATA LAB ICMP Ping Detected"
```

## 4. HTTP User-Agent Detection Test

Generate HTTP traffic with a custom User-Agent:

```powershell
curl.exe -A "SuricataLabTest" http://example.com
```

Verify alert:

```powershell
Get-Content "C:\SuricataLogs\fast.log"
```

Search structured EVE output:

```powershell
Get-Content "C:\SuricataLogs\eve.json" |
Select-String "Suspicious HTTP"
```

## 5. Possible TCP Port Scan Detection Test

Generate scan-like TCP connection attempts:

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

Verify alert:

```powershell
Get-Content "C:\SuricataLogs\fast.log" |
Select-String "Possible TCP Port Scan"
```

Search structured EVE output:

```powershell
Get-Content "C:\SuricataLogs\eve.json" |
Select-String "Possible TCP Port Scan"
```

## 6. Stop Suricata

Press:

```text
Ctrl + C
```

## 7. Evidence

Screenshots of each alert verification are stored in the `screenshots/` folder.
