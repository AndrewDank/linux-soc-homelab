# Lab 03 — Investigating Linux time synchronization warnings

**Status:** Investigation ongoing — network time synchronization issue observed; root cause not confirmed.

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
```

## Observations (November 28, 2026; local time)

1. `journalctl` displayed repeated warnings from `chronyd`, including failures to connect to Ubuntu time servers on TCP port `4460` between approximately 9:04:52 PM and 9:05:06 PM.
2. `timedatectl status` reported `System clock synchronized: yes` and `NTP service: active`. The configured time zone was `America/Los_Angeles`.
3. `chronyc -N tracking` listed `2.ntp.ubuntu.com` as its recorded reference source, reported stratum 3 and `Leap status: Normal`, and showed a reference time earlier than the current time.
4. `chronyc -N sources -v` listed five configured sources. **All five** showed `^?` (currently unusable) and `Reach: 0`. Three showed a last received sample about 43 minutes earlier; the other two had no received sample shown. No source had the `^*` current-selection indicator in this snapshot.

## Interpretation

The system had established a time reference earlier, yet its configured sources were not returning valid recent responses when checked. A synchronized flag alone does **not** prove that every current time-server connection works.

Port `4460/tcp` is used for Network Time Security key exchange (NTS-KE), while regular NTP exchanges typically use `123/udp`. Connection failures could involve network filtering, routing, the remote service, or NTS negotiation; **these causes were not confirmed**.

The available evidence **does not establish a cyberattack**. This is a system/network reliability finding that deserves troubleshooting.

## Next read-only diagnostic

```bash
sudo chronyc -N authdata
```

This can reveal the NTS authentication state and information about unsuccessful key-establishment attempts. Compare its output with the official Ubuntu/chrony documentation before drawing a conclusion.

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
