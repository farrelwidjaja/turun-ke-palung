# Laporan uji Turun ke Palung

**20 Desember 2026** · Revisi akhir · [Panduan membuka situs](README.md)

Empat perbaikan pertama lulus. Berkas akhir berukuran **142,37 KB**, turun **10,21%** dari versi sebelum fase ini. Syarat kelima belum bisa dinyatakan lulus penuh karena peramban uji memblokir pembukaan langsung lewat `file://`. Salinan HTML tetap berjalan dengan akses jaringan diblokir.

| No. | Yang diperiksa | Hasil | Bukti utama |
| --- | --- | --- | --- |
| 1 | Pemberitahuan suara | **Lulus** | Kedua pesan terlihat. Empat simulasi kegagalan mengembalikan sakelar ke keadaan mati. |
| 2 | Akhir tur | **Lulus** | Satu klik mengakhiri tur. Tidak ada dialog terbuka di atas kartu tur. |
| 3 | Tur 200 m dan gerakan sekitar 809 m | **Lulus** | Ikan lentera dan ikan kapak terlihat di komputer. Tidak ada tumpang tindih dalam 551 bingkai yang diperiksa. |
| 4 | Pencarian salah ketik | **Lulus** | Masing-masing kata menghasilkan satu pilihan yang langsung membuka kartu. |
| 5 | Ukuran dan akses lokal | **Belum lulus penuh** | Berkas menyusut 16,19 KB. Uji tanpa jaringan dan pembacaan lokal berhasil. Navigasi langsung melalui `file://` di peramban belum teruji. |

**Catatan di luar lima perbaikan.** Pada 200 m, daftar cek menyebut 20 atm dan 7 °C. Versi sebelum revisi ini dan berkas akhir sama-sama menampilkan **21 atm, 17 °C, dan 1% cahaya**. Adegan terlihat gelap. Dua angka pertama belum sesuai dengan daftar cek. Rumus dan data lama dipertahankan sesuai batas revisi. Rinciannya ada di bagian perhitungan.

## 1. Pemberitahuan suara

Tekan ikon pengeras suara di atas, buka **Pengaturan**, lalu ulangi dari sakelar **Suara laut**. Ikon berubah antara pengeras suara bergelombang dan ikon bisu. Kedua kontrol mengikuti keadaan yang sama.

| Keadaan | Label tombol | `aria-pressed` | `aria-checked` di Pengaturan | Pemberitahuan |
| --- | --- | --- | --- | --- |
| Menyala | Matikan suara | `true` | `true` | Suara laut menyala. |
| Mati | Nyalakan suara | `false` | `false` | Suara laut mati. |

Pesan biasa hilang otomatis setelah sekitar 3,8 detik. Saat Pengaturan terbuka, pesan muncul di baris tersendiri di bawah nama sakelar. Pada layar kecil, pesan berada di atas angka kedalaman dan tidak menutupi tombol Keluar. Keempat lebar layar juga diperiksa dengan membandingkan batas pesan dan tombol di layar.



Pada salinan uji dengan pengukur sinyal, nilai RMS mencapai 0,08413 saat aktif dan 0,00000 setelah suara dimatikan. Pengukuran dilakukan pada keluaran digital peramban. Suara yang keluar dari pengeras suara fisik belum diperiksa.

| Simulasi pada salinan uji | Waktu sampai keadaan mati | Hasil |
| --- | ---: | --- |
| Web Audio tidak tersedia | 41 milidetik | Pesan gagal muncul |
| Permintaan untuk memulai audio ditolak | 22 milidetik | Pesan gagal muncul |
| Peramban tidak merespons permintaan audio | 2.506 milidetik | Pesan gagal muncul |
| Audio aktif tanpa sinyal | 2.552 milidetik | Pesan gagal muncul |

Pada keempat kondisi, tombol kembali bertuliskan **Nyalakan suara** dengan ikon bisu. Nilai `aria-busy` dan `aria-pressed` kembali menjadi `false`. Pesannya berbunyi “Suara gagal menyala. Cek izin suara di peramban.” Salinan untuk simulasi tidak disertakan dalam situs.

## 2. Akhir tur dan penyelaman bebas

Tur melewati 0, 200, 1.000, 3.800, 6.000, dan 10.935 m. Pada pemberhentian keenam, kartu **Challenger Deep** terlihat, tombol **Selesai** aktif, dan jumlah dialog yang terbuka nol.


Setelah satu klik, kartu tur hilang, tombol **Mulai Tur** tersedia lagi, dan tidak ada dialog terbuka. Kedalaman tetap 10.935 m. Hasilnya sama saat **Kurangi gerakan** aktif.


Dalam mode bebas, kembali dari 10.685 m ke **Dasar palung** menampilkan kartu pencapaian. Tombol **Kembali ke permukaan** membawa pengguna ke 0 m. Uji terpisah dengan tombol **End** juga menampilkan kartu pencapaian.

## 3. Makhluk di zona senja

Teks setiap pemberhentian muncul setelah kedalaman tujuan tercapai. Tur dan **Lompat zona** sama-sama menampilkan ikan lentera serta ikan kapak laut dalam di 200 m. Pada layar HP, satu makhluk utama ditampilkan agar gambarnya tetap terbaca.


Saat berpindah kedalaman, ilustrasi lama yang sudah keluar dari rentang langsung dihapus. Arah gerak gambar di sekitar pergantian pada 766 m disesuaikan agar tepi gambar tidak menyentuh label. Pada 809 m terlihat cumi vampir dan ikan lentera.


Pada salinan dengan pengukur, kedalaman diubah bolak-balik antara 728 dan 828 m lalu ditetapkan di 809 m. Pengukur membandingkan kotak pembatas ilustrasi SVG dan label pada setiap bingkai. Dari 551 bingkai, tidak ada yang memuat lebih dari dua makhluk atau kotak yang saling berpotongan. Pemeriksaan tujuh bingkai saat teks ikan lentera terlihat di 200 m juga tidak menemukan pasangan yang salah.


## 4. Pencarian

Kedua kueri langsung memunculkan **Hasil pencarian**. Satu ketukan pada baris **Buka kartu** membawa pengguna ke titik perjumpaan dan membuka fakta. Tidak perlu memilih saran ejaan dahulu.

| Kueri | Hasil yang diuji |
| --- | --- |
| `anglr` dan `angler` | Ikan sungut bungkuk (*Melanocetus johnsonii*) pada 1.350 m |
| `penyu ijo` dan `penyu` | Penyu hijau pada 30 m |
| `gurita` | Gurita dumbo pada 3.600 m |
| `zzqkrwp` | Pesan bahwa tidak ada makhluk yang cocok, disertai contoh kata “gurita” |



## 5. Ukuran dan akses lokal

Ukuran diukur pada `index.html` sesudah diekstrak. Satu KB dihitung sebagai 1.000 bita. Ukuran ZIP mencakup bukti uji yang tidak dimuat oleh situs.

| Versi | Bita | KB |
| --- | ---: | ---: |
| Pertama | 712.716 | 712,72 |
| Sebelum lima perbaikan | 158.560 | 158,56 |
| Akhir | 142.370 | **142,37** |

Penghematan mencapai 16.190 bita atau 10,21% dari revisi sebelumnya dan 570.346 bita atau 80,02% dari versi pertama. Berkas huruf WOFF2 hanya menyertakan karakter yang dibutuhkan untuk teks, angka, judul, dan kolom pencarian. Tiga berkas huruf terkompresi berukuran 6.836, 6.932, dan 5.240 bita sebelum penyandian. Pemberitahuan hak cipta kedua keluarga huruf tetap ada, dengan satu salinan teks lisensi bersama. Pengatur waktu dan animasi lama yang sudah tidak diperlukan dihapus.

| Pengujian | Hasil dan batasnya |
| --- | --- |
| Pratinjau HTTP statis | **Lulus.** Berkas tunggal berjalan di peramban komputer. Tidak ada unggahan ke Vercel pada fase ini. |
| Koneksi jaringan diblokir | **Lulus.** Salinan isi HTML dimuat melalui `srcdoc` dalam bingkai terisolasi dengan `connect-src 'none'` dan penyimpanan sesi dibatasi. Tiga kanvas tampil. Tur lengkap, pencarian, kartu, dan sakelar suara berfungsi. |
| Pembacaan berkas lokal | **Lulus untuk logika program.** Node.js membaca berkas melalui URL `file://` dan menjalankan skrip dengan tiruan elemen halaman serta kanvas. Penyimpanan sesi disimulasikan tidak tersedia. Pembukaan, tur, pencarian, pencapaian, dan 251 posisi dari 680 sampai 930 m lolos. |
| Dibuka langsung lewat `file://` di peramban | **Belum teruji.** Kebijakan peramban uji menolak navigasi lokal sebelum halaman dimuat. Kedua pengujian di atas tidak membuktikan tampilan langsung melalui protokol ini. |
| Vercel setelah unggah | **Belum teruji untuk ZIP ini.** Situs yang sedang tayang tetap menggunakan versi sebelumnya. |

Saat bingkai uji terisolasi pertama kali dimuat dengan lebar nol, kanvas tidak terbentuk. Pengujian diulang sesudah bingkai berukuran 1.363 × 936 piksel dan berhasil. Penanganan bingkai tersembunyi tidak diubah karena berada di luar lima perbaikan.

Untuk mengulangi pemeriksaan langsung di komputer, ekstrak ZIP, putuskan sambungan internet, lalu buka `index.html` dengan peramban. Pastikan alamat dimulai dengan `file://`. Tekan **Mulai Menyelam**, ikuti tur, lalu coba pencarian dan suara.

## Tampilan HP

Empat ukuran diuji dalam bingkai peramban dengan ukuran area tampilan berikut. Tangkapan layar gabungan diperkecil secara proporsional agar keempatnya bisa dilihat bersamaan. Pengujian pada perangkat fisik Android dan iOS belum dilakukan.

| Lebar × tinggi dalam piksel | Lebar isi | Tur 200 m | Akhir tur | Hasil pencarian |
| --- | ---: | --- | --- | --- |
| 320 × 568 | 320 | Ikan lentera | Satu klik | Muat |
| 360 × 640 | 360 | Ikan lentera | Satu klik | Muat |
| 390 × 844 | 390 | Ikan lentera | Satu klik | Muat |
| 430 × 932 | 430 | Ikan lentera | Satu klik | Muat |

Tidak ada gulir mendatar pada halaman atau kedua hasil pencarian yang diperiksa. Di empat ukuran ini, memilih penyu hijau membuka kartu di 30 m. Pada lebar 320 piksel dengan tinggi 568 piksel, judul tambahan di dalam kartu tur disembunyikan sesuai tata letak sebelumnya. Nomor, kedalaman, penjelasan, dan tombol tetap terlihat.





## Pemeriksaan fungsi yang sudah ada

| Bagian | Hasil uji |
| --- | --- |
| Kendali | Tombol Turun dan Naik menghasilkan 0 → 5 → 0 m. Gulir mengubah posisi dari 0 ke 78 m. Menyeret penggeser dari 200 m menghasilkan 4.371 m. Tombol panah, Page Up, Home, dan End merespons. Penggeser diuji bolak-balik secara numerik di semua kedalaman meter bulat. |
| Zona | Epipelagik 0–200 m, Mesopelagik 200–1.000 m, Batipelagik 1.000–4.000 m, Abisopelagik 4.000–6.000 m, dan Hadalpelagik 6.000–10.935 m. Tepat pada batas bersama, zona yang lebih dalam mulai berlaku. |
| Penanda | Nama dan angka kelima penanda terlihat dan bisa dipilih. Hasil pengukuran tertera pada tabel di bawah. |
| Kartu fakta | Semua 20 kartu dibuka satu per satu. Masing-masing memiliki ilustrasi, nama ilmiah, keterangan skala, serta lima bagian fakta yang lengkap. Sepuluh kartu ditutup menggunakan tombol dan sepuluh dengan Escape. Mengetuk label penyu hijau di pemandangan membuka kartunya. |
| Skala | Tulisan “Gambar tidak berskala” terlihat. Kartu memuat penjelasan bahwa ukuran gambar disesuaikan agar ciri tubuh mudah dilihat. Ilustrasi dan ukuran relatif dipertahankan. |
| Data makhluk | Ikan sungut bungkuk umumnya dijumpai pada 100–1.500 m, tercatat hingga sekitar 4.500 m, dan ditampilkan pada 1.350 m. Kartu pari manta mencantumkan bentang sirip umumnya hingga sekitar 7 m dan laporan 8–9 m yang belum pasti. |
| Kelompok dan marga | Myctophidae dan Xenophyophorea memiliki keterangan nama kelompok. Grimpoteuthis, Scotoplanes, dan Peniagone memiliki keterangan nama marga. |
| Urutan di Hadalpelagik | Ikan siput Mariana 7.500 m, sel raksasa laut dalam 10.600 m, lalu amfipoda palung 10.900 m. |
| Kuis | Sepuluh jawaban benar menghasilkan sepuluh umpan balik langsung dan skor 100/100. **Main lagi** kembali ke soal pertama. Jawaban salah juga memunculkan penjelasan. |
| Pengaturan | Setelah halaman dimuat ulang, **Kurangi gerakan** tetap aktif, partikel tetap **Rendah**, dan layar pembuka tidak muncul lagi dalam tab yang sama. Dalam uji kanvas tiruan, jumlah partikel turun dari 251 ke 78 untuk gerakan biasa, serta dari 25 ke 10 untuk gerakan yang dikurangi. |
| Teks dan aset | Teks baru, pesan, dan label pada bukti diperiksa secara visual. Pemindaian berkas tidak menemukan identitas pembuat, tanda air, atau pemuatan aset eksternal. Tidak ada pemeriksaan ejaan independen untuk seluruh kombinasi teks dinamis. |


## Perhitungan dan hasil penanda

| Lokasi atau patokan | Kedalaman | Tekanan | Perkiraan suhu | Perkiraan cahaya |
| --- | ---: | ---: | ---: | ---: |
| Permukaan | 0 m | 1 atm | 27 °C | 100% |
| Monas | 132 m | 14 atm | 21,1 °C | 4,8% |
| Batas zona senja | 200 m | 21 atm | 17 °C | 1% |
| Burj Khalifa | 828 m | 83 atm | 5,7 °C | < 0,1% |
| Bangkai Titanic | 3.800 m | 378 atm | 2,1 °C | 0% |
| Gunung Everest | 8.849 m | 879 atm | 1,9 °C | 0% |
| Challenger Deep | 10.935 m | 1.086 atm | 2,5 °C | 0% |

- **Tekanan.** Untuk kedalaman `d` dalam meter, simulasi menghitung `1 + (1025 × 9,81 × d) / 101325` atmosfer. Angka 1 adalah tekanan udara di permukaan. Massa jenis air laut diasumsikan 1.025 kg/m³ dan percepatan gravitasi 9,81 m/s². Satu atmosfer setara dengan 101.325 pascal. Kenaikannya sekitar satu atmosfer setiap 10 m. Di dasar, hasilnya sekitar 1.086,16 atm dan ditampilkan sebagai 1.086 atm. Air nyata bisa berubah massa jenisnya karena tekanan, suhu, dan kadar garam.
- **Perumpamaan.** Pada bidang 1 cm², berat air di atasnya setara dengan massa sekitar `0,1025 × d` kg. Pada 1.350 m hasilnya sekitar 138 kg. Perumpamaan ini hanya untuk tambahan tekanan air. Tekanan air bekerja dari segala arah.
- **Suhu.** Nilai di antara titik acuan dihitung secara bertahap. Contohnya 27 °C di permukaan, 17 °C pada 200 m, 4 °C pada 1.000 m, 1,5 °C pada 6.000 m, dan 2,5 °C di dasar. Ini profil ilustratif laut tropis.
- **Cahaya.** Contoh air jernih memakai persentase `100 × 0,01^(d/200)`. Mulai 1.000 m, nilai dianggap 0%. Cahaya yang dibuat sendiri oleh makhluk laut dihitung terpisah sebagai efek visual.
- **Posisi.** Rel diperlebar di kedalaman dangkal. Uji bolak-balik dari kedalaman ke posisi rel dan kembali ke kedalaman menghasilkan angka awal di seluruh 10.936 posisi meter bulat, termasuk 0. Pada 20.488 pasangan makhluk dan kedalaman yang diperiksa dalam jadwal kemunculan, tidak ada yang keluar dari rentang data masing-masing. Ini menguji konsistensi program dengan data yang dipilih.

## Catatan biologi

Kisaran yang tertulis merupakan contoh habitat atau kedalaman pengamatan. Di alam, jenis, umur, lokasi, dan waktu dapat memengaruhi kedalaman hewan. Beberapa rentang disesuaikan dengan rujukan, misalnya 1–12 m untuk ikan badut, 460–800 m untuk ikan kepala transparan, dan 6.200–8.200 m untuk ikan siput Mariana.

Teripang mahkota dipilih sebagai contoh teripang laut dalam. Paus bungkuk melengkapi daftar sehingga ada 20 makhluk. *Hirondellea gigas* diberi nama amfipoda palung karena termasuk kelompok hewan yang berkerabat dengan udang. Sel raksasa *Xenophyophorea* ditampilkan sampai sekitar 10.600 m, sesuai laporan dari Sirena Deep di Palung Mariana. Di Challenger Deep, kartu pencapaian menyoroti amfipoda.

Status “Dilindungi di Indonesia” merujuk pada perlindungan di Indonesia. “Belum ditampilkan” berarti kartu tidak menyatakan status perlindungannya.

## Rujukan dari versi sebelumnya

Daftar ini dipertahankan untuk menelusuri data. Fase ini memeriksa konsistensi isi situs tanpa melakukan penelaahan sumber baru.

- **Penajaman data.** [FishBase tentang kedalaman ikan sungut bungkuk](https://www.fishbase.se/country/CountrySpeciesSummary.php?c_code=740&genusname=Melanocetus&lang=English&speciesname=johnsonii) dan [Australian Museum tentang bentang sirip pari manta](https://australian.museum/learn/animals/fishes/giant-manta-ray-mobula-birostris/).

- **Zona, kedalaman, dan kondisi laut.** [NOAA tentang lapisan laut](https://noaa.gov/jetstream/ocean/layers-of-ocean), [Challenger Deep](https://oceanservice.noaa.gov/facts/oceandepth.html), [tekanan](https://oceanservice.noaa.gov/facts/pressure.html), dan [jangkauan sinar matahari](https://oceanservice.noaa.gov/facts/light_travel.html).
- **Titik pembanding.** [Kementerian Kebudayaan tentang Monas](https://museum.kemenbud.go.id/museum/profile/monumen%2Bnasional), [lembar fakta Burj Khalifa](https://www.burjkhalifa.ae/en/assets/FACT-SHEET.pdf), [WHOI tentang Titanic](https://www.whoi.edu/press-room/news-release/titanic-40th/), dan [NOAA tentang perbandingan Everest dengan palung](https://oceanexplorer.noaa.gov/exploration-extras/22-national-ocean-month/).
- **Zona terang.** [Ikan badut](https://www.aquariumofpacific.org/onlinelearningcenter/species/clown_anemonefish), [penyu hijau](https://www.fisheries.noaa.gov/species/green-turtle), [lumba-lumba hidung botol](https://www.fisheries.noaa.gov/species/common-bottlenose-dolphin), [pari manta](https://www.fisheries.noaa.gov/species/giant-manta-ray), [hiu putih besar](https://www.montereybayaquarium.org/animals-the-ocean/animals-a-to-z/white-shark), [paus bungkuk](https://www.fisheries.noaa.gov/species/humpback-whale), dan [daftar jenis dilindungi dari KKP](https://ppid.kkp.go.id/media/uploads/document_information_public/Jenis_Ikan_Dilindungi_BPSPL_Pontianak.pdf).
- **Zona senja.** [Ikan lentera](https://twilightzone.whoi.edu/explore-the-otz/creature-features/lanternfishes/), [ikan kapak](https://fishesofaustralia.net.au/home/species/3938), [cumi-cumi raksasa](https://ocean.si.edu/ocean-life/invertebrates/giant-squid), [ikan kepala transparan](https://www.mbari.org/animal/barreleye-fish/), dan [cumi vampir](https://www.mbari.org/animal/vampire-squid/).
- **Zona tengah malam dan jurang.** [Ikan sungut bungkuk](https://fishesofaustralia.net.au/Home/species/3586), [belut pelikan](https://australian.museum/learn/animals/fishes/pelican-eel-eurypharynx-pelecanoides/), [gurita dumbo](https://ocean.si.edu/ocean-life/invertebrates/grimpoteuthis-dumbo-octopus), [ikan tripod](https://fishesofaustralia.net.au/Home/species/2779), [babi laut](https://www.mbari.org/animal/sea-pig/), dan [teripang mahkota](https://www.mbari.org/animal/crowned-sea-cucumber/).
- **Zona palung.** [University of Washington tentang ikan siput Mariana](https://www.washington.edu/news/2017/11/28/theres-a-deeper-fish-in-the-sea/), [penelitian tentang amfipoda palung](https://pubmed.ncbi.nlm.nih.gov/40054448/), [kemampuan menguraikan kayu](https://pmc.ncbi.nlm.nih.gov/articles/PMC3419748/), [pengamatan di Sirena Deep](https://scripps.ucsd.edu/news/researchers-identify-mysterious-life-forms-extreme-deep-sea), dan [National Oceanography Centre tentang sel raksasa](https://www.noc.ac.uk/blogs/jc257-xenophyo-what).

Tautan ini disediakan untuk penelusuran lebih lanjut. Situs berjalan tanpa menghubungi sumber tersebut.
