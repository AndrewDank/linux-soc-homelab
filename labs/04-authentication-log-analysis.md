# Lab 04 — Investigating Linux authentication and administrator activity

**Status:** Completed initial investigation; cause of one failed authentication remains unconfirmed  
**Environment:** Xubuntu 26.04 on a repurposed HP laptop

## Objective

Examine Linux authentication and `sudo` events, build a timeline, and decide whether the observed activity appears authorized. Distinguish what the logs prove from plausible explanations.

## Read-only commands used

```bash
sudo journalctl -b -t sudo -n 15 --no-pager
sudo journalctl --no-pager | grep -i 'sudo' | tail -n 15
sudo journalctl --no-pager | grep -i 'authentication failure' | tail -n 10
sudo journalctl --since "2026-11-12 11:45" --until "2026-11-12 11:49" --no-pager | grep -i sudo
```

The first command returned **no entries** in the current boot. A broader journal search showed `sudo` messages from other boot sessions. A search for the phrase `authentication failure` showed one matching record in the available logs. These searches do **not** establish the total number of failed authentications by all mechanisms on the system.

## Findings — November 12, 2026

| Local time | Evidence | Interpretation |
| --- | --- | --- |
| 11:46:33 AM | `pam_unix(sudo:auth): authentication failure` | A `sudo` authentication attempt failed for the local user. The reason is not proven by this record alone. |
| 11:46:48 AM | `sudo` root session opened; `COMMAND=/usr/bin/apt update` | Privileged package-list refresh command ran about 15 seconds later. |
| 11:46:55 AM | Root session closed | The `apt update` privileged session ended. |
| 11:47:12 AM | Root session opened; `COMMAND=/usr/bin/apt upgrade` | Another privileged command was run to install available package upgrades. The `sudo` entry alone does not prove that all upgrades completed. |

**Context verified with the user:** The laptop owner confirmed that they were setting up Xubuntu and running updates that day. They do **not** remember the precise reason for the failed authentication; a mistyped password is plausible but **not confirmed**.

## Related administrator event — November 28, 2026

Another journal review showed a privileged `/usr/sbin/poweroff` command. The laptop owner confirmed that they intentionally shut down the machine. This is consistent with expected maintenance, not evidence by itself of an attack.

## Assessment

**Likely expected administrative activity.** The observed `sudo` events align with the user's system-setup and shutdown activities. A failed `sudo` authentication followed soon afterward by privileged update commands is consistent with an initially unsuccessful password entry followed by authorization, but the exact cause of the failure remains unknown.

No reviewed evidence establishes malicious activity. The investigated event is classified as **likely benign** based on log correlation and user confirmation; the review is limited to the records and time windows inspected.

## SOC skills practiced

- Searching Linux logs with `journalctl`, `grep`, and `tail`
- Reading PAM and `sudo` messages
- Correlating related events by time and account
- Confirming user-reported context without confusing it with log proof
- Separating **observation**, **hypothesis**, and **assessment**
- Writing a concise conclusion with explicit uncertainty

## Privacy and scope

This report summarizes the findings and omits the original personal hostname, terminal path, and unredacted logs. It does not represent a simulated attack.

## Further learning

Investigate SSH authentication logs in a future, isolated lab after configuring SSH securely on the local network.

## Reference

- [systemd journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
