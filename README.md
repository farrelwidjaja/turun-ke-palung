# Turun ke Palung

Jelajahi lima zona laut dari permukaan hingga Challenger Deep, sekitar 10.935 meter di bawah permukaan laut. Ada 20 makhluk untuk ditemukan, tur enam pemberhentian, dan kuis sepuluh soal.

## Mulai dalam satu menit

1. Ekstrak **turun-ke-palung-final.zip**.
2. Buka **index.html** di peramban seperti Chrome, Edge, Firefox, atau Safari versi baru.
3. Tekan **Mulai Menyelam**, lalu coba tombol **Turun** sekali. Pada kedalaman 5 m kamu bisa mengetuk ikan badut untuk membaca faktanya.

Seluruh situs ada dalam satu berkas HTML, termasuk ilustrasi, huruf, suara, dan data. Setelah berkas tersimpan, kamu bisa menjelajah tanpa internet, akun, instalasi, atau kunci layanan. Buka [laporan uji](LAPORAN-UJI.md) untuk melihat hasil, keterbatasan, dan bukti pengujian. Biarkan folder **bukti** di samping laporan agar tangkapan layar bisa dibuka dari sana. Situs hanya memakai **index.html**.

## Membuka di komputer

- **Windows.** Klik kanan berkas ZIP, pilih **Extract All** atau **Ekstrak Semua**, lalu buka folder hasil ekstraksi. Klik dua kali **index.html**.
- **macOS.** Klik dua kali ZIP di Finder, buka folder hasil ekstraksi, lalu klik dua kali **index.html**.
- **Linux.** Ekstrak ZIP dengan pengelola arsip, klik kanan **index.html**, lalu pilih peramban lewat menu **Buka dengan**.

Jika yang terlihat berupa teks kode, gunakan menu **Buka dengan** dan pilih peramban. Kamu juga bisa menyeret berkas HTML dari folder ke jendela peramban.

## Membuka di HP

### Android

1. Di aplikasi pengelola berkas, buka **Unduhan**, ketuk ZIP, lalu pilih **Ekstrak**.
2. Buka folder hasil ekstraksi. Ketuk **index.html** lalu pilih **Buka dengan** dan pilih peramban yang tersedia.
3. Jika aplikasi hanya menampilkan pratinjau dan tombol tidak bereaksi, coba buka dari peramban lain atau kunjungi tautan Vercel dari langkah di bawah.

### iPhone atau iPad

1. Simpan ZIP ke aplikasi **File** dan ketuk untuk mengekstraknya.
2. Cari **index.html** di folder hasil ekstraksi. Buka dengan aplikasi yang mendukung HTML dan JavaScript lokal jika tersedia.
3. Pratinjau bawaan kadang tidak menjalankan interaksi. Cara praktisnya adalah membuka tautan situs di Safari setelah berkas HTML diunggah ke Vercel.

## Mengendalikan penyelaman

| Tujuan | Cara |
| --- | --- |
| Turun atau naik | Gulir roda tetikus ke bawah atau ke atas. Di HP, usap area laut ke atas untuk turun, atau ke bawah untuk naik. Tombol **Turun** dan **Naik** juga bisa dipakai. |
| Memilih kedalaman | Seret penggeser di sisi kanan komputer atau di bawah layar HP. Bagian dangkal diperlebar supaya pergeseran kecil lebih mudah. |
| Melompat | Tekan **Lompat zona** untuk melihat lima zona dan lima patokan. Kamu juga bisa mengetuk ikon oranye atau namanya pada rel. |
| Membaca data | Ketuk panel tekanan, suhu, dan cahaya. Di sana ada contoh beban per sentimeter persegi serta perbandingan kedalaman. Ketuk nama zona untuk membuka kembali penjelasannya. |
| Mencari penghuni | Pilih **Cari** atau ikon kaca pembesar. Ketik “anglr” atau “penyu ijo”. Satu hasil langsung muncul. Ketuk baris **Buka kartu** untuk menuju ikan sungut bungkuk atau penyu hijau. |
| Menjelajahi koleksi | Buka **Makhluk laut** atau **Daftar**. Ketuk salah satu dari 20 nama. Gambar dan label di laut juga bisa diketuk. |
| Mengikuti tur | Tekan **Mulai Tur** atau **Tur**. Di setiap pemberhentian, pilih **Lanjut**, **Kembali**, atau **Keluar**. Saat tiba di dasar, tekan **Selesai** satu kali untuk mengakhiri tur. Kamu bisa terus menjelajah dari sana. |
| Bermain kuis | Pilih **Kuis**, jawab 10 soal, lalu tekan **Lihat hasil**. Pilih **Main lagi** untuk mengulang dari awal. |
| Mengatur tampilan | Pilih ikon roda gigi atau **Atur**. Aktifkan **Kurangi gerakan** atau pilih kualitas partikel rendah agar perangkat bekerja lebih ringan. |
| Mengatur suara | Suara mulai dalam keadaan mati. Ketuk ikon pengeras suara atau pilih **Pengaturan → Suara laut**. Kedua tombol mengikuti status yang sama. |

**Saat menyelam bebas**, ketuk **Dasar palung** di rel kedalaman. Setelah kartu pencapaian terbuka, pilih **Kembali ke permukaan** atau **Jelajahi dasar palung**.

Setiap perubahan suara memunculkan pesan singkat “Suara laut menyala.” atau “Suara laut mati.” Di Pengaturan, pesan muncul di bawah tulisan **Suara laut**. Jika suara gagal menyala, sakelar kembali ke posisi mati. Cek izin suara di peramban, lalu coba lagi. Jika status sudah **Nyala** tetapi suaranya belum terdengar, periksa volume media, perangkat keluaran, dan apakah tab dibisukan.

Isi kartu yang panjang bisa digulir. Tombol tutup berada di bagian atas kartu. Layar pembuka dan pengenalan setiap zona hanya muncul sekali selama sesi tab jika penyimpanan sesi tersedia.

## Menggunakan papan ketik

- **Tab** dan **Shift + Tab** berpindah antarkontrol. **Enter** atau **Spasi** mengaktifkan tombol.
- Saat penggeser terpilih, panah kanan atau bawah menambah 1 m. Panah kiri atau atas mengurangi 1 m. Tahan **Shift** untuk melangkah 50 m.
- **Page Down** dan **Page Up** melangkah 250 m. **Home** menuju permukaan dan **End** menuju dasar palung.
- Di pencarian, gunakan panah bawah untuk memilih hasil pertama atau **Enter** untuk langsung membukanya.
- **Escape** menutup kartu. Saat tur berlangsung, tekan **Escape** untuk keluar setelah kartu yang terbuka ditutup.

## Memasang salinan di Vercel

Langkah ini opsional. Untuk menguji dari perangkat, cukup buka **index.html** yang sudah diekstrak. Sebagian peramban membatasi penyimpanan sesi untuk alamat `file://`. Jika itu terjadi, pengaturan bisa kembali ke nilai awal saat tab dibuka lagi.

1. Letakkan **index.html** di folder kosong. Pertahankan namanya. Biarkan laporan, panduan, dan tangkapan layar di perangkatmu.
2. Untuk memperbarui alamat lama, masuk ke [dasbor Vercel](https://vercel.com/dashboard) dan pilih proyek **turun-ke-palung-revisi**. Unggah versi yang baru ke proyek tersebut. Untuk membuat proyek terpisah, gunakan [Vercel Drop](https://vercel.com/drop) dan pilih nama lain.
3. Setelah unggahan selesai, buka tautan yang diberikan. Coba **Mulai Tur** lalu **Lanjut**. Pada 200 m terlihat ikan lentera. Di akhir tur, satu kali menekan **Selesai** akan menutup kartu tur.

Situs tidak memerlukan kompilasi, basis data, atau variabel lingkungan. Siapa pun yang memiliki akses ke tautan publik bisa membukanya.

## Memahami simulasi

- Angka kedalaman menunjukkan posisi dalam perjalanan. Patokan seperti Titanic menggambarkan kedalaman yang setara di lokasi lain.
- Makhluk dari berbagai samudra ditampilkan dalam kisaran hidupnya. Ukuran gambar disesuaikan agar ciri tubuh mudah diamati. Angka di daftar merupakan contoh titik perjumpaan.
- Suhu, cahaya, dan tekanan adalah perkiraan untuk belajar. Gunakan perangkat dan panduan profesional untuk penyelaman sungguhan.
- Efek ruang dibuat dengan lapisan Canvas dan ilustrasi SVG. Saat perangkat meminta pengurangan gerakan, animasi berhenti dan pergantian kedalaman berlangsung seketika.
