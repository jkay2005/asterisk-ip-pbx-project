# 🧪 Functional Testing & Wireshark Protocol Analysis

This document summarizes the functional validation tests and the Wireshark packet-level analysis of **SIP**, **SDP**, and **RTP** traffic captured on `VMnet2` (`192.168.56.0/24`).

---

## 1. Functional Test Scenarios

All scenarios were executed using **Zoiper 5** (`5115`, `7111`, `8116`), **MicroSIP 3.21.6** (`6116`, `7112`, `8110`, `8118`, `0951000011`), and Asterisk CLI checks.

| Test Case | Procedure | Expected Result | Status |
| :--- | :--- | :--- | :--- |
| **Endpoint & Trunk Registration** | Register PJSIP & IAX2 clients; run `pjsip show contacts` and `iax2 show peers` | PJSIP contacts & trunks show `Avail`; IAX2 `5115` shows `OK` | ✅ Passed |
| **Internal Calling** | Call between `6116` (MicroSIP) and `5115` (Zoiper) in both directions | Ringing, two-way audio, and hangup succeed | ✅ Passed |
| **Inter-PBX Outbound Call** | `5115` dials `90951000011` via `TO_OUTSIDE_11` | `0951000011` rings, answers, exchanges audio, and terminates cleanly | ✅ Passed |
| **Inter-PBX Inbound & IVR** | `0951000011` dials `0952014311` via `TO_COMPANY_11` | `IVR_ABC_11` plays greeting; DTMF `1`–`5` route as configured | ✅ Passed |
| **Ring Groups** | Dial into Sales (`8119`, `ringall`) and Tech (`7110`, `hunt`) | Extensions ring according to strategy; fallback announcement triggers on no answer | ✅ Passed |
| **Conference Bridge** | Join `4114` with User/Admin PINs (`5115`, `6116`, `7112`, `8118`) | `confbridge list 4114` lists all active channels | ✅ Passed |
| **Voicemail** | Leave a message via IVR option `4` or `*5115`; retrieve via `500` | Voicemail recorded and retrieved successfully | ✅ Passed |
| **Call Cancellation** | `5115` dials `90951000011` and hangs up before `0951000011` answers | `CANCEL` / `487 Request Terminated` terminates the pending `INVITE` | ✅ Passed |

Reference screenshots: [`../screenshots/04-functional-testing/`](../screenshots/04-functional-testing/).

---

## 2. Wireshark Capture Setup

- **Capture Interface:** `VMware Network Adapter VMnet2`
- **Capture Filter:** `net 192.168.56.0`
- **Capture Files ([`../packet-analysis/`](../packet-analysis/)):**
  1. `01_register_11.pcapng` — SIP registration of `0951000011` on PBX B
  2. `02_answer_bye_11.pcapng` — Successful call setup, RTP audio, and `BYE` termination
  3. `03_cancel_11.pcapng` — Pre-answer call cancellation (`CANCEL` / `487`)

---

## 3. SIP Message Structure

Every SIP message consists of a **Start-Line** (`Request-Line` or `Status-Line`), **Message Headers**, a blank line, and an optional **Message Body** (typically SDP).

Example from `02_answer_bye_11.pcapng` (`PBX A → PBX B`, **Frame 27** `INVITE`):
- **Request-Line:** `INVITE sip:0951000011@192.168.56.20:5060 SIP/2.0`
- **Via:** `SIP/2.0/UDP 192.168.56.10:5060;rport;branch=...`
- **From / To:** `From: "GiamDoc" <sip:5115@10.0.0.138>;tag=...` · `To: <sip:0951000011@192.168.56.20>`
- **Call-ID:** `428caa59-19e6-44a5-994f-0fd1312d8dfd`
- **CSeq:** `26329 INVITE`
- **Contact:** `<sip:asterisk@192.168.56.10:5060>`
- **Content-Type:** `application/sdp` (`Content-Length: 339`)

> **Tip:** Because `200 OK` is used as a success response for multiple methods (`REGISTER`, `INVITE`, `BYE`, `CANCEL`), always inspect `CSeq` (e.g., `26329 INVITE` vs `26330 BYE`) to match each response to its request.

---

## 4. Packet Analysis by Scenario

### 4.1. SIP Registration (`01_register_11.pcapng`, Frames 24–27)

MicroSIP `0951000011` (`192.168.56.1:49770`) registers with PBX B (`192.168.56.20:5060`):

| Frame | Direction | Message | Details |
| :---: | :--- | :--- | :--- |
| `24` | `192.168.56.1 → 192.168.56.20` | `REGISTER` | Initial registration request (`CSeq: 17914 REGISTER`, `Expires: 300`) |
| `25` | `192.168.56.20 → 192.168.56.1` | `401 Unauthorized` | Digest authentication challenge (`CSeq: 17914 REGISTER`) |
| `26` | `192.168.56.1 → 192.168.56.20` | `REGISTER` | Re-sent with `Authorization` header (`CSeq: 17915 REGISTER`) |
| `27` | `192.168.56.20 → 192.168.56.1` | `200 OK` | Registration confirmed (`CSeq: 17915 REGISTER`, `Contact` `expires=299`) |

---

### 4.2. Call Setup & Termination (`02_answer_bye_11.pcapng`)

Caller `5115` (Zoiper, IAX2) dials `90951000011` → `PBX A` → `PBX B` → `0951000011` (MicroSIP). Because `5115 – PBX A` uses IAX2, SIP signaling appears on two legs with distinct `Call-ID`s (Asterisk operating as a **B2BUA**):
- **Leg 1 (`PBX A – PBX B`):** `Call-ID: 428caa59-19e6-44a5-994f-0fd1312d8dfd`
- **Leg 2 (`PBX B – MicroSIP`):** `Call-ID: 6fd466f0-5705-49cc-a85a-ff6b598b40a8`

| Event | Leg 1 (`PBX A – PBX B`) | Leg 2 (`PBX B – MicroSIP`) |
| :--- | :--- | :--- |
| `INVITE` | `PBX A → PBX B` (Frame 27) | `PBX B → MicroSIP` (Frame 4111) |
| `100 Trying` | `PBX B → PBX A` (Frame 28) | `MicroSIP → PBX B` (Frame 4114) |
| `183 Session Progress` | `PBX B → PBX A` (Frames 69, 72, 4116) | — |
| `180 Ringing` | — | `MicroSIP → PBX B` (Frame 4115) |
| `200 OK (INVITE)` | `PBX B → PBX A` (Frame 6964) | `MicroSIP → PBX B` (Frame 6961) |
| `ACK` | `PBX A → PBX B` (Frame 6965) | `PBX B → MicroSIP` (Frame 6962) |
| `BYE` | `PBX A → PBX B` (Frame 15395, `CSeq 26330`) | `PBX B → MicroSIP` (Frame 15412, `CSeq 622`) |
| `200 OK (BYE)` | `PBX B → PBX A` (Frame 15397) | `MicroSIP → PBX B` (Frame 15413) |

---

### 4.3. SDP Negotiation & RTP Media Streams (`02_answer_bye_11.pcapng`)

#### SDP Offer / Answer Summary
- **Codec Negotiated:** `PCMU/8000` (Payload Type `0`, G.711u), bidirectional (`a=sendrecv`).

| Frame / Leg | `c=` (Media IP) | `m=audio` Port | Role |
| :--- | :--- | :---: | :--- |
| `27` / `PBX A → PBX B` | `192.168.56.10` | `13362` | SDP Offer |
| `6964` / `PBX B → PBX A` | `192.168.56.20` | `18548` | SDP Answer |
| `4111` / `PBX B → MicroSIP` | `192.168.56.20` | `11140` | SDP Offer |
| `6961` / `MicroSIP → PBX B` | `192.168.1.168` *(NAT/local IP)* | `4000` | SDP Answer |

#### Observed RTP Streams (Wireshark RTP Stream Analysis)

| RTP Stream (`Src → Dst`) | Packets | Lost | Mean Jitter (ms) | Max Jitter (ms) |
| :--- | :---: | :---: | :---: | :---: |
| `192.168.56.20:18548 → 192.168.56.10:13362` | 3,087 | 0 (0%) | 0.203 | 0.994 |
| `192.168.56.10:13362 → 192.168.56.20:18548` | 3,074 | 0 (0%) | 10.404 | 16.203 |
| `192.168.56.1:4000 → 192.168.56.20:11140` | 1,413 | 0 (0%) | 0.268 | 0.520 |
| `192.168.56.20:11140 → 192.168.56.1:4000` | 1,381 | 0 (0%) | 11.102 | 16.272 |

All four RTP streams achieved **0% packet loss**. Notice that in Frame 6961, MicroSIP advertised `192.168.1.168` in SDP `c=`, while actual RTP packets traveled over `192.168.56.1:4000` on `VMnet2`.

---

### 4.4. Call Cancellation (`03_cancel_11.pcapng`, Frames 6439–6446)

When `5115` hangs up before `0951000011` answers, the pending `INVITE` is terminated with `CANCEL` (sharing the same `CSeq` number as the `INVITE` on each leg):

| Message | Leg 1 (`PBX A – PBX B`, `CSeq 9202`) | Leg 2 (`PBX B – MicroSIP`, `CSeq 10406`) |
| :--- | :--- | :--- |
| `CANCEL` | Frame `6439` (`9202 CANCEL`) | Frame `6443` (`10406 CANCEL`) |
| `200 OK (CANCEL)` | Frame `6440` (`9202 CANCEL`) | Frame `6444` (`10406 CANCEL`) |
| `487 Request Terminated` | Frame `6441` (`9202 INVITE`) | Frame `6445` (`10406 INVITE`) |
| `ACK` | Frame `6442` (`9202 ACK`) | Frame `6446` (`10406 ACK`) |
