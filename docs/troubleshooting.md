# Troubleshooting and recovery

[← Back to the guide](../README.md)

Work through one symptom at a time. Keep the local keyboard and monitor attached until network access is verified.

| Symptom | Start here |
| --- | --- |
| USB does not appear in boot menu | Try a different USB port; check UEFI USB boot support. |
| USB appears but won't start | Verify the ISO checksum and rewrite it using Rufus DD mode; try another USB drive. |
| Windows asks to format the installer USB | Cancel. Linux partitions may not be readable in Windows. |
| Installer does not show intended disk | Confirm firmware detects it, check hardware and controller compatibility. Do not blindly change controller modes on data-bearing disks. |
| Graphical installer fails | Try the Terminal UI installer. |
| Keyboard/password seems wrong | Confirm keyboard layout; Linux does not echo password characters. |
| Reboots back into installer | Remove the USB after installation is complete and select the internal boot disk. |
| Wrong short hostname | Use the guide's optional hostname repair only for an empty standalone server. |
| Cannot reach web interface | Check Ethernet, IP/prefix, cable, gateway, browser address and service status. |
| Old node directory remains after rename | Inspect before making changes. Never delete a directory containing guest configurations; consult Proxmox documentation. |

## Read-only diagnostics

Run these individually at the Proxmox local console:

```bash
hostname
hostname -f
cat /etc/hosts
ip -br addr
ip route
ls /etc/pve/nodes
readlink -f /etc/pve/local
systemctl is-active pve-cluster pvedaemon pveproxy
journalctl -u pveproxy -n 30 --no-pager
pvesm status
```

Check the browser URL includes HTTPS and port 8006. Check that the client is on a trusted network that can reach the management address.

If name resolution is correct, the empty standalone host is healthy, and certificates are stale after a rename, official Proxmox certificate regeneration may be needed:

```bash
pvecm updatecerts --force
systemctl restart pveproxy
```

These change certificates and restart the web proxy. Do not run them blindly on a production or clustered server; consult the [official command reference](https://pve.proxmox.com/pve-docs/pvecm.1.html). Verify the new server certificate before connecting.

## Roll back a standalone hostname-only change

Only if you previously made the backups specified in the guide and are still on an empty standalone host, restore the original files from the physical console:

```bash
cp -a /etc/hostname.bak /etc/hostname
cp -a /etc/hosts.bak /etc/hosts
reboot
```

Reverse other related configuration edits if you made them. Check hostname resolution and services afterward. This does not undo a disk installation. If you erased an operating system, restore a verified backup.

## When asking for help

Provide the exact screen/error, Proxmox version, and which step failed. Remove actual IP addresses, account emails, MAC addresses, serial numbers, passwords and any other sensitive identifiers from public screenshots and terminal output.
