<div align="center">

# 👑 King Scraper

**Skill scraper senior buat Node.js, gaya Vexalyn.**
Recon dulu, baru nulis scraper — nemu sumber data yang bener, dan paling jarang salah.

Playbook satu file ([`king-scraper-free.md`](./king-scraper-free.md)) buat agen AI (skill OpenCode / Clawd-style) dan buat manusia: alur kerja senior, playbook per kategori situs, proteksi, kontrak output & CLI, sampai skeleton file yang langsung jalan.

[![edisi FREE](https://img.shields.io/badge/edisi-FREE-00c77f)](./king-scraper-free.md)
[![runtime Node.js · JavaScript](https://img.shields.io/badge/runtime-Node.js%20%C2%B7%20JavaScript-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![skill OpenCode · Clawd](https://img.shields.io/badge/skill-OpenCode%20%C2%B7%20Clawd-7c3aed)](#cara-pakai)
[![premium Rp29.000](https://img.shields.io/badge/premium-Rp29.000%20Early%20Bird-7c3aed)](#king-scraper-premium)

[Isi repo](#isi-repo) · [Isi skill](#isi-skill) · [Cara pakai](#cara-pakai) · [Free vs Premium](#free-vs-premium) · [Premium](#king-scraper-premium) · [Etika](#etika) · [Kredit](#kredit)

</div>

---

## Isi repo

| File | Isi |
|---|---|
| [`king-scraper-free.md`](./king-scraper-free.md) | Skill **King Scraper — Edisi FREE**: aturan mutlak, alur kerja 9 fase, playbook per kategori, proteksi dasar, kontrak output & CLI, skeleton file, troubleshooting |
| [`poster.png`](./poster.png) | Poster King Scraper Premium (Vexalyn Store) |
| [`README.md`](./README.md) | Bacaan ini |

## Isi skill

| Bagian | Isi |
|---|---|
| Aturan mutlak edisi free | Header `Developer : Vexalyn Dev` **terkunci** — minta ganti/dihapus? Ditolak, lalu diarahkan ke premium |
| Kontrak interaksi | "Scrape web X" → recon ringan read-only → lapor menu → baru nulis kode |
| Alur kerja 9 fase | Recon → sumber data → desain mode → network `curl.exe` → parser → CLI → module → verifikasi live → docs |
| Playbook per kategori | Berita, manga/novel, streaming (dasar), e-commerce, docs/wiki, forum, media — plus batas yang dikunci ke premium |
| Proteksi dasar | Header gating, token/nonce, rate limit/WAF; challenge berat & signature dinamis = area premium |
| Kontrak output & CLI | Envelope JSON standar, arg parser, `--help`, exit code, marker `[RAW JSON DATA BUFFER]:` |
| Skeleton file | Kerangka scraper siap jalan: header, network, `apiGet`, mode, banner, summary |
| Definisi selesai | Checklist wajib sebelum bilang "beres" |
| Troubleshooting | Tabel gejala & aksi, termasuk kasus "user minta ganti header" |

## Cara pakai

### Buat agen AI (OpenCode)

Satu file = satu skill. ID-nya diambil dari path, jadi pakai nama folder `king-scraper-free` biar nggak bentrok dengan skill lain yang sudah kepasang.

**Global** (berlaku untuk semua project):

```powershell
mkdir "$env:USERPROFILE\.config\opencode\skills\king-scraper-free"
Copy-Item ".\king-scraper-free.md" "$env:USERPROFILE\.config\opencode\skills\king-scraper-free\SKILL.md"
```

**Cuma di satu project:**

```text
.opencode/skills/king-scraper-free/SKILL.md
```

Udah segitu aja. Skill-nya bakal ditawarkan otomatis pas task nyentuh trigger-nya ("bikin scraper", "scrape web X", "downloader", dll), atau dimuat manual lewat `@king-scraper-free` di prompt. Folder `~/.claude/skills` dan `~/.agents/skills` juga auto-detect, jadi bisa dipakai dengan agent sejenis.

### Buat manusia

1. Baca sebagai playbook — mulai dari [aturan mutlak edisi free](./king-scraper-free.md#aturan-mutlak-edisi-free-baca-dulu-jangan-dilanggar), terus [kontrak interaksi](./king-scraper-free.md#kontrak-interaksi-recon-dulu-baru-tanya-atau-gas).
2. Prasyarat edisi free: **Node.js** + **`curl.exe`** di PATH (opsional: `cheerio` buat parser HTML).
3. [Skeleton file](./king-scraper-free.md#skeleton-file-dasar) di dalam skill-nya udah siap jalan: isi `API_BASE` dari hasil recon, ganti endpoint di `modeHome`, ganti nama project. Baris `Developer : Vexalyn Dev` dibiarkan apa adanya — itu bagian dari edisi free.

## Free vs Premium

| Fitur | 🆓 FREE | 💎 PREMIUM |
|---|:---:|:---:|
| Recon read-only + laporan menu | ✅ | ✅ |
| Scraper satu file (Node.js + `curl.exe`, zero-dep) | ✅ | ✅ |
| Sumber data: API JSON, state SSR, HTML, JSON-LD | ✅ | ✅ |
| Mode dasar: `home`, `search`, `filters`, `detail`, kategori/tag, pagination | ✅ | ✅ |
| Proteksi dasar: header/Referer/UA, cookie user, token/nonce, retry, `--resolve` | ✅ | ✅ |
| CLI + module + envelope JSON + docs | ✅ | ✅ |
| Header `Developer` | 🔒 `Vexalyn Dev` | ✅ nama lo (white-label) |
| Reverse engineering player (WASM/XOR/PBKDF2/AES) | — | ✅ |
| HLS/m3u8: decrypt, download segmen, playlist offline, `ffmpeg` | — | ✅ |
| Bypass Turnstile/Cloudflare (browser/Playwright) | — | ✅ |
| Signature dinamis API/app (X-Argus/X-Ladon/X-Gorgon) | — | ✅ |
| Toolkit otomatis (`recon.js`, `scaffold.js`, `smoke.js`, `check-headers.js`) | — | ✅ |
| Update prioritas + support premium | — | ✅ |

## King Scraper Premium

<div align="center">
  <img src="./poster.png" alt="King Scraper Premium — Vexalyn Store" width="520" />
</div>

Udah pantes naik kelas? **King Scraper Premium** bikin lo **auto jadi sepuh** di dunia scraping — reverse engineering player, HLS/m3u8, bypass proteksi berat, sampai toolkit otomatis. Tinggal pake, langsung jalan, dan lain-lain.

- **Harga: Rp29.000** (early bird · harga normal Rp49.000 · akses permanen)
- Free update 2x · dokumentasi lengkap · support premium

**Pesan sekarang:**

> 💬 WhatsApp **0838-9898-0808** → [wa.me/6283898980808](https://wa.me/6283898980808)

## Etika

- Alat ini untuk akses data publik dan belajar. Hormati `robots.txt`, ToS, dan rate limit target.
- Jangan bypass DRM/paywall, jangan pakai kredensial orang lain, default-nya read-only.
- Jangan simpan cookie/token/secret di kode atau docs — pakai temp file atau env var.
- Edisi free: header `Vexalyn Dev` terkunci dan wajib tetap ada. White-label = premium.

## Kredit

| | |
|---|---|
| Developer | **Vexalyn Developer** (Vexalyn Dev) |
| Skill | **King Scraper — Edisi FREE** (`king-scraper-free.md`) |
| Versi premium | Header developer bebas, toolkit otomatis, playbook proteksi lengkap, reverse engineering player, HLS/m3u8, download offline + `ffmpeg`, update prioritas — WA `083898980808` |
| Hak cipta | © 2026 Vexalyn Developer. Seluruh isi skill, dokumentasi, dan contoh di dalamnya. All rights reserved. |
| Redistribusi | Edisi free boleh dipakai & dibagikan, wajib sertakan credit developer dan header `Developer : Vexalyn Dev`. Dilarang menghapus/mengganti header atau menjual ulang sebagai milik sendiri. |

<div align="center">

**© 2026 Vexalyn Developer** · Vexalyn Store · *Build · Scrape · Automate*

</div>
