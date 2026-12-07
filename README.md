# ☎️ Asterisk-Based IP-PBX System Deployment & Configuration

![Asterisk](https://img.shields.io/badge/Asterisk-18.16.0-FF7A00?style=for-the-badge&logo=asterisk&logoColor=white)
![FreePBX](https://img.shields.io/badge/FreePBX-16.0.33-red?style=for-the-badge)
![SIP](https://img.shields.io/badge/Protocol-SIP%20%7C%20IAX2-blue?style=for-the-badge)
![RTP](https://img.shields.io/badge/Media-RTP-00599C?style=for-the-badge)
![VMware](https://img.shields.io/badge/Virtualization-VMware-607078?style=for-the-badge&logo=vmware)
![Wireshark](https://img.shields.io/badge/Analysis-Wireshark-1679A7?style=for-the-badge&logo=wireshark)

**Academic Project | NT536.R11 – Multimedia Communication Technology**  
**University of Information Technology (UIT) – VNU-HCM**

---

## 📌 Project Overview

This repository documents the design, deployment, configuration, functional testing, and protocol-level packet analysis of an **IP-PBX (Internet Protocol Private Branch Exchange) telephony system** built with **FreePBX 16.0.33** and **Asterisk 18.16.0** (Sangoma 7) in a VMware Workstation virtualized environment.

The project implements a two-PBX VoIP infrastructure simulating an enterprise phone system (`PBX A`) connected to an external carrier/partner PBX (`PBX B`), supporting internal extension communication (PJSIP & IAX2), inter-PBX trunking, inbound and outbound call routing, Interactive Voice Response (IVR), voicemail services, and detailed SIP/SDP/RTP traffic analysis using **Wireshark**.

---

## ✨ Key Features & Capabilities

* **Dual IP-PBX Infrastructure:** Deployed two independent FreePBX 16 / Asterisk 18 servers (`pbx-company-11` and `pbx-outside-11`) on VMware Workstation over a Host-only network (`VMnet2`).
* **Multi-Protocol Extension Management:** Configured internal extensions using both **PJSIP** and **IAX2**, registered via **MicroSIP 3.21.6** and **Zoiper 5** softphone clients.
* **Inter-PBX PJSIP Trunking:** Connected `PBX A` and `PBX B` via IP-based PJSIP trunks (`TO_OUTSIDE_11` and `TO_COMPANY_11`) over UDP port `5060`.
* **Dialplan & Call Routing:** Implemented outbound prefix dialing (`9` + `0951000011`) and inbound routing (`0952014311` → IVR) across both PBX systems.
* **Interactive Voice Response (IVR) & Voicemail:** Configured automated greetings, DTMF menu navigation (replay, voicemail recording), and mailbox retrieval.
* **SIP/SDP/RTP Packet Analysis:** Captured and analyzed live VoIP traffic in Wireshark across registration, call setup (B2BUA two-leg signaling), RTP media quality (jitter & packet loss), normal call termination (`BYE`), and pre-answer cancellation (`CANCEL` / `487`).

---

## 🏗️ System Architecture & Network Topology

The lab environment consists of two FreePBX virtual machines interconnected via a VMware Host-only network (`VMnet2: 192.168.56.0/24`), while the Windows host runs softphone clients and Wireshark. Each VM uses `eth1` (static IP on `VMnet2`) for VoIP lab traffic and `eth0` (NAT) for package installation and management.

### Infrastructure Components

| Component | Hostname / Endpoint | IP Address | Role |
| :--- | :--- | :--- | :--- |
| **PBX A** | `pbx-company-11` | `192.168.56.10/24` | Company IP-PBX (FreePBX 16.0.33 / Asterisk 18.16.0) |
| **PBX B** | `pbx-outside-11` | `192.168.56.20/24` | Simulated external IP-PBX (FreePBX 16.0.33 / Asterisk 18.16.0) |
| **Windows Host** | `VMnet2` Adapter | `192.168.56.1` | Hosts MicroSIP 3.21.6, Zoiper 5, and Wireshark |
| **Virtual Network** | `VMnet2` (Host-only) | `192.168.56.0/24` | Connects PBX A, PBX B, and Windows softphones |

### Network Topology

![IP-PBX Network Architecture](architecture/network-topology.png)

*(Editable diagram source: [`architecture/network-topology.drawio`](architecture/network-topology.drawio))*

---

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **PBX Platform** | FreePBX 16.0.33, Asterisk 18.16.0 |
| **Operating System** | Sangoma 7 (Linux) |
| **Virtualization** | VMware Workstation (`VMnet2` Host-only + NAT) |
| **VoIP Signaling** | SIP (PJSIP over UDP/5060), IAX2 (UDP/4569) |
| **Session & Media** | SDP (Offer/Answer), RTP (G.711u / `PCMU/8000`) |
| **Softphone Clients** | MicroSIP 3.21.6 (PJSIP), Zoiper 5 (IAX2) |
| **Network Analysis** | Wireshark (Flow Graph, RTP Stream Analysis) |

---

## ⚙️ Implementation & Configuration

### 1. Extensions Configuration

* **PBX A (`192.168.56.10`)** – 7 internal extensions across 4 departments:

| Department / Role | Extension | Protocol | Client |
| :--- | :--- | :--- | :--- |
| Giám đốc (Director) | `5115` | `IAX2` | Zoiper 5 |
| Nhân sự (HR) | `6116` | `PJSIP` | MicroSIP 3.21.6 |
| Kỹ thuật (Technical) | `7111`, `7112` | `IAX2`, `PJSIP` | — |
| Bán hàng (Sales) | `8110`, `8116`, `8118` | `PJSIP`, `IAX2`, `PJSIP` | — |

* **PBX B (`192.168.56.20`)** – Simulated external subscriber: `0951000011` (`PJSIP`, registered on MicroSIP).

### 2. Inter-PBX PJSIP Trunks

| Parameter | PBX A → PBX B | PBX B → PBX A |
| :--- | :--- | :--- |
| **Trunk Name** | `TO_OUTSIDE_11` | `TO_COMPANY_11` |
| **SIP Server / Port** | `192.168.56.20:5060` | `192.168.56.10:5060` |
| **Match Permit** | `192.168.56.20/32` | `192.168.56.10/32` |
| **Transport** | `UDP` | `UDP` |
| **Authentication / Registration** | `None` / `None` | `None` / `None` |
| **Context / Direct Media** | `from-pstn` / `No` | `from-pstn` / `No` |

### 3. Dialplan & Call Routing

* **Outbound Call (`OUT_EXTERNAL_11` on PBX A):** Dialing `90951000011` strips prefix `9` and routes `0951000011` over trunk `TO_OUTSIDE_11` to PBX B, where Inbound Route `IN_EXTERNAL_11` delivers the call to extension `0951000011`.
* **Inbound Call:** Calls to the simulated public number `0952014311` route through PBX B to the IVR on PBX A.
* **IVR & Voicemail:** Automated greeting with DTMF navigation (`5` to replay greeting, `4` for voicemail recording, `500` for mailbox retrieval).

### 4. CLI Verification Commands

```bash
asterisk -rx "pjsip show transports"
asterisk -rx "pjsip show contacts"
asterisk -rx "iax2 show peers"
```

---

## 🧪 System Testing & Validation

The system was validated using **Zoiper 5** (`5115`), **MicroSIP 3.21.6** (`6116`, `0951000011`), Asterisk CLI checks, and Wireshark captures.

| Test Case | Testing Procedure | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **SIP & IAX2 Registration** | Register `6116`, `0951000011` (PJSIP) and `5115` (IAX2) | `pjsip show contacts` shows `Avail`; `iax2 show peers` shows `OK` | ✅ Passed |
| **Internal Calling** | Bidirectional calls between `6116` and `5115` | Ringing, audio, and hangup work in both directions | ✅ Passed |
| **Inter-PBX Outbound Call** | `5115` dials `90951000011` via `TO_OUTSIDE_11` | `0951000011` rings, answers, and exchanges RTP audio | ✅ Passed |
| **Call Termination (`BYE`)** | Hang up an active call from caller side | `BYE` → `200 OK` exchanged on both SIP legs | ✅ Passed |
| **Call Cancellation (`CANCEL`)** | `5115` calls `90951000011` and cancels before answer | `CANCEL` → `200 OK` → `487 Request Terminated` → `ACK` | ✅ Passed |
| **Inbound Calling & IVR** | Call `0952014311` routed via PBX B to PBX A IVR | Company greeting plays; DTMF `5` replays, `4` records voicemail | ✅ Passed |
| **Voicemail Retrieval** | Access mailbox via extension `500` | Recorded voicemail is retrieved | ✅ Passed |

---

## 🔬 Network Protocol Analysis (`packet-analysis/`)

Wireshark captures were collected on `VMnet2` (`192.168.56.0/24`) for the call scenario `5115` (IAX2) → `PBX A` → `PBX B` → `0951000011` (MicroSIP). Because `5115 – PBX A` uses IAX2, SIP signaling is observed on two legs (`PBX A – PBX B` and `PBX B – MicroSIP`), each with its own `Call-ID` due to Asterisk acting as a **B2BUA (Back-to-Back User Agent)**.

### Packet Capture Files

| Capture File | Scenario | Key Observations |
| :--- | :--- | :--- |
| [`01_register_11.pcapng`](packet-analysis/01_register_11.pcapng) | MicroSIP `0951000011` registering on PBX B | Frames 24–27: `REGISTER` (`CSeq 17914`) → `401 Unauthorized` → `REGISTER` with `Authorization` (`CSeq 17915`) → `200 OK` (`expires=299`). |
| [`02_answer_bye_11.pcapng`](packet-analysis/02_answer_bye_11.pcapng) | Complete call setup, RTP audio, and `BYE` | `INVITE` → `100 Trying` → `183 Session Progress` / `180 Ringing` → `200 OK` → `ACK`; SDP negotiates `PCMU/8000` (G.711u); 4 bidirectional RTP streams (`0%` packet loss); `BYE` → `200 OK` ends both legs. |
| [`03_cancel_11.pcapng`](packet-analysis/03_cancel_11.pcapng) | Caller hangs up before receiver answers | Frames 6439–6446: `CANCEL` → `200 OK (CANCEL)` → `487 Request Terminated` → `ACK` on both legs (`CSeq 9202` and `10406`). |

### Observed SIP Methods & Response Codes

| SIP Message | Purpose in Lab Captures |
| :--- | :--- |
| `REGISTER` | Registers SIP endpoint (`0951000011`) with PBX B Registrar. |
| `401 Unauthorized` | Challenges initial `REGISTER` to request digest authentication. |
| `INVITE` | Initiates call session and carries SDP Offer (`c=`, `m=audio`, `a=rtpmap:0 PCMU/8000`). |
| `100 Trying` | Indicates the PBX/endpoint is processing the `INVITE`. |
| `183 Session Progress` | Signals early media / call progress on the `PBX B → PBX A` trunk leg. |
| `180 Ringing` | Indicates the destination MicroSIP endpoint is ringing. |
| `200 OK` | Confirms `REGISTER`, `INVITE` (with SDP Answer), `BYE`, or `CANCEL` (distinguished by `CSeq` method). |
| `ACK` | Acknowledges final response (`200 OK` or `487 Request Terminated`) to `INVITE`. |
| `BYE` | Terminates an established call session (`CSeq` increments from `INVITE`). |
| `CANCEL` | Cancels a pending `INVITE` before `200 OK` (shares the same `CSeq` number as `INVITE`). |
| `487 Request Terminated` | Final response confirming the `INVITE` transaction was terminated by `CANCEL`. |

### Observed RTP Streams (`02_answer_bye_11.pcapng`)

| RTP Stream (`Src → Dst`) | Packets | Packet Loss | Mean Jitter (ms) | Max Jitter (ms) |
| :--- | :---: | :---: | :---: | :---: |
| `192.168.56.20:18548 → 192.168.56.10:13362` | 3,087 | 0 (0%) | 0.203 | 0.994 |
| `192.168.56.10:13362 → 192.168.56.20:18548` | 3,074 | 0 (0%) | 10.404 | 16.203 |
| `192.168.56.1:4000 → 192.168.56.20:11140` | 1,413 | 0 (0%) | 0.268 | 0.520 |
| `192.168.56.20:11140 → 192.168.56.1:4000` | 1,381 | 0 (0%) | 11.102 | 16.272 |

---

## 📁 Repository Structure

```text
asterisk-ip-pbx-project/
│
├── README.md
├── .gitignore
├── 23520729_DuongGiaKhiem_23520450_DoThaiHau_23520806_TranNguyenTrungKien_ASS2.pdf
│
├── architecture/
│   ├── network-topology.drawio
│   └── network-topology.png
│
├── asset/
│   └── lab2.docx
│
├── configuration/
│   ├── dialplan/
│   ├── extensions/
│   ├── sip/
│   └── voicemail/
│
├── docs/
│
├── packet-analysis/
│   ├── 01_register_11.pcapng
│   ├── 02_answer_bye_11.pcapng
│   └── 03_cancel_11.pcapng
│
└── screenshots/
    ├── 01-infrastructure/
    ├── 02-pbx-configuration/
    ├── 03-softphone/
    ├── 04-functional-testing/
    └── 05-wireshark/
```

---

## 📚 Academic Information

| Attribute | Details |
| :--- | :--- |
| **Project Name** | Asterisk-Based IP-PBX System Deployment & Configuration |
| **Course** | NT536.R11 – Multimedia Communication Technology |
| **Instructor** | Đỗ Thị Hương Lan |
| **Group** | Group 11 |
| **Members** | Dương Gia Khiêm (`23520729`) · Trần Nguyễn Trung Kiên (`23520806`)  · Đỗ Thái Hậu (`23520450`) |
| **Institution** | University of Information Technology (UIT) – VNU-HCM |
| **PBX Platform** | FreePBX 16.0.33 / Asterisk 18.16.0 (Sangoma 7) |

---

## ⚠️ Disclaimer

This project was developed for academic and educational purposes as part of the NT536.R11 course at the University of Information Technology (UIT), VNU-HCM. All external phone numbers (`0951000011`, `0952014311`) are simulated in a local virtualized lab environment and are not connected to the public PSTN.
