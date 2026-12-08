# dupoin-shared-hosting

File deployment untuk landing page **dupoin.web.id** — All-in-One Trading App PT Dupoin Futures Indonesia (broker berlisensi BAPPEBTI sejak 2004).

## Isi repository

| File | Fungsi |
|---|---|
| `index.html` | Landing page utama (self-contained: animasi, ticker live, widget WhatsApp, FAQ, JSON-LD schema lengkap) |
| `404.html` | Halaman error kustom (noindex) |
| `.htaccess` | Apache: paksa HTTPS, redirect www → non-www, gzip, cache, header keamanan |
| `robots.txt` | Membuka akses Google/Bing + 21 bot AI (GPTBot, ClaudeBot, PerplexityBot, dst.) |
| `sitemap.xml` | Peta situs untuk Search Console |
| `llms.txt` | Ringkasan bisnis siap-kutip untuk mesin pencari AI (llmstxt.org) |
| `manifest.webmanifest` | Metadata PWA |
| `security.txt` + `.well-known/security.txt` | Standar keamanan RFC 9116 |
| `og-image.jpg` | Thumbnail share WhatsApp/IG/X (1200×630) |
| `favicon.ico`, `favicon-32/192/512.png`, `apple-touch-icon.png` | Set favicon lengkap |
| `5bd93549a341268e5983298cd922dd98.txt` | Kunci IndexNow (wajib di root) |
| `PANDUAN/PANDUAN-UPLOAD.txt` | Panduan upload + aktivasi SEO step-by-step |

## Deploy ke shared hosting

1. **cPanel / File Manager**: upload semua file ke `public_html` (aktifkan *Show Hidden Files* agar `.htaccess` ikut).
2. **Via Git (jika hosting mendukung)**: `git pull` repo ini ke `public_html`.
3. Selesai — `index.html` self-contained, tanpa build step.

## Setelah online (urutan wajib)

1. Tes `https://dupoin.web.id/` + redirect `www` + halaman 404.
2. Daftar **Google Search Console** → submit `sitemap.xml` → *Request Indexing*.
3. Daftar **Bing Webmaster Tools** → impor dari GSC → submit sitemap.
4. Panggil **IndexNow** (perintah lengkap ada di `PANDUAN/PANDUAN-UPLOAD.txt`).

Lisensi nomor perizinan & kontak resmi tercantum pada halaman (footer) dan `llms.txt`.
