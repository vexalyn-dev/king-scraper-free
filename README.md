# King Scraper v1

> Skill scraper senior buat Node.js, gaya Vexalyn. Satu file berisi playbook lengkap: recon → nulis scraper → nembus proteksi → reverse engineer player video. Dibuat buat agen AI (skill OpenCode / Clawd-style), tapi manusia juga bisa bacain sebagai checklist.

**File skill:** [`king-scraper.md`](./king-scraper.md)

## Isi apa aja

| Bagian | Kegunaan |
|---|---|
| Kontrak interaksi | "Tolong scrape web X" → recon ringan dulu, lapor menu, tanya atau gas (kalau "lengkap" langsung gas) |
| Aturan header wajib | Header file standar buat semua scraper (`Developer: Vexalyn Dev`) |
| Alur kerja senior | 9 fase: recon → sumber data → desain mode → network (curl.exe) → parser → CLI → module → verifikasi live → docs |
| Playbook per kategori | Paket "lengkap" buat streaming, manga/novel, berita, e-commerce, downloader, dll (taksonomi 7 keluarga mode) |
| Proteksi | Tangga proteksi: header → token/nonce → signature → WAF/rate limit → JS challenge/Turnstile → DRM, plus tabel diagnosa cepat |
| Reverse engineering player | WASM, XOR, PBKDF2+AES, AES-128 segmen HLS, m3u8 master/media, cek sync `0x47`, ffmpeg offline remux |
| Kontrak output & CLI | Envelope JSON standar, arg parser, `--help`, exit code |
| Definisi selesai | Checklist sebelum bilang "beres" |
| Troubleshooting | Tabel gejala: `HTTP 0`, 403/429, "Just a moment...", signature invalid, segmen kurang, dll |
| Etika & batas | Data publik, hormati robots.txt, jangan bypass DRM, jangan share kredensial, default read-only |

## Cara pakai

### Buat agen AI (OpenCode)

Satu file = satu skill. Dua opsi:

**Opsi A — global (berlaku semua project, disarankan):**

```powershell
# Windows
mkdir "$env:USERPROFILE\.config\opencode\skills\king-scraper"
Copy-Item ".\king-scraper.md" "$env:USERPROFILE\.config\opencode\skills\king-scraper\SKILL.md"
```

**Opsi B — cuma di satu project:**

```text
.opencode/skills/king-scraper/SKILL.md
```

Setelah itu selesai. Kalau task-nya nyentuh trigger skill-nya ("bikin scraper", "scrape web X", "m3u8", "bypass turnstile", dll), OpenCode akan ngasih tau skill-nya otomatis. Bisa juga dimuat manual lewat `@king-scraper` di prompt.

Catatan:

- ID skill diambil dari **path file** (di sini: `king-scraper`), bukan dari field `name` di frontmatter.
- Kalau sudah ada skill lain ber-ID sama yang kepasang, satu bakal nimpa yang lain (sumber yang terdaftar belakangan menang). Ganti folder namanya (mis. `king-scraper-v1`) kalau mau dua-duanya hidup bareng.
- Folder `~/.claude/skills` dan `~/.agents/skills` juga auto-detect OpenCode — kalau pakai agent lain, taruh dengan bentuk yang sama.

### Buat manusia

1. Baca sebagai playbook/checklist sebelum ngerjain task scraping. Mulai dari bagian [Kontrak interaksi](./king-scraper.md#kontrak-interaksi-recon-dulu-baru-tanya-atau-gas).
2. Prasyarat:
   - **Node.js** (jalankan scraper)
   - **curl.exe** di PATH (scraper pakai `child_process` + curl, bukan `fetch`)
   - **ffmpeg / ffprobe** (cuma buat bagian download & remux media/HLS)
   - Opsional: `cheerio` (parser HTML), `playwright` (browser buat challenge)
3. Contoh di dalam file merujuk file di workspace Vexalyn (`reanime.js`, `kiryuu.js`, `melolo.js`, dll). File-file itu **tidak** ikut di repo ini — repo ini hanya berisi file skill-nya. Pola & skeleton sudah lengkap di bagian [Skeleton file](./king-scraper.md#skeleton-file), jadi tetap bisa dipakai tanpa workspace aslinya.

## Batas & etika

- Buat akses data publik dan belajar. Hormati `robots.txt`, ToS, dan rate limit target.
- Jangan bypass DRM/paywall, jangan pakai cookie/kredensial orang lain, aksi tulis default-nya off (read-only).
- Jangan commit cookie/token/secret ke kode atau docs — pakai temp file atau env var.
- Tanggung jawab pemakaian ada di pengguna.

## King Scraper Premium

![King Scraper Premium — Vexalyn Store](./poster.png)

Udah capek bikin scraper dari nol dan nebak-nebak proteksinya? **King Scraper Premium** bikin lo **auto jadi sepuh** di dunia scraping — tinggal pake, langsung jalan, dan lain-lain.

**Yang lo dapet:**

- **Recon & Discovery** — paham target sebelum scraping
- **Advanced Scraper Template** — siap pake & gampang dikustomisasi
- **Bypass Proteksi** — Cloudflare, Turnstile, & lainnya
- **Automated Testing** — pastikan hasil selalu akurat
- **Akses permanen** + free update 2x + dokumentasi lengkap + support premium

**Harga: Rp29.000** (early bird, harga normal Rp49.000)

Pesan sekarang via WA: **0838-9898-0808** → [wa.me/6283898980808](https://wa.me/6283898980808)

## Kredit & hak cipta

| | |
|---|---|
| Developer | **Vexalyn Developer** (Vexalyn Dev) |
| Skill | **King Scraper** (`king-scraper.md`) |
| Hak cipta | © 2026 Vexalyn Developer. Seluruh isi skill, dokumentasi, dan contoh di dalamnya. All rights reserved. |
| Redistribusi | Boleh dipakai & dibagikan, sertakan credit developer ini. |
