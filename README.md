# 🏠 Homelab Walkthroughs

Step-by-step runbooks for my homelab. Each step says why it matters and what should happen, so I can rebuild it, fix it, or explain it.

> **🚧 Project status (Planned):** I'm rebuilding my homelab, and these are the steps I'll follow. The **My result** lines stay blank until I've done each one.

---

## 📚 Runbooks

| # | Runbook | What it sets up | Status |
|---|---|---|---|
| 1 | [Proxmox on an ASUS ExpertCenter PN64](Runbooks/01-Proxmox-on-ASUS-PN64.md) | The server everything else runs on | 🔵 Planned |
| 2 | [Pi-hole](Runbooks/02-Pi-hole.md) | Ad and tracker blocking for the whole network | 🔵 Planned |

Do them in order, because Pi-hole runs on the Proxmox server.

---

## 🏗️ How it fits together

```mermaid
flowchart LR
    D["📱 My devices"] -->|"Where is github.com?"| P
    subgraph S["🖥️ ASUS ExpertCenter PN64 (lab-pve-01)"]
        P["🛑 Pi-hole<br/>lab-dns-01"]
        T["🧪 Test container<br/>lab-test-01"]
    end
    P -->|"allowed names only"| U["🌐 Public DNS"]
```

---

## 🧰 Gear

| Part | What I use | Job |
|---|---|---|
| Server | ASUS ExpertCenter PN64, Intel Core i5-12500H | Runs Proxmox |
| Network | UniFi gateway | Tells each device which DNS server to use |
| Later | Raspberry Pi | A second Pi-hole, so DNS has a backup |

**Names** follow `lab-[role]-[number]`, like `lab-pve-01` for Proxmox and `lab-dns-01` for DNS.

**Addresses** in these runbooks are examples, not my real ones.

---

## 🔁 My rules

1. Take a snapshot before any change.
2. Try it in the test container first.
3. Change one thing at a time.
4. Prove it worked, then write it down.
5. A backup doesn't count until I've restored it.

---

## 🔗 Related

- 🤖 [Homelab Open LLM Runbook](https://github.com/reyestech/Homelab-Open-LLM-Runbook): an AI helper that will watch this server
- ☸️ [Kubernetes on Azure](https://github.com/reyestech/azure-kubernetes-hlab): the cloud lab I plan to move onto my own hardware

**🛠️ Build → 💥 Break → 🔧 Fix → 📝 Document → 🔁 Repeat**
