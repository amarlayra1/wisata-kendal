# Catatan Audit dan Konsolidasi Korpus

## Status korpus
- Jumlah dokumen Markdown di `data/processed/`: **110 berkas**.
- Angka tersebut menunjukkan jumlah dokumen, bukan 110 destinasi yang seluruhnya telah diverifikasi secara independen.
- Korpus mencakup destinasi wisata serta konteks pendukung pariwisata seperti sejarah lokal, budaya/tradisi, kuliner, penginapan, dan restoran.
- Rincian kategori dan tingkat sumber dihitung dari metadata dan dicantumkan di `catatan_kualitas_data.md`.

## Prinsip konsolidasi
- Alias atau variasi ejaan untuk objek yang sama tidak boleh dibuat menjadi dokumen terpisah tanpa alasan substantif.
- Objek yang sebelumnya telah diidentifikasi untuk digabung/diperkaya, bukan diduplikasi: Masjid Agung Kendal, Makam Wali Gembyang, Makam Wali Joko, Masjid Jami Sunan Abinawa, Pendopo Makam Sunan Katong, Tirto Arum Baru, Kampoeng Djawa Sekatul, River Walk Boja, Omah'e Opa, Curug Jeglong, Curug Sewu, Pantai Cahaya, Pantai Ngebum, Kebun Teh Medini, Bukit Lutung, Danau Banaran, Curug Glawe, Desa Wisata Gondang, dan Desa Wisata Pakis.
- `Krupuk Rambak`/`Kerupuk Rambak` diperlakukan sebagai satu nama/topik kuliner; `Sate Bumbon`/`Sate Bumbon Pegandon` satu topik; `Momoh`/`Momoh Kaliwungu` satu topik.

## Potensi tumpang tindih yang perlu diperiksa
- Pulau Tiban vs Desa Wisata Kartika Beach (EXT007/EXT008).
- Bukit Watu Lawang vs Selo Arjuno-Bligo (EXT018/WIS018).
- Pemandian Air Panas Citra Asri vs Promas Greenland/Nglimut (EXT016/WIS029/WIS025).
- Curug Citro Arum vs Curug Lawe (EXT005/EXT002).

Pasangan di atas merupakan kandidat pemeriksaan, bukan kesimpulan bahwa objek-objek tersebut pasti sama.

## Catatan verifikasi
- Informasi jam buka, harga tiket, fasilitas, alamat, akses, dan kontak dapat berubah atau tidak tersedia pada sumber.
- Catat verifikasi pada `verifikasi_tiket_jam.csv` dengan sumber dan tanggal pemeriksaan.
- Perbedaan informasi yang pernah dicatat untuk Curug Sewu, Baon Pinus, Pantai Moro, Pantai Cahaya, dan Masjid Agung Kendal harus diperiksa kembali ke sumber primer sebelum digunakan sebagai jawaban acuan.
- Dokumen dari media/blog merupakan sumber pelengkap dan tidak otomatis setara dengan sumber resmi.
- Pemeriksaan jumlah berkas, struktur, dan duplikasi nama tidak sama dengan verifikasi independen atas seluruh isi dokumen.

## Penggunaan untuk eksperimen RAG
Bangun ulang preprocessing, chunking, embedding, dan indeks retrieval berdasarkan versi korpus ini. Dense dan Hybrid harus diuji pada korpus, konfigurasi chunking, dan pertanyaan uji yang sama. Gunakan ground truth dokumen relevan yang telah diperiksa manual.
