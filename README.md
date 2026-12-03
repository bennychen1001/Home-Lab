# Proxmox Homelab

A two-node Proxmox VE cluster on the home LAN. It runs a security monitoring stack (Wazuh) and a general-purpose Docker host.

> Snapshot taken **2026-12-03** from the Proxmox API. Figures such as usage and uptime change over time. Re-check them before relying on them.

---

## Overview

| Item | Value |
|---|---|
| Platform | Proxmox VE 9.2.2 (`pve-manager/9.2.2`) |
| Kernel | `7.0.2-6-pve` |
| Nodes | 2 (`bkc-homelab`, `bkc-homelab-2`) |
| Guests | 2 QEMU VMs, 0 LXC containers |
| Network | Flat `192.168.1.0/24`, one Linux bridge per node |
| Storage | Local only (`local` dir + `local-lvm` thin pool on each node) |
| Backups | None configured |
| Firewall | No rules at cluster or VM level |

### Guests

| VMID | Name | Node | vCPU | RAM | RAM used | Role |
|---|---|---|---|---|---|---|
| 100 | **Wazuh** | bkc-homelab | 4 | 7.8 GB | ~95% | SIEM / XDR: log collection, intrusion detection, file-integrity monitoring |
| 101 | **Docker** | bkc-homelab | 2 | 4.9 GB | ~42% | Container host for self-hosted services |

Both VMs start at boot and have been up since the last node reboot (about 9 days).

---

## Architecture

```
                    ┌──────────────────────────┐
                    │   Home router / gateway  │
                    │       192.168.1.1        │
                    └────────────┬─────────────┘
                                 │  192.168.1.0/24 (flat LAN)
              ┌──────────────────┴───────────────────┐
              │                                      │
┌─────────────┴──────────────┐        ┌──────────────┴─────────────┐
│  bkc-homelab  (primary)    │        │  bkc-homelab-2 (secondary) │
│  192.168.1.188             │◄──────►│  192.168.1.189             │
│  i5-10600  6C/12T          │  PVE   │  i5-9500T  6C/6T           │
│  15.3 GB RAM               │cluster │  15.5 GB RAM               │
│                            │        │                            │
│  vmbr0 ── nic0             │        │  vmbr0 ── nic0             │
│   ├─ VM 100  Wazuh         │        │   (no guests)              │
│   └─ VM 101  Docker        │        │                            │
│                            │        │                            │
│  local      67.7 GB (dir)  │        │  local      67.7 GB (dir)  │
│  local-lvm 141.2 GB (thin) │        │  local-lvm 141.2 GB (thin) │
└────────────────────────────┘        └────────────────────────────┘
```

### Compute

| Node | CPU | Threads | RAM | Current load |
|---|---|---|---|---|
| `bkc-homelab` | Intel Core i5-10600 @ 3.30 GHz (desktop, 65 W) | 12 | 15.3 GB | ~80% RAM, <1% CPU |
| `bkc-homelab-2` | Intel Core i5-9500T @ 2.20 GHz (low-power "T", 35 W) | 6 | 15.5 GB | ~16% RAM, <1% CPU |

Both are single-socket machines. The 9500T is a mini-PC part with no Hyper-Threading.

### Networking

- Each node has one Linux bridge, **`vmbr0`**, bound to `nic0`. STP is off.
- Management IPs are static: `.188` (node 1) and `.189` (node 2). Both use the gateway `192.168.1.1`.
- Guests attach to `vmbr0` and sit on the same flat LAN as everything else in the house.
- There are no VLANs, bonds or SDN zones.
- Unused NICs:
  - `bkc-homelab`: `nic1`, `wlo1` (Wi-Fi)
  - `bkc-homelab-2`: `nic1`, `wlp0s20f3` (Wi-Fi)

### Storage

| Storage | Type | Content | bkc-homelab | bkc-homelab-2 |
|---|---|---|---|---|
| `local` | directory | ISO, CT templates, backups, import | 25.7 / 67.7 GB (38%) | 4.3 / 67.7 GB (6%) |
| `local-lvm` | LVM-thin | VM disks, CT rootfs | 51.3 / 141.2 GB (36%) | 0 / 141.2 GB |

ISOs on `bkc-homelab:local`:
- `ubuntu-24.04.5-live-server-amd64.iso`, most likely the guest OS used for the VMs
- `gparted-live-1.8.1-6-amd64.iso`, for disk maintenance

No storage is shared between the nodes, so every VM disk lives only on the node that runs it.

---

## Design Notes

### What works well
- **Clear roles.** Security monitoring (Wazuh) and application workloads (Docker) run in separate VMs. If a container breaks, the SIEM keeps running.
- **Full VMs instead of LXC.** Wazuh's indexer (OpenSearch) and Docker both work better with their own kernel. This avoids nested-container and AppArmor problems.
- **Thin provisioning.** `local-lvm` thin pools let disks be over-allocated and support fast snapshots.
- **Same software on both nodes.** The PVE version and kernel match, so the nodes stay compatible for migration and joint upgrades.
- **Static management IPs.** Cluster communication and the web UI don't depend on DHCP.

### Known gaps and risks

| # | Issue | Impact | Suggested fix |
|---|---|---|---|
| 1 | **No backups.** There are no vzdump jobs or backup files, and no snapshots exist. | One disk failure on `bkc-homelab` loses both VMs. | Schedule a nightly vzdump to `bkc-homelab-2:local` at minimum. Better: add a Proxmox Backup Server (PBS) VM or box on node 2 with dedup and retention (e.g. keep-daily 7, keep-weekly 4). |
| 2 | **Two-node cluster with no QDevice.** | If one node goes down, the other loses quorum. Guests keep running, but you can't start or stop or change config until it's fixed (e.g. `pvecm expected 1`). HA is impossible. | Add a corosync **QDevice** on a Pi, NAS or any small always-on host. |
| 3 | **Uneven load.** Node 1 is at ~80% RAM; node 2 is nearly idle. | Node 1 has no RAM headroom for new guests or for a spike in Wazuh. | Migrate **Docker (101)** to `bkc-homelab-2`. Use node 2 for new workloads. |
| 4 | **Wazuh RAM at ~95%.** | The OpenSearch indexer may be OOM-killed or swap heavily, and alerts may drop. | Raise the VM to 10–12 GB, or cap the JVM heap in `/etc/wazuh-indexer/jvm.options` at about 50% of VM RAM. Set index retention (ISM policy) so the indexes don't keep growing. |
| 5 | **No firewall rules** at cluster, node or VM level. | The web UI (8006), SSH and all guest ports are open to the whole LAN. | Turn on the cluster firewall with a default-deny inbound policy. Allow 8006/22 from an admin IP set, and allow Wazuh agent ports (1514/1515 TCP) and the dashboard (443) as needed. |
| 6 | **Flat network.** Lab, IoT and personal devices share one L2 segment. | A compromised guest can reach every device in the house. | Make `vmbr0` VLAN-aware and add a lab/DMZ VLAN for guests, if the switch and router support 802.1Q. |
| 7 | **Single NIC carries everything.** Corosync, management, guest traffic and future migration traffic all share `nic0`. | Heavy guest or backup traffic can cause corosync latency and node fencing or flapping. | Connect `nic1` on both nodes, either directly or through the switch. Use it as a dedicated corosync/migration link (`ring1`), or bond it with `nic0`. |
| 8 | **Local storage only.** | Migration has to copy disks (`--with-local-disks`): it is slow and HA can't use it. | Consider **ZFS replication** (convert to ZFS, then `pvesr` jobs every 15 min) for near-HA without shared storage. Ceph is overkill for 2 nodes. |
| 9 | **No VM templates.** | New VMs are installed by hand from ISO. | Build a cloud-init Ubuntu 24.04 template (`qm template`) and clone from it. |

### Suggested target layout

```
bkc-homelab   (i5-10600, 12T)            bkc-homelab-2  (i5-9500T, 6T, low power)
├─ VM 100  Wazuh   (4c / 10–12 GB)       ├─ VM 101  Docker   (2c / 6 GB)   ← migrated
└─ (headroom for compute-heavy VMs)      ├─ VM 1xx  PBS      (2c / 4 GB)   ← new
                                         └─ (cloud-init template 9000)
QDevice: external Pi/NAS                 Firewall: cluster-level, default deny
Backups: nightly → PBS, plus off-box copy (USB/NAS/cloud)
```

The reasoning: Wazuh/OpenSearch is the hungriest workload, so it stays on the faster node with more threads. The low-power node takes the light, always-on services and the backup target. Backups then live on different hardware from the VMs they protect.

---

## Operations Cheat Sheet

```bash
# Cluster health
pvecm status
pvecm nodes

# Guests
qm list
qm config 100
qm migrate 101 bkc-homelab-2 --online --with-local-disks

# Backups (ad hoc, until a schedule exists)
vzdump 100 101 --storage local --mode snapshot --compress zstd

# Snapshots before risky changes
qm snapshot 100 pre-upgrade
qm rollback 100 pre-upgrade

# Storage
pvesm status
lvs pve

# Updates (one node at a time; migrate guests first)
apt update && apt full-upgrade
```

Web UI: `https://192.168.1.188:8006` or `https://192.168.1.189:8006`

---

## Change Log

| Date | Change |
|---|---|
| 2026-12-03 | Initial documentation generated from a live cluster inventory. |
