# Lab 02 — Linux network connectivity troubleshooting

## Objective
Verify that a Xubuntu live environment can detect Wi-Fi, establish a connection, resolve a hostname, and access a website.

## Commands used

### Inspect network interfaces
```bash
nmcli device status
```
**Observation:** The wireless interface `wlo1` was listed as disconnected, while an Ethernet interface `eno1` was unavailable. This established that Linux could detect the Wi-Fi hardware.

### Scan nearby Wi-Fi networks
```bash
nmcli device wifi list
```
**Observation:** Nearby access points appeared in the results. Actual SSIDs and hardware addresses are intentionally omitted from this public report.

### Connect to Wi-Fi
```bash
nmtui
```
**Observation:** After selecting a network and entering its password locally, `nmcli device status` reported the wireless interface as **connected**.

### Test DNS and ICMP
```bash
ping -c 4 ubuntu.com
```
**Observation:** The hostname resolved to an IP address, but no ICMP echo replies were received in the observed test. The captured results reported 100% packet loss.

### Test web access
```bash
xdg-open https://ubuntu.com
```
**Observation:** The Ubuntu website opened successfully in the browser.

## Analysis
- **Wi-Fi connection:** Confirmed by NetworkManager's connected status.
- **DNS:** Functioning for the tested hostname because it resolved to an IP address.
- **ICMP echo:** Received no replies in the test; this alone does not prove that internet service is down or identify why packets were not returned.
- **HTTPS web access:** Successfully opened the tested website, providing stronger evidence that internet access was working for this use case.

## Conclusion
The network was functional for browsing despite the failed ping test. Different tests exercise different parts of network communication, and a failed ping should not be interpreted as a definitive outage without corroborating evidence.

## SOC relevance
This exercise reinforces an important analyst habit: distinguish **observations** from **conclusions**. A network symptom requires corroborating checks before escalation or attribution to malicious activity.

## Next step
Compare network troubleshooting observations with system logs using `journalctl`.

> No attack or compromise was observed or claimed during this lab.
