# ⚙️ PBX Configuration & Call Routing Guide

This document details the FreePBX 16 / Asterisk 18 configuration implemented on **PBX A** (`192.168.56.10`) and **PBX B** (`192.168.56.20`). Exported configuration files are stored in [`../configuration/`](../configuration/).

---

## 1. Extensions Configuration

### PBX A (`pbx-company-11`) – Internal Extensions
Configured under **Applications → Extensions**:

| Department / Role | Extension | Display Name | Protocol | Softphone Client |
| :--- | :--- | :--- | :--- | :--- |
| Giám đốc (Director) | `5115` | `GiamDoc` | `IAX2` | Zoiper 5 |
| Nhân sự (HR) | `6116` | `NhanSu` | `PJSIP` | MicroSIP 3.21.6 |
| Kỹ thuật (Tech 1) | `7111` | `KyThuat1` | `IAX2` | Zoiper 5 |
| Kỹ thuật (Tech 2) | `7112` | `KyThuat2` | `PJSIP` | MicroSIP 3.21.6 |
| Bán hàng (Sales 1) | `8110` | `KinhDoanh1` | `PJSIP` | MicroSIP 3.21.6 |
| Bán hàng (Sales 2) | `8116` | `KinhDoanh2` | `IAX2` | Zoiper 5 |
| Bán hàng (Sales 3) | `8118` | `KinhDoanh3` | `PJSIP` | MicroSIP 3.21.6 |

### PBX B (`pbx-outside-11`) – Simulated External Extension

| Role | Extension | Display Name | Protocol | Softphone Client |
| :--- | :--- | :--- | :--- | :--- |
| External Subscriber | `0951000011` | `KhachNgoai11` | `PJSIP` | MicroSIP 3.21.6 |

---

## 2. SIP Settings & Inter-PBX PJSIP Trunks

Under **Settings → Asterisk SIP Settings**, configure **Local Networks** as `192.168.56.0 / 255.255.255.0` (`192.168.56.0/24`) and RTP port range `10000–20000`.

Both servers connect via IP-based PJSIP trunks under **Connectivity → Trunks**:

| Parameter | PBX A → PBX B | PBX B → PBX A |
| :--- | :--- | :--- |
| **Trunk Name** | `TO_OUTSIDE_11` | `TO_COMPANY_11` |
| **SIP Server / Port** | `192.168.56.20:5060` | `192.168.56.10:5060` |
| **Match (Permit)** | `192.168.56.20/32` | `192.168.56.10/32` |
| **Transport** | `0.0.0.0-udp` | `0.0.0.0-udp` |
| **Authentication** | `None` | `None` |
| **Registration** | `None` | `None` |
| **Context** | `from-pstn` | `from-pstn` |
| **Direct Media** | `No` | `No` |

---

## 3. Call Routing (Outbound & Inbound Routes)

### Outbound Calling (PBX A → PBX B)
1. **PBX A – Outbound Route (`OUT_EXTERNAL_11`):**
   - **Dial Pattern:** Prefix `9` + Match Pattern `0951000011`
   - **Trunk Sequence:** `TO_OUTSIDE_11`
   - When an internal user dials `90951000011`, PBX A strips the prefix `9` and forwards `0951000011` over `TO_OUTSIDE_11` to PBX B.
2. **PBX B – Inbound Route (`IN_EXTERNAL_11`):**
   - **DID Number:** `0951000011`
   - **Destination:** `Extensions → 0951000011 KhachNgoai11`

### Inbound Calling (PBX B → PBX A IVR)
1. **PBX B – Outbound Route (`OUT_COMPANY_11`):**
   - **Dial Pattern:** Match Pattern `0952014311`
   - **Trunk Sequence:** `TO_COMPANY_11`
2. **PBX A – Inbound Route (`DID_ABC_11`):**
   - **DID Number:** `0952014311`
   - **Destination:** `IVR → IVR_ABC_11`

---

## 4. Ring Groups, Announcements & IVR (PBX A)

### System Recordings & Announcements
Configured under **Admin → System Recordings** and **Applications → Announcements**:

| Announcement | Recording | Destination after Playback |
| :--- | :--- | :--- |
| `SalesBusy11` | `sales_busy_11` | Voicemail `8110 KinhDoanh1 (No Message)` |
| `DirectorThanks11` | `director_thanks_11` | Voicemail `5115 GiamDoc (No Message)` |
| `TechBusy11` | `tech_busy_11` | Ring Group `7110 KyThuat11` |

### Ring Groups
Configured under **Applications → Ring Groups**:

| Ring Group | Description | Members | Strategy | Ring Time | Destination if No Answer |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `8119` | `BanHang11` | `8110`, `8116`, `8118` | `ringall` | 15s | Announcement `SalesBusy11` |
| `7110` | `KyThuat11` | `7111`, `7112` | `hunt` | 15s | Announcement `TechBusy11` |

### IVR (`IVR_ABC_11`)
- **Announcement:** `abc_welcome_11`
- **DTMF Entries:**
  - `1` → Ring Group `8119 BanHang11`
  - `2` → Ring Group `7110 KyThuat11`
  - `3` → Extension `6116 NhanSu`
  - `4` → Announcement `DirectorThanks11` (leads to Voicemail `5115`)
  - `5` → Replay `IVR_ABC_11`

---

## 5. Conference Bridge & Voicemail (PBX A)

### Conference Bridge (`4114`)
Configured under **Applications → Conferences**:
- **Conference Number:** `4114` (`HopCongTy11`)
- **User PIN:** `654321` · **Admin PIN:** `123456`
- **Verify active participants:**
  ```bash
  asterisk -rx "confbridge list"
  asterisk -rx "confbridge list 4114"
  ```

### Voicemail & Feature Codes
- Enabled Voicemail per extension (e.g., `5115` with password `115511`, `8110` with password `118110`).
- **Feature Codes (Admin → Feature Codes):**
  - `500` — Dial Voicemail (check mailbox)
  - `*97` — My Voicemail
  - `*<ext>` (e.g., `*5115`) — Direct Dial to an extension's voicemail

Reference screenshots: [`../screenshots/02-pbx-configuration/`](../screenshots/02-pbx-configuration/).
