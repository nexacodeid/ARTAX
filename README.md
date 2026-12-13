<div align="center">

<img src="./assets/artax-banner.svg" width="100%" alt="ARTAX — AI Security Research Agent" />

# ARTAX

**AI-ASSISTED SECURITY RESEARCH WORKSPACE**

Terminal-first security research for authorized bug bounty and penetration testing.

`Evidence-first` · `Authorized research` · `Human review`

![Version](https://img.shields.io/badge/Version-3.0.0-67E8F9?style=for-the-badge&labelColor=101827)

![Python](https://img.shields.io/badge/Python-3.x-8B5CF6?style=for-the-badge&logo=python&logoColor=white)
![Termux](https://img.shields.io/badge/Termux-Android-18181B?style=for-the-badge&logo=android&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Supported-18181B?style=for-the-badge&logo=linux&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge)

[Overview](#overview) · [Features](#features) · [Configuration](#configuration) · [Security](#security-architecture) · [Contact](#contact)

<img src="./assets/artax-divider.svg" width="100%" alt="" />

</div>

## Overview

**ARTAX**, sebelumnya BugHunter-AI, adalah workspace riset keamanan berbasis AI yang dirancang untuk terminal Android (Termux) dan Linux. Proyek ini menggabungkan analisis berbantuan LLM, pengelolaan bukti, integrasi tool keamanan, dan penyusunan laporan dalam satu antarmuka terminal.

AI berperan sebagai asisten analisis. Kode juga memiliki integrasi function calling dan eksekusi lokal; operator bertanggung jawab atas peninjauan dan izin setiap tindakan. Setiap temuan perlu didukung bukti yang dapat diperiksa, dan setiap pengujian aktif harus mengikuti izin pemilik aset serta ketentuan program yang berlaku.

<div align="center">
<img src="./assets/artax-terminal.svg" width="100%" alt="Ilustrasi animasi antarmuka terminal ARTAX" />
<br />
<sub>Animated interface concept · Bukan rekaman hasil pengujian aktual.</sub>
</div>

<div align="center">
<img src="./assets/artax-principles.svg" width="100%" alt="Evidence, analysis and human review" />
</div>

## Features

| Module | Description |
| :--- | :--- |
| **Research workspace** | Pengelolaan ruang lingkup dan data riset keamanan. |
| **AI analysis** | Analisis data, penyusunan hipotesis, dan peninjauan bukti. |
| **Evidence handling** | Pemisahan temuan berbasis output tool dari hipotesis AI. |
| **Security tooling** | Integrasi tool keamanan untuk lingkungan dan aset yang berizin. |
| **Developer workspace** | Editor kode bawaan untuk kebutuhan pengembangan. |
| **Bounty intelligence** | Informasi program bug bounty dan pool bounty dari sumber yang tersedia. |
| **Reporting** | Ekspor laporan TXT/JSON dan audit trail aktivitas. |
| **Access controls** | Identitas owner dan PIN opsional, pembatasan scope, serta pengendalian request. |

<img src="./assets/artax-divider.svg" width="100%" alt="" />

## Project environment

| Component | Environment |
| :--- | :--- |
| Runtime | Python 3 |
| Platform | Termux / Linux |
| Interface | Terminal UI dengan Rich, prompt_toolkit, matrix rain dan efek status |
| AI integration | Provider LLM yang kompatibel dengan OpenAI API |
| Configuration | `.env` |
| Entry point | `bughunter_ai.py` |
| Repository | [xyraacode/bughunter-ai](https://github.com/xyraacode/bughunter-ai) |

Dependensi Python yang disebutkan dalam dokumentasi proyek: `requests`, `python-dotenv`, `prompt_toolkit`, `rich`, dan `dnspython`.

> Nama ARTAX digunakan sebagai identitas visual README. Kode v3.0.0 masih menggunakan wordmark BUGHUNTER; nama repository dan entry point dipertahankan sesuai README awal. Semua animasi adalah ilustrasi, bukan data live.

## Configuration

Simpan konfigurasi lokal dalam `.env`. Jangan commit API key, PIN, bukti sensitif, atau data pelanggan ke repository publik.

| Variable | Purpose |
| :--- | :--- |
| `OPENAI_API_KEY` | Kunci API provider LLM. |
| `OPENAI_MODEL` | Model yang digunakan oleh aplikasi. |
| `OPENAI_BASE_URL` | Endpoint provider yang kompatibel. |
| `REPORTS_DIR` | Direktori laporan lokal. |
| `OWNER_NAME` / `OWNER_PIN` | Identitas dan PIN akses opsional. |
| `NOISE_PROFILE` | Pengaturan pacing request sesuai izin dan batas program. |

### Workspace commands

| Command | Function |
| :--- | :--- |
| `/help` | Menampilkan bantuan aplikasi. |
| `/findings [severity]` | Meninjau daftar temuan. |
| `/bounty [keyword]` | Menelusuri informasi program bug bounty. |
| `/ide` | Membuka editor kode bawaan. |
| `/model list` | Meninjau pilihan model AI. |

## Security architecture

```mermaid
flowchart TD
    A[Human authorization] --> B[Scope and policy review]
    B --> C[Authorized evidence collection]
    C --> D[Evidence parsing]
    D --> E[AI-assisted analysis]
    E --> F[Human verification]
    F --> G[Responsible reporting]
    classDef violet fill:#23183e,stroke:#a78bfa,color:#ffffff;
    class A,B,C,D,E,F,G violet;
```

| Principle | Intended safeguard |
| :--- | :--- |
| **Scope gate** | Membatasi aktivitas pada aset yang diotorisasi. |
| **Verified-only** | Memisahkan output berbasis bukti dari hipotesis model. |
| **Untrusted-output boundary** | Memperlakukan output eksternal sebagai data tidak tepercaya. |
| **Noise governor** | Membatasi laju request untuk mengurangi gangguan terhadap layanan. |
| **Human verification** | Memerlukan peninjauan manusia sebelum menyatakan temuan valid. |

Kontrol ini merupakan tujuan desain, bukan jaminan keamanan. Berdasarkan pembacaan kode v3.0.0, konfirmasi tool bersifat opsional dan tidak aktif secara default. Scope internal bukan sandbox menyeluruh. Label verified pada parser tidak membuktikan dampak atau validitas kerentanan secara otomatis; seluruh temuan harus ditinjau manual. Kode sumber belum diuji secara dinamis.

## Responsible use

> [!IMPORTANT]
> ARTAX hanya ditujukan untuk pengujian keamanan yang sah dan berizin. Scope internal aplikasi tidak menggantikan izin tertulis atau kebijakan resmi program bug bounty.

- Patuhi ruang lingkup, batas request, metode yang diperbolehkan, serta aturan disclosure program.
- Hindari akses atau pengumpulan data pihak lain yang tidak diperlukan.
- Perlakukan temuan AI sebagai hipotesis sampai didukung bukti dan ditinjau manusia.
- Laporkan kerentanan melalui jalur resmi dan lindungi informasi sensitif.

<img src="./assets/artax-divider.svg" width="100%" alt="" />

## Contact

Pengembangan tool, kustomisasi workspace, serta jasa penetration testing berdasarkan kontrak dan izin tertulis.

[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/6281221523195)
[![GitHub](https://img.shields.io/badge/GitHub-xyraacode-18181B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xyraacode)

## Credits & license

- **Author:** [xyraacode](https://github.com/xyraacode)
- **Architecture inspiration:** [ARTEX](https://github.com/BaaRai/ARTEX), yang disebut dalam dokumentasi awal sebagai proyek AGPL-3.0. ARTAX dideskripsikan sebagai implementasi ulang Python; kompatibilitas lisensi tetap perlu dipastikan jika terdapat kode yang diadaptasi.
- **License:** MIT, sesuai dokumentasi awal. Lihat [LICENSE](LICENSE).

<div align="center">
<img src="./assets/artax-divider.svg" width="100%" alt="" />

<img src="./assets/artax-footer.svg" width="100%" alt="ARTAX — Evidence over assumptions, xyraacode" />

</div>
