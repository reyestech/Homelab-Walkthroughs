# 🖥️ **Proxmox on an ASUS ExpertCenter PN64**

Turn a mini PC into a small server that can run many virtual machines and containers, with snapshots to undo mistakes.

> **🚧 Project status (Planned):** Written for Proxmox VE 9.3. I haven't run it start to finish yet, so the **My result** lines are blank.

> ⚠️ **This erases the drive.** Copy off anything you want to keep first.

---

## 📜 Introduction

Proxmox VE is free, open-source software that installs right on the PC and runs everything else. I'm using it because I can try something, break it, and roll back.

### Objectives
- [ ] Install Proxmox on the PN64.
- [ ] Get updates working without a paid subscription.
- [ ] Secure the sign-in.
- [ ] Break a test container and roll it back.
- [ ] Restore a backup and prove it works.

---

## 🧰 Hardware

| Part | Details |
|---|---|
| CPU | Intel Core i5-12500H: 12 cores (4 fast, 8 efficient) and 16 threads |
| Memory | 2 DDR5-4800 SO-DIMM slots. Mine: _fill in_ |
| Storage | 1 M.2 2280 NVMe slot and 1 2.5" SATA bay. Mine: _fill in_ |
| Network | Intel 2.5 Gb Ethernet. Some models have a second port |

> 💡 ASUS's US page lists a maximum of 2 x 16 GB for this CPU. Check before buying more.

---

## 🔧 Before you start

- [ ] A USB drive larger than the installer
- [ ] A monitor and keyboard, just for the install
- [ ] A network cable, which stays plugged in
- [ ] A free address on your network for the server

| Setting | Example | Mine |
|---|---|---|
| Name | `lab-pve-01.home.arpa` | _fill in_ |
| Address | `192.168.1.10/24` | _fill in_ |
| Gateway | `192.168.1.1` | _fill in_ |
| DNS server | `1.1.1.1` | _fill in_ |

> 💡 **Don't use Pi-hole as this server's DNS.** Pi-hole will run on this machine. If it's down, the server couldn't look anything up to fix it.

---

## 1️⃣ Set up the BIOS

**Rationale:** Virtual machines need the CPU's virtualization feature turned on.

Turn on the PC and press **F2** or **Del** to open the BIOS. Setting names can vary by version.

| Setting | Set it to | Why |
|---|---|---|
| Intel Virtualization Technology | Enabled | Needed to run virtual machines |
| VT-d | Enabled | Only needed to hand a piece of hardware to one virtual machine |
| Restore on AC power loss | Power on | The server comes back by itself after an outage |

**My result:** _fill in_

---

## 2️⃣ Make the USB installer

**Rationale:** Checking the file first rules out a bad download.

1. Download the newest installer from the [Proxmox VE download page](https://www.proxmox.com/en/downloads/proxmox-virtual-environment/iso). Don't pick the ARM64 one, because the PN64 has an Intel CPU.
2. On Windows, compare the file with the SHA256 value on that page:

```powershell
Get-FileHash .\proxmox-ve_*.iso -Algorithm SHA256
```

3. Write it to the USB drive with [Etcher](https://etcher.io). If you use Rufus, choose **DD mode**.

*Expected outcome: the two SHA256 values match.*

**My result:** _fill in_

---

## 3️⃣ Install Proxmox

**Rationale:** The defaults are fine for one drive. The network settings matter most, because that's how you'll reach the server.

1. Start the PC from the USB drive. If it skips the drive, choose it in the BIOS boot settings.
2. Pick **Install Proxmox VE (Graphical)**.
3. Choose the drive. Keep **ext4** unless you have a reason to use ZFS, which needs more memory.
4. Set your time zone, a strong password, and an email address.
5. Choose the network port with the filled circle, which means the cable is connected. Enter the settings from the table above.
6. Install, remove the USB drive, and let it restart.

*Expected outcome: the screen shows a web address ending in `:8006`.*

**My result:** _fill in_

---

## 4️⃣ Sign in

From another computer, open `https://192.168.1.10:8006`. Sign in as `root` with **Linux PAM** selected.

*Expected outcome: a certificate warning, because the server made its own certificate, and a "No valid subscription" message. Both are normal at home.*

**My result:** _fill in_

---

## 5️⃣ Get updates working

**Rationale:** A new install looks for updates in the paid repository. Without a subscription that fails, so security updates never arrive.

1. Select the server, then **Updates > Repositories**.
2. Disable every **enterprise** entry.
3. Select **Add** and choose **No-Subscription**.
4. Open the server's **Shell** and run:

```bash
apt update
apt full-upgrade
reboot
```

> ⚠️ Use `full-upgrade`, not `upgrade`. Proxmox warns that plain `upgrade` can leave it partly updated or broken.

After it restarts, check it:

```bash
pveversion
lscpu | grep Virtualization
```

*Expected outcome: a version starting with `pve-manager/9`, and `VT-x`. If the second line is missing, go back to step 1.*

**My result:** _fill in_

---

## 6️⃣ Secure the sign-in

**Rationale:** Whoever gets into Proxmox controls everything running on it.

Make a separate account for daily use:

```bash
pveum user add labadmin@pve --comment "Daily admin"
pveum passwd labadmin@pve
pveum acl modify / --users labadmin@pve --roles Administrator
```

- [ ] Add two-factor for both accounts: **Datacenter > Permissions > Two Factor**
- [ ] Save recovery keys in a password manager
- [ ] Sign in as `labadmin` with **Proxmox VE authentication server** selected
- [ ] Never open port 8006 to the internet

**My result:** _fill in_

---

## 7️⃣ Break something and roll it back

**Rationale:** This is why I'm using Proxmox, so I want to see it work before I depend on it.

In the server's Shell, download a Debian template. Use the exact name from the list:

```bash
pveam update
pveam available --section system | grep debian-13
pveam download local <template name>
```

Create a test container. It asks you to set a password:

```bash
pct create 900 local:vztmpl/<template name> \
  --hostname lab-test-01 --cores 1 --memory 512 \
  --rootfs local-lvm:4 --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --features nesting=1 --password
```

Save a snapshot, delete a file, and get it back:

```bash
pct start 900
pct exec 900 -- touch /root/keep-me.txt
pct snapshot 900 clean
pct exec 900 -- rm /root/keep-me.txt
pct rollback 900 clean --start 1
pct exec 900 -- ls /root
```

*Expected outcome: `keep-me.txt` is back.*

**My result:** _fill in_

📷 _Screenshot: the file coming back_

---

## 8️⃣ Back it up and restore it

**Rationale:** A snapshot is part of the container, so it's lost if the container is. A backup is a separate file, and it only counts if it restores.

```bash
vzdump 900 --storage local --mode snapshot --compress zstd
ls /var/lib/vz/dump/
pct restore 901 /var/lib/vz/dump/<backup file> --storage local-lvm --unique 1
pct start 901
pct exec 901 -- ls /root
```

*Expected outcome: container 901 has the same file.*

Remove the copy with `pct stop 901` and `pct destroy 901`. Then set a schedule in **Datacenter > Backup**, and use its **Retention** tab to limit how many backups it keeps.

> ⚠️ These backups are on the same drive as the server. They can fill it up, and if the drive dies, both are gone. The next step is keeping a copy on another machine.

**My result:** _fill in_

---

## 🔍 If something goes wrong

| What I see | What to check |
|---|---|
| The installer hangs or the screen goes blank | Start again and pick **Install Proxmox VE (Terminal UI)** |
| The web page won't open | Is it `https` with `:8006`? Is the cable in the port chosen during setup? Run `ip a` on the server's own screen |
| Updates fail with a 401 error | An enterprise repository is still on (step 5) |
| A virtual machine says KVM isn't available | Virtualization is off in the BIOS (step 1) |
| Can't connect after moving it to another network | The address is fixed. Change it in `/etc/network/interfaces` and `/etc/hosts`, then restart |

---

## ↩️ Start over

Start from the USB drive and install again. It erases the drive, so copy your backups off first.

---

## 🧠 What I learned

- **What surprised me:** _fill in_
- **What I'd do differently:** _fill in_

---

## 🚀 Next

- [ ] Install [Pi-hole](02-Pi-hole.md)
- [ ] Send backups to another machine, like a Raspberry Pi with a shared folder
- [ ] Add more mini PCs and make a cluster

---

## 📎 References

- [Proxmox: installing](https://pve.proxmox.com/pve-docs/chapter-pve-installation.html)
- [Proxmox: package repositories](https://pve.proxmox.com/wiki/Package_Repositories)
- [Proxmox: system updates](https://pve.proxmox.com/wiki/System_Software_Updates)
- [Proxmox: container commands](https://pve.proxmox.com/pve-docs/pct.1.html)
- [Proxmox: users and permissions](https://pve.proxmox.com/pve-docs/pveum.1.html)
- [ASUS: PN64 specifications](https://www.asus.com/us/displays-desktops/mini-pcs/pn-series/asus-expertcenter-pn64/techspec/)
