# 🚀 Deployment & Infrastructure Setup Guide

This guide describes how to deploy the two-PBX virtualized VoIP lab environment (**FreePBX 16.0.33 / Asterisk 18.16.0** on **Sangoma 7**) using **VMware Workstation**, along with softphone endpoints (**MicroSIP 3.21.6** and **Zoiper 5**) on the Windows host.

---

## 1. Network Architecture & IP Plan

Both PBX virtual machines use two network interfaces:
- **`eth0` (NAT):** Provides internet access for system updates, package installation, and initial setup.
- **`eth1` (Host-only – `VMnet2`):** Dedicated static subnet (`192.168.56.0/24`) for all SIP, IAX2, and RTP lab traffic.

| Component | Hostname / Adapter | Interface | IP Address | Role |
| :--- | :--- | :--- | :--- | :--- |
| **PBX A** | `pbx-company-11` | `eth1` (VMnet2) | `192.168.56.10/24` | Company IP-PBX |
| **PBX B** | `pbx-outside-11` | `eth1` (VMnet2) | `192.168.56.20/24` | Simulated external IP-PBX |
| **Windows Host** | `VMware Network Adapter VMnet2` | Host-only | `192.168.56.1/24` | Runs MicroSIP, Zoiper 5, and Wireshark |

For the full topology diagram, see [`../architecture/network-topology.png`](../architecture/network-topology.png).

---

## 2. Deploying PBX A (`pbx-company-11`)

1. **Create VM & Install FreePBX 16 / Sangoma 7:**
   - Attach two network adapters: Adapter 1 (`NAT` → `eth0`) and Adapter 2 (`Host-only: VMnet2` → `eth1`).
   - Install from the Sangoma 7 / FreePBX 16 ISO.
2. **Configure Static IP on `eth1`:**
   - Assign `192.168.56.10/24` to `eth1` while keeping the default gateway on `eth0` (NAT).
   - Verify interfaces and routing from the Linux console:
     ```bash
     ip -br addr
     ip route
     ```
3. **Initial Web Setup:**
   - Open `https://192.168.56.10` in a browser on the Windows host.
   - Complete the **Initial Setup** form:
     - **Username:** `admin11`
     - **System Identifier:** `pbx-company-11`
     - **Automatic Module Updates / Security Updates:** `Email Only`
   - Click **Setup System**, skip system activation if prompted, and ensure **Sangoma Smart Firewall** is enabled.

Reference screenshots: [`../screenshots/01-infrastructure/`](../screenshots/01-infrastructure/).

---

## 3. Deploying PBX B (`pbx-outside-11`)

1. **Full Clone from PBX A:**
   - Power off `pbx-company-11` and create a **Full Clone** in VMware Workstation named `pbx-outside-11`.
2. **Update Hostname & Static IP:**
   - Change the hostname to `pbx-outside-11`.
   - Update `eth1` IP address to `192.168.56.20/24` while keeping `eth0` on NAT.
   - Access the web GUI at `https://192.168.56.20`.
3. **Verify Inter-PBX Connectivity:**
   ```bash
   # From PBX A
   ping -c 3 192.168.56.20

   # From PBX B
   ping -c 3 192.168.56.10
   ```

---

## 4. Softphone Clients Setup (Windows Host)

All softphone clients run on the Windows host (`192.168.56.1`) and communicate with the PBX servers over `VMnet2`.

### MicroSIP 3.21.6 (PJSIP Endpoints)
To run multiple PJSIP accounts simultaneously, use separate portable copies of MicroSIP in distinct folders.

1. Open **Menu → Add Account...**
2. Configure the following fields:
   - **SIP Server & Domain:** `192.168.56.10` (for PBX A) or `192.168.56.20` (for PBX B)
   - **Username & Login:** Extension number (e.g., `6116`, `7112`, `8110`, `8118`, or `0951000011`)
   - **Password:** Extension Secret from FreePBX
   - **Transport:** `UDP`
3. Save and confirm the status bar shows **Online**.

### Zoiper 5 (IAX2 Endpoints)
1. Launch Zoiper 5 (Community Edition) and enter `<extension>@192.168.56.10` (e.g., `5115@192.168.56.10`, `7111@192.168.56.10`, `8116@192.168.56.10`) with the extension's Secret.
2. During transport probing, select **IAX UDP** (`Found`).
3. Confirm the account shows a green checkmark (`Registered`).

Reference screenshots: [`../screenshots/03-softphone/`](../screenshots/03-softphone/).

---

## 5. System Readiness Verification

Run the following Asterisk CLI commands on `PBX A` and `PBX B` to verify transports, registered contacts, and IAX2 peers:

```bash
asterisk -rx "pjsip show transports"
asterisk -rx "pjsip show contacts"
asterisk -rx "iax2 show peers"
```

Expected output:
- PJSIP transport `0.0.0.0-udp` is bound to `0.0.0.0:5060`.
- Registered PJSIP extensions and inter-PBX trunks appear with status `Avail`.
- Registered IAX2 peers (e.g., `5115` on port `4569`) appear with status `OK`.
