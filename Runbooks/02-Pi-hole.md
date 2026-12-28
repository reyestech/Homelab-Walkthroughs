# 🛑 **Pi-hole: Block Ads for the Whole Network**

Run a small DNS server that refuses to look up ad and tracker sites, then have every device use it.

> **🚧 Project status (Planned):** Written for Pi-hole version 6. I haven't run it yet, so the **My result** lines are blank.

---

## 📜 Introduction

DNS is the internet's phone book. A device asks "where is github.com?" and gets an address back. Pi-hole answers for the whole network, but gives a dead end for known ad and tracker sites.

> ⚠️ **If Pi-hole goes down, the internet looks down for everyone.** That's why this runbook starts with a way back and tests on one computer first.

### Objectives
- [ ] Run Pi-hole in a small container.
- [ ] Prove it works before anyone else uses it.
- [ ] Point the network at it.
- [ ] Practice finding a DNS problem.

---

## ↩️ The way back

Read this first. If anything goes wrong, set the network's DNS server in UniFi back to **Auto** (step 5) and reconnect the device. That gets everyone online while you fix it.

---

## 🔧 Before you start

- [ ] [Proxmox](01-Proxmox-on-ASUS-PN64.md) is running
- [ ] A free address outside the range your router hands out

Pi-hole needs very little: 512 MB of memory and at least 2 GB of space, with 4 GB recommended.

| Setting | Example | Mine |
|---|---|---|
| Name | `lab-dns-01` | _fill in_ |
| Address | `192.168.1.53` | _fill in_ |
| Gateway | `192.168.1.1` | _fill in_ |

---

## 1️⃣ Create the container

**Rationale:** In its own container, I can snapshot it or replace it without touching anything else.

In the Proxmox server's Shell. Use the template name from the Proxmox runbook:

```bash
pct create 101 local:vztmpl/<template name> \
  --hostname lab-dns-01 --cores 1 --memory 512 \
  --rootfs local-lvm:8 --nameserver 1.1.1.1 --onboot 1 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.1.53/24,gw=192.168.1.1 \
  --features nesting=1 --password
pct snapshot 101 before-pihole
pct start 101
pct enter 101
```

*Expected outcome: a prompt that says `root@lab-dns-01`.*

**My result:** _fill in_

---

## 2️⃣ Install Pi-hole

**Rationale:** The installer is a script from the internet that runs with full control. I download it and read it before I run it.

```bash
apt update && apt full-upgrade -y
apt install -y curl
curl -sSL https://install.pi-hole.net -o basic-install.sh
less basic-install.sh
bash basic-install.sh
```

Choose a public DNS provider, say yes to the default blocklist and query logging, and keep the defaults for the rest. It shows a random web password at the end. Set your own:

```bash
pihole setpassword
pihole status
```

*Expected outcome: it's listening on port 53 and blocking is enabled. The web page opens at `http://192.168.1.53/admin`.*

> 💡 **A warning about setting the time is normal here.** Proxmox keeps the time for its containers, so turn that feature off:
> `pihole-FTL --config ntp.sync.active false`

**My result:** _fill in_

---

## 3️⃣ Test it without changing anything

**Rationale:** I can ask Pi-hole directly, so nobody else is affected if it's wrong.

From a Windows PC:

```powershell
nslookup github.com 192.168.1.53
nslookup doubleclick.net 192.168.1.53
```

*Expected outcome: the first gives a real address. The second gives `0.0.0.0`, which is the dead end. You may also see `::`, which means the same thing.*

**My result:** _fill in_

---

## 4️⃣ Try it on one computer

**Rationale:** A day on my own PC finds the sites it breaks before anyone else does.

1. Set `192.168.1.53` as the DNS server on one PC.
2. Use it normally for a day.
3. If a site breaks, find what was blocked in Pi-hole's **Query Log** and allow it:

```bash
pihole allow example.com
```

To see if Pi-hole is the cause, pause it for five minutes with `pihole disable 5m`.

**My result:** _fill in_

---

## 5️⃣ Give it to the whole network

**Rationale:** The router tells every device which DNS server to use, so I only change it in one place.

In UniFi Network:

1. Go to **Settings > Networks** and choose the network.
2. Under **DHCP Service Management**, find **DNS Server** and turn off **Auto**.
3. Enter `192.168.1.53` and apply the change.
4. Reconnect a device so it picks up the new setting. The others switch over by themselves, usually within a day.

> ⚠️ **Don't add a public DNS server as the second one.** Devices can use either, so ads get through. For a real backup, run a second Pi-hole.

> 💡 **Leave the gateway's own DNS alone** (**Settings > Internet**). It needs to reach UniFi's servers even when Pi-hole is down.

Check on a Windows PC:

```powershell
ipconfig /all
```

*Expected outcome: DNS Servers shows `192.168.1.53`, and the device appears in Pi-hole's Query Log.*

**My result:** _fill in_

📷 _Screenshot: the dashboard after a day_

---

## 🔍 Practice: "The internet is down"

Stop Pi-hole with `pct stop 101` on the Proxmox server. Then work it like a support case:

| Question | How to check | What it tells you |
|---|---|---|
| Can I reach anything? | `ping 1.1.1.1` | If it works, the internet is up and names are the problem |
| Does Pi-hole answer? | `nslookup github.com 192.168.1.53` | If it times out, Pi-hole is down |
| Does another DNS server answer? | `nslookup github.com 1.1.1.1` | If it works, the problem is Pi-hole, not the internet |
| Is it running? | `pct status 101` on Proxmox | Shows whether the container stopped |

Start it again with `pct start 101`, then prove names work.

**My result:** _fill in_

---

## 🔧 If ads still get through

| What to check | Why |
|---|---|
| `ipconfig /all` also shows an IPv6 DNS server | The device can use that one and go around Pi-hole |
| The browser's **Secure DNS** setting is on | The browser may be using its own DNS |
| UniFi's content filtering is on | It sends DNS questions to the gateway instead |

---

## 🧹 Keep it healthy

| Task | How |
|---|---|
| Update | Take a snapshot first, then `pihole -up` |
| Refresh the blocklist | `pihole -g`. It also runs by itself every week |
| Save the settings | **Settings > Teleporter** in the web page. Keep that file off GitHub |
| Watch it live | `pihole -t` |

---

## 🚫 What it can't do

- Block YouTube ads, because they come from the same place as the videos
- Block ads in every app, for the same reason
- Stop a device that has its own DNS server built in

---

## 🧠 What I learned

- **What surprised me:** _fill in_
- **What broke, and how I found it:** _fill in_

---

## 🚀 Next

- [ ] Add a second Pi-hole on a Raspberry Pi
- [ ] Give my lab machines names in Pi-hole's local DNS

---

## 📎 References

- [Pi-hole: what you need](https://github.com/pi-hole/docs/blob/master/docs/main/prerequisites.md)
- [Pi-hole: command list](https://github.com/pi-hole/pi-hole/blob/master/manpages/pihole.8)
- [Pi-hole: UniFi setup](https://github.com/pi-hole/docs/blob/master/docs/routers/ubiquiti-usg.md)
- [Ubiquiti: DNS troubleshooting](https://help.ui.com/hc/en-us/articles/17484948645015-UniFi-DNS-Troubleshooting-Guide)
