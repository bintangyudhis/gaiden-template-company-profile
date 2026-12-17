# Gaiden Template: Company Profile

Lima template company profile HTML statis dan Tailwind CSS, teks Bahasa
Indonesia, siap disalin untuk perusahaan jasa, studio, konsultan, arsitek,
perusahaan teknologi, dan firma profesional.

Semua nama perusahaan, orang, proyek, klien, angka, dan testimoni di repo ini
contoh fiktif. Ganti semuanya dengan data nyata perusahaan Anda sebelum
halaman dipakai publik. Jangan biarkan nama contoh, foto contoh, atau klaim
contoh tampil sebagai fakta.

## Isi repo

| Folder | Gaya | Cocok untuk |
| --- | --- | --- |
| `template-01/` | Studio desain hitam putih plus violet, sapaan satu kata raksasa | Studio desain, agency, konsultan merek |
| `template-02/` | Konsultan korporat navy dan amber | Konsultan manajemen, keuangan, operasi |
| `template-03/` | Arsitek dan interior krem hangat | Studio arsitek, interior, renovasi |
| `template-04/` | Perusahaan teknologi slate dan biru | Software house, integrator sistem |
| `template-05/` | Firma jasa profesional hijau tua dan ivory | Firma pembukuan, pajak, dokumen usaha |

`index.html` di root adalah galeri yang menautkan kelima template. Tiap
template satu berkas `index.html` mandiri, tidak bergantung folder lain,
jadi satu folder bisa disalin sendiri.

## Cara kerja bisnis template ini

Template ini bahan awal, bukan situs jadi. Alur pakainya:

1. Pilih gaya yang paling dekat dengan usaha Anda dari galeri.
2. Salin folder template itu ke tempat hosting Anda.
3. Ganti teks, foto, warna, alamat, dan kontak dengan data perusahaan Anda.
4. Hubungkan formulir kontak ke layanan pengiriman pesan.
5. Terbitkan. Perbarui isi dengan mengedit berkas HTML yang sama.

Tidak ada basis data, tidak ada panel admin, dan tidak ada biaya langganan
dari template ini. Biaya yang mungkin ada hanya hosting, domain, dan layanan
formulir bila Anda memilih yang berbayar.

## Cara menjalankan lokal

Tidak perlu memasang apa pun. Buka `index.html` di peramban, atau jalankan
server statis sederhana dari folder repo:

```bash
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`. Cara server lebih mirip hosting asli,
terutama untuk tautan antar folder.

## Cara mengganti teks, foto, dan warna

### Teks

Buka `index.html` template pilihan Anda di editor teks. Semua teks terlihat
langsung di HTML. Cari kata `contoh` dan `fiktif` untuk menemukan bagian
yang wajib diganti. Periksa juga judul tab peramban di tag `title` dan
keterangan di meta `description`.

### Foto

Foto contoh memakai `picsum.photos` dengan seed, misalnya
`https://picsum.photos/seed/gaiden-karya1/1200/700`. Ganti alamat `src`
dengan foto Anda sendiri. Simpan foto di folder yang sama, misalnya
`foto/kantor.jpg`, lalu tulis `src="foto/kantor.jpg"`. Ganti juga teks `alt`
dengan keterangan foto yang sebenarnya. Pertahankan `width`, `height`, dan
`loading="lazy"` supaya halaman tidak melompat saat foto dimuat.

### Warna dan huruf

Di bagian atas tiap berkas ada konfigurasi Tailwind:

```html
<script>tailwind.config={theme:{extend:{colors:{ink:'#0a0a0a',paper:'#ffffff',accent:'#6d28d9',muted:'#525252'}}}}</script>
```

Ubah nilai hex `ink` (teks utama), `paper` (latar), `accent` (warna aksen
dan tombol), dan `muted` (teks sekunder). Jaga kontras teks terhadap latar
minimal 4,5 banding 1. Huruf diatur di `fontFamily` pada konfigurasi yang
sama. Bawaan memakai huruf sistem, jadi tidak ada unduhan font.

## Formulir kontak

Formulir bawaan tidak mengirim apa pun. Tombol kirim hanya menampilkan
pesan bahwa formulir belum terhubung. Pilih salah satu cara berikut.

### Formspree

Buat formulir di Formspree, lalu ubah tag form menjadi:

```html
<form action="https://formspree.io/f/KODE_ANDA" method="POST">
```

Hapus atribut `data-contoh` supaya pesan contoh tidak muncul. Nama kolom
`nama`, `email`, dan `pesan` sudah terisi.

### Netlify Forms

Bila hosting di Netlify, tambahkan atribut `name="kontak"` dan
`data-netlify="true"` pada tag form, dan hapus `data-contoh`. Netlify
mendeteksi formulir saat deploy.

### API sendiri

Arahkan `action` ke endpoint Anda atau tangani kiriman dengan JavaScript
`fetch`. Validasi tetap wajib di server. Jangan menaruh kunci API rahasia
di HTML, karena siapa pun bisa membacanya.

## Tailwind CDN dan versi produksi

Template memakai Tailwind Play CDN dari `https://cdn.tailwindcss.com`
supaya bisa dibuka langsung tanpa proses build. CDN ini cocok untuk mencoba
dan situs kecil. Untuk produksi yang serius, compile Tailwind menjadi satu
berkas CSS:

```bash
npm install -D tailwindcss
npx tailwindcss -i input.css -o output.css --content "./template-01/index.html"
```

Lalu ganti dua tag script Tailwind dengan
`<link rel="stylesheet" href="output.css">`. Kelas warna khusus `ink`,
`paper`, `accent`, dan `muted` perlu didefinisikan di konfigurasi Tailwind
proyek Anda.

## Aksesibilitas dan gerak

Tiap template memakai HTML semantik, tautan lewati ke isi, label formulir
yang terlihat, fokus keyboard yang jelas, dan teks alternatif foto. Animasi
muncul saat scroll memakai IntersectionObserver dan mati otomatis bila
pengunjung mengaktifkan `prefers-reduced-motion`. Tanpa JavaScript, isi
tetap terbaca.

## Dependensi

| Dependensi | Versi | Keterangan |
| --- | --- | --- |
| Tailwind CSS Play CDN | terbaru dari cdn.tailwindcss.com | Kelas utilitas, dimuat dari CDN |
| picsum.photos | layanan foto contoh | Hanya foto contoh, wajib diganti |
| Peramban modern | - | HTML, CSS, JavaScript vanilla tanpa library lain |

Tidak ada dependensi yang dipasang di komputer Anda untuk menjalankan
template ini.

## Lisensi dan kredit referensi

Repo ini lisensi MIT, lihat berkas `LICENSE`. Anda boleh memakai, mengubah,
dan menjual hasil ubahan Anda.

Template-01 mengikuti struktur dan arah desain referensi
[8bsite/design-studio-website-template](https://github.com/8bsite/design-studio-website-template)
yang berlisensi MIT, diverifikasi 17 Desember 2026. Template ini dibangun
ulang sebagai HTML dan Tailwind dengan teks Bahasa Indonesia dan branding
Gaiden, bukan fork dan bukan salinan berkas referensi. Fakta demo referensi
tidak dipakai.
