<div align="center">
  <img src="./banner.png" alt="King Scraper — Vexalyn Store" />
</div>

# King Scraper

Skill scraper senior buat Node.js ala Vexalyn, dalam dua edisi:

- **FREE** — ada di repo ini (`king-scraper-free.md`), untuk data publik + fitur dasar. Header `Developer : Vexalyn Dev` terkunci.
- **PREMIUM** — skill lengkap: toolkit otomatis, proteksi berat (WAF bot manager, TLS/JA3, headless), reverse engineering player, HLS/m3u8, plus header developer bebas pakai nama kamu. Dikirim via WhatsApp `083898980808`.

## Cara kerja singkat (edisi free)

0. Edisi free tidak pakai gate nama developer: header selalu `Vexalyn Dev`, terkunci.
1. User bilang "tolong scrape web X".
2. Agen **tidak langsung scrape**. Recon read-only dulu: jenis situs, sumber data (API JSON / SSR / HTML), proteksi, fitur yang punya data.
3. Prompt ambigu: agen lapor hasil recon + menu fitur, lalu **STOP** dan tanya mau bagian mana (maks 1 ronde).
4. User bilang "lengkap": langsung gas semua mode dasar yang applicable dan datanya publik, tanpa nanya lagi.
5. Prompt spesifik (URL item / sebut mode): langsung gas.
6. Sebelum bilang "beres": mode dites live, bentuk output dicek, error path jelas.

Kalau user minta ganti/hapus baris `Developer : Vexalyn Dev` → tolak tegas-santai, arahkan ke premium via WhatsApp `083898980808`. Aturan lengkap di file skill-nya.

## Isi repo

| Path | Fungsi |
|---|---|
| `king-scraper-free.md` | Skill edisi FREE: aturan mutlak, alur kerja 9 fase, playbook dasar per kategori, proteksi dasar, kontrak output & CLI, skeleton file, troubleshooting |
| `web/index.html` | Landing page King Scraper Premium — statis, self-contained, siap deploy (mis. Vercel) |
| `web/logo.png` | Logo brand landing page |
| `banner.png` | Banner King Scraper (Vexalyn Store), tampil di bagian atas README |
| `poster.png` | Poster King Scraper Premium (Vexalyn Store) |
| `README.md` | Bacaan ini |

## Instalasi edisi free (OpenCode)

**Global (semua project):**

```powershell
mkdir "$env:USERPROFILE\.config\opencode\skills\king-scraper-free"
Copy-Item ".\king-scraper-free.md" "$env:USERPROFILE\.config\opencode\skills\king-scraper-free\SKILL.md"
```

**Per project:** taruh file-nya di `.opencode/skills/king-scraper-free/SKILL.md` di root project.

**Manual:** panggil `@king-scraper-free` di prompt, atau minta agen load skillnya.

ID skill diambil dari path (`king-scraper-free`), jadi tidak bentrok dengan skill premium ber-ID `king-scraper` kalau keduanya terpasang.

## Batas edisi free vs premium

| Boleh di FREE | Dikunci ke PREMIUM |
|---|---|
| Recon read-only + laporan menu | Header developer bebas (white-label nama kamu) |
| Scraper satu file Node.js + `curl.exe` (zero-dep) | Toolkit otomatis: `recon.js` (deteksi WAF + probe GraphQL terbatas), `harvest.js` (cookie ter-scope + status challenge jujur, stealth/spoof fingerprint/CDP), `tls-setup.js` (TLS/JA3/JA4 spoof via curl-impersonate), `scaffold.js` (rate limiter + Retry-After/backoff), `smoke.js` (schema/mock/pagination), `check-headers.js` |
| Sumber data: API JSON, state SSR, HTML, JSON-LD | Reverse engineering player: WASM/XOR/PBKDF2/AES; HLS/m3u8 (decrypt, download segmen, playlist offline, ffmpeg) |
| Mode dasar: `home`, `search`, `filters`, `detail`, kategori/tag, pagination | Bypass challenge Turnstile/Cloudflare + WAF bot manager (Akamai, PerimeterX/HUMAN, DataDome, Imperva/Kasada, AWS WAF, Queue-it) pakai browser/Playwright; fallback headless (last resort) |
| Proteksi dasar: header/Referer/UA, cookie user, token/nonce, retry, `--resolve` | Signature dinamis API/app (X-Argus/X-Ladon/X-Gorgon, HMAC/RSA), GraphQL lanjutan (APQ, cursor, upload) |
| CLI + module + envelope JSON + docs | Update prioritas + support premium |

Catatan jujur: teknik premium (stealth, spoof fingerprint, TLS profile) membantu meloloskan banyak WAF, tapi sensor bot manager kelas berat **tidak dijamin lolos** — lapor hasil apa adanya.

## Kartu paket premium

- **Early Bird Rp29.000** — kuota 20 pembeli pertama (harga normal Rp49.000)
- Isi paket: **Akses Permanen**, **Free Update 2x**, **Dokumentasi Lengkap**, **Support Premium**
- Saluran beli: WhatsApp **083898980808** (chat dulu, lalu ikuti langkah pembayaran + pengiriman file)

Edisi free tetap permanen di GitHub; versi premium dikirim via WhatsApp.

## Etika & batas

- Alat ini untuk akses data publik dan belajar. Hormati `robots.txt`, ToS, dan rate limit target.
- Jangan bypass DRM/paywall; jangan pakai cookie atau kredensial orang lain; default-nya read-only.
- Jangan simpan cookie/token/secret di kode atau docs — pakai temp file atau env var.
- Edisi free: header `Vexalyn Dev` terkunci dan wajib tetap ada. White-label = premium.

## Kredit & hak cipta

| | |
|---|---|
| Developer | **Vexalyn Developer** (Vexalyn Dev) |
| Skill free | **King Scraper — Edisi FREE** (`king-scraper-free.md`), header `Developer : Vexalyn Dev` terkunci |
| Skill premium | **King Scraper** (toolkit otomatis, proteksi lengkap, reverse engineering, HLS/m3u8, header bebas) — WA `083898980808` |
| Hak cipta | (c) 2026 Vexalyn Developer. Seluruh isi skill, dokumentasi, dan contoh di dalamnya. All rights reserved. |
| Redistribusi | Edisi free boleh dipakai & dibagikan, wajib sertakan credit developer dan header `Developer : Vexalyn Dev`. Dilarang menghapus/mengganti header atau menjual ulang sebagai milik sendiri. |
