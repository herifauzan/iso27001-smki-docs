# PANDUAN LENGKAP & CHECKLIST IMPLEMENTASI ISO/IEC 27001:2022 (VERSI 2.0)
## Ekosistem Keamanan Terpadu Microsoft 365 E3 + Microsoft Defender Suite, Intune & Microsoft Azure
### PT ECOMINDO SARANA CIPTA

---

| Atribut Dokumen | Detail |
|---|---|
| **Kode Dokumen** | `SMKI-08-GUI-02` |
| **Versi** | `2.0` (Revisi Lisensi: Microsoft 365 E3 + Microsoft Defender Suite & Azure) |
| **Tanggal Efektif** | `03 Desember 2026` |
| **Pemilik Dokumen** | Information Security Manager (`Heri Fauzan`) & IT Operations |
| **Dokumen Acuan** | `GOV-POL-TK3I`, `PROC-01` s.d. `PROC-09`, `SOA-IS-01`, `STD-SoD-01`, dan Hasil Gap Assessment `SMKI-00-FRM-4` (18 November 2026) |
| **Klasifikasi** | `INTERNAL` |

---

## 1. PENDAHULUAN & RUANG LINGKUP (SCOPE)

Dokumen **Versi 2.0** ini memperluas panduan implementasi teknis sebelumnya (*Endpoint Intune & Defender v1.0*) agar mencakup **seluruh perangkat keamanan (*security tools*) yang tersedia pada langganan Microsoft 365 E3 + Microsoft Defender Suite dan Microsoft Azure** di lingkungan **PT Ecomindo Sarana Cipta**.

Penyusunan Versi 2.0 ini secara khusus dirancang untuk **menutup temuan kesenjangan (*gap*) pada `SMKI-00-FRM-4` (18 November 2026)** dengan mengotomatiskan kontrol keamanan pada seluruh lapisan arsitektur *cloud-native* dan kerja jarak jauh (*100% Work From Home / WFH*) maupun kantor operasional (*Gran Rubina Business Park, Jakarta*):

### 1.1 Inventarisasi Security Tools Berlisensi (M365 E3 + Defender Suite & Azure)

| No | Layanan / Tool pada Langganan | Sumber Lisensi | Fungsi Utama Keamanan | Domain ISO 27001:2022 Terkait |
|---:|---|---|---|---|
| 1 | **Microsoft Entra ID Premium P2** *(Azure AD Premium P2)* | **Defender Suite** | Identity Protection (deteksi *Password Spray* & *impossible travel*), Conditional Access berbasis risiko, **PIM** (*Privileged Identity Management* / JIT), *Access Reviews*, MFA wajib. | A.5.15, A.5.16, A.5.17, A.5.18, A.8.2, A.8.5 |
| 2 | **Microsoft 365 Defender (Defender XDR)** | **Defender Suite** | Konsol XDR terpadu untuk korelasi insiden lintas endpoint, identitas, email, dan aplikasi cloud; *Automated Investigation & Response* (AIR); *Threat Analytics*. | A.5.7, A.5.24–A.5.27, A.8.16 |
| 3 | **Windows Defender ATP / Defender for Endpoint (P2)** | **Defender Suite** | EDR, Next-Gen Antivirus, *Attack Surface Reduction* (ASR), *Tamper Protection*, *Web Content Filtering*, dan *Defender Vulnerability Management* (TVM). | A.8.1, A.8.7, A.8.8, A.8.23 |
| 4 | **Microsoft Intune (Plan 1 MDM/MAM)** | **M365 E3** | Manajemen laptop Windows 10/11 & macOS (Autopilot/Company Portal), enkripsi BitLocker/FileVault AES-256, blokir USB, Windows LAPS, *Update Rings*, *Remote Wipe*. | A.5.9, A.5.11, A.6.7, A.7.7–A.7.10, A.8.1, A.8.9, A.8.24 |
| 5 | **Microsoft Defender for Office 365 (Plan 1 & Plan 2 + SafeDocs)** | **Defender Suite** | *Safe Links*, *Safe Attachments*, proteksi anti-phishing/anti-spoofing email & Teams, **SafeDocs** (Protected View scanning), dan **Attack Simulation Training** (simulasi phishing). | Klausul 7.3, A.6.3, A.8.7, A.8.23 |
| 6 | **Microsoft Defender for Identity** | **Defender Suite** | Deteksi serangan identitas, *brute-force/password spray*, *lateral movement*, dan eskalasi privilese secara *real-time*. | A.8.2, A.8.5, A.8.16 |
| 7 | **Microsoft Defender for Cloud Apps (CASB)** | **Defender Suite** | *Shadow IT discovery*, tata kelola aplikasi OAuth pihak ketiga, kontrol sesi browser (*Conditional Access App Control*), dan integrasi kebijakan aplikasi cloud. | A.5.23, A.8.3, A.8.12 |
| 8 | **Microsoft Defender for IoT (Enterprise IoT Security)** | **Defender Suite** | Pemantauan keamanan dan inventarisasi perangkat jaringan/IoT di kantor Gran Rubina (router, switch, access point, CCTV IP, printer). | A.7.1–A.7.4, A.8.20 |
| 9 | **Microsoft Purview (Fitur E3: Manual Labels, Basic DLP, eDiscovery Standard)** | **M365 E3** | *Manual Sensitivity Labels* (`Public`, `Internal`, `Confidential`, `Restricted`), **Basic DLP** (Exchange, SharePoint, OneDrive), *Manual Retention Labels*, dan **eDiscovery Standard**. *(Catatan: Auto-labeling, Endpoint DLP, & Teams DLP memerlukan add-on Purview Suite).* | A.5.12, A.5.13, A.5.14, A.5.28, A.5.34, A.8.11, A.8.12 |
| 10 | **Microsoft 365 Audit Standard** | **M365 E3** | *Unified Audit Log* terpusat untuk M365, Entra ID, SharePoint, OneDrive, dan Exchange dengan retensi bawaan **180 hari** (diekspor ke Azure Log Analytics untuk retensi ≥ 2 tahun). | Klausul 7.5.3, A.5.28, A.5.33, A.8.15 |
| 11 | **Microsoft Azure Security & Governance Stack** | **Azure (Pay-As-You-Go)** | **Defender for Cloud** (CSPM), **Azure Monitor / Log Analytics / Sentinel** (kapasitas & retensi log >180 hari), **Azure Update Manager**, **Azure Backup**, **Azure Key Vault**, **VNet/NSG**, dan **Azure DevOps**. | A.5.3, A.8.4, A.8.6, A.8.13, A.8.14, A.8.17, A.8.20–A.8.22, A.8.25–A.8.32 |

> [!NOTE]
> Item **"Do Not Use - Defender Threat Intelligence"** pada daftar lisensi M365 merupakan *legacy SKU placeholder* dari Microsoft. Fitur *Threat Intelligence* dan *Threat Analytics* secara aktif diakses langsung melalui portal **Microsoft 365 Defender (`security.microsoft.com` > Threat intelligence / Threat analytics)**.

---

## 2. MATRIKS PENUTUPAN GAP `SMKI-00-FRM-4` DENGAN TOOLS AZURE & M365 E3 + DEFENDER SUITE

Tabel berikut memetakan secara langsung **temuan gap utama dari `SMKI-00-FRM-4` (18 November 2026)** ke solusi teknis yang diaktifkan menggunakan langganan **M365 E3 + Defender Suite** dan **Azure**:

| Referensi Gap (`SMKI-00-FRM-4`) | Ringkasan Kesenjangan pada Gap Assessment | Solusi Teknis di M365 E3 + Defender Suite & Azure | Bukti Audit (*Evidence*) yang Dihasilkan |
|---|---|---|---|
| **Klausul 5.2 & 7.5.3** | Belum ada bukti distribusi TK3I via M365 & pengendalian versi/retensi dokumen | **SharePoint Online + M365 Audit Standard (180 hari) + Purview Manual Retention Labels (E3)** | Log akses/baca dokumen kebijakan di Audit Log; kebijakan retensi manual 5 tahun di SharePoint. |
| **Klausul 7.3 & A.6.3** | Belum ada bukti pelaksanaan pelatihan awareness & simulasi phishing | **Defender for Office 365 Plan 2 — Attack Simulation Training (Defender Suite)** + MS Teams/Forms | Laporan kampanye simulasi phishing bulanan/kuartalan (*click rate* & penyelesaian modul). |
| **Klausul 9.1** | Belum ada hasil pengukuran 10 KPI periode pertama | **Microsoft Secure Score + Intune Compliance (E3) + Defender TVM + Azure Monitor** | Ekspor bulanan/kuartalan Secure Score, Exposure Score (<30), MFA %, dan Patching SLA %. |
| **A.5.3 & A.8.2** | SoD belum tervalidasi sistem; akun privileged belum menggunakan PIM/JIT | **Entra ID P2 (PIM — Defender Suite) + Azure DevOps Branch Policy** | Log aktivasi JIT admin (PIM) dengan *approval* & alasan; *branch policy* min. 1 reviewer. |
| **A.5.7** | Sumber intelijen ancaman & frekuensi reviu belum ditetapkan formal | **Microsoft 365 Defender Threat Analytics (Defender Suite) + MSRC/BSSN Feed** | Laporan *Threat Analytics* mingguan di Defender Portal & tindak lanjut kerentanan. |
| **A.5.12 & A.5.13** | Belum ada *sensitivity label* default di M365 | **Microsoft Purview Manual Sensitivity Labels (E3)** *(Auto-labeling memerlukan add-on Purview Suite)* | Konfigurasi 4 label (`Public`, `Internal`, `Confidential`, `Restricted`) tersedia di Word/Excel/Teams/SharePoint. |
| **A.5.18** | Reviu hak akses berkala belum memiliki log otomatis | **Entra ID P2 Access Reviews (Defender Suite)** | Laporan hasil *Access Review* kuartalan untuk grup admin, Azure, dan SharePoint klien. |
| **A.5.23 & A.8.3** | Register layanan cloud & kontrol Shadow IT / pembatasan sharing M365 | **Defender for Cloud Apps (CASB — Defender Suite) + SharePoint External Sharing Policy (E3)** | Dashboard *Cloud Discovery* (Shadow IT), kebijakan OAuth app, dan blokir *anonymous sharing*. |
| **A.5.24 – A.5.28** | Belum ada bukti triase insiden otomatis & prosedur bukti digital (*chain of custody*) | **Microsoft 365 Defender XDR (Defender Suite) + eDiscovery Standard & M365 Audit (E3)** | Tiket insiden XDR, log *Audit Search* & ekspor kasus eDiscovery Standard dengan hash integritas. |
| **A.5.34 & A.8.12** | Pemetaan PII (UU PDP) & pencegahan kebocoran data (DLP) belum aktif penuh | **Microsoft Purview Basic DLP (E3: Exchange, SharePoint, OneDrive) + Intune USB Block** *(Endpoint/Teams DLP butuh add-on Purview Suite)* | Kebijakan DLP aktif di email/SharePoint/OneDrive mendeteksi NIK/NPWP/data finansial; USB block di Intune. |
| **A.8.6** | Belum ada pemantauan kapasitas TIK (Azure, M365, storage) | **Azure Monitor (Pay-As-You-Go) + M365 Admin Center Usage Reports (E3)** | Dashboard kapasitas CPU/RAM/Storage Azure & laporan utilisasi lisensi M365 bulanan. |
| **A.8.15 – A.8.17 & A.5.33** | Pengumpulan log terpusat, retensi 2 tahun, aturan alert, dan sinkronisasi jam (NTP) | **M365 Audit Standard (180 hari) diekspor ke Azure Log Analytics / Sentinel (retensi ≥ 2 th) + NTP** | Retensi log ≥ 2 tahun di Log Analytics, daftar *alert rules* aktif (Password Spray), dan konfigurasi NTP. |
| **A.8.18** | Belum ada kontrol penggunaan program utilitas *privileged* (PowerShell, script) | **Defender for Endpoint ASR Rules (Defender Suite) + AppLocker / WDAC via Intune (E3)** | Kebijakan ASR memblokir eksekusi script/PowerShell tidak tepercaya dan kredensial LSASS. |
| **A.8.23** | Pemfilteran web & proteksi URL berbahaya belum aktif merata | **MDE Web Content Filtering + Defender for Office 365 Safe Links (Defender Suite)** | Kebijakan `ECOMINDO-WEB-SECURITY-POLICY` & *Safe Links* aktif pada email/Teams. |

---

## 3. IMPLEMENTASI KEAMANAN IDENTITAS & AKSES (ENTRA ID P2 & DEFENDER FOR IDENTITY)

Menjawab ancaman utama pada `Risk_Assessment.xlsx` (`RSK-VSA-01`, `RSK-VSA-09`, `RSK-VSA-11`) serta insiden *Password Spray*:

### 3.1 Conditional Access & Identity Protection (Entra ID P2)
Masuk ke **Microsoft Entra admin center (`entra.microsoft.com`) > Protection > Conditional Access**:
1. **`CA-01-Require-MFA-All-Users`**: Wajib MFA (*Phishing-resistant* / Microsoft Authenticator *Number Matching*) untuk seluruh karyawan, kontraktor, dan tamu saat mengakses M365, Azure Portal, dan Azure DevOps.
2. **`CA-02-Block-Legacy-Auth`**: Blokir seluruh protokol autentikasi lama (*Legacy Authentication*: POP3, IMAP, SMTP Auth) yang sering dimanfaatkan serangan *Password Spray*.
3. **`CA-03-Require-Compliant-Device`**: Akses ke aplikasi korporat (M365, Git/Azure DevOps) wajib berasal dari perangkat berstatus **Compliant** di Microsoft Intune.
4. **`CA-04-Risk-Based-Protection` (Fitur P2)**:
   - *Sign-in Risk Policy*: Jika risiko *Medium/High* (mis. *Impossible Travel* atau IP anonim/Tor), wajib **MFA ulang** atau **Block**.
   - *User Risk Policy*: Jika risiko *High* (kredensial bocor/kompromi), **Wajib ganti password aman + MFA** sebelum akses diizinkan.

### 3.2 Privileged Identity Management (PIM) & Access Reviews (Entra ID P2 — A.8.2, A.5.3, A.5.18)
1. **Zero Standing Privilege**: Tidak ada admin yang memiliki hak *Global Administrator*, *Security Administrator*, atau *Azure Contributor* secara permanen (*Active*).
2. **Konfigurasi PIM**: Ubah seluruh assignment menjadi **Eligible** dengan durasi aktivasi maksimal **4–8 jam**, wajib menyertakan *Justification*, verifikasi MFA, dan *Approval* untuk peran kritis (*Segregation of Duties* sesuai `STD-SoD-01`).
3. **Access Reviews Kuartalan**: Jadwalkan *Access Review* otomatis setiap 3 bulan di Entra ID P2 untuk meninjau keanggotaan grup admin, akses repositori proyek klien, dan akun eksternal/tamu.

### 3.3 Microsoft Defender for Identity
- Aktifkan sensor dan korelasi di `security.microsoft.com` > **Settings > Identities** untuk memantau anomali autentikasi, eskalasi hak akses, dan pola *brute-force/password spray* secara terintegrasi dengan Defender XDR.

---

## 4. IMPLEMENTASI KEAMANAN ENDPOINT & WFH (INTUNE & DEFENDER FOR ENDPOINT P2)

Melanjutkan dan memperkuat standar endpoint untuk seluruh laptop **Windows 10/11** dan **macOS** karyawan WFH:

### 4.1 Checklist Kontrol Teknis Endpoint (Windows & macOS)

| ID | Kontrol Keamanan | Konfigurasi Wajib (Intune & Defender for Endpoint P2) | Kontrol ISO & Gap |
|---:|---|---|---|
| **CHK-01** | **Enrollment & Inventarisasi** | Windows Autopilot (baru) / Company Portal (eksisting); macOS ADE / Company Portal. Tersinkron ke `Inventory-AM-01`. | A.5.9, A.8.1 |
| **CHK-02** | **Full-Disk Encryption** | BitLocker `XTS-AES 256-bit` + TPM 2.0 + *Key Escrow* ke Entra ID; FileVault AES-256 + *Key Escrow* ke Intune. | A.8.24 |
| **CHK-03** | **NGAV & EDR (MDE P2)** | Defender Antivirus *Real-time ON*, *Cloud Protection High*, *PUA Block*, **Tamper Protection ON**, Sensor MDE *Active* (`SEC-POL-WIN-EDR-ONBOARDING`, `SEC-POL-WIN-DEFENDER-AV`, `SEC-POL-MAC-DEFENDER-AV`). | A.8.7, A.8.16 |
| **CHK-04** | **ASR Rules & Utilitas Privileged** | Minimal 8 ASR Rules mode **Block** (`SEC-POL-WIN-ASR-RULES`: blokir LSASS credential theft, Office child process, obfuscated scripts/PowerShell). | A.8.18 (Tutup Gap) |
| **CHK-05** | **Patch & Vulnerability (TVM)** | Windows Update Rings: Quality deferral 0–2 hari, deadline **7 hari**; macOS via **Declarative Device Management (DDM)** (`SEC-POL-MAC-DDM-SOFTWARE-UPDATE`, deadline 7–14 hari). Target *Exposure Score* **< 30**. | A.8.8 |
| **CHK-06** | **Screen Lock & Telekarya WFH** | *Inactivity timeout* maksimal **10 menit**; *Require password immediately*; koneksi via VPN + Wi-Fi WPA2/WPA3. | A.6.7, A.7.7, A.7.9 |
| **CHK-07** | **Least Privilege & LAPS** | Akun harian **Standard User**; admin lokal dikelola **Windows LAPS** (rotasi otomatis 30 hari ke Entra ID). | A.5.15, A.8.2 |
| **CHK-08** | **USB Media & Device Control** | Windows: Blokir *Write* / *Removable Storage* & matikan Autorun; macOS: **Media Management Disc Burning** (`SEC-POL-MAC-MEDIA-RESTRICTION`: *Burn Support = Off/Authenticate*) + MDE Device Control USB. | A.7.10 |
| **CHK-09** | **Web Content Filtering** | Blokir kategori *Phishing*, *Malicious*, *Adult*, *High-Liability*, *P2P/Torrent* via MDE Network Protection (`Network Filter` di macOS). | A.8.23 (Tutup Gap) |
| **CHK-10** | **Offboarding & Insiden** | *Isolate Device* (MDE) untuk insiden malware; *Remote Wipe / Retire* (Intune) + *Revoke Entra Session* saat terminasi. | A.5.11, A.6.5 |

### 4.2 Integrasi Intune-to-Defender Connector
Pastikan pada `security.microsoft.com` (**Settings > Endpoints > Advanced features**) toggle **Microsoft Intune connection = On**, dan di `intune.microsoft.com` (**Endpoint security > Microsoft Defender for Endpoint**) seluruh konektor Windows & macOS berstatus **On** serta **Enforce Endpoint Security Configurations = On**.

### 4.3 Standar Enrollment Laptop Eksisting (Company Portal App)
> [!NOTE]
> Karena lingkup audit ISO 27001 bersifat terbatas dan pengaturan *Mobility (MDM and WIP)* di Entra ID tidak perlu dibuka untuk seluruh organisasi, **Aplikasi Company Portal (Portal Perusahaan)** ditetapkan sebagai metode standar resmi pendaftaran seluruh laptop eksisting (Windows & macOS) dalam scope ISO.
- **Windows:** Pasang *Company Portal* dari Microsoft Store -> login `@ecomindo.com` -> *Set up / Register* -> verifikasi tombol **`Info`** dan **`Sync`** pada *Settings > Accounts > Access work or school* (alternatif jika Store diblokir: klik **`Enroll only in device management`**).
- **macOS:** Pastikan *Apple MDM Push Certificate* aktif -> pasang *Company Portal for macOS* -> install *Management Profile* di *System Settings > Privacy & Security > Profiles*.

### 4.4 Pembaruan OS macOS via Declarative Device Management (DDM)
> [!IMPORTANT]
> Menu lama *Legacy macOS update policies* telah **didepresiasi (*deprecated*)**. Pengelolaan update macOS wajib menggunakan **Settings Catalog > Declarative Device Management > Software Update** (`SEC-POL-MAC-DDM-SOFTWARE-UPDATE`):
- Atur **Target OS Version** dan **Target Date Time** (deadline instalasi paksa maksimal **7–14 hari** sesuai SLA `PROC-03`).
- *(Opsional)* Tambahkan *System Configuration > Restrictions > Enforced Software Update Major OS Deferred Install Delay* = `14` hari untuk uji kompatibilitas rilis mayor.

### 4.5 Pembatasan Media & USB pada macOS (`SEC-POL-MAC-MEDIA-RESTRICTION`)
- Buat *Settings Catalog (macOS)* -> kategori **Media Management Disc Burning** -> centang **Burn Support** dan atur ke **`Off`** (atau **`Authenticate`**).
- Untuk pembatasan *USB mass storage* (Read-Only / Block), gunakan kebijakan **Device Control di Defender for Endpoint (MDE)** via custom profile `.mobileconfig` (Disk Arbitration).

### 4.6 Standar Penamaan Policy & Izin Sistem macOS MDE
Gunakan penamaan policy terstandar di Intune agar konsisten dengan bukti audit:
- **Windows:** `SEC-POL-WIN-EDR-ONBOARDING`, `SEC-POL-WIN-DEFENDER-AV`, `SEC-POL-WIN-ASR-RULES`, `SEC-POL-WIN-BITLOCKER-AES256`.
- **macOS:** `SEC-POL-MAC-FILEVAULT-AES256`, `SEC-POL-MAC-DEFENDER-AV`, `SEC-POL-MAC-MDE-ONBOARDING`, dan **`SEC-POL-MAC-MDE-PERMISSIONS`** (*Settings Catalog* wajib sebelum onboarding MDE):
  - **System Extensions** (Team ID `UBF8T346G9`): `com.microsoft.wdav.epsext` (*Endpoint Security*) & `com.microsoft.wdav.netext` (*Network*).
  - **Privacy Preferences Policy Control (PPPC / Full Disk Access):** `com.microsoft.wdav` -> `SystemPolicyAllFiles` = `Allowed`.
  - **Network Filter (Web Protection):** Filter Name `Microsoft Defender Content Filter`, Filter Sockets `True`, Bundle ID `com.microsoft.wdav.netext`.

---

## 5. IMPLEMENTASI KEAMANAN EMAIL, KOLABORASI & AWARENESS (DEFENDER FOR O365 P1/P2 & SAFEDOCS)

Menutup gap **Klausul 7.3 & A.6.3** serta melindungi saluran komunikasi utama Microsoft 365:
1. **Safe Attachments & Safe Links (Defender for O365 P2)**:
   - Aktifkan *Safe Attachments* mode **Dynamic Delivery / Block** untuk Exchange Online, SharePoint, OneDrive, dan Microsoft Teams.
   - Aktifkan *Safe Links* pada email dan Microsoft Teams untuk pemindaian URL *real-time* saat diklik.
2. **Office 365 SafeDocs**:
   - Aktifkan SafeDocs di *Defender Portal > Settings > Email & collaboration > SafeDocs* agar file yang dibuka dalam *Protected View* dipindai oleh Microsoft Defender sebelum pengguna menekan *Enable Editing*.
3. **Anti-Phishing & Autentikasi Email**:
   - Pastikan **SPF, DKIM, dan DMARC** (`p=quarantine` / `p=reject`) aktif pada domain `@ecomindo.com` serta aktifkan *Impersonation Protection* untuk jajaran Direksi (CEO, COO, Finance, ISM).
4. **Attack Simulation Training (Simulasi Phishing — Menutup Gap Kl. 7.3 & A.6.3)**:
   - Masuk ke `security.microsoft.com` > **Attack simulation training**.
   - Jadwalkan simulasi phishing minimal **1x per kuartal** (skenario *Credential Harvest*, *Malware Attachment*, *Link in Attachment*).
   - Wajibkan pelatihan remedial otomatis bagi karyawan yang mengklik tautan simulasi, dan ekspor laporan partisipasi sebagai bukti audit `PROC-06`.

---

## 6. IMPLEMENTASI TATA KELOLA DATA, DLP & AUDIT FORENSIK (PURVIEW E3, AUDIT & CASB)

Menutup gap **A.5.12, A.5.13, A.5.23, A.5.28, A.5.33, A.5.34, dan A.8.12** sesuai kapabilitas **M365 E3 + Defender Suite**:

### 6.1 Sensitivity Labels & Data Classification (Microsoft Purview — Fitur E3: A.5.12, A.5.13)
Buka **Microsoft Purview portal (`purview.microsoft.com`) > Information Protection > Labels**:
1. Buat dan publikasikan 4 label klasifikasi resmi sesuai `GOV-POL-TK3I` & `PROC-04`:
   - `Public` (tanpa enkripsi)
   - `Internal` (**Default label** secara manual/kebijakan pengguna di Word/Excel/PowerPoint/SharePoint)
   - `Confidential` (enkripsi + watermark + pembatasan akses internal/klien ber-NDA)
   - `Restricted` (enkripsi ketat, larangan *copy/print/forward* eksternal untuk data kredensial & PII nasabah)
2. *Catatan Lisensi:* M365 E3 mendukung **Manual Sensitivity Labeling** penuh. Fitur *Auto-Labeling* otomatis berbasis pemindaian konten membutuhkan add-on **Microsoft Purview Suite**.

### 6.2 Data Loss Prevention / DLP (Microsoft Purview — Fitur E3: A.8.12, A.5.34 UU PDP)
1. Aktifkan kebijakan **Basic DLP** bawaan M365 E3 pada **Exchange Online, SharePoint Online, dan OneDrive for Business**.
2. Konfigurasikan deteksi tipe informasi sensitif: **NIK KTP Indonesia, NPWP, Nomor Rekening/Kartu Kredit, API Keys/Credentials**, serta dokumen berlabel `Confidential` / `Restricted`.
3. Aksi otomatis: **Block with override** (untuk `Confidential` dengan justifikasi bisnis) dan **Block tanpa override** (untuk `Restricted`/PII nasabah ke penerima eksternal tak dikenal).
4. *Catatan Lisensi & Mitigasi Endpoint:* **Endpoint DLP** (blokir copy/upload langsung di Windows/macOS) dan **Teams Chat DLP** tidak termasuk di E3 + Defender Suite (butuh add-on *Purview Suite*). Sebagai mitigasi tanpa biaya tambahan, terapkan **USB Removable Storage Block** melalui Intune (`A.7.10`) dan **Web Content Filtering / App Control** melalui MDE P2 & CASB.

### 6.3 Defender for Cloud Apps (CASB — Defender Suite: A.5.23, A.8.3)
1. Aktifkan **Cloud Discovery** (terintegrasi dengan log Defender for Endpoint) untuk mendeteksi penggunaan aplikasi SaaS tidak resmi (*Shadow IT*) oleh karyawan WFH.
2. Terapkan **App Governance** untuk memblokir aplikasi pihak ketiga berisiko yang meminta izin OAuth berlebihan ke M365/Entra ID.

### 6.4 M365 Audit Standard, eDiscovery & Retensi Log >180 Hari (A.5.28, A.5.33, A.8.15)
1. Pastikan **Unified Audit Log** aktif di Purview (`Audit > Start recording user and admin activity`). Pada M365 E3, log tersimpan secara bawaan selama **180 hari**.
2. Untuk memenuhi jadwal retensi rekaman audit **2 tahun** (`A.5.33`, `A.8.15`), hubungkan konektor log M365 & Entra ID ke **Azure Log Analytics / Microsoft Sentinel** (biaya konsumsi Azure per GB) atau tambahkan add-on *Purview Audit Premium*.
3. Gunakan **eDiscovery Standard (E3)** saat investigasi insiden untuk menerapkan *Legal Hold* dan mengekspor bukti digital beserta hash verifikasi (*Chain of Custody*).

---

## 7. IMPLEMENTASI KEAMANAN INFRASTRUKTUR AZURE, IOT KANTOR & DEVSECOPS

Menutup gap **A.7.1–A.7.4, A.8.6, A.8.13–A.8.17, A.8.20–A.8.32**:

1. **Microsoft Defender for Cloud (CSPM & Workload Protection)**:
   - Aktifkan pada seluruh langganan Azure (Dev, Staging, Prod). Pantau **Azure Secure Score** dan aktifkan rekomendasi *ISO 27001:2022 Regulatory Compliance Dashboard*.
2. **Azure Monitor & Log Analytics (Kapasitas `A.8.6` & Logging `A.8.15–A.8.17`)**:
   - Konfigurasikan *Metric Alerts* untuk utilisasi CPU (>85%), RAM, dan Storage (>80%) guna memenuhi kontrol **A.8.6 Capacity Management**.
   - Kirim seluruh log Azure Activity, NSG Flow Logs, dan Entra ID Sign-in/Audit Logs ke **Log Analytics Workspace** (retensi minimal 1–2 tahun) dengan sinkronisasi waktu NTP seragam.
3. **Azure Update Manager & Azure Backup (`A.8.8`, `A.8.13`, `A.8.14`)**:
   - Terapkan jadwal patching otomatis pada Azure VMs sesuai SLA (`Kritis ≤ 7 hari`, `Tinggi ≤ 30 hari`).
   - Aktifkan **Azure Backup (Geo-Redundant Storage)** dengan *Soft Delete* dan *Immutability* untuk melindungi backup dari ransomware.
4. **Segmentasi Jaringan & Key Vault (`A.8.20`, `A.8.22`, `A.8.24`, `A.8.31`)**:
   - Pisahkan VNet/Subscription antara lingkungan *Development*, *Staging*, dan *Production*. Gunakan *Private Endpoints*, *NSG*, dan simpan seluruh secrets/sertifikat di **Azure Key Vault**.
5. **Azure DevOps & Secure SDLC (`A.5.3`, `A.8.4`, `A.8.25`, `A.8.28`, `A.8.29`)**:
   - Aktifkan *Branch Policy* (wajib min. 1 reviewer, pembuat PR tidak boleh *approve* sendiri sesuai SoD), serta integrasikan **SAST, SCA (*dependency scanning*), dan *Secret Scanning*** pada pipeline CI/CD.
6. **Defender for IoT (Enterprise IoT Security — Kantor Gran Rubina)**:
   - Pantau perangkat non-laptop pada jaringan kantor Gran Rubina (router, switch, Wi-Fi AP, printer jaringan, CCTV IP) untuk mendeteksi perangkat tidak dikenal atau kerentanan firmware.

---

## 8. ALUR KERJA OPERASIONAL TERPADU (END-TO-END WORKFLOW)

```mermaid
flowchart TD
    U["Karyawan WFH / Kantor"]
    ENTRA["Entra ID P2 & Defender for Identity"]
    INTUNE["Microsoft Intune & MDE P2"]
    CA["Conditional Access"]
    CASB["Defender for Cloud Apps (CASB)"]
    PURVIEW["Microsoft Purview (E3) & SafeDocs"]
    MDO["Defender for Office 365 P2"]
    AZURE["Azure (Defender for Cloud, Monitor, Log Analytics, Key Vault, DevOps)"]
    XDR["Microsoft 365 Defender XDR"]
    AUDIT["M365 Audit Standard (180d) & eDiscovery + Log Analytics (2th)"]

    U -->|"1. Auth + MFA + PIM"| ENTRA
    U -->|"2. Laptop Compliant"| INTUNE
    ENTRA -->|"3. Risk & Device Check"| CA
    INTUNE -->|"3b. Compliance Status"| CA
    CA -->|"4. Session & Shadow IT"| CASB
    CASB -->|"5. Label & DLP Check"| PURVIEW
    PURVIEW -->|"6. Email & Teams"| MDO
    INTUNE -->|"7a. Endpoint Telemetry"| XDR
    ENTRA -->|"7b. Identity Alerts"| XDR
    MDO -->|"7c. Email/Phishing Alerts"| XDR
    CASB -->|"7d. Cloud App Alerts"| XDR
    AZURE -->|"8. Cloud & Capacity Logs"| XDR
    XDR -->|"9. Audit Evidence & KPI"| AUDIT
```

---

## 9. PAKET BUKTI AUDIT SIAP AUDITOR (AUDITOR-READY EVIDENCE PACK)

Saat Audit Internal (`Tri Novembinanto`) maupun Audit Sertifikasi ISO/IEC 27001:2022 (Tahap 1 & Tahap 2), siapkan artefak berikut langsung dari portal Microsoft:

1. **Identitas & Akses (`Entra ID P2`)**:
   - Export konfigurasi kebijakan Conditional Access (`CA-01` s.d. `CA-04`).
   - Export log aktivasi **PIM** (bukti *Just-In-Time* admin & approval) dan laporan **Access Review** kuartalan.
2. **Endpoint & Enkripsi (`Intune & MDE P2`)**:
   - Export CSV status kepatuhan perangkat (*Compliant vs Non-Compliant*) dan status enkripsi BitLocker/FileVault (100% Encrypted).
   - Screenshot *Defender Vulnerability Management* (*Exposure Score* < 30), konfigurasi 8 ASR Rules (*Block*), dan kebijakan *Web Content Filtering*.
3. **Email, Phishing & Awareness (`Defender for O365 P2 & SafeDocs`)**:
   - Export hasil kampanye **Attack Simulation Training** (bukti Klausul 7.3 & A.6.3) serta status aktif *Safe Links*, *Safe Attachments*, dan *SafeDocs*.
4. **Klasifikasi Data, DLP & Log (`Purview E3, Audit Standard & Log Analytics`)**:
   - Screenshot 4 *Manual Sensitivity Labels* dan kebijakan DLP aktif (Exchange/SharePoint/OneDrive).
   - Export *Unified Audit Log* (180 hari), bukti integrasi ke *Azure Log Analytics* (retensi 2 tahun), dan sampel paket *eDiscovery Standard* (*Chain of Custody*).
5. **Cloud, Kapasitas & KPI (`Azure & Defender XDR`)**:
   - Screenshot *Microsoft Secure Score* & *ISO 27001 Compliance Dashboard* di Defender for Cloud.
   - Laporan kapasitas *Azure Monitor*, status *Azure Backup*, dan tangkapan layar *Branch Policy* + *SAST/SCA* di Azure DevOps.

---

*Disahkan sebagai Panduan Implementasi Teknis Resmi Versi 2.0 PT Ecomindo Sarana Cipta untuk mendukung pemenuhan penuh ISO/IEC 27001:2022 dan penutupan temuan Gap Assessment `SMKI-00-FRM-4`.*
