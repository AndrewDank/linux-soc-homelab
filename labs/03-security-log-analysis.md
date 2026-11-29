# Lab 03 — Investigating Linux time synchronization warnings

**Status:** Synchronization observed working again; intermittent NTS connection failure cause not confirmed.

## Goal

Use Linux logs and read-only diagnostic commands to distinguish an observed system warning from a confirmed security incident.

## Environment

Repurposed HP Pavilion laptop running Xubuntu 26.04. This write-up intentionally omits the device's personal hostname and home-network details.

## Commands used

```bash
sudo journalctl -b -p warning -n 15 --no-pager
timedatectl status
chronyc -N tracking
chronyc -N sources -v
sudo chronyc -N authdata
```

## Observations (November 28, 2026; local time)

1. `journalctl` displayed repeated warnings from `chronyd`, including failures to connect to Ubuntu time servers on TCP port `4460` between approximately 9:04:52 PM and 9:05:06 PM.
2. `timedatectl status` reported `System clock synchronized: yes` and `NTP service: active`. The configured time zone was `America/Los_Angeles`.
3. `chronyc -N tracking` listed `2.ntp.ubuntu.com` as its recorded reference source, reported stratum 3 and `Leap status: Normal`, and showed a reference time earlier than the current time.
4. `chronyc -N sources -v` listed five configured sources. **All five** showed `^?` (currently unusable) and `Reach: 0`. Three showed a last received sample about 43 minutes earlier; the other two had no received sample shown. No source had the `^*` current-selection indicator in this snapshot.

5. `sudo chronyc -N authdata` showed NTS mode for all five Ubuntu sources. Each had `KeyID: 1`, `Type: 30`, and `KLen: 128`, which indicates a prior successful NTS key establishment. The `Last` value was approximately 47 minutes for each source. The 1st and 3rd sources showed `Atmp: 879`, `NAK: 1`, and `Cook: 0`. The 2nd, 4th, and bootstrap sources showed `Atmp: 0`, `NAK: 0`, `Cook: 7`, and `CLen: 64`.

## Interpretation

The system had established a time reference earlier, yet its configured sources were not returning valid recent responses when checked. A synchronized flag alone does **not** prove that every current time-server connection works.

Port `4460/tcp` is used for Network Time Security key exchange (NTS-KE), while regular NTP exchanges typically use `123/udp`. Connection failures could involve network filtering, routing, the remote service, or NTS negotiation; **these causes were not confirmed**.

The NTS authentication data suggests that key establishment worked earlier, but the 1st and 3rd sources have experienced many unsuccessful re-establishment attempts since then. The NAK flags indicate an NTS negative acknowledgment (which can follow an expired or invalid cookie). Other sources retained cookies, even though the latest reachability snapshot did not show successful recent NTP responses. Neither of these findings alone proves a specific cause.

The available evidence **does not establish a cyberattack**. This is a system/network reliability finding that deserves troubleshooting.

## Next read-only diagnostic

```bash
sudo journalctl -b -t chronyd -n 20 --no-pager
```

Review recent Chrony messages to determine whether network time security connection failures continue. Do not change time-server or firewall configuration until the evidence supports a specific hypothesis.

## Learning outcome

- Distinguish a logged event from its root cause.
- Correlate event timestamps and service names.
- Understand `journalctl`, `timedatectl`, and `chronyc` output.
- Record uncertainty rather than claiming an incident without evidence.
- Recognize why trustworthy timestamps matter in SOC investigations.

## References

- [Ubuntu Server: Synchronize time using chrony](https://ubuntu.com/server/docs/how-to/networking/chrony-client/)
- [Chrony: chronyc reference manual](https://chrony-project.org/doc/latest/chronyc.html)

*This is a record of an actual home-lab exercise. No intentionally generated attack traffic is claimed.*


## Follow-up: Repeat warnings at 9:30 PM PST

A later read-only check used:

```bash
sudo journalctl -b -t chronyd -n 20 --no-pager
```

The 20 latest entries in this snapshot were repeated `Could not connect` messages from `chronyd` between approximately **9:30:23 PM and 9:30:42 PM PST** on November 28, 2026. The affected sources shown were `1.ntp.ubuntu.com` and `3.ntp.ubuntu.com`, with destination **TCP port 4460** (Network Time Security key establishment). The public record omits the computer's hostname and the specific resolved addresses.

**Assessment:** The connection failures recurred after the earlier 9:04–9:05 PM event window. This supports the conclusion that connectivity problems were ongoing during the observation period, but the cause has **not** been established. These logs do not prove a firewall block, a server outage, or malicious activity.

**Next safe diagnostic:** Test TLS reachability to the NTS-KE service using the method described in Ubuntu's Chrony documentation. Interpret a successful TCP/TLS connection only as reachability evidence, not proof that Chrony itself is fully synchronized.


## Follow-up: TLS connection test on November 29, 2026

The following read-only test was performed on the Linux laptop:

```bash
timeout 10 openssl s_client -connect 1.ntp.ubuntu.com:4460 -servername 1.ntp.ubuntu.com -brief </dev/null
```

**Observed result:** The connection was established to the resolved server address on TCP port 4460. OpenSSL displayed TLS 1.3, cipher suite `TLS_AES_256_GCM_SHA384`, certificate-chain verification `OK`, and `DONE`.

**Interpretation:** At the time of this test, the laptop could reach the time server's NTS-KE port and complete a TLS handshake. This is different from the earlier `chronyd` connection failures, so network reachability was not consistently blocked across the observations. The output does **not** establish that a complete NTS key exchange succeeded, that `chronyd` has recovered, or that UDP port 123 is functioning. The OpenSSL invocation did not explicitly request hostname verification (it used `-servername` for SNI).

**Next evidence to collect:** Re-run `chronyc -N sources -v` and check the current source selection (`^*`), reachability values, and sample ages. Do not declare resolution based on the OpenSSL test alone.


## Follow-up: Synchronization source recovered (November 29, 2026)

A repeat `chronyc -N sources -v` check following the successful TLS connectivity test showed:

| Source | State | Reach |
| --- | --- | --- |
| `1.ntp.ubuntu.com` | `^?` (unusable) | `0` |
| `2.ntp.ubuntu.com` | `^+` (combined with selected source) | `377` |
| `3.ntp.ubuntu.com` | `^?` (unusable) | `0` |
| `4.ntp.ubuntu.com` | `^*` (selected source) | `377` |
| `ntp-bootstrap.ubuntu.com` | `^-` (usable but not combined) | `377` |

The output also listed two IP-address-only sources whose state was `^?`; their origin and selection reason were not established in this exercise.

**Meaning:** Chrony had a selected source and another combined source. The octal reach value `377` indicates a valid response during each of the previous eight polls for the applicable source. This confirms that Chrony was obtaining time samples again, despite two Ubuntu source names remaining unusable.

## Final assessment

**Observed outcome:** Time synchronization had recovered by the final source check. **Root cause:** Unconfirmed intermittent connectivity/NTS issues affecting particular sources. **Security classification:** No evidence of compromise, malicious activity, or a confirmed cybersecurity incident. The exercise is documented as an operational reliability investigation, not an attack report.

**Skills demonstrated:** Log triage, distinguishing symptoms from root causes, reading source-selection and reachability indicators, making a safe connectivity test, and documenting incomplete evidence without overstating conclusions.
