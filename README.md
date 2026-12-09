# Adrian L Tobing — Portfolio

Situs portfolio satu halaman. HTML, CSS, dan JavaScript biasa — tanpa framework, tanpa build step.
Cukup unggah isinya ke hosting statis mana pun.

## Struktur

```
index.html            halaman utama; seluruh konten Bahasa Indonesia ada di sini sebagai HTML
assets/style.css      seluruh gaya
assets/site.js        toggle bahasa, drawer, sticky header, scroll reveal, parallax
assets/*.png, *.svg   foto, favicon, apple touch icon, gambar Open Graph
robots.txt            mengizinkan semua crawler, menunjuk ke sitemap
sitemap.xml           satu URL
.nojekyll             mencegah GitHub Pages memproses ulang file
```

## Dua bahasa

Bahasa Inggris adalah bahasa default dan ditulis langsung di `index.html`, jadi mesin
pencari membacanya tanpa menjalankan JavaScript. Bahasa Indonesia disimpan sebagai kamus
di `assets/site.js` dan ditukar saat pengunjung menekan ID. Pilihannya disimpan di
`localStorage`, jadi kunjungan berikutnya mengingat pilihan terakhir.

Untuk mengubah teks, sunting dua tempat:

- Inggris — langsung di `index.html`
- Indonesia — di objek `DICT` pada baris pertama `assets/site.js`

Setiap elemen yang bisa diterjemahkan punya atribut `data-i18n` berisi kunci kamusnya,
misal `data-i18n="services.0.title"`. Atribut seperti `alt` dan `aria-label` memakai
`data-i18n-attr="alt:profileAlt"`.

## Deploy ke GitHub Pages

1. Buat repository bernama `adrianlt.github.io` (atau repository biasa).
2. Unggah seluruh isi folder ini ke akar repository.
3. Settings → Pages → Source: Deploy from a branch → `main` / `(root)`.
4. Situs aktif di `https://adrianlt.github.io`.

### Memakai domain sendiri

1. Settings → Pages → Custom domain → isi domain Anda, Save.
2. Di penyedia DNS, untuk apex domain buat empat A record ke
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
   Untuk www, buat CNAME ke `adrianlt.github.io`.
3. Tunggu DNS menyebar, lalu centang **Enforce HTTPS**.

Setelah domainnya aktif, ganti alamat lama di tiga tempat:
`<link rel="canonical">` dan `og:url` di `index.html`, serta `sitemap.xml` dan `robots.txt`.

## Catatan

- Font dimuat dari Google Fonts. Untuk menghilangkan ketergantungan itu, unduh
  Plus Jakarta Sans dan Bricolage Grotesque, letakkan di `assets/fonts/`, lalu ganti
  tag `<link>` dengan aturan `@font-face`.
- Gerakan scroll dimatikan otomatis bila pengunjung mengaktifkan `prefers-reduced-motion`.
