---
name: King Scraper
description: "Skill scraper senior untuk Node.js ala Vexalyn. Pakai saat user minta scrape, ekstrak, reverse-engineer, atau download data dari website/app apa pun (mis. 'tolong scrape web X'), bikin/benerin/review scraper multi-mode satu file, atau nembus proteksi (Turnstile/Cloudflare challenge, signature API, token, WAF). Aturan main: JANGAN langsung scrape, recon dulu struktur webnya; kalau prompt ambigu tanya bagian mana; kalau user bilang 'lengkap' otomatis penuhi paket lengkap sesuai jenis situs. Cover: curl.exe --resolve, JSON/SSR/HTML, WASM/XOR/PBKDF2/AES, HLS/m3u8, offline download + ffmpeg, verifikasi live. Trigger: bikin scraper, tambah mode, ambil data website, bypass blokir, turnstile, signature, m3u8, mp4, direct stream, downloader."
---

# King Scraper

> Scraper senior bukan yang paling banyak nulis kode, tapi yang paling cepat nemu **sumber data yang benar** dan paling jarang salah.

Skill ini buat agen AI (dan manusia) yang ngerjain scraping: recon, nulis scraper baru, nambah mode, benerin yang rusak, nembus proteksi, sampai bedah player video. Semua contoh diambil dari scraper nyata di workspace ini (`reanime.js`, `kiryuu.js`, `melolo.js`, dll), jadi polanya bukan teori.

**Isi cepat:** [Cara agen pakai skill ini](#cara-agen-pakai-skill-ini) · [Kontrak interaksi](#kontrak-interaksi-recon-dulu-baru-tanya-atau-gas) · [Aturan header wajib](#aturan-header-wajib) · [Senior vs junior](#senior-vs-junior-bedanya-di-cara-mikir) · [Alur kerja senior](#alur-kerja-senior) · [Playbook lengkap per jenis situs](#playbook-lengkap-per-jenis-situs) · [Proteksi & cara nembusnya](#proteksi-kenali-dulu-jangan-langsung-serang) · [Reverse engineering player](#reverse-engineering-player--video-bagian-sepuh) · [HLS/m3u8](#hls--m3u8-checklist) · [Kontrak output & CLI](#kontrak-output--cli) · [Skeleton file](#skeleton-file) · [Definisi selesai](#definisi-selesai) · [Troubleshooting](#troubleshooting) · [Contoh nyata](#contoh-nyata-di-workspace-ini)

---

## Cara agen pakai skill ini

1. **Recon dulu, jangan langsung scrape.** User bilang "tolong scrape web X" -> jangan langsung nulis scraper atau narik data banyak. Jalankan [Kontrak interaksi](#kontrak-interaksi-recon-dulu-baru-tanya-atau-gas): recon ringan, lapor menu, tanya bagian mana kalau ambigu; kalau user bilang "lengkap" atau kasih target spesifik, langsung gas pakai playbook.
2. **Baca skill ini dulu** sebelum nyentuh kode.
3. **Lihat workspace dulu.** Cek `README/*.md` dan file scraper yang paling mirip kasusnya. Ikuti konvensi yang sudah ada: header, banner, output JSON, opsi CLI, bahasa pesan.
4. **Ikuti alur kerja** di [Alur kerja senior](#alur-kerja-senior). Untuk kasus kecil (cuma nambah 1 mode ke scraper yang sudah jalan), jalankan bagian yang relevan saja: recon endpoint -> parser -> mode -> CLI -> tes.
5. **Setiap klaim harus berdasar probe nyata** (response asli, angka asli). Kalau belum dites, bilang belum dites. Jangan ngarang field, URL, atau jumlah item.
6. **Verifikasi live** semua yang ditulis. Lihat [Definisi selesai](#definisi-selesai).
7. **Jawab user dengan bahasa Indonesia casual**, ringkas, sebut file dan perintah yang bisa langsung dipakai.

Prinsip yang tidak boleh dilanggar:

- Jangan hapus atau ganti credit developer (`Vexalyn Dev`).
- Jangan sentuh file yang tidak terkait. Ingat: `package.json` di root workspace ini punya project lain (`samehadaku`), jangan diubah.
- Jangan simpan cookie/token/secret ke kode atau docs. Kalau butuh, pakai env var atau file temp.
- Kalau situs berubah dan scraper rusak: probe ulang, benerin, update docs. Jangan cuma nambah `try/catch` buat nyembunyiin error.

## Kontrak interaksi: recon dulu, baru tanya atau gas

**Aturan #1: user bilang "tolong scrape web X", agen TIDAK langsung nulis scraper dan TIDAK langsung narik data banyak. Recon ringan dulu (read-only), baru mutusin langkah berikutnya.**

```
User: "tolong scrape web X"
        │
        ▼
[1] RECON RINGAN (read-only, belum nulis kode)
    - ini jenis situs apa?
    - data datang dari mana? (API / SSR / HTML / embed / app API)
    - ada proteksi apa? (header, token, signature, WAF, challenge)
    - fitur apa aja yang punya data?
        │
        ▼
[2] Prompt ambigu? ── ya ──► lapor menu + tanya (maks 1 ronde) ──► user jawab
        │ tidak (spesifik / "lengkap" / kasih URL item)                │
        │                                                              ▼
        │                                                       user pilih
        ▼
[3] Pilih playbook (streaming / downloader / news / ... atau universal)
        ▼
[4] Bangun mode → verifikasi live → docs → lapor hasil
```

### Langkah wajib

1. **Recon ringan** (read-only, ±1-3 menit): GET homepage + `robots.txt`/`sitemap.xml` kalau ada, lihat HTML/JS, probe 1-2 endpoint kandidat. Tidak download banyak file, tidak daftar akun, tidak spam request.
2. **Laporan mini + menu** ke user:
   - ini web kategori apa,
   - sumber data & proteksi yang kelihatan,
   - daftar fitur yang bisa di-scrape (menu),
   - rekomendasi: "kalau mau semua yang publik, balas `lengkap`".
3. **Tunggu jawaban** kalau permintaan ambigu. Kalau permintaan sudah spesifik (user kasih URL item/episode, nyebut mode tertentu, atau bilang "lengkap"/"semua"), **langsung lanjut tanpa nanya lagi**.
4. **Eksekusi** pakai [Alur kerja senior](#alur-kerja-senior) + [playbook](#playbook-lengkap-per-jenis-situs) yang cocok.

### Yang boleh ditanya (maks 1 ronde, 1-3 pertanyaan)

- "Mau bagian mana?" + menu fitur hasil recon.
- "Butuh sampai URL stream langsung / download file, atau metadata + link aja?"
- "Output-nya buat apa? default gue siapin CLI + JSON + module."
- Kalau butuh login: "Ini butuh cookie/session kamu. Boleh paste cookie dari browser? Jangan pernah kirim password."

### Yang TIDAK boleh ditanya

Jangan tanya hal yang bisa dicari sendiri via recon: "webnya pakai API apa?", "ada Cloudflare-nya nggak?", "strukturnya gimana?", "bisa di-scrape nggak?". Cari dulu, baru lapor.

### Contoh percakapan

**A. Prompt ambigu (recon dulu, baru tanya)**

> User: "tolong scrape web spotify"
>
> Agent (setelah recon): "Spotify = kategori music/downloader. Yang bisa di-scrape publik: search track/artist/album/playlist, detail track (metadata), preview 30 detik (MP3), embed, chart/playlist publik. Lagu penuh itu DRM + akun, jadi nggak bisa ditarik jadi MP3 penuh dari situsnya. Mau ambil bagian mana? Balas `lengkap` buat semua yang publik, atau sebut mode-nya."

**B. Prompt "lengkap" (langsung gas, tanpa tanya lagi)**

> User: "scrape web reanime lengkap"
>
> Agent (setelah recon): "Streaming anime. Gue bikin paket lengkap: home, banner, search, filters, detail, episodes, watch, stream (URL .m3u8 langsung + opsi download), schedule, random, top, news, community, leaderboard, requests, guides. Gas." -> langsung bangun semua mode, verifikasi live, tulis docs.

**C. Prompt spesifik (tanpa menu)**

> User: "scrape episode 3 anime ini: https://.../watch/abc"
>
> Agent: recon target -> ambil detail + episode + stream URL. Selesai, tanpa tanya menu.

**D. Web yang belum pernah dilihat**

> User: "scrape web [domain] lengkap"
>
> Agent: recon -> kalau kategorinya nggak ada di playbook, pakai [taksonomi universal](#taksonomi-universal-lengkap-itu-isinya-apa): home, search, detail, kategori/filter, plus fitur unik yang ketemu di navigasi. Gas.

### Arti "lengkap" (default full-stack)

Kalau user bilang "lengkap" / "semua" / "full", artinya:

- Semua mode yang applicable menurut [playbook kategori situs](#playbook-per-kategori) (+ alias, `--help`).
- CLI + module exports + README (`README/<nama>.md`).
- Verifikasi live tiap mode + error path.
- Proteksi yang ketemu sudah ditangani, atau kalau butuh aksi user (captcha/login), disiapin jalur manualnya + dijelaskan.
- Data yang memang mustahil (DRM, auth) dicatat di `meta.notes`, bukan didiemin.

## Aturan header wajib

Setiap file scraper `.js` di workspace ini **wajib** diawali header standar ini, persis di baris paling atas (sebelum `"use strict";` dan `require`):

```js
/**
 * Project     : <Nama> Scraper
 * Platform    : <Nama Situs/App>
 * Base URL    : https://contoh.com
 * Language    : JavaScript
 * Runtime     : Node.js
 * Developer   : Vexalyn Dev
 */
```

Aturan isinya:

| Field | Isi |
|---|---|
| `Project` | `<Nama> Scraper` atau `<Nama> Downloader`. Contoh: `Re:ANIME Scraper`, `Kiryuu Manga & Novel Scraper`, `TikTok Downloader`. |
| `Platform` | Nama situs/app yang di-scrape. Contoh: `Kiryuu`, `YouTube Music`. |
| `Base URL` | Origin utama tanpa trailing slash. Contoh: `https://reanime.cz`, `https://v8.kiryuu.to`. |
| `Language` | Selalu `JavaScript`. |
| `Runtime` | Selalu `Node.js`. |
| `Developer` | Selalu `Vexalyn Dev`. Jangan diganti, jangan dihapus. |

- Boleh nambah baris `Catatan:` setelah `Developer` buat hal penting (sumber API internal, lisensi port, batasan). Contoh: `melolo.js`.
- Spasi dan titik dua disejajarkan seperti contoh. Jangan bikin format baru.
- Berlaku untuk file baru maupun file lama yang header-nya masih beda: samakan.

Contoh benar:

```js
/**
 * Project     : Kiryuu Manga & Novel Scraper
 * Platform    : Kiryuu
 * Base URL    : https://v8.kiryuu.to
 * Language    : JavaScript
 * Runtime     : Node.js
 * Developer   : Vexalyn Dev
 */

"use strict";
```

## Senior vs junior: bedanya di cara mikir

| Junior | Senior |
|---|---|
| Langsung buka DevTools, ngoprek selector | Tanya dulu: data ini datang dari mana? API JSON, state SSR, atau HTML? |
| Copy header dari browser tanpa paham | Tahu header mana yang wajib (Referer, token), mana yang kosmetik |
| Nulis parser rapuh ke satu teks | Cari struktur stabil: ID, JSON, schema; teks cuma fallback |
| "Di browser jalan kok" | "Di browser jalan" belum bukti. Bukti = request yang sama jalan dari curl/Node |
| Error diem-diem / output kosong | Error jelas: status code + pesan bahasa manusia |
| Nambah kode kalau ada bug | Hapus asumsi yang salah, tambah 1 mode, tes, baru lanjut |
| Baca semua bundle ribuan baris | Grep string kunci, potong kandidat, verifikasi satu per satu |
| Ngulang request yang sama terus | Cache / dedupe / hormati rate limit |
| Nyerah kalau kena Cloudflare | Cek dulu: blokir DNS? butuh `--resolve`? butuh Referer? challenge beneran? baru naik level |

## Alur kerja senior

### Fase 0: Recon (jangan nulis kode dulu)

Tujuan: tahu target itu apa, dirender bagaimana, datanya dari mana, dan proteksinya apa. Hasil fase ini yang dipakai buat **laporan mini + menu** di [Kontrak interaksi](#kontrak-interaksi-recon-dulu-baru-tanya-atau-gas).

1. Ambil halaman utama dan simpan ke temp:
   ```powershell
   curl.exe -sL -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" "https://target.tld/" -o "$env:TEMP\recon_home.html"
   ```
   Di PowerShell selalu tulis `curl.exe`, bukan `curl` (alias `Invoke-WebRequest` di Windows PowerShell).
2. Lihat bentuk response: HTML penuh (SSR), HTML kosong + JS (SPA), atau JSON.
3. Cari endpoint dan state:
   - JSON API: `/api/`, `/wp-json/`, `/ajax`, `fetch(`, `axios`, `XMLHttpRequest`.
   - State SSR: `__NEXT_DATA__`, `__NUXT__`, `window.__INITIAL_STATE__`, `kit.start(app, element, {...})` (SvelteKit), `application/ld+json`.
   - Form/AJAX: `action=`, `nonce`, `admin-ajax.php`, `X-WP-Nonce`.
   - Auth khusus/proteksi: `Authorization`, `X-`, `token`, signature, `cf-mitigated`, body "Just a moment".
4. Kalau ada JS bundle, simpan dan grep string kunci saja: `/api/`, `v1/`, `token`, `nonce`, `m3u8`, `atob`, `crypto.subtle`, `WebAssembly`, `pbkdf2`, `X-`, `referer`, `seed`.
5. Catat di notes (temp): method, URL, query, body, header wajib, cookie/nonce, status sukses, bentuk response.
6. Sebelum nulis kode: lapor menu + tanya kalau ambigu (lihat kontrak interaksi).

Output fase ini: catatan endpoint + beberapa contoh response asli. Simpan di temp, bukan di folder project.

### Fase 1: Tentukan sumber data paling stabil

Urutan preferensi:

1. **API JSON** yang dipakai frontend. Paling stabil. Pakai ini.
2. **State SSR** (script JSON di HTML). Ekstrak JSON-nya dengan brace matching, jangan regex HTML.
3. **JSON-LD** (`<script type="application/ld+json">`).
4. **DOM HTML** dengan cheerio, atau regex sempit kalau zero-dep.
5. **API internal app mobile**. Replicate signature/headers, pahami risikonya.

Kalau ada dua sumber (API + SSR), jadikan API primary dan SSR fallback. Contoh: `modeEpisodes` di `reanime.js`.

### Fase 2: Desain mode, schema, kontrak

- Enumerasi fitur yang punya data, jadikan mode: `home`, `search`, `detail`, `episodes`, `watch`, `download`, dst. Nama mode lowercase; alias bahasa Indonesia boleh lewat `MODE_ALIAS`.
- Kalau user minta "lengkap": pakai [playbook kategori situs](#playbook-per-kategori) buat daftar mode, jangan ngarang mode yang datanya nggak ada.
- Tentukan bentuk `data` per mode: list = array of object, detail = object. Field konsisten antar mode.
- Normalisasi field: `id`, `slug`, `title`, `url` absolut, angka = number, boolean = boolean, tanggal ISO.
- Semua URL absolut: `new URL(href, SITE).href`.
- Sertakan `target_url`, `api_url` (kalau ada), `meta` (parameter, jumlah, fallback yang dipakai), `total_items` untuk list.
- Data yang memang tidak tersedia: `null` / `[]` + `notes`. Jangan direka.

### Fase 3: Lapisan network

Di workspace ini network utama = `curl.exe` lewat `child_process.execFile` (bukan `fetch`). Alasannya: butuh `--resolve`, `--compressed`, `-r`, timeout per request, dan output biner yang aman. Contoh inti (asumsi konstanta `HOST`, `FALLBACK_IPS`, `REQ_IP`, `REQ_TIMEOUT`, `SITE`, `UA` sudah didefinisikan di atas):

```js
const { execFile } = require("child_process");

function runCurl(args) {
  return new Promise((resolve) => {
    execFile("curl.exe", args, { encoding: "buffer", windowsHide: true, maxBuffer: 40 * 1024 * 1024 }, (err, stdout) => {
      resolve(err ? null : Buffer.isBuffer(stdout) ? stdout : Buffer.from(stdout || ""));
    });
  });
}

const SENTINEL = "__VEXALYN_STATUS__";

function resolveCandidates(host) {
  // HANYA host yang diblokir DNS/ISP yang di-resolve. Host/CDN lain jangan.
  if (host !== HOST) return [""];
  return [REQ_IP, ...FALLBACK_IPS].filter(Boolean).filter((v, i, a) => a.indexOf(v) === i);
}

async function http(url, opts = {}) {
  const host = new URL(url).hostname.toLowerCase();
  let last = { status: 0, body: "", url };
  for (const ip of resolveCandidates(host)) {
    const args = ["-s", "-L", "--compressed", "--max-time", String(opts.timeout || REQ_TIMEOUT)];
    if (opts.method && opts.method !== "GET") args.push("-X", opts.method);
    args.push(
      "-w", `\n${SENTINEL}%{http_code}|%{url_effective}`,
      "-A", opts.ua || UA,
      "-H", `Accept: ${opts.accept || "application/json, text/html, */*"}`,
      "-H", "Accept-Language: en-US,en;q=0.9",
      "-H", `Referer: ${opts.referer || SITE + "/"}`,
    );
    if (opts.cookie) args.push("-b", opts.cookie);
    if (ip) args.push("--resolve", `${HOST}:443:${ip}`);
    args.push(url);
    const buf = await runCurl(args);
    if (!buf) continue;
    const idx = buf.lastIndexOf(Buffer.from(SENTINEL));
    if (idx === -1) { last = { status: 0, body: buf.toString("utf8"), url }; continue; }
    const parts = buf.slice(idx + SENTINEL.length).toString().trim().split("|");
    const status = parseInt(parts[0], 10) || 0;
    last = { status, body: buf.slice(0, idx).toString("utf8"), url: parts.slice(1).join("|") || url, ip: ip || undefined };
    const retryable = status === 0 || (host === HOST && [403, 429, 520, 521, 522, 523, 524, 525, 526].includes(status));
    if (!retryable) return last;
  }
  return last;
}
```

Aturan penting:

- **`--resolve` cuma untuk host yang diblokir** (contoh `reanime.cz`). Format `--resolve host:443:ip`. Sediakan `FALLBACK_IPS`, bisa di-override lewat `--ip`. Host pihak ketiga (CDN, `flixcloud.cc`, `lostdreamland.cc`) **tidak** pakai `--resolve`: IP CDN dinamis dan sertifikatnya bisa tidak cocok.
- **Sentinel**: status code dan URL akhir ditempel di ujung response via `-w`, lalu dipotong pakai `lastIndexOf`. Jangan parse status dari body.
- **Binary**: untuk file mentah (key, segmen) jangan decode utf8. Pakai `encoding: "buffer"` dan potong Buffer (lihat `httpBuffer` di `reanime.js`). Untuk file gede, tulis langsung ke disk via `-o` / stream, jangan tampung di stdout.
- **Cookie**: kirim lewat `-b "nama=value; ..."` (cookie + UA harus sama dengan yang dipakai waktu solve challenge).
- **Retry**: status 0 dan 403/429/52x (khusus host yang di-resolve) coba IP berikutnya. Backoff / delay untuk loop yang banyak request.
- **Header default**: UA Chrome, `Accept`, `Accept-Language`, `Referer`. Referer wajib untuk segmen flixcloud (`Referer: https://flixcloud.cc/`, tanpa itu 404).
- **Timeout** default 30-40 detik, clamp 5..120. Jangan ada request tanpa timeout.
- **Error jelas**: `HTTP 404 pada <url>`. Untuk response JSON error, coba baca `message` / `error` dulu.

### Fase 4: Parser & normalizer

- Helper kecil: `decodeEntities`, `stripTags`, `cleanText`, `toInt`, `clamp`, `normTitle`, `absUrl`.
- Parse JSON selalu dalam `try/catch`, cek `typeof x === "object"`.
- **State SSR**: cari marker (mis. `__NEXT_DATA__`, `kit.start(app, element, { ... })`), ambil objek dengan brace-matching yang sadar string/escape, baru `JSON.parse` / `new Function("return (...)")`. Contoh: `extractKit`, `kitData`, `kitFind` di `reanime.js`.
- **HTML**: cheerio kalau sudah ada di `node_modules` (`kiryuu.js`), atau helper regex kecil kalau mau zero-dep (`reanime.js`). Selector berdasarkan atribut/struktur, hindari bergantung ke teks panjang.
- **Dedupe** list by `id`/`slug`, pertahankan urutan. Jangan duplicate embed antar server.
- **Fallback berlapis**: API -> SSR -> HTML. Tandai di `meta` kalau fallback yang dipakai.
- **Tanggal & timezone**: simpan ISO. Untuk jadwal, catat `timezone` yang diminta vs `api_timezone` mentah biar tidak bingung.

### Fase 5: Mode

- Satu mode = satu `async function modeX(opts)` yang mengembalikan payload (tanpa envelope). Envelope dibikin di `main()` / `scrape()`.
- Mode tidak print apa-apa. Output ke stdout urusan CLI.
- Input target lewat `opts._` dan opsi lewat `opts`. Helper: `optStr(opts, ["quality"])`, `flagOn(opts, ["download"])`, `toInt(...)`.
- Validasi input di awal, pesan error bahasa Indonesia yang actionable: `--save butuh direktori. Contoh: --save=./out`.

```js
async function modeDetail(opts) {
  const target = opts._[0] || optStr(opts, ["url", "slug"]);
  if (!target) throw new Error("Target wajib diisi. Contoh: node scraper.js detail <slug|url>");
  const slug = slugFromTarget(target);
  const json = await apiGet(`v1/anime/${slug}`);
  const item = fullAnime(json.anime || json);
  return {
    target_url: `${SITE}/anime/${slug}`,
    api_url: apiUrl(`v1/anime/${slug}`),
    meta: { slug },
    data: item,
  };
}
```

### Fase 6: CLI & UX

- Format: `node file.js <mode> [target] [opsi]`.
- Opsi: `--key=value` atau `--key value`; flag boolean `--download`; `-h` / `--help`; opsi global `--ip`, `--timeout`.
- `MODE_ALIAS` untuk alias Indonesia + Inggris, lowercase semua.
- Banner ASCII + info developer, spinner hanya kalau `process.stdout.isTTY`, summary + JSON mentah di akhir.
- Error: `console.log(`${C_RED}[X] ${err.message}${RESET}`)`, `process.exitCode = 1`. Jangan bocorin stack trace mentah ke user.
- `if (require.main === module) { main().catch(...); }` supaya file bisa di-`require`.

### Fase 7: Module

- `module.exports = { ... }` semua yang berguna: `http`, parser, normalizer, mode, konstanta.
- `main` cuma jalan kalau `require.main === module`.
- Pemakaian: `const re = require("./reanime.js"); const payload = await re.modeStream({ _: ["slug", "2"], type: "dub" });`
- TUI / interactive di `Cli-interactive/` pakai module, bukan spawn CLI.

### Fase 8: Verifikasi live

- `node --check file.js` tiap habis edit.
- Tes minimal: 1 mode list (home), 1 detail, mode yang baru diubah, error path (URL ngaco / target kosong), `--help`.
- Bandingkan output dengan situs: jumlah item, judul, URL. Jangan cuma "status success".
- Untuk media: cek magic bytes / sync byte / `ffprobe`, bukan cuma "file ada".
- Perubahan besar: smoke test semua mode.
- Bersihin artefak tes. Simpan script tes dan output di `C:\Users\ASUS\AppData\Local\Temp\...`, bukan di folder project.

### Fase 9: Dokumentasi

- Update `--help` dan/atau `README/<file>.md`: mode, opsi, contoh nyata, catatan.
- Docs bahasa Indonesia casual, pakai tabel dan contoh perintah nyata (bukan placeholder).
- Cantumkan credit developer + copyright.

## Playbook lengkap per jenis situs

Web itu macem-macem, bukan cuma streaming. Bagian ini yang bikin agen tau arti "lengkap" untuk tiap jenis web.

### Taksonomi universal: "lengkap" itu isinya apa?

Semua web bisa dipetakan ke 7 keluarga mode. Buat web yang belum ada di playbook, petakan fitur navigasinya ke keluarga ini:

| Keluarga | Isi umum | Nama mode khas |
|---|---|---|
| A. Discovery | Beranda, trending, latest, rekomendasi | `home`, `trending`, `latest` |
| B. Cari & jelajah | Search, filter/facet, kategori, tag, genre | `search`, `filters`, `browse`, `genre` |
| C. Entitas | Detail item + metadata (anime/produk/track/artikel/user) | `detail`, `product`, `track`, `profile` |
| D. Relasi/anak | Episode, chapter, track, komentar, review, related | `episodes`, `chapter`, `comments`, `reviews` |
| E. Media/aset | URL stream langsung, download, gambar, subtitle, file | `watch`, `stream`, `download`, `images` |
| F. Waktu | Jadwal, kalender, arsip tanggal | `schedule`, `archive` |
| G. Ekstra | Random, ranking, news, guides, community, request | `random`, `top`, `news`, `guides`, `community`, `leaderboard`, `requests` |

Aturan: ambil semua keluarga yang **didukung data situs**. Kalau navigasi situs nggak nunjukin sebuah keluarga, lewati dan catat di `meta.notes`. Jangan maksa bikin mode yang datanya nggak ada.

### Playbook per kategori

| Kategori | Ciri | Paket lengkap (mode) | Contoh |
|---|---|---|---|
| Streaming anime / film / drama | Ada episode, server stream, jadwal rilis | `home`, `banner`, `search`, `filters`, `detail`, `episodes`, `watch`, `stream` (+ direct URL), `schedule`, `random`, `top`, `news`, `community`, `leaderboard`, `requests`, `guides` (sesuai yang ada) | `reanime.js`, `nekopoi.js`, `hentaitv.js` |
| Manga / manhwa / manhua / novel | Ada chapter list, halaman baca (gambar/teks) | `home`, `latest`, `browse`, `search`, `genres`, `genre`, `manga` (detail + chapter), `chapter`, `random` | `kiryuu.js` |
| Short drama / video app | Feed vertikal, episode pendek, API internal | `home`/`feed`, `search`, `categories`, `detail`, `episodes`, `watch`/`play`, `hot-search`, `suggest`, `comments` | `melolo.js` |
| Music / media downloader | Input URL -> metadata + URL media | `resolve` (URL -> metadata + media URL), `search`, `detail` (track/artist/album/playlist), `download`/`preview`, `chart` | `ttdl.js`, `pindl.js`, `fbdl.js`, `igdl.js`, `ytmusic.js` |
| Portal berita / blog / magazine | Artikel, kanal, tag, komentar | `home`, `latest`/`terbaru`, `channels`, `channel`, `article` (detail), `search`, `tag`, `comments`, `author`, `random` | `cnnindo.js` |
| E-commerce / marketplace | Produk, harga, varian, ulasan, toko | `home`/`feed`, `search`, `filters`, `categories`, `product` (detail + varian), `reviews`, `store`, `recommendations`, `flash-sale`/`trending` | - |
| Sosial / komunitas / forum | Post, komentar, profil, voting | `feed`, `search`, `trending`, `profile`, `post` (detail), `comments`, `tags`/`topics`, `leaderboard`, `followers`/`following` | `reanime.js` (community/leaderboard) |
| Docs / wiki / referensi | Halaman dokumentasi, heading, versi | `index`/`sitemap`, `search`, `page`, `toc`, `raw` (markdown), `versions` | - |
| Lirik / teks | Pencarian lagu + isi lirik | `search`, `lyrics`, `artist`, `top`/`chart`, `login`/`refresh` (kalau sesi butuh) | `lyricsify.js` |
| Lowongan / listing / direktori | Daftar item + filter + detail | `search`, `filters`, `detail`, `categories`, `companies` | - |

Catatan penting per kategori:

- **Streaming**: kalau ada embed player, tambahin mode `resolve`/`stream` yang ngeluarin URL `.m3u8`/media langsung; lihat bab [Reverse engineering player](#reverse-engineering-player--video-bagian-sepuh) dan [HLS](#hls--m3u8-checklist).
- **Downloader**: "lengkap" = bisa resolve URL item -> metadata + semua kualitas/varian yang tersedia + opsi simpan file. Kalau layanannya DRM (Spotify full track, Netflix, dll), lengkap = semua yang publik + preview + metadata, dan jelasin batasnya; jangan ngarang.
- **News / e-commerce / sosial**: fokus read-only. Jangan bikin aksi tulis (post, komentar, like, checkout, follow) kecuali user secara eksplisit minta fitur otomasi akun dan paham risikonya.
- **App mobile**: kalau web-nya cuma "pintu masuk" ke API app, pakai playbook app API (`melolo.js`): device constants, headers, signature, status `partial` kalau kena risk control.
- **Web dengan login**: data publik dulu. Data yang butuh login cuma dikerjain kalau user ngasih cookie/session-nya dengan sadar.

### Web yang belum ada di playbook

1. Lihat navigasi utama (header/footer/menu) + `robots.txt`/`sitemap.xml`.
2. Petakan tiap menu ke 7 keluarga di atas.
3. Minimal paket lengkap generic: `home`, `search`, `detail`, `categories`/`filters`, plus fitur unik yang jelas punya data.
4. Kalau ragu antara dua kategori, pilih yang paling banyak datanya; gabungin mode yang relevan.

## Proteksi: kenali dulu, jangan langsung serang

Banyak web nggak bisa di-scrape cuma modal `curl` polos. Urutannya selalu: **diagnosa -> pilih level paling ringan yang cukup -> baru naik level kalau perlu**. Jangan mulai dari browser atau solver kalau ternyata cuma butuh header Referer.

### Tangga proteksi

| Level | Ciri | Cara nembus (teknis) | Contoh |
|---|---|---|---|
| 1. Header gating | 403/404/401 tanpa header tertentu; 200 kalau header ada | Bandingin curl tanpa vs dengan header; copy persis `Referer`, `Origin`, `User-Agent`, `Accept`, `X-Requested-With` | Segmen flixcloud butuh `Referer: https://flixcloud.cc/` |
| 2. Token / nonce / session | Ada `nonce`, `token`, `csrf`, cookie login | Ambil dulu dari halaman/endpoint (token kadaluarsa -> refresh otomatis); cookie login dari user/env | `kiryuu.js` (nonce WordPress), API pakai Bearer |
| 3. Signature dinamis | Header/token berubah tiap request; 400/403 `signature invalid` | Reverse engineer JS/app: cari header, cari fungsi sign, port ke Node, verifikasi test vector | `melolo.js` (X-Argus/X-Ladon/X-Gorgon), `reanime.js` (field map sha256) |
| 4. Rate limit / WAF / IP block | 429 + `Retry-After`, 403 berulang, 52x | Delay + jitter, cache, kurangi paralel; `--resolve` ke IP asli kalau DNS diblokir, IP fallback; jangan spam | `reanime.js` (FALLBACK_IPS + retry 403/429/52x) |
| 5. JS challenge / Turnstile | Body "Just a moment...", `cf-mitigated: challenge`, iframe Turnstile | Cek endpoint API langsung; kalau perlu, browser asli buat solve sekali -> pakai cookie + UA yang sama di curl; refresh kalau expired | `bypasslink.js` |
| 6. DRM / paywall | Widevine/PlayReady/FairPlay, stream terenkripsi kunci lisensi | **Bukan target bypass.** Ambil metadata/preview yang publik atau pakai akses resmi user | Spotify full track, Netflix |

### Diagnosis cepat dari response

| Yang kamu lihat | Kemungkinan | Langkah pertama |
|---|---|---|
| 403/503 + body "Just a moment" / "Checking your browser" | Cloudflare challenge | Cek API endpoint; kalau kena juga, jalankan playbook challenge |
| 200 tapi data kosong, ada header `cf-mitigated: challenge` | Challenge terselubung | Sama seperti atas |
| 401/403 dengan pesan token/expired | Token/session | Refresh token, cek header `Authorization`/cookie |
| 400/403 dengan pesan signature/invalid sign | Signature | Playbook signature |
| 429 + `Retry-After` | Rate limit | Delay, cache, kurangi request |
| 404 padahal URL media benar | Header wajib (Referer/Origin) atau URL expired | Uji tanpa/dengan Referer; resolve ulang |
| Body base64 acak di `.m3u8` | Enkripsi tingkat aplikasi | Bab reverse engineering + HLS |
| Captcha di form login | Turnstile/reCAPTCHA/hCaptcha | Jangan bypass login; minta cookie user yang sudah login |

### Playbook challenge: Turnstile / Cloudflare / JS challenge

1. **Cek apakah semua kena atau cuma HTML**. Challenge Cloudflare sering cuma di halaman; endpoint `/api/`, RSS, `sitemap.xml`, atau endpoint mobile kadang bebas. Probe dulu.
2. **Kalau cuma halaman yang kena, pakai browser asli**:
   - Jalankan browser (Playwright chromium / chrome-devtools MCP) dengan **persistent profile** (`userDataDir`) supaya hasil solve kesimpan.
   - Tunggu challenge lewat: cek cookie `cf_clearance` ada atau title halaman bukan "Just a moment...".
   - Ambil cookie + UA dari context yang sama.
   - Pakai cookie + UA itu di `http()` (curl `-b "name=value; ..."`) dengan IP egress yang sama (cookie challenge terikat IP + UA).
3. **Jangan hardcode cookie** ke source. Simpan di file temp / env var; refresh otomatis kalau dapat 403.
4. **Kalau Turnstile butuh klik/iframe**: tunggu otomatis dulu (sering invisible auto-solve); kalau nggak, klik checkbox/iframe di browser; kalau tetap gagal, minta user solve manual sekali di browser (profil yang sama), lalu lanjut.
5. **Kalau tetap gagal**: lapor jujur lagi kena apa, lalu kasih opsi: (a) user kasih cookie manual (DevTools -> Network -> Copy as cURL), (b) pakai data dari endpoint lain yang nggak diproteksi, (c) berhenti. Jangan ngaku bisa kalau belum bisa.

Contoh harvest cookie (Playwright):

```js
const { chromium } = require("playwright");

async function harvestSession(url, profileDir) {
  const ctx = await chromium.launchPersistentContext(profileDir, { headless: false });
  const page = ctx.pages()[0] || (await ctx.newPage());
  await page.goto(url, { waitUntil: "domcontentloaded" });
  await page.waitForFunction(
    () => !/just a moment|checking your browser/i.test(document.title),
    null,
    { timeout: 60000 }
  );
  const cookies = await ctx.cookies();
  const ua = await page.evaluate(() => navigator.userAgent);
  const cookieHeader = cookies.map((c) => `${c.name}=${c.value}`).join("; ");
  await ctx.close();
  return { cookieHeader, ua };
  // simpan { cookieHeader, ua } ke temp/env, jangan ke source
}
```

Catatan: `bypasslink.js` di workspace melakukan ini (Playwright + PowerShell) buat Turnstile; baca kalau butuh contoh yang lebih lengkap.

### Playbook signature baru (web / app mobile)

1. **Bandingin 2+ request asli**: header mana yang beda tiap request? yang berubah kalau path/query/body/timestamp beda? Catat nama header, panjang, encoding.
2. **Cari di bundle JS**: grep nama header / `sign` / `hmac` / `sha` / `md5` / `timestamp` / `nonce` / `encrypt`; cari pembungkus `fetch` / `XMLHttpRequest` / interceptor; lihat fungsi yang dipanggil tepat sebelum request.
3. **App mobile**: decompile APK (jadx) atau cek library native; cek apa ada port publik yang jelas lisensinya (contoh `melolo.js` port signature dari `INsITdeveloper/melolo-re`, MIT). Catat kredit + lisensi di header `Catatan:`.
4. **Identifikasi input signature**: method + path + query + body + timestamp + device id + salt/kunci. Coba ubah satu variabel di test vector, lihat output berubah atau nggak.
5. **Port ke Node** pakai `crypto` bawaan. Bikin **test vector**: request asli dari browser -> input + header asli; port kamu harus menghasilkan header yang sama (atau lolos di server).
6. **Pisahkan konstanta** (`DEVICE`, `SIGN_KEYS`, `APP_VERSION`) di atas file biar gampang diupdate kalau rotasi. Kalau server nolak, error jelas + cek bundle versi terbaru.
7. **Verifikasi live**: request sukses 200 + data masuk. Kalau cuma jalan 1x, curigai timestamp/nonce/replay protection.
8. **Batas**: cuma buat API yang user punya akses sah. Jangan pakai signature buat akun/identitas orang lain.

### Prinsip keamanan & etika proteksi

- Jangan pernah simpan cookie/token/secret di kode atau docs. Temp file atau env var.
- Jangan pernah minta password user. Kalau butuh login, cukup cookie/session.
- Jangan bypass paywall/DRM. Untuk layanan berbayar: ambil yang publik, atau arahkan ke fitur ekspor resmi / akses yang user bayar sendiri.
- Jangan DDoS-in target pakai retry/paralel. Satu request pelan > seribu request gagal.

## Reverse engineering player & video (bagian "sepuh")

### Loop kerja

1. Kumpulkan bundle/player script (sumber embed + JS). Simpan di temp.
2. Grep string kunci, jangan baca semuanya: `api`, `token`, `m3u8`, `atob`, `subtle`, `derive`, `pbkdf2`, `xor`, `WebAssembly`, `w_payload`, `seed`, `encode`, `decrypt`.
3. Petakan data flow: input (embed id, versi) -> request 1 (SSR/embed) -> token -> endpoint API -> kunci -> playlist -> segmen.
4. Verifikasi tiap lapisan sebelum gabung: status 200? panjang output masuk akal? prefix benar (`#EXTM3U`, `{`, byte 0x47)? JSON valid? Bandingkan dengan network browser kalau bisa.
5. Baru gabungin jadi fungsi. Kalau satu lapisan gagal, isolasi lapisan itu; jangan buang semua.

### Pola kripto yang sering muncul

- **Base64 / XOR**: `Buffer.from(b64, "base64")` lalu XOR byte dengan key berulang, atau sebaliknya. Hasil benar "kelihatan": `#EXTM3U`, `{`, JSON, dsb.
- **Nama field dinamis**: nama field di JSON bisa diturunkan dari seed, mis. `sha256(seed).slice(0, 10)`. Fungsi `flixFieldMap(seed)` di `reanime.js`. Jangan hardcode; turunkan dari seed.
- **Token**: sering `sha256hex(token + suffix).slice(0, 10)` jadi nama field/kunci di response. Curigai kalau lihat nama field hex 10 karakter.
- **WASM**: `WebAssembly.instantiate(buffer, imports)`, tulis input ke memory di offset, panggil export, baca output dari memory. Cari export yang return pointer/length. Kunci 32 byte bisa muncul di memori.
- **PBKDF2 + AES**: `crypto.pbkdf2Sync(pass, salt, iter, len, "sha256")` -> XOR seed -> hash -> `crypto.createDecipheriv("aes-256-cbc", key, iv)`. Perhatikan encoding output (base64/hex/utf8) dan padding.
- **AES-128 segmen HLS**: key 16 byte dari URI `#EXT-X-KEY`; IV dari atribut `IV=0x...` (16 byte hex), atau kalau tidak ada: nomor `EXT-X-MEDIA-SEQUENCE` + indeks segmen sebagai integer 128-bit big-endian.
- **JWT**: baca payload untuk `exp`, `client_ip`, dll. Jangan anggap payload sebagai auth yang valid.
- **Referer / Origin**: fetch manual tanpa header lalu dengan header. Kalau status beda, itu kuncinya. Tulis di kode + docs.

```js
// IV default HLS: nomor media sequence, 128-bit big-endian (taruh di 8 byte terakhir)
const iv = keyIv || (() => {
  const b = Buffer.alloc(16);
  b.writeBigUInt64BE(BigInt(mediaSequence), 8);
  return b;
})();
const decipher = crypto.createDecipheriv("aes-128-cbc", key16, iv);
const ts = Buffer.concat([decipher.update(encrypted), decipher.final()]);
```

### HLS / m3u8 checklist

- Dua jenis playlist: **master** (ada `#EXT-X-STREAM-INF`, `#EXT-X-MEDIA`) vs **media** (ada `#EXTINF`, `#EXT-X-KEY`, segmen).
- Master: parse `BANDWIDTH`, `RESOLUTION`, `CODECS`, `AUDIO`, `SUBTITLES`. Resolve URL relatif dengan `new URL(line, baseUrl)`.
- Media: parse `#EXT-X-KEY:METHOD=AES-128,URI="...",IV=0x...`; URI key bisa relatif; key bisa ganti di tengah playlist. Ada juga `#EXT-X-MAP` (init fMP4) dan `#EXT-X-BYTERANGE`.
- Playlist `--save` remote: URL segmen di dalam playlist harus absolut. Playlist offline (`--download`): path lokal.
- Segmen bisa berekstensi palsu (`.webp` / `.png`) tapi isinya MPEG-TS: cek byte pertama tiap 188 byte = `0x47`. Jangan percaya ekstensi.

```js
function looksLikeTs(buf) {
  if (buf.length < 188) return false;
  let hits = 0, total = 0;
  for (let o = 0; o + 188 <= buf.length; o += 188) { total++; if (buf[o] === 0x47) hits++; }
  return total > 0 && hits / total > 0.98;
}
```

- **Dedupe**: embed yang sama antar server cuma di-resolve / diunduh sekali. Satu objek `direct` dipakai bersama; cek `if (!direct.download && !direct.download_error)` sebelum unduh. Folder unduhan per `aid`: `flixdown/<aid>/`.
- **Expiry & IP binding**: URL master sering JWT ber-`exp` dan terikat `client_ip`. Kembalikan `expires_at`, `expires_in_seconds`, `client_ip`; kasih catatan resolve ulang kalau sudah lewat atau pindah IP.
- **`.mp4` langsung hampir tidak ada**: sumber flixcloud HLS AES-128, bukan file MP4. Jalur `.mp4` = `--download` (dekripsi lokal) lalu remux ffmpeg.
- **ffmpeg remote tidak bisa diandalkan**: segmen `.webp/.png` butuh `-allowed_segment_extensions`, butuh `-protocol_whitelist "file,https,http,tls,tcp,crypto,data,cache"`, dan `-referer` tidak selalu terpropagasi ke segmen (404). Jadi: unduh + dekripsi lokal, tulis playlist offline, baru ffmpeg offline:

```powershell
ffmpeg -i "flixdown\<aid>\master.m3u8" -map 0:v:0 -map 0:a:0 -c copy output.mp4
```

- **Verifikasi media**: segmen terdekripsi cek sync `0x47` (contoh hasil uji: 2975/2975 video, 1093/1093 audio), lalu `ffprobe` output akhir: `ffprobe -v error -show_entries format=duration,size -show_entries stream=codec_name,width,height,channels,sample_rate -of json out.mp4`.
- **Tes bertahap**: uji 1-3 segmen dulu sebelum unduh ratusan segmen. Pantau `video_complete` / `audio_complete`; kalau ada segmen gagal setelah retry, lempar error `Unduhan tidak lengkap: N dari M segmen gagal`.

## Kontrak output & CLI

### Envelope

```json
{
  "creator": "Vexalyn Developer",
  "mode": "stream",
  "statusCode": 200,
  "status": "success",
  "elapsed_time": "3.42 seconds",
  "target_url": "https://...",
  "api_url": "https://...",
  "meta": { "catatan": "bebas" },
  "total_items": 5,
  "data": []
}
```

- `creator` selalu `Vexalyn Developer`. `mode` lowercase. `statusCode` 200 kalau sukses. `elapsed_time` format `"<angka> seconds"`.
- Mode list: `total_items` + `data: []`. Mode detail: `data: {}` tanpa `total_items` (kecuali relevan).
- Error: tidak ada envelope error. CLI cetak `[X] <pesan>` lalu exit code 1. Mode yang bisa sukses sebagian (mis. API internal terkunci) boleh `status: "partial"`.
- CLI mencetak banner + summary + blok JSON setelah `[RAW JSON DATA BUFFER]:`. Buat agen: kalau bisa, `require` module dan panggil `modeX(opts)` buat dapat objek bersih; kalau harus lewat CLI, ambil JSON setelah marker itu.

### Arg parser standar

```js
function parseArgs(argv) {
  const opts = { _: [] };
  for (let i = 0; i < argv.length; i++) {
    const a = argv[i];
    if (!a.startsWith("--")) { opts._.push(a); continue; }
    const eq = a.indexOf("=");
    if (eq !== -1) { opts[a.slice(2, eq)] = a.slice(eq + 1); continue; }
    const key = a.slice(2), next = argv[i + 1];
    if (next !== undefined && !next.startsWith("--")) { opts[key] = next; i++; }
    else opts[key] = true;
  }
  return opts;
}
```

### Konvensi penamaan & bahasa

- Identifier, nama file, nama mode, nama field JSON: **Inggris**, camelCase / snake_case konsisten.
- Pesan ke user, banner, error, komentar penjelas: **Indonesia casual** (sesuai file yang ada).
- Komentar cuma buat "kenapa" yang tidak kelihatan dari kode (quirk crypto, kenapa `--resolve`, kenapa Referer). Jangan komentar "apa".

## Skeleton file

```js
/**
 * Project     : <Nama> Scraper
 * Platform    : <Nama Situs/App>
 * Base URL    : https://contoh.com
 * Language    : JavaScript
 * Runtime     : Node.js
 * Developer   : Vexalyn Dev
 */

"use strict";

const { execFile } = require("child_process");
// require built-in lain seperlunya: crypto, fs, path

const C_PURPLE = "\x1b[35m";
const C_PINK = "\x1b[95m";
const C_BLUE = "\x1b[94m";
const C_CYAN = "\x1b[96m";
const C_GREEN = "\x1b[92m";
const C_RED = "\x1b[91m";
const RESET = "\x1b[0m";

const SITE = "https://contoh.com";
const UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36";

/* ================= NETWORK ================= */
// runCurl, http / httpBuffer, apiGet, buildQuery

/* ================= PARSER ================= */
// decodeEntities, stripTags, cleanText, extractState, normalizer

/* ================= MODES ================= */
async function modeHome(opts) { /* return { target_url, api_url, meta, total_items, data } */ }

/* ================= CLI ================= */
// parseArgs, modeHelp, printSummary, optStr, flagOn: ikuti pola file yang sudah ada
async function main() {
  const opts = parseArgs(process.argv.slice(2));
  const mode = String(opts._.shift() || "").toLowerCase();
  if (!mode || mode === "help" || opts.help) return modeHelp();
  const t0 = Date.now();
  let payload;
  if (mode === "home") payload = await modeHome(opts);
  else throw new Error(`Mode tidak dikenal: ${mode}`);
  const elapsed = Number(((Date.now() - t0) / 1000).toFixed(2));
  const response = { creator: "Vexalyn Developer", mode, statusCode: 200, status: "success", elapsed_time: `${elapsed} seconds`, ...payload };
  printSummary(response);
}

module.exports = { SITE, http, parseArgs, modeHome, /* ... */ };

if (require.main === module) {
  main().catch((err) => {
    console.log(`${C_RED}[X] ${err && err.message ? err.message : err}${RESET}`);
    process.exitCode = 1;
  });
}
```

Struktur file nyata (besar) memakai pemisah section komentar: `/* ===== NETWORK ===== */`, `PARSER`, `NORMALIZERS`, `MODES`, `SUMMARY`, `HELP`, `MAIN`. Ikuti itu biar file 2000+ baris tetap kebaca.

## Definisi selesai

Centang semua sebelum bilang "beres":

- [ ] Recon dilakukan dulu (bukan langsung nulis kode); prompt ambigu sudah diklarifikasi, kecuali user bilang "lengkap" atau kasih target spesifik.
- [ ] Kalau "lengkap": semua mode dari playbook kategori sudah ada (+ alias + `--help`).
- [ ] Proteksi yang ketemu sudah ditangani atau dilaporkan dengan opsi jelas; cookie/token nggak di-hardcode.
- [ ] Header standar ada di baris paling atas (Project, Platform, Base URL, Language, Runtime, Developer).
- [ ] `node --check file.js` lolos.
- [ ] Mode baru / yang diubah dites **live**, bentuk output dicek (bukan cuma status success).
- [ ] Error path dites: input kosong / salah -> pesan jelas, exit code 1.
- [ ] `--help` up to date (mode, opsi, contoh).
- [ ] `module.exports` up to date.
- [ ] Docs (`README/<file>.md` atau `--help`) akurat, contoh nyata.
- [ ] Tidak ada file tes / output nyangkut di folder project.
- [ ] Credit developer tetap ada.

## Troubleshooting

| Gejala | Penyebab umum | Aksi |
|---|---|---|
| `HTTP 0` / curl hang | Timeout, jaringan, DNS | Naikkan `--timeout`, cek `curl.exe -v`, coba IP fallback / `--ip` |
| `403` / `429` / `52x` terus | Cloudflare / WAF / rate limit | Coba IP fallback, cek UA & Referer, pelan-pelan (jangan spam) |
| Body "Just a moment..." / header `cf-mitigated: challenge` | Challenge Cloudflare / Turnstile | Jalankan playbook challenge: harvest cookie + UA lewat browser, pakai di `http()` |
| `400` / `403` dengan pesan signature invalid | Signature dinamis | Jalankan playbook signature baru |
| `401` / `403` token expired | Sesi/token | Refresh token; kalau perlu login, minta cookie user |
| Response HTML padahal harusnya JSON | Kena challenge / redirect | Cek status + 200 karakter awal body, butuh cookie/header khusus |
| `JSON tidak valid` | Response kosong / HTML | Log 200 karakter awal ke temp, cek status, cek endpoint |
| `data` kosong padahal 200 | Selector / nama field berubah | Lihat response asli, cek `flixFieldMap` / parser state |
| `master playlist tidak berisi varian` | Struktur embed berubah / token expire | Resolve ulang; kalau masih, bedah ulang field map |
| `Unduhan tidak lengkap: N/M segmen gagal` | Jaringan putus / URL expire | Jalankan ulang `--download`, cek status per segmen |
| ffmpeg 404 / `not in allowed_segment_extensions` / `Option referer not found` | Remote segmen butuh Referer & ekstensi aneh | Pakai `--download` lokal, remux offline |
| Video hasil tidak bisa diputar | Segmen belum didekripsi / IV salah / audio salah | Cek sync `0x47`, cek `key.bin` 16 byte + IV, `ffprobe` |
| Data cuma dapat sebagian, sisanya terkunci | Risk control / perlu login | Kembalikan `status: "partial"` + `meta.notes`, jangan ngarang |
| `node -e` error aneh di PowerShell | Quoting bug | Tulis file tes `.js` di temp, jangan inline `node -e` |
| File gagal ditulis / terkunci | Proses lain masih pegang file | Tutup handle, pakai nama folder baru |

## Catatan lingkungan (Windows)

- PowerShell: `curl` = alias `Invoke-WebRequest`; **selalu `curl.exe`**.
- Temp kerja yang disarankan: `C:\Users\ASUS\AppData\Local\Temp\opencode` (atau subfolder sendiri di `%TEMP%`).
- Script tes bantu: tulis file `.js` di temp lewat tool write, jalankan `node <file>`. Hindari `node -e` dengan kutip kompleks.
- `package.json` di root workspace ini punya project lain (`samehadaku`). Jangan diedit. Scraper baru sebaiknya zero-dependency (Node built-ins + `curl.exe`); pakai dependency yang sudah ada (`cheerio`, `playwright`) hanya kalau memang perlu.
- Sebelum menjalankan file: `node --check file.js`.
- Jangan `Get-Content` file config besar seperti `~/.config/opencode/opencode.json` (isinya ratusan KB).

## Contoh nyata di workspace ini

| File | Pola yang bisa dicuri | Baca kalau... |
|---|---|---|
| `reanime.js` | SvelteKit `kit` SSR + API JSON + Cloudflare `--resolve` + flixcloud (WASM, XOR, AES-256/128) + HLS + `--download` + module | Mau contoh paling lengkap: scraper + reverse engineer + offline download |
| `kiryuu.js` | WordPress AJAX + nonce + cheerio + JSON-LD + `scrape()` envelope | Target HTML/AJAX/WordPress |
| `melolo.js` | API internal app + signed headers (X-Argus/X-Ladon/X-Gorgon) + device constants + status `partial` | Target API aplikasi mobile / signature |
| `cnnindo.js` | Portal berita: home, terbaru, channels, channel, article, search, tag, random | Target berita / magazine |
| `nekopoi.js`, `hentaitv.js` | Streaming video: catalog, genre, detail, stream/watch, jadwal, random | Target streaming selain reanime |
| `lyricsify.js` | Pencarian lirik + refresh/login token + TUI | Target lirik / teks + sesi login |
| `ytmusic.js`, `ttdl.js`, `pindl.js`, `fbdl.js`, `igdl.js` | Ekstraksi URL media + streaming ke file | Target downloader media sosial |
| `bypasslink.js` | Browser asli (Playwright / PowerShell) buat challenge Turnstile | `curl` sudah tidak cukup, butuh eksekusi browser |
| `Cli-interactive/*.js` | TUI yang `require` scraper sebagai module | Mau bikin antarmuka interaktif |
| `README/reanime.md`, `README/melolo.md` | Gaya dokumentasi: ringkas, tabel, contoh nyata, credit | Mau nulis docs scraper |

Urutan baca buat pemula: `kiryuu.js` dan `cnnindo.js` (paling mudah dibaca) -> `reanime.js` (level dewa) -> `reanime.md` (dokumentasi).

## Etika & batas

- Alat ini untuk akses data publik dan belajar. Hormati `robots.txt`, ToS, dan rate limit situs target.
- Jangan hammer API (scraper ini sengaja single-thread per request; paralel cuma untuk unduhan segmen yang memang didesain paralel).
- Jangan bypass DRM / paywall. Jangan pakai cookie atau kredensial orang lain tanpa izin.
- Default-nya read-only: jangan bikin aksi tulis (post, komentar, like, checkout) tanpa permintaan eksplisit.
- Jangan commit cookie, token, atau data pribadi ke kode / docs.
- Jangan pakai buat distribusi konten bajakan. Tanggung jawab pemakaian ada di pengguna.

---

## Kredit & hak cipta

| | |
|---|---|
| Developer | **Vexalyn Developer** (Vexalyn Dev) |
| Skill | **King Scraper** (`king-scraper.md`) |
| Hak cipta | © 2026 Vexalyn Developer. Seluruh isi skill, dokumentasi, dan contoh di dalamnya. All rights reserved. |
| Proyek terkait | `reanime.js`, `kiryuu.js`, `melolo.js`, dan scraper lain di workspace Vexalyn Scraper |
| Redistribusi | Boleh dipakai & dibagikan, sertakan credit developer ini. |

*Dibuat dari pengalaman scrape beneran: curl `--resolve`, SvelteKit SSR, WordPress nonce, API internal app, signature, Turnstile, WASM, AES, HLS, dan ffmpeg. Kalau target berubah, skill ini juga harus ikut di-update.*
