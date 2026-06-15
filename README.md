# SIARIP KPU

**Sistem Informasi Arsip Digital & Retensi** — platform terpadu digitalisasi,
klasifikasi, penyimpanan, pencarian, retensi, dan penyusutan arsip elektronik di
lingkungan KPU RI, KPU Provinsi, dan KPU Kabupaten/Kota.

Selaras **PKPU 17/2023**, **PKPU 13/2019**, **Kep. KPU 57/2022**, & **Kep. KPU 1258/2024**.

## Tautan

Setelah GitHub Pages aktif (Settings → Pages → Branch: `main` → `/root`):

- **Halaman karya / showcase:** https://yunikepuspita-sudo.github.io/siarip/
- **Demo PWA (aplikasi):** https://yunikepuspita-sudo.github.io/siarip/app/
- **Slide deck (PDF):** [SIARIP-KPU-Slide-Deck.pdf](./SIARIP-KPU-Slide-Deck.pdf)

## Struktur

```
.
├── index.html                  # halaman karya / showcase (landing)
├── icon.svg                    # ikon
├── SIARIP-KPU-Slide-Deck.pdf   # slide deck 17 halaman
├── img/                        # 8 tangkapan layar asli aplikasi (galeri)
└── app/                        # Progressive Web App (installable, offline-first)
    ├── index.html              # app shell
    ├── app.js                  # router + seluruh tampilan
    ├── data.js                 # seed data (subbagian, klasifikasi, JRA, 27 satker)
    ├── ai.js                   # mesin AI: klasifikasi, auto-metadata, retensi checker
    ├── styles.css
    ├── manifest.json           # metadata PWA
    ├── service-worker.js       # cache offline (network-first)
    └── icons/
```

## Modul aplikasi

Dashboard berjenjang (eksekutif/provinsi/satker), Digitalisasi (Scan→OCR→AI
metadata→QR→PDF/A), Klasifikasi otomatis, Repository (full-text search), Arsip
Terjaga (RBAC + AES-256 + audit trail), AI Kearsipan (auto-metadata & Retensi
Checker), serta Integrasi SRIKANDI.

## Menjalankan secara lokal

PWA statis — cukup disajikan oleh web server apa pun:

```bash
npx serve .
# buka http://localhost:3000/           (showcase)
# buka http://localhost:3000/app/       (aplikasi PWA)
```

## Catatan

Data bersifat **ilustratif** untuk demonstrasi. Pada produksi: OCR
(Tesseract/PaddleOCR), klasifikasi & metadata via LLM + RAG, penyimpanan
PostgreSQL + Elasticsearch + MinIO/Object Storage Nasional, serta SSO KPU, MFA,
enkripsi dokumen, dan audit trail immutable.
