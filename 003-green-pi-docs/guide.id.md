<!-- guide.id.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — panduan pengguna

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html">Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html" selected>Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*Ilustrasi menampilkan antarmuka dalam bahasa Inggris.*

*Versi singkat: [quick-start.id.md](quick-start.id.md)*

Green π adalah ekstensi Chrome yang mencari di semua halaman situs sekaligus: berdasarkan teks yang terlihat, sumber HTML, selektor CSS, atau XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Daftar isi

1. [Cara kerja](#cara-kerja)
2. [Membuka panel](#membuka-panel)
3. [Sekilas tentang panel](#sekilas-tentang-panel)
4. [Memindai situs](#memindai-situs)
5. [Pencarian](#pencarian)
6. [Mengolah hasil](#mengolah-hasil)
7. [Mencari dari menu halaman](#mencari-dari-menu-halaman)
8. [Audit SEO](#audit-seo)
9. [Laporan dan menghapus halaman tersimpan](#laporan-dan-menghapus-halaman-tersimpan)
10. [Pengaturan](#pengaturan)
11. [Kueri yang berguna](#kueri-yang-berguna)
12. [Privasi](#privasi)
13. [Jika ada masalah](#jika-ada-masalah)

## Cara kerja

![Pindai sekali — cari sesering yang Anda mau](images/how-it-works.svg)

1. **Pindai.** Ekstensi membaca sitemap situs dan mengunduh setiap halaman yang tercantum di sana.
2. **Simpan.** HTML halaman disimpan di browser, di perangkat Anda.
3. **Cari.** Setiap pencarian memeriksa halaman yang tersimpan, sehingga cepat dan tidak memuat situs lagi.

Pindai ulang situs jika isinya sudah berubah: pemindaian baru menggantikan halaman yang tersimpan.

## Membuka panel

Klik ikon Green π di bilah alat Chrome. Panel samping terbuka di sebelah halaman. Jika ikonnya tersembunyi, buka menu Ekstensi (ikon kepingan puzzle) lalu sematkan Green π.

Secara default ekstensi berbahasa Inggris. Untuk mengganti bahasa, tekan tombol roda gigi di sudut panel dan pilih bahasa di daftar **Bahasa**.

Bahasa Anda belum ada, atau Anda menemukan kesalahan dalam terjemahan? Usulan untuk menerjemahkan Green π ke bahasa lain mana pun sangat diterima: tulis ke [lecosson@gmail.com](mailto:lecosson@gmail.com).

Panel selalu bekerja dengan situs di tab aktif. Pindah ke tab lain, dan baris **Situs** ikut berubah.

## Sekilas tentang panel

![Panel samping](images/panel.svg)

| # | Bagian | Kegunaannya |
|---|--------|-------------|
| 1 | **Tindakan** | `Pindai situs`, `Audit SEO`, `Laporan`, `Bersihkan log`, `Hentikan tindakan` |
| 2 | **Status**, **Situs**, **Pindaian terakhir**, **Dipindai** | Apa yang sedang dikerjakan ekstensi, situs di tab aktif, kapan situs dipindai, dan berapa halaman yang tersimpan |
| 3 | **Cari** | Daftar jenis pencarian, kolom kueri, dan tombol `Cari` |
| 4 | Konsol | Pesan kemajuan, halaman yang ditemukan, dan setelah pencarian dengan hasil, tombol hasil di bagian bawah |
| 5 | Pengaturan | Tombol roda gigi di sudut |

Pada panel yang sempit, kontrol berada di atas dan konsol di bawah. Lebarkan panel, dan keduanya berdampingan.

Selama pemindaian atau pencarian berjalan, kontrol dinonaktifkan. Hanya `Bersihkan log` dan `Hentikan tindakan` yang tetap bisa dipakai.

## Memindai situs

1. Buka halaman mana pun di situs itu.
2. Tekan **Pindai situs**.

Ekstensi membaca `https://your-site/sitemap.xml`, mengikuti sitemap bertingkat, lalu mengunduh halaman satu per satu. Baris **Dipindai** menunjukkan kemajuannya, misalnya `57 / 128`. Konsol menampilkan setiap halaman dan, di akhir, `✅ Selesai, halaman tersimpan: 128 / 128`.

Yang perlu diketahui:

- **Hanya halaman dari sitemap yang dipindai.** Halaman yang tidak tercantum di sana tidak disimpan dan tidak bisa ditemukan.
- **HTML disimpan persis seperti yang dikirim server.** Konten yang ditambahkan JavaScript belakangan di browser tidak ikut tersimpan.
- **Pemindaian baru menggantikan halaman lama** situs ini. Jika sitemap kosong atau tidak bisa dibaca, halaman lama tetap disimpan.
- **Pemindaian tidak membebani situs.** Ada jeda antarhalaman (lihat [Pengaturan](#pengaturan)). Jika situs menjawab "terlalu banyak permintaan" (HTTP 429), ekstensi menunggu lalu mencoba lagi. Permintaan yang tidak dijawab dihentikan setelah 30 detik.
- **Anda bisa menghentikannya.** Tekan `Hentikan tindakan`. Halaman yang sudah tersimpan tetap ada.
- Sitemap terkompresi (`.xml.gz`) didukung.

## Pencarian

Pilih jenis pencarian di daftar di samping label **Cari**, ketik kueri, lalu tekan Enter atau tombol `Cari`.

![Jenis pencarian](images/search-types.svg)

| Jenis | Yang dicari | Contoh kueri | Menemukan halaman yang |
|-------|-------------|--------------|------------------------|
| **teks** | Teks halaman, tanpa tag | `free shipping` | menampilkan kata-kata ini kepada pengunjung |
| **teks Regex** | Teks yang sama, dengan ekspresi reguler | `\d+ items? left` | teksnya cocok dengan pola |
| **sumber** | HTML mentah: tag, atribut, komentar, skrip | `gtm.js` | HTML-nya memuat string ini |
| **sumber Regex** | HTML mentah, dengan ekspresi reguler | `<meta name="robots"[^>]*noindex` | HTML-nya cocok dengan pola |
| **CSS** | Elemen, seperti `document.querySelectorAll()` | `img:not([alt])` | punya setidaknya satu elemen yang cocok dengan selektor |
| **XPath** | Elemen, dengan ekspresi XPath 1.0 | `//h2[not(preceding::h1)]` | punya setidaknya satu node yang dipilih ekspresi |

Rinciannya:

- **teks** dan **sumber** tidak membedakan huruf besar dan kecil: `Price` menemukan `price` dan `PRICE`. Ekspresi reguler juga tidak membedakannya.
- **Kueri diperiksa saat Anda mengetik.** Selektor CSS, ekspresi XPath, atau ekspresi reguler yang salah disorot merah disertai penjelasan, dan pencarian tidak dimulai.
- **Kueri tetap ada di kolom saat Anda mengganti jenis.** Sudah mengetik teks dan ingin mencarinya di sumber? Cukup ganti jenisnya.
- **Setiap halaman yang ditemukan menempati dua baris di konsol**: tautan, lalu di bawahnya judul dan jumlah kecocokan dalam tanda kurung. Tautan atau judul yang panjang dipotong dengan elipsis. Klik tautan untuk membuka halaman di tab baru. Setelah pencarian **teks**, tautan menggulir halaman yang dibuka ke kata-kata yang ditemukan.
- **CSS dan XPath dapat menampilkan elemennya sendiri.** Ini fungsi eksperimental, lihat [Fitur eksperimental](#fitur-eksperimental). Jika diaktifkan, kotak centang **Cari node** muncul di bawah baris pencarian.
- **Biarkan panel terbuka selama pencarian.** Menutupnya menghentikan pencarian.

### Riwayat pencarian

Klik kolom kueri untuk melihat kueri Anda sebelumnya pada jenis pencarian ini; mulailah mengetik untuk menyaringnya. Tombol panah berpindah di dalam daftar, Enter memilih.

Untuk menghapus satu kueri, klik tanda silang di barisnya atau sorot baris itu lalu tekan Shift+Delete. Untuk menghapus semuanya, buka [Pengaturan](#pengaturan).

## Mengolah hasil

Jika pencarian menemukan sesuatu, tombol untuk hasil muncul di bagian bawah konsol, di bawah halaman yang ditemukan:

| Tombol | Fungsinya |
|--------|-----------|
| `Buka semua (N)` | Membuka setiap halaman yang ditemukan di tab baru. Jika lebih dari 10 halaman, ekstensi bertanya dulu. |
| `Salin URL` | Menyalin alamat, satu per baris. |
| `Salin tabel` | Menyalin tabel: judul, kecocokan, alamat. Tempelkan ke dokumen atau spreadsheet, dan bentuknya tetap tabel. |
| `Ekspor CSV` | Mengunduh `search-results.csv`. |
| `salin node` | Hanya setelah pencarian dengan **Cari node** aktif: menyalin semua node yang ditemukan dari semua halaman, satu per baris. |
| `salin hasil` | Hanya setelah pencarian dengan **Pascaproses** aktif: menyalin hasil kode Anda, satu item per baris. |

Tombol tetap berada di bagian bawah konsol sampai pencarian berikutnya, pemindaian berikutnya, klik `Bersihkan log`, atau perpindahan ke situs lain.

## Fitur eksperimental

Dua fungsi bersifat eksperimental. Keduanya nonaktif secara default. Aktifkan di [Pengaturan](#pengaturan), pada bagian **Fitur eksperimental**:

- **Cari node** — kotak centang **Cari node** di bawah baris pencarian, hanya untuk CSS dan XPath;
- **Pascaproses** — kotak centang **Pascaproses**, yang hanya bisa diaktifkan jika **Cari node** aktif. Mematikan **Cari node** juga mematikan **Pascaproses**.

Fungsi eksperimental dapat berubah atau dihapus di versi berikutnya.

### Cari node

Jika kotak centang aktif, konsol menampilkan elemen (node) yang ditemukan di bawah setiap halaman yang ditemukan:

- elemen ditampilkan sebagai HTML-nya, misalnya `<a href="/about">About</a>`;
- untuk XPath, atribut menampilkan nilainya, misalnya `https://example.com` untuk `//a/@href`, dan node teks menampilkan teksnya;
- setiap elemen satu baris; elemen yang panjang dipotong dengan elipsis di konsol dan ditampilkan penuh di `salin node`, `salin tabel`, dan berkas CSV;
- konsol menampilkan 10 elemen pertama dari sebuah halaman, dan menyebutkan berapa banyak lagi.

**Batasan — mohon baca.** Pencarian dapat menemukan sangat banyak node (misalnya `div` di halaman besar), jadi ekstensi menjaga hasilnya dalam batasan berikut:

- **hingga 1000 node per halaman** — sisa node halaman tidak disimpan;
- **setiap node hingga 10000 karakter** — node yang lebih panjang dipotong dengan elipsis;
- di konsol, 10 node pertama sebuah halaman ditampilkan, masing-masing dipotong hingga 500 karakter.

Dengan kotak centang aktif, `salin tabel` dan berkas CSV berisi satu baris per node, dan data halaman diulang di setiap baris.

### Pascaproses

**Pascaproses** memungkinkan Anda menulis JavaScript sendiri yang memproses semua node yang ditemukan sekaligus, setelah pencarian memeriksa setiap halaman. Hasilnya menggantikan daftar node.

Tulis hanya isi fungsi di kolom teks. Ekstensi membungkusnya seperti ini:

```
function postprocess(found) {
    ...your code...
}
```

`found` adalah larik objek `{ url, node }`: alamat halaman dan satu node yang ditemukan di halaman itu. Larik berisi node dari semua halaman yang ditemukan, sesuai urutan halaman. Apa pun yang dikembalikan fungsi (`return`) menjadi hasilnya. Hasil yang bukan larik dihitung sebagai satu item.

Contoh:

```
return found.map(({url, node}) => url + " " + node.outerHTML);
```

```
return [...new Set(found.map(({node}) => node.outerHTML))];
```

```
return found.map(({url}) => url);
```

Hal yang perlu diketahui:

- **Kode dijalankan sekali**, saat pencarian selesai, atas node dari semua halaman.
- **Bandingkan string, bukan node.** Dua node dengan HTML yang sama adalah dua objek berbeda bagi kode, sehingga `Set` dari node tidak menghapus duplikat. Gunakan `node.outerHTML` (atau `node.value` untuk atribut).
- **Hasil ditampilkan setelah daftar halaman**: konsol menampilkan 10 baris pertama, dan baris `✅ Hasil pascaproses: N` memberikan totalnya. `salin hasil` menyalin semua baris, hingga 100000 baris, masing-masing hingga 10000 karakter.
- **Batas yang sama berlaku untuk node** seperti di **Cari node**: hingga 1000 node per halaman.
- **Kode diperiksa saat Anda mengetik.** Kesalahan sintaksis ditampilkan di bawah kolom, dan pencarian tidak dimulai selama kesalahan itu ada.
- **Kesalahan saat kode berjalan** (misalnya `found[0].node.foo.bar`) menghentikan pencarian dan ditampilkan di konsol.
- **Kode boleh berjalan paling lama 30 detik.** Proses yang lebih lama dihentikan dengan pesan.
- **Memori.** Node dari setiap halaman yang ditemukan disimpan di memori hingga pencarian selesai. Di situs yang sangat besar dengan kueri yang cocok hampir di semua halaman, ini bisa memakai banyak memori; gunakan kueri yang lebih sempit dalam kasus itu.
- **Kode tidak dapat mengakses jaringan.** Kode berjalan di halaman terpisah milik ekstensi tanpa akses ke internet atau ke situs.

## Mencari dari menu halaman

![Mencari dari menu konteks halaman](images/context-menu.svg)

Klik kanan di halaman situs yang sudah dipindai:

| Klik kanan pada | Item menu | Yang dicari |
|-----------------|-----------|-------------|
| Teks yang dipilih | `Cari "…" di situs ini` | Teks itu, sebagai pencarian **teks** |
| Tautan | `Cari halaman yang menautkan ke sini` | Alamat tautan, sebagai pencarian **sumber** |
| Gambar | `Cari halaman dengan gambar ini` | Alamat gambar, sebagai pencarian **sumber** |

Panel terbuka, jenis pencarian dan kueri terisi, lalu pencarian dimulai. Untuk tautan ke situs yang sama, hanya jalurnya yang dicari (`/about`), karena tautan yang sama bisa ditulis dengan berbagai cara di HTML.

## Audit SEO

Tekan **Audit SEO** untuk memeriksa sekaligus semua halaman situs saat ini yang telah dipindai terhadap masalah yang umum. Tidak ada yang diunduh: audit membaca halaman yang disimpan oleh pemindaian terakhir.

Konsol menampilkan satu baris per pemeriksaan dengan jumlah halaman yang bermasalah:

- judul tidak ada, kosong, atau lebih dari 60 karakter;
- meta deskripsi tidak ada atau kosong;
- tidak ada judul H1, atau lebih dari satu;
- halaman ditutup dari pengindeksan (noindex);
- tidak ada tautan canonical, bahasa halaman (`html lang`), atau meta tag viewport;
- gambar tanpa teks alt, tautan tanpa teks, sumber daya yang dimuat melalui `http://`.

Tombol `tampilkan halaman` pada baris menjalankan pencarian biasa untuk masalah itu: halaman muncul di konsol, tempat tombol di bagian akhirnya memungkinkan Anda membuka, menyalin, atau mengekspornya. Kueri pemeriksaan dimasukkan ke kolom pencarian, sehingga Anda dapat melihat cara kerjanya dan mengubahnya.

## Laporan dan menghapus halaman tersimpan

Tekan **Laporan** untuk melihat semua situs yang tersimpan: alamatnya, jumlah halaman, dan tanggal pindaian terakhir.

Setiap baris diawali tombol `✕ hapus`. Tombol ini menghapus halaman tersimpan situs tersebut dari perangkat Anda.

## Pengaturan

Tombol roda gigi di sudut panel membuka pengaturan:

- **Bahasa** — bahasa panel, item menu halaman, dan panduan ini saat dibuka dari panel. Bawaannya bahasa Inggris.
- **Jeda antarhalaman saat memindai (ms)** — jeda di antara halaman. Bawaannya 100. Naikkan jika situs lambat atau mulai menolak permintaan.
- **Beri tahu saat pemindaian selesai** — menampilkan notifikasi sistem di akhir pemindaian. Chrome meminta izin Anda satu kali, saat Anda mengaktifkannya.
- **Sembunyikan pesan selamat datang** — panduan singkat tidak lagi ditampilkan di konsol saat panel dibuka. Tombol **Jangan tampilkan pesan ini lagi** di bawah panduan singkat melakukan hal yang sama.
- **Riwayat pencarian** — tombol `Hapus` menghapus semua kueri yang diingat.
- **Fitur eksperimental** — sakelar untuk [Cari node dan Pascaproses](#fitur-eksperimental). Keduanya nonaktif secara default.
- Tautan ke panduan ini, ke Kebijakan privasi, dan ke daftar perubahan.

## Kueri yang berguna

**Konten**

| Tugas | Jenis | Kueri |
|-------|-------|-------|
| Halaman yang menyebut nama produk lama | teks | `Old Name` |
| Halaman dengan nomor telepon dalam format apa pun | teks Regex | `\+?\d[\d\s().-]{8,}\d` |
| Halaman dengan "lorem ipsum" yang tertinggal | teks | `lorem ipsum` |

**SEO**

| Tugas | Jenis | Kueri |
|-------|-------|-------|
| Gambar tanpa teks alt | CSS | `img:not([alt])` |
| Halaman yang ditutup dari pengindeksan | CSS | `meta[name="robots"][content*="noindex"]` |
| Halaman dengan lebih dari satu h1 | XPath | `//h1[2]` |
| Halaman yang h2-nya muncul sebelum h1 mana pun | XPath | `//h2[not(preceding::h1)]` |
| Tautan yang terbuka di tab baru tanpa `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Pengembangan dan QA**

| Tugas | Jenis | Kueri |
|-------|-------|-------|
| Halaman yang memuat sebuah skrip | sumber | `analytics.js` |
| Halaman yang masih memakai kelas CSS lama | CSS | `.old-banner` |
| Halaman dengan gaya inline | CSS | `[style]` |
| Halaman yang menautkan ke suatu halaman | sumber | `/old-page` |
| Formulir tanpa action | CSS | `form:not([action])` |

## Privasi

Halaman tersimpan, riwayat pencarian, dan pengaturan hanya disimpan di browser Anda. Ekstensi tidak punya server dan tidak mengirim apa pun ke mana pun: ia hanya mengunduh halaman situs yang Anda pindai.

Selengkapnya: [Kebijakan privasi](https://lecosson.github.io/001-green-pi-policy/) (dalam bahasa Inggris). Yang baru di setiap versi: [Yang berubah](https://lecosson.github.io/002-green-pi-changes/) (dalam bahasa Inggris).

## Jika ada masalah

| Yang Anda lihat | Yang perlu dilakukan |
|-----------------|----------------------|
| `Belum ada halaman yang dipindai untuk situs ini, jalankan pemindaian dulu.` | Tekan `Pindai situs`, lalu cari lagi. |
| `❌ Gagal memuat: HTTP 404` tepat setelah pemindaian dimulai | Situs tidak punya `/sitemap.xml`. Situs seperti ini belum bisa dipindai. |
| `Tidak ada yang dipindai, halaman yang tersimpan sebelumnya tetap ada` | Sitemap tidak berisi halaman. |
| Halaman ada tetapi tidak pernah ditemukan | Halaman itu tidak ada di sitemap, atau kontennya ditambahkan oleh JavaScript. |
| Baris **Situs** kosong | Tab aktif bukan situs web (misalnya halaman pengaturan browser). Buka halaman situs. |
| Kolom kueri berwarna merah | Selektor, ekspresi, atau pola mengandung kesalahan: baca pesan di bawah kolom. |
| `⚠ Sibuk: …` | Operasi lain sedang berjalan. Tunggu sampai selesai atau tekan `Hentikan tindakan`. |
| Banyak baris `⚠ HTTP 429` saat pemindaian | Situs membatasi permintaan. Perbesar jeda di [Pengaturan](#pengaturan) lalu pindai lagi. |
| `❌ Kode pascaproses gagal: …` | Kode mengandung kesalahan; pesan menunjukkan yang mana. Perbaiki kode lalu cari lagi. |
| `❌ Kode pascaproses berjalan lebih dari 30 dtk dan dihentikan` | Kode berjalan terlalu lama, biasanya karena loop yang tidak pernah berhenti. Sederhanakan. |
| Kotak centang **Pascaproses** di Pengaturan berwarna abu-abu | Aktifkan **Cari node** terlebih dahulu. |
