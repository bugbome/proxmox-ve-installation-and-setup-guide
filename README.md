# Proxmox VE Installation and Setup Guide

**From a spare computer to your first standalone virtualization server — no prior IT or Linux experience required.**

This guide explains how to download Proxmox Virtual Environment (VE), prepare a bootable USB (Universal Serial Bus) flash drive with Rufus, install the operating system, configure a unique server name and network address, and verify the installation. Follow the sections in order. You do **not** need to install Git or know how to use GitHub to read this guide.

📄 **[Download the complete 20-page PDF SOP — Revision 3.0](docs/Proxmox_VE_Installation_SOP_Rev3.pdf)** (click the file, then use GitHub's download button).

> [!WARNING]
> The process erases the USB flash drive you select in Rufus and the internal disk you select in the Proxmox installer. Back up anything you need and confirm both devices by name and capacity before writing to them. Do not perform this on your everyday or work computer unless it is authorized for reinstallation.

## Start here

| Step | What you will learn |
| --- | --- |
| 1 | [Prepare the computers and equipment](#1-prepare-the-computers-and-equipment) |
| 2 | [Download Proxmox and Rufus](#2-download-proxmox-and-rufus) |
| 3 | [Make the bootable USB](#3-make-the-bootable-usb) |
| 4 | [Configure firmware settings](#4-configure-firmware-settings) |
| 5 | [Start the Proxmox installer](#5-start-the-proxmox-installer) |
| 6 | [Select the installation disk](#6-select-the-installation-disk) |
| 7 | [Set language, time and administrator credentials](#7-set-language-time-and-administrator-credentials) |
| 8 | [Configure the management network](#8-configure-the-management-network) |
| 9 | [Review and install Proxmox](#9-review-and-install-proxmox) |
| 10 | [Log in at the local console](#10-log-in-at-the-local-console) |
| 11 | [Correct an incorrect hostname if necessary](#11-optional-correct-an-incorrect-hostname) |
| 12 | [Connect Ethernet and open the web interface](#12-connect-ethernet-and-open-the-web-interface) |
| 13 | [Complete the verification checklist](#13-complete-the-verification-checklist) |

[Printable acceptance checklist](docs/installation-checklist.md) · [Troubleshooting and recovery](docs/troubleshooting.md) · [Official references](#official-references)

---

## 1. Prepare the computers and equipment

### What is Proxmox?

Proxmox VE is an operating system that lets one physical computer run multiple independent environments. For example, you can run a Windows virtual machine and a Linux virtual machine on the same server. You control them from a web browser. A **virtual machine (VM)** behaves like a separate computer in software. A **container** is a lightweight isolated Linux environment.

**Bare-metal installation** means installing Proxmox directly on a physical computer rather than inside Windows. The computer becomes a dedicated server.

### What you need

| Item | Purpose |
| --- | --- |
| Windows computer with internet access | Download the installation files and run Rufus. This is the preparation computer. |
| Dedicated x86-64 Intel or AMD computer | The target machine that will become the Proxmox server. Hardware virtualization support is required. |
| Memory (RAM) | 16–32 GB is a useful starting point for a home lab; more may be needed for your workloads. |
| Solid-state drive (SSD) | Example: a 256 GB boot SSD. A separate larger drive can be added later for virtual machines. |
| Empty USB flash drive | 8 GB or larger recommended; all existing files on it will be erased. |
| Monitor and keyboard | Connect to the target computer to control the installation. |
| Ethernet cable and network router/switch | Connect the server to your local network for web access. |
| Backup | A verified copy of any important files from the disks that may be erased. |

Physical arrangement:

```text
Preparation computer (Windows)
           |
           |  download ISO + write it with Rufus
           v
      USB flash drive
           |
           |  move USB to the target computer
           v
 Target computer (future Proxmox server)
           |
           |  Ethernet cable
           v
    Router / network switch
```

1. Back up and test recovery of any files on the target PC.
2. Shut down the target PC and disconnect any drives you do not intend to erase, when practical. If you are not comfortable opening the PC, ask someone with hardware experience.
3. Keep the Windows preparation PC separate from the target PC.
4. Connect a keyboard and monitor to the target.
5. Write down the target disk's brand and capacity. Later, match these to the installer.
6. Plan your server name and unused network address in Step 8 before installing.

**Continue only when you can identify the target computer, the empty USB and the correct internal SSD.**

## 2. Download Proxmox and Rufus

Do these tasks on the **Windows preparation computer**.

### A. Download the Proxmox installer

1. Open Microsoft Edge, Chrome or another web browser.
2. Click the address bar and open the [official Proxmox VE ISO download page](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso).
3. Locate the **Proxmox VE ISO Installer** for x86-64. Do not select Proxmox Backup Server or Mail Gateway.
4. Click the download button and wait for it to finish. An ISO is a disk-image file containing the installer and boot information.
5. Press **Windows key + E** to open File Explorer. Click **Downloads** on the left (or the folder where you saved the file).
6. In Windows 11, choose **View → Show → File name extensions** if extensions are hidden. Confirm the downloaded file ends in `.iso`.
7. Leave the ISO intact. Do not extract it, rename it to another extension or copy it directly to the USB.

### B. Check the downloaded ISO

A SHA-256 checksum is a fingerprint used to verify that a file matches the publisher's download.

1. Find the SHA-256 checksum published alongside the exact ISO release on the official download page.
2. In File Explorer, identify the exact downloaded ISO filename.
3. Right-click the Windows Start button and choose **Terminal** or **Windows PowerShell**. Use PowerShell.
4. Paste the following command after changing the example filename to your downloaded filename. Press Enter.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\proxmox-ve_9.3-1.iso"
```

The filename above is an example, not a requirement to download an older release. If you saved the ISO elsewhere, substitute its full path.

5. Compare the entire displayed hash with the published SHA-256 value. Uppercase and lowercase letters are equivalent.
6. If any character differs, stop, delete the incorrect downloaded ISO and obtain a fresh official copy.

### C. Download Rufus

1. Visit [rufus.ie](https://rufus.ie/), the official Rufus website.
2. Scroll to the download section.
3. For a typical Intel or AMD Windows computer, select the Windows x64 standard or portable version. On Windows ARM, choose the suitable ARM64 version instead.
4. Save the executable (`.exe`) to Downloads. The portable version can be run without a separate installation.
5. Open Downloads again and confirm both files exist:

| Example filename | Purpose |
| --- | --- |
| `proxmox-ve_9.3-1.iso` | The Proxmox installation image |
| `rufus-4.16p.exe` | The Rufus executable (your version may differ) |

**Expected result:** you have a verified ISO and Rufus executable. Nothing has been erased yet.

## 3. Make the bootable USB

Still on the **Windows preparation computer**:

1. Insert the empty USB flash drive. Unplug other external storage drives to reduce the chance of selecting the wrong one.
2. Open Downloads and double-click the Rufus executable.
3. If Windows asks whether to allow the genuine Rufus application to make changes, click **Yes**.
4. In Rufus, open the **Device** dropdown. Select the USB by its name and capacity. Confirm it is not another disk.
5. Under **Boot selection**, choose **Disk or ISO image**.
6. Click **SELECT**. Browse to Downloads, click the verified Proxmox ISO, then click **Open**.
7. Leave the partition and target settings selected by Rufus for the image; do not try to make it a Windows installation disk.
8. Click **START**.
9. If asked to download a different version of GRUB, choose **No**. If Rufus asks how to write an ISOHybrid image, select **Write in DD Image mode** (raw disk-image writing), then click OK. Use the documented DD workflow for your Rufus version.
10. Read the warning that the USB will be erased. Reconfirm the correct device. Click OK only if you are sure.
11. Wait until the progress bar finishes and the status returns to **READY**.
12. Click **CLOSE**. Use Windows' **Safely Remove Hardware** option or File Explorer's **Eject** option if available. Remove the USB after writing has finished.

### Rufus selection example (instructional illustration)

| Control | Example selection |
| --- | --- |
| Device | USB FLASH DRIVE (16 GB) |
| Boot selection | Disk or ISO image |
| SELECT | `proxmox-ve_9.3-1.iso` |
| Partition / target options | Rufus-selected values |
| START | Begin writing |
| Image mode | **DD Image mode** |

> [!IMPORTANT]
> Simply copying the ISO onto a flash drive does not make it bootable. Rufus writes the necessary disk structure. Windows may ask you to format the resulting USB because it cannot read all Linux partitions. Choose **Cancel**; formatting it would destroy the installer.

**Expected result:** a bootable installation flash drive ready to move to the target PC.

## 4. Configure firmware settings

BIOS (Basic Input/Output System) and UEFI (Unified Extensible Firmware Interface) are the settings a computer uses before an operating system starts.

1. Turn the target computer off.
2. Connect the monitor, keyboard, and power cable.
3. Turn it on and repeatedly tap the manufacturer's setup key. On many PCs it is **F2** or **Delete**; consult your model's manual if unsure.
4. Use the firmware menus to locate the settings below. Names and menu locations differ by manufacturer.

![Adapted firmware overview with fictional hardware identifiers](assets/bios-overview.jpg)

*Adapted field photograph. Model labels and identifying values are illustrative replacements.*

| Setting | Recommended value | Why |
| --- | --- | --- |
| Intel VT-x or AMD-V | Enabled | Allows hardware-assisted virtual machines. |
| Intel VT-d or AMD IOMMU | Enabled if supported and needed | Enables device passthrough where appropriate. |
| Boot mode | UEFI where supported | Modern boot method. |
| Integrated wired network adapter | Enabled | Allows management over Ethernet. |
| Wake-on-LAN (WoL) | LAN Only / Enabled, optional | Allows remote power-on using wired network packets. |
| Deep Sleep / ErP | Disable only if necessary for WoL | Some power-saving modes stop the network adapter listening while powered off. |
| AC Recovery | Power On, optional | Restarts the server when electricity returns. |

Modern compatible Proxmox installers support Secure Boot. Do not disable security features unless there is a documented reason; avoid altering storage controller settings on systems with data you need to keep.

5. Click **Apply Changes**, **Save and Exit** or the corresponding menu option. Confirm to save.

**Expected result:** the PC is configured to support virtualization. Wake-on-LAN has not yet been tested.

## 5. Start the Proxmox installer

1. Turn off the target PC and insert the prepared USB flash drive.
2. Power on the PC and repeatedly tap its **one-time boot menu** key (commonly F12, F11, F9 or Esc; check the manufacturer).
3. Select the UEFI entry for the USB flash drive. Use the keyboard arrow keys and press **Enter**.
4. When the Proxmox menu appears, select **Install Proxmox VE (Graphical)** and press Enter.

![Proxmox graphical installer selected in boot menu](assets/installer-boot-menu.jpg)

5. Wait for the installer to load. If the graphical interface does not work, try the Terminal UI installer option instead.
6. Read the license agreement. Select **I agree** if you accept it.

**Expected result:** the installer advances to the target hard disk selection screen. If the original operating system starts instead, reboot and choose the correct USB boot entry.

## 6. Select the installation disk

> [!CAUTION]
> The selected internal disk will be erased. Do not continue if it contains files that you need or if you are unsure which disk is selected.

1. On the **Target Harddisk** screen, inspect the disk name, model and capacity.
2. A nominal 256 GB SSD may show as approximately 238 GiB (gibibytes). This is normal because the units differ.
3. NVMe SSDs often appear as `/dev/nvme0n1`; SATA drives may appear as `/dev/sda`. These are examples: device names can change.

![Target disk example](assets/target-disk.jpg)

4. Select the intended dedicated internal drive.
5. Click **Options**.
6. Select **ext4** for a straightforward single-drive standalone installation. Leave advanced disk-size fields at their defaults unless you have a specific storage plan.

![ext4 and default size settings](assets/filesystem-options.jpg)

| Option | Plain-language meaning |
| --- | --- |
| hdsize | Space made available to the installer. |
| swapsize | Disk space that can supplement RAM. |
| maxroot | Maximum space allocated to the system volume. |
| minfree | Volume-group space left unallocated. |
| maxvz | Maximum size of guest-storage volume. |

7. Click **OK**, then **Next**. A separate SSD for virtual machine storage can be configured later.

## 7. Set language, time and administrator credentials

On the region and account screens:

1. Select your actual country, time zone and keyboard layout. Verify the keyboard matches your physical keyboard.
2. Click **Next**.
3. Enter a strong, unique **root password** twice. Root is the Linux system administrator account. Store the password in a trusted password manager. Do not share or publish it.
4. Enter an actual administrator email address you monitor. The sample `admin@example.invalid` in the images is fictional and should not be used for real email.
5. Click **Next** to reach **Management Network Configuration**.

For system notifications to arrive, functional mail configuration will be needed later.

## 8. Configure the management network

A network address lets you access the server in your browser from another computer. An IP (Internet Protocol) address is like a delivery address within a network. A gateway is typically your router. DNS (Domain Name System) translates names into addresses. A subnet prefix indicates which addresses are on the same network.

### A. Find your actual network settings

On the Windows preparation PC, make sure it is connected to the network where the server will be used. Open Terminal or PowerShell and run:

```powershell
ipconfig /all
```

Look at the active Ethernet or Wi-Fi adapter. Ignore disconnected, virtual and unrelated VPN adapters.

| Example result | Meaning |
| --- | --- |
| IPv4 Address: 192.168.50.105 | Address already assigned to your Windows computer. Do not reuse it. |
| Subnet Mask: 255.255.255.0 | This example corresponds to prefix length /24. |
| Default Gateway: 192.168.50.1 | Example router address. |
| DNS Servers: 192.168.50.1 | Example DNS resolver. |

Choose a different, unused server address. Ask your network administrator or inspect your router's DHCP (Dynamic Host Configuration Protocol) settings. Reserve the address or use an approved address outside the DHCP allocation pool to avoid conflicts. A failed ping by itself does not establish that an address is unused.

### B. Enter the settings in the Proxmox installer

![Illustrative installer defaults before entering network settings](assets/network-defaults.jpg)

*Initial installer defaults are not necessarily correct for your own network.*

The table below is **one fictional example**, not a universal configuration. Substitute the real values you identified.

| Installer field | Example |
| --- | --- |
| Management Interface | Wired Ethernet adapter, e.g. `nic0` |
| Hostname (FQDN) | `pve-elitedesk.home.arpa` |
| IP Address (CIDR) | `192.168.50.20/24` |
| Gateway | `192.168.50.1` |
| DNS Server | `192.168.50.1` |
| Pin network interface names | Leave checked if offered |

FQDN means Fully Qualified Domain Name. CIDR means Classless Inter-Domain Routing. If the installer has a separate prefix box, enter `192.168.50.20` in the IP field and `24` in the prefix field for this example.

![Adapted management network screen with example settings](assets/network-example.jpg)

Use a **hyphen** in the short server name:

- Correct: `pve-elitedesk.home.arpa` → short name `pve-elitedesk`.
- Incorrect for this desired name: `pve.elitedesk.home.arpa` → short name `pve`.

The first period separates the short host name from the domain. Choose a unique name for every server. The example MAC (Media Access Control) address in the images is fictional; select your actual wired adapter, not the example address.

If Ethernet is disconnected but you know the correct network configuration, you can finish the local installation. Network access cannot be verified until Ethernet is connected.

Click **Next**.

## 9. Review and install Proxmox

1. Check the final installation summary. Confirm the target disk, filesystem, country, time zone, keyboard, administrator email, network interface, hostname, IP, prefix, gateway and DNS.
2. The short hostname should be the intended unique name (for example, `pve-elitedesk`). If incorrect, click **Previous** and correct it before installing whenever possible.
3. Confirm that erasing the selected internal drive is acceptable.

![Adapted final summary containing sample values](assets/installation-summary.jpg)

4. Click **Install**. Allow installation to finish. Do not unplug the USB or disconnect power during writing.

![Installer creating the root filesystem](assets/installation-progress.jpg)

5. When the installer reports successful completion and prompts for reboot, remove the USB at the reboot stage so the PC starts from the internal disk. If the install menu opens again, remove the USB and restart.
6. Wait for the Proxmox console login screen.

## 10. Log in at the local console

The monitor attached to the server is the **local console**. You do not need a second computer to verify this stage.

1. At the login prompt, type `root` and press Enter.
2. Type the password created during installation, then press Enter. Linux does not show characters or asterisks while you type a password. This is normal.
3. When you see a prompt similar to `root@pve-elitedesk:~#`, you have logged in.

![Illustrative first-login transcript using fictional network values](assets/first-login.jpg)

The transcript depicts the original hostname error case, where the short name was initially `pve`. Your correctly configured server should already have your chosen name.

Run these **read-only** commands one at a time, pressing Enter after each. Do not type the prompt itself.

```bash
pveversion
hostname
hostname -f
ip -br addr
lsblk
cat /etc/hosts
```

| Command | What you are checking |
| --- | --- |
| pveversion | Installed Proxmox version |
| hostname | Short server name |
| hostname -f | Full server name |
| ip -br addr | Configured network addresses |
| lsblk | Detected storage devices |
| cat /etc/hosts | Local address-to-name mapping |

**Base installation milestone:** if Proxmox boots from its internal drive and you can log in as root, the local installation is successful. The server is not yet proven network-accessible, updated, or joined to a cluster.

## 11. Optional: correct an incorrect hostname

Skip this step if your name is already correct.

> [!CAUTION]
> The procedure below applies only to a fresh, empty, standalone server with no virtual machines or containers. Do not use it on a joined cluster member. If unsure, stop and consult an experienced administrator.

### A. Confirm the situation

Run the following at the local root console:

```bash
hostname
hostname -f
cat /etc/hostname
cat /etc/hosts
ls /etc/pve/nodes
qm list
pct list
test ! -e /etc/pve/corosync.conf && echo "No Corosync configuration found"
```

![Illustrative hostname inspection transcript](assets/hostname-before.jpg)

Check that no guests exist and the machine is not a cluster member. Absence of a Corosync file is only one indicator; if the web interface is available, inspect **Datacenter → Cluster** as well. Stop if the state is uncertain.

### B. Back up the identity files

Run exactly once before editing, and keep the backups:

```bash
cp -a /etc/hostname /etc/hostname.bak
cp -a /etc/hosts /etc/hosts.bak
```

### C. Set the new short hostname

The following command overwrites the hostname file. Substitute your chosen unique short name when needed. Do not include the domain in this file.

```bash
printf '%s\n' pve-elitedesk > /etc/hostname
```

### D. Update the local name-to-address mapping

Open the hosts file using the Nano terminal text editor:

```bash
nano /etc/hosts
```

Find the existing management-address line. Change only that line to contain your actual management IP address, full name and short name. For this guide's fictional network, the relevant lines look like this:

```text
127.0.0.1 localhost.localdomain localhost
192.168.50.20 pve-elitedesk.home.arpa pve-elitedesk
```

These are **file contents, not shell commands**. Do not replace all of the file. Retain the existing localhost and IPv6 entries. Use arrow keys to move in Nano, Ctrl+O to save, Enter to confirm the filename, then Ctrl+X to exit. If other system or mail settings reference the old name, review them before changing them.

Check the files:

```bash
cat /etc/hostname
cat /etc/hosts
```

![Illustrative corrected hostname files](assets/hostname-corrected.jpg)

If they contain the desired values, restart the server:

```bash
reboot
```

### E. Verify the renamed server

After restarting, log in as root again:

```bash
hostname
hostname -f
getent hosts pve-elitedesk.home.arpa
ls /etc/pve/nodes
readlink -f /etc/pve/local
```

![Illustrative rebooted console with corrected example hostname](assets/rebooted-host.jpg)

The short name, full name, resolved management address and local node directory should match your intended values. If an old node directory remains, services fail, or certificates are incorrect, do not delete node directories. Follow the [troubleshooting guide](docs/troubleshooting.md) and resolve the issue before joining a cluster.

## 12. Connect Ethernet and open the web interface

### A. Verify the network

1. Connect an Ethernet cable from the server's wired network port to your router or switch.
2. Confirm the other end is connected and the link lights show a connection if the hardware has indicators.
3. On the Proxmox local terminal, run:

```bash
ip -br addr
ip route
ping -c 4 192.168.50.1
ping -c 4 1.1.1.1
getent hosts www.proxmox.com
```

Replace the example gateway with your actual gateway. A successful ping to the gateway indicates local reachability; successful internet IP and name-resolution checks help distinguish routing from DNS problems. No ping response may also mean that ICMP is blocked. See [troubleshooting](docs/troubleshooting.md) if a check fails.

### B. Check services

```bash
systemctl is-active pve-cluster pvedaemon pveproxy
pvesm status
```

Expected: each core service reports `active` and the intended storage is available. Resolve problems before proceeding.

### C. Open Proxmox in your browser

1. Go back to your Windows computer on the same local network.
2. Open a browser.
3. Enter the HTTPS address shown on the Proxmox console. In the fictional example:

```text
https://192.168.50.20:8006
```

4. Replace the example address with your actual server address. Port `8006` is the usual Proxmox management port.
5. An initial certificate warning may appear because the server uses a self-signed certificate. Confirm the identity/fingerprint of your own local server before accepting it. Never bypass a warning for an unknown site.
6. On the login screen, enter username **root**, your chosen password, and select **Linux PAM standard authentication** (Pluggable Authentication Modules).
7. Click **Login**. Confirm the expected standalone server appears.

Do not expose port 8006 directly to the public internet. Use a trusted network or properly configured secure remote access.

## 13. Complete the verification checklist

Use the [printable checklist](docs/installation-checklist.md) to document what actually passed.

- [ ] Booted from the internal SSD with installation USB removed.
- [ ] Logged in as root at the local console.
- [ ] Correct short and full hostname; local resolution matches intended IP.
- [ ] Core Proxmox services active; storage verified.
- [ ] Wired Ethernet connected; management address and route correct.
- [ ] Local network, DNS and required internet access verified.
- [ ] Logged in to the web management interface from another device.
- [ ] No unexpected guest configurations or cluster membership.

**Next steps, not part of this installation:** configure appropriate package repositories and install supported updates, set up backups and guest storage, create your first virtual machine, and test Wake-on-LAN. Cluster integration is a separate procedure that requires compatible versions, healthy networking and unique identities.

### Field evidence and privacy

This guide was adapted from the 20-page Revision 3 standard operating procedure (SOP). The field case demonstrated installation and successful local login, including an optional hostname correction. Ethernet, web access, updates and cluster membership were **not** verified in that photographed case; the instructions for those tasks explain what to verify separately.

Images use fictional example addresses, service identifiers and hostnames. Terminal illustrations are reconstructed from the observed steps for clarity. The example node name is not a claim about the photographed hardware model. Rufus instructions are explanatory rather than a claim of captured screenshots. Never publish your actual credentials or machine identifiers.

## Official references

- [Proxmox VE ISO downloads](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso)
- [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox VE installation media documentation](https://pve.proxmox.com/wiki/Prepare_Installation_Media)
- [Rufus official website](https://rufus.ie/)
- [Proxmox node rename documentation](https://pve.proxmox.com/wiki/Rename_a_PVE_node)
- [Proxmox cluster management documentation](https://pve.proxmox.com/pve-docs/pvecm.1.html)

**Revision:** Markdown v1.0, based on PDF SOP Revision 3.0. Installer labels, version numbers and firmware menus can differ between hardware and releases. The PDF is included as a fixed reference; the Markdown guide includes extra beginner explanations and links.

[Back to top](#proxmox-ve-installation-and-setup-guide)
