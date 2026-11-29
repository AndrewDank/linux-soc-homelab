# Lab 01 — Installing Linux on repurposed hardware

## Objective
Repurpose an older HP laptop as a dedicated Linux cybersecurity practice machine.

## Environment
- HP Pavilion laptop with Intel Core i5-5200U and 6 GB RAM
- Approximately 750 GB internal hard drive (identified as ST750LM022)
- Xubuntu 26.04 desktop installer
- 16 GB SanDisk Cruzer Glide USB drive
- AC power (laptop battery missing)

## Steps performed
1. Confirmed the laptop powered on from a compatible HP AC adapter.
2. Inspected Windows System Information to identify CPU and memory.
3. Downloaded the Xubuntu ISO. Initially downloaded a small `.torrent` file by mistake, then obtained the actual ISO.
4. Used Rufus to write the ISO to the USB drive.
5. Selected the USB drive from the HP UEFI boot menu.
6. Successfully started a live Xubuntu desktop before installing.
7. Checked Wi-Fi detection and connectivity in the live environment.
8. Chose **Erase disk and install Xubuntu**, with no disk encryption, on the internal `ST750LM022` drive. Verified the USB installer was marked unchanged in the installation summary.
9. Completed installation, rebooted, and reached the Xubuntu login screen and desktop.

## Evidence and outcome
- The machine booted Xubuntu from its internal storage after installation.
- The display, keyboard, terminal, and wireless adapter functioned in the live environment.
- During installation, the setup phase spent time on unattended upgrades; installer logs showed activity rather than an immediately confirmed error.

## Lessons learned
- An ISO image must be written to bootable installation media; copying or selecting a `.torrent` file does not create the installer.
- UEFI firmware determines which device the computer starts from.
- Disk identity must be verified before selecting an operation that erases data.
- A slow installation on older hardware is not necessarily a failed installation; logs provide useful evidence.

## Next step
Investigate Linux events and package-management logs on the installed operating system.
