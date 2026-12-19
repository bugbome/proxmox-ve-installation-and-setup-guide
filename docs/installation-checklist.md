# Installation and setup checklist

[← Back to the guide](../README.md) · [PDF SOP](Proxmox_VE_Installation_SOP_Rev3.pdf)

Use this locally or print it. Do not commit your completed worksheet if it contains actual network or hardware identifiers. Never record passwords here.

## Before installation

- [ ] Identified the preparation PC and the dedicated target PC.
- [ ] Verified the target has virtualization support and suitable RAM and storage.
- [ ] Backed up the target disk and checked recovery.
- [ ] Identified an erasable USB drive and the correct target SSD.
- [ ] Confirmed a unique server name and unused address, reserved or excluded from DHCP as appropriate.
- [ ] Downloaded Proxmox ISO and Rufus from their official websites.
- [ ] Verified the ISO's SHA-256 checksum.

## USB and firmware

- [ ] Selected the correct USB in Rufus, selected the ISO and wrote in DD mode.
- [ ] Rufus finished; safely ejected the USB.
- [ ] Verified virtualization enabled and wired network adapter enabled.
- [ ] Configured optional Wake-on-LAN settings if needed.
- [ ] Booted from the USB in the one-time boot menu.

## Install

- [ ] Selected the correct internal drive by model and size.
- [ ] Chose filesystem and reviewed sizing.
- [ ] Set country, time zone and keyboard.
- [ ] Created and securely stored a unique root password; configured real admin email.
- [ ] Verified hostname, address, prefix, gateway and DNS.
- [ ] Reviewed final summary and confirmed target erasure.
- [ ] Install completed; USB removed at reboot.

## Local acceptance

- [ ] Proxmox boots from the internal disk.
- [ ] Root login works.
- [ ] Version and storage identified.
- [ ] Short hostname, FQDN and hosts mapping match the plan.
- [ ] Core services are active and local storage is healthy.
- [ ] If renamed, verified current node directory and local resolution.

## Network acceptance (requires Ethernet)

- [ ] Management address is correct and unique.
- [ ] Gateway and required routing work.
- [ ] DNS resolves names.
- [ ] Reached the web interface from another trusted device.
- [ ] Verified certificate identity; successfully logged in as root using Linux PAM.

## Scope boundary

The original field case passed local boot, console login and hostname correction. Network access and the subsequent service and cluster checks were not confirmed in that case. Mark only what you personally verified. An installed server still needs updates, secure access, backups and tested recovery before relying on it. Cluster joining and Wake-on-LAN testing are separate tasks.
