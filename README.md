<div align="center">

# BugHunter-AI

**Agen AI untuk bug bounty dan pentest berbasis terminal, dibuat untuk Termux & Linux.**

Verified-only · Scope-locked · Human-in-the-loop

[🇮🇩 Bahasa Indonesia](README.md) · [🇬🇧 English](README.en.md)

</div>

---

## Peringatan Penggunaan

BugHunter-AI dibuat untuk pengujian keamanan yang **sah dan berizin**: program bug bounty resmi (HackerOne, Bugcrowd, Intigriti, YesWeHack, Immunefi, dll), atau aset milik sendiri dengan izin tertulis.

Tool ini **tidak boleh** dipakai untuk menyerang target tanpa izin. Segala konsekuensi hukum dari penyalahgunaan adalah tanggung jawab penuh pengguna, bukan pembuat tool ini.

## Apa Ini?

BugHunter-AI adalah agen AI yang berjalan di terminal (Termux/Linux), menggabungkan:

- **Tool recon dan scan yang sudah teruji** (subfinder, dnsx, httpx, nmap, nuclei, nikto, gobuster, sqlmap, whois)
- **Agen AI dengan function-calling** yang memilih dan menjalankan tool sesuai konteks percakapan
- **Mode verified-only**: setiap temuan wajib berasal dari parser tool asli, AI tidak pernah diizinkan mengarang data
- **Editor kode bawaan (IDE mini)** untuk menulis dan langsung menjalankan script
- **Pencarian program bug bounty aktif** beserta total pool bounty-nya (sumber: Immunefi)

Filosofi utamanya: AI berperan sebagai *orkestrator dan analis*, bukan *penyerang otonom*. Setiap aksi yang berdampak nyata ke target tetap melalui tool yang sudah dibatasi (bounded), bukan keputusan bebas AI yang tidak bisa diaudit.

## Fitur

| Kategori | Fitur |
|---|---|
| Recon | subfinder, dnsx, httpx, whois |
| Scan | nmap, nuclei, nikto, gobuster, sqlmap (safe mode) |
| Deteksi khusus | subdomain takeover, exposed sensitive file (.env, .git, kredensial) |
| AI | chat bebas dengan tool-calling, mode analis (`/analyze`), retest otomatis |
| Developer | editor kode bawaan (`/ide`), eksekusi script on-demand |
| Intel | pencarian program bug bounty aktif & total bounty (`/bounty`) |
| Keamanan internal | noise governor (pacing request), untrusted-output boundary, scope gate, PIN owner opsional |
| Laporan | export `.txt` dan `.json`, audit trail lengkap tiap command yang dijalankan |

## Instalasi (Termux)

```bash
pkg update && pkg upgrade -y
pkg install -y python git
git clone https://github.com/xyraacode/bughunter-ai.git
cd bughunter-ai
python bughunter_ai.py
```

Semua library Python yang dibutuhkan (`requests`, `python-dotenv`, `prompt_toolkit`, `rich`, `dnspython`) terpasang otomatis saat pertama kali dijalankan.

## Konfigurasi

File `.env` dibuat otomatis saat pertama kali dijalankan. Isi sesuai kebutuhan:

```env
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o
OPENAI_BASE_URL=
TOOL_TIMEOUT=600
MAX_AGENT_ITERATIONS=12
REPORTS_DIR=./reports
AUTO_INSTALL_TOOLS=1
OWNER_NAME=
OWNER_PIN=
NOISE_PROFILE=balanced
```

| Variabel | Keterangan |
|---|---|
| `OPENAI_API_KEY` | Kunci API untuk provider LLM yang kompatibel OpenAI (OpenAI, Groq, dll) |
| `OPENAI_MODEL` | Nama model, harus mendukung function calling |
| `OPENAI_BASE_URL` | Endpoint provider, kosongkan untuk OpenAI resmi |
| `AUTO_INSTALL_TOOLS` | `1` untuk memasang tool pentest otomatis saat dibutuhkan |
| `OWNER_NAME` / `OWNER_PIN` | Identitas dan PIN akses opsional |
| `NOISE_PROFILE` | `off`, `quiet`, `balanced`, atau `aggressive`, mengatur kecepatan request ke target |

## Perintah Utama

```
/scope add <target>     otorisasi target sebelum scan apa pun
/auto <target>          pipeline penuh: recon, takeover/exposure check, scan, hunt, report
/recon <target>         subfinder + whois
/hunt <target>          nuclei + nikto
/findings [severity]    tabel temuan, bisa difilter
/analyze <target>       AI membaca raw data dan menulis hipotesis (belum terverifikasi)
/retest <no>            jalankan ulang satu temuan, cek masih reproducible atau sudah fixed
/bounty [keyword]       cari program bug bounty aktif & total bounty-nya
/ide                    editor kode bawaan
/model list             lihat dan ganti model AI, tersimpan permanen ke .env
```

Ketik `/help` di dalam aplikasi untuk daftar lengkap.

## Arsitektur Keamanan

- **Scope gate**: tool manapun menolak berjalan di luar target yang sudah diotorisasi lewat `/scope add`
- **Verified-only**: temuan selalu berasal dari parser deterministik, bukan dari AI
- **Untrusted-output boundary**: output mentah dari target dibungkus penanda khusus agar tidak disalahartikan AI sebagai instruksi
- **Noise governor**: membatasi kecepatan request per host, mengurangi risiko dianggap serangan DoS
- **Retest loop**: memverifikasi ulang temuan sebelum dilaporkan, mengurangi false positive

Beberapa konsep di atas terinspirasi dari arsitektur proyek open-source [ARTEX](https://github.com/BaaRai/ARTEX) (AGPL-3.0), diimplementasikan ulang sebagai kode original dalam bahasa Python.

## Jasa Profesional

Butuh bantuan membangun tool serupa, kustomisasi BugHunter-AI, atau jasa penetration testing dengan kontrak dan izin resmi?

**WhatsApp:** [+62 812-2152-3195](https://wa.me/6281221523195)

Semua layanan pentest dikerjakan hanya dengan kontrak dan izin tertulis dari pemilik aset.

## Lisensi

MIT License. Lihat berkas [LICENSE](LICENSE).

## Kredit

Dibuat oleh **xyraacode**.
