# Linux SOC Home Lab

A hands-on cybersecurity learning project built with a repurposed HP laptop running Xubuntu Linux.

## Purpose

I am learning Linux administration, network troubleshooting, and security operations fundamentals as I prepare for an entry-level Security Operations Center (SOC) analyst role. This repository documents what I actually tested, the evidence I observed, and what I learned.

## Lab environment

| Component | Configuration |
| --- | --- |
| Computer | Older HP Pavilion laptop (repurposed) |
| CPU | Intel Core i5-5200U (2.20 GHz) |
| RAM | 6 GB |
| Storage | Approximately 750 GB internal hard drive |
| Operating system | Xubuntu 26.04 |
| Network | Home Wi-Fi; Ethernet interface available |
| Other | Laptop runs on AC power because its battery is missing |

## Completed exercises

1. **[Install Linux on repurposed hardware](labs/01-linux-installation.md)** — Created a bootable USB drive, tested Xubuntu in a live session, installed it on the internal drive, and confirmed it booted independently.
2. **[Investigate Linux network connectivity](labs/02-network-troubleshooting.md)** — Identified network interfaces, connected to Wi-Fi, compared failed ICMP ping replies with working DNS and HTTPS access, and documented the limits of the evidence.

## Active investigation

- **[Lab 03 — Investigating Linux time synchronization warnings](labs/03-security-log-analysis.md)** — Analyzed `journalctl` warnings, checked `timedatectl` and Chrony sources, and documented unresolved connectivity findings without claiming an attack.

## Completed SOC log investigations

- **[Lab 04 — Linux authentication and sudo log analysis](labs/04-authentication-log-analysis.md)** — Correlated a failed `sudo` authentication with subsequent package maintenance, confirmed authorized shutdown activity, and assessed the findings without assuming the cause of the failure.

## Planned exercises (not yet completed)

- Configure and test SSH remote access from a separate computer.
- Practice basic log triage and write a short simulated incident report.

## Skills practiced

- Linux installation and basic system administration
- UEFI boot selection and bootable installation media
- Linux command-line basics
- Wi-Fi interface identification and configuration with `nmcli` and `nmtui`
- DNS, ICMP, and HTTPS troubleshooting
- Evidence-based technical documentation

## Documentation approach

Each lab describes the objective, relevant commands, observations, interpretation, and next steps. A failed test is documented as evidence, not automatically treated as proof of a security incident.

**Privacy note:** Public documentation omits Wi-Fi passwords, real network names, identifying hardware addresses, public IP addresses, account credentials, and unredacted personal logs.

## Project status

In progress. Labs 01 and 02 document system setup and networking; Lab 03 documents a time-synchronization investigation with recovered service but unknown root cause; Lab 04 documents completed initial authentication and administrator-event triage.
