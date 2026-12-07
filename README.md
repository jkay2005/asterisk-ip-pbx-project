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

This repository documents the design, deployment, configuration, functional testing, and protocol-level traffic analysis of an **IP-PBX (Internet Protocol Private Branch Exchange) telephony system** built with **FreePBX 16.0.33** and **Asterisk 18.16.0** (Sangoma 7) in a VMware Workstation virtualized environment.

The project implements a two-PBX VoIP infrastructure simulating an enterprise phone system (`PBX A`) connected to an external carrier/partner PBX (`PBX B`), supporting internal communication (PJSIP & IAX2), inter-PBX trunking, inbound/outbound routing, Ring Groups, Conference Bridge, IVR, voicemail, and SIP/SDP/RTP packet analysis with **Wireshark**.

> **Note:** This `README.md` provides a high-level overview of the project. Detailed step-by-step guides, configuration breakdowns, and protocol analysis will be maintained in [`docs/`](docs/).

---

## ✨ Key Features & Capabilities

* **Dual IP-PBX Infrastructure:** Two independent FreePBX 16 / Asterisk 18 virtual machines (`pbx-company-11` and `pbx-outside-11`) interconnected via a VMware Host-only network (`VMnet2`).
* **Multi-Protocol Extensions:** Internal extensions configured with **PJSIP** and **IAX2**, registered on **MicroSIP 3.21.6** and **Zoiper 5**.
* **Inter-PBX PJSIP Trunking:** IP-based PJSIP trunks (`TO_OUTSIDE_11` and `TO_COMPANY_11`) linking `PBX A` and `PBX B` over UDP port `5060`.
* **Call Routing, Ring Groups & Conference:** Outbound prefix dialing (`9`), inbound DID routing, department Ring Groups, and a multi-party Conference Bridge.
* **IVR & Voicemail:** Automated company greetings with DTMF menu navigation, department announcements, and per-extension voicemail boxes.
* **VoIP Traffic Analysis:** Wireshark packet captures covering SIP registration, call setup (B2BUA), RTP audio transport, call termination (`BYE`), and call cancellation (`CANCEL` / `487`).

---

## 🏗️ System Architecture & Network Topology

The lab runs two FreePBX virtual machines on VMware Workstation using `eth1` (Host-only `VMnet2: 192.168.56.0/24`) for VoIP traffic and `eth0` (NAT) for management. Softphone clients and Wireshark run on the Windows host (`192.168.56.1`).

### Infrastructure Components

| Component | Hostname / Endpoint | IP Address | Role |
| :--- | :--- | :--- | :--- |
| **PBX A** | `pbx-company-11` | `192.168.56.10/24` | Company IP-PBX (FreePBX 16.0.33 / Asterisk 18.16.0) |
| **PBX B** | `pbx-outside-11` | `192.168.56.20/24` | Simulated external IP-PBX (FreePBX 16.0.33 / Asterisk 18.16.0) |
| **Windows Host** | `VMnet2` Adapter | `192.168.56.1` | Hosts MicroSIP 3.21.6, Zoiper 5, and Wireshark |
| **Virtual Network** | `VMnet2` (Host-only) | `192.168.56.0/24` | Connects PBX A, PBX B, and softphone endpoints |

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
| **Network Analysis** | Wireshark |

---

## ⚙️ Configuration, Testing & Analysis Summary

* **PBX Configuration ([`configuration/`](configuration/)):** Exported Asterisk/FreePBX configuration files organized separately for `PBX_A` and `PBX_B` across `sip/`, `extensions/`, `dialplan/`, and `voicemail/`.
* **Functional Testing ([`screenshots/`](screenshots/)):** Visual evidence of VM setup, PBX configuration, softphone registration, internal/inter-PBX calls, IVR, Ring Groups, Conference, Voicemail, and CLI checks (`pjsip show contacts`, `iax2 show peers`, `confbridge list`).
* **Packet Captures ([`packet-analysis/`](packet-analysis/)):**
  * [`01_register_11.pcapng`](packet-analysis/01_register_11.pcapng) — SIP endpoint registration (`REGISTER` → `401 Unauthorized` → `REGISTER` → `200 OK`).
  * [`02_answer_bye_11.pcapng`](packet-analysis/02_answer_bye_11.pcapng) — End-to-end call establishment (`INVITE` → `100`/`183`/`180` → `200 OK` → `ACK`), SDP/RTP media exchange, and termination (`BYE` → `200 OK`).
  * [`03_cancel_11.pcapng`](packet-analysis/03_cancel_11.pcapng) — Pre-answer call cancellation (`CANCEL` → `200 OK` → `487 Request Terminated` → `ACK`).
* **Detailed Documentation ([`docs/`](docs/)):**
  * [`deployment-guide.md`](docs/deployment-guide.md) — VMware networking, FreePBX installation, cloning, and softphone setup.
  * [`configuration-guide.md`](docs/configuration-guide.md) — Extensions, PJSIP trunks, dialplan routes, Ring Groups, IVR, Conference, and Voicemail.
  * [`packet-analysis-and-testing.md`](docs/packet-analysis-and-testing.md) — Functional test results and Wireshark SIP/SDP/RTP protocol analysis.

---

## 📁 Repository Structure

```text
asterisk-ip-pbx-project/
│
├── README.md
├── .gitignore
│
├── architecture/
│   ├── network-topology.drawio
│   └── network-topology.png
│
├── configuration/
│   ├── dialplan/
│   │   ├── PBX_A/
│   │   └── PBX_B/
│   ├── extensions/
│   │   ├── PBX_A/
│   │   └── PBX_B/
│   ├── sip/
│   │   ├── PBX_A/
│   │   └── PBX_B/
│   └── voicemail/
│       ├── PBX_A/
│       └── PBX_B/
│
├── docs/
│   ├── deployment-guide.md
│   ├── configuration-guide.md
│   └── packet-analysis-and-testing.md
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
| **Instructor** | ThS. Đỗ Thị Hương Lan |
| **Group** | Group 11 |
<<<<<<< HEAD
| **Members** | Dương Gia Khiêm (`23520729`) · Trần Nguyễn Trung Kiên (`23520806`)  · Đỗ Thái Hậu (`23520450`) |
=======
| **Members** | Dương Gia Khiêm  · Trần Nguyễn Trung Kiên ·  Đỗ Thái Hậu |
>>>>>>> c418534 (docs: add deployment, configuration, and packet analysis guides with screenshots)
| **Institution** | University of Information Technology (UIT) – VNU-HCM |
| **PBX Platform** | FreePBX 16.0.33 / Asterisk 18.16.0 (Sangoma 7) |

---

## ⚠️ Disclaimer

This project was developed for academic and educational purposes as part of the NT536.R11 course at the University of Information Technology (UIT), VNU-HCM. All external phone numbers and endpoints are simulated in a local virtualized lab environment and are not connected to the public PSTN.
