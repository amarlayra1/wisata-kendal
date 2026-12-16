# Catatan Kualitas Data Korpus Wisata Kabupaten Kendal

## 1. Ringkasan korpus

Versi korpus ini memuat **110 dokumen Markdown** pada folder `data/processed/`.
Jumlah tersebut adalah jumlah berkas/dokumen, bukan jumlah 110 destinasi wisata
yang seluruhnya telah diverifikasi secara independen. Cakupan dokumen telah
diperluas dari daftar daya tarik wisata menjadi beberapa topik pendukung
pariwisata Kabupaten Kendal, termasuk sejarah lokal, budaya/tradisi, kuliner,
penginapan, dan restoran.

Dokumen digunakan sebagai bahan korpus penelitian sistem tanya jawab berbasis
Retrieval-Augmented Generation (RAG). Setiap dokumen perlu diperlakukan sesuai
isi dan kualitas sumbernya; keberadaan dokumen di dalam korpus tidak otomatis
menjadikan seluruh informasinya sebagai fakta terverifikasi.

## 2. Sebaran kategori berdasarkan metadata

Tabel berikut dihitung dari nilai `kategori` pada metadata dokumen Markdown.
Kategori merupakan label klasifikasi yang dipakai dalam korpus dan tidak selalu
berarti satu dokumen mewakili satu objek wisata yang berdiri sendiri.

| Kategori | Jumlah dokumen |
|---|---:|
| Agrowisata | 2 |
| Agrowisata dan Desa Wisata | 1 |
| Agrowisata dan Wisata Buatan | 1 |
| Agrowisata dan Wisata Edukasi | 1 |
| Agrowisata dan Wisata Keluarga | 1 |
| Desa Wisata | 2 |
| Desa Wisata dan Wisata Edukasi | 1 |
| Desa Wisata dan Wisata Pantai | 1 |
| Wisata Alam (Air Terjun) | 9 |
| Wisata Alam (Bukit Batu) | 1 |
| Wisata Alam (Bukit) | 2 |
| Wisata Alam (Danau) | 2 |
| Wisata Alam (Gua) | 1 |
| Wisata Alam (Hutan Pinus) | 1 |
| Wisata Alam (Pemandian Air Panas) | 2 |
| Wisata Alam (Pendakian) | 1 |
| Wisata Alam (Perkebunan Teh) | 1 |
| Wisata Alam (Petualangan Sungai) | 1 |
| Wisata Alam (Sungai) | 2 |
| Wisata Buatan (Kolam Renang) | 1 |
| Wisata Buatan (Restoran dan Rekreasi) | 1 |
| Wisata Buatan (Taman Rekreasi) | 3 |
| Wisata Buatan (Wisata Air) | 3 |
| Wisata Buatan (Wisata Keluarga) | 1 |
| Wisata Kota (Ruang Terbuka Hijau) | 1 |
| Wisata Pantai | 7 |
| Wisata Pantai (Mangrove) | 1 |
| Wisata Pantai dan Edutainment | 1 |
| Wisata Pesisir | 1 |
| Wisata Religi | 1 |
| Wisata Religi dan Budaya | 1 |
| Wisata Sejarah dan Rekreasi | 2 |
| Wisata Sejarah dan Religi | 5 |
| budaya_tradisi | 2 |
| kuliner_khas | 9 |
| penginapan | 4 |
| restoran | 1 |
| sejarah_daerah | 1 |
| sejarah_industri | 1 |
| sejarah_lokal | 1 |
| sejarah_lokal_maritim | 1 |
| sejarah_transportasi | 2 |
| seni_budaya | 2 |
| sumber_informasi_sejarah_budaya | 1 |
| tradisi_budaya_religi | 1 |

## 3. Tingkat sumber yang tercantum pada metadata

Tabel berikut dihitung dari nilai `tingkat_sumber` yang tersedia pada metadata
dokumen. Label ini menggambarkan jenis/tingkat sumber yang dicatat oleh penyusun,
bukan hasil audit independen atas seluruh klaim di setiap halaman sumber.

| Tingkat sumber | Jumlah dokumen |
|---|---:|
| pelengkap_media | 22 |
| resmi_disporapar | 38 |
| resmi_pemkab | 16 |
| sumber_pemerintah_atau_resmi | 3 |

Jika sebuah dokumen tidak memiliki metadata `tingkat_sumber`, dokumen tersebut
tidak masuk ke hitungan tabel tingkat sumber. Untuk menilai kelayakan data,
periksa `sumber_utama`, `sumber_pelengkap`, `status_verifikasi`, serta isi
dokumen yang bersangkutan.

## 4. Batasan dan hal yang perlu diperhatikan

1. **Jumlah dokumen bukan jumlah destinasi terverifikasi.** Sebagian dokumen
   membahas sejarah, manuskrip/arsip, tradisi, kuliner, penginapan, atau konteks
   pendukung pariwisata. Beberapa dokumen dapat menjadi konteks jawaban, bukan
   entitas destinasi yang dapat dikunjungi.
2. **Kekuatan sumber bervariasi.** Utamakan sumber resmi pemerintah daerah,
   Disporapar, instansi pemerintah, pengelola resmi, atau dokumen resmi.
   Sumber media/blog dapat membantu memperluas cakupan, tetapi informasi
   operasional dan klaim faktualnya perlu diperiksa silang.
3. **Informasi operasional dapat kosong atau berubah.** Alamat rinci, jam
   operasional, harga tiket, fasilitas, akses, kontak, dan status buka dapat
   tidak tercantum atau sudah berubah. Jangan mengisi kekosongan dengan
   perkiraan. Gunakan `docs/verifikasi_tiket_jam.csv` untuk mencatat verifikasi
   lanjutan, lengkap dengan sumber dan tanggal pemeriksaan.
4. **Konflik sumber harus dipertahankan sebagai catatan, bukan diselesaikan
   dengan tebakan.** Catatan versi sebelumnya mengidentifikasi perbedaan
   informasi pada Curug Sewu, Baon Pinus, Pantai Moro, Pantai Cahaya, dan
   Masjid Agung Kendal. Periksa kembali sumber primer sebelum menjadikan
   informasi tersebut sebagai kunci jawaban.
5. **Klaim superlatif perlu atribusi.** Klaim seperti “tertinggi”, “terbesar”,
   atau “pertama” harus ditulis sebagai klaim sumber, kecuali telah didukung
   verifikasi independen.
6. **Lokasi yang tidak tersedia tidak boleh ditebak.** Jika kecamatan, desa,
   alamat, atau koordinat tidak dicantumkan dalam sumber, pertahankan sebagai
   informasi tidak tersedia sampai ada bukti yang dapat dikutip.
7. **Periksa kemungkinan duplikasi/entitas beririsan.** Catatan konsolidasi
   terdahulu menyebut beberapa pasangan yang perlu diperiksa identitasnya,
   antara lain Pulau Tiban dan Desa Wisata Kartika Beach; Bukit Watu Lawang
   dan Selo Arjuno-Bligo; Pemandian Citra Asri, Promas Greenland, dan Nglimut;
   serta Curug Citro Arum dan Curug Lawe. Jangan menganggapnya sama atau
   berbeda tanpa pemeriksaan sumber/lokasi.
8. **Kualitas isi tidak seragam.** Dokumen yang singkat atau hanya bersumber
   dari satu halaman dapat memiliki konteks lebih terbatas. Evaluasi kelengkapan
   tiap dokumen sebelum membuat pertanyaan uji dan jawaban acuan.

## 5. Implikasi untuk pengujian Dense dan Hybrid Retrieval

- Gunakan korpus dan proses chunking yang sama untuk kedua strategi retrieval.
- Bangun ulang embedding dan indeks FAISS setelah korpus berubah; jangan
  menggunakan indeks dari versi korpus sebelumnya.
- Siapkan pertanyaan uji dengan dokumen relevan (ground truth/qrels) yang
  diperiksa manual berdasarkan isi dokumen.
- Pisahkan pertanyaan yang jawabannya tersedia, tidak tersedia, atau masih
  memerlukan verifikasi. Pertanyaan tentang harga/jam buka tidak boleh diberi
  jawaban acuan jika dokumen tidak mendukungnya.
- Laporkan metrik retrieval, misalnya Hit Rate@5, Recall@5, dan MRR@5.
  Jangan menyimpulkan Dense atau Hybrid lebih baik sebelum pengujian benar-benar
  dijalankan dengan pertanyaan dan relevansi acuan yang tervalidasi.

## 6. Berkas pendukung

- `docs/manifest_korpus.csv`: daftar dokumen dan sumber utama yang tercatat.
- `docs/daftar_destinasi.csv`: daftar entitas destinasi beserta atribut yang
  tercatat pada inventaris.
- `docs/verifikasi_tiket_jam.csv`: lembar kerja verifikasi informasi operasional.
- `docs/CATATAN_AUDIT.md`: catatan konsolidasi dan potensi duplikasi.

**Catatan:** pembaruan dokumen ini menyelaraskan keterangan kualitas dengan
korpus 110 dokumen. Pembaruan ini bukan pernyataan bahwa semua 110 dokumen
telah diverifikasi ulang secara independen.
