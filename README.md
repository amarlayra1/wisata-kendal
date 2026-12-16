# Korpus Wisata Kabupaten Kendal

Repositori ini berisi 110 dokumen Markdown untuk korpus penelitian sistem tanya jawab informasi wisata Kabupaten Kendal dengan pendekatan Retrieval-Augmented Generation (RAG).

## Struktur

```text
wisata-kendal/
├── data/
│   └── processed/       # 110 dokumen Markdown
├── docs/                # catatan audit, kualitas, dan manifest korpus
├── .gitignore
└── README.md
```

## Penggunaan

Dokumen utama berada di `data/processed/`. Setiap dokumen dapat dibaca sebagai teks Markdown dan digunakan pada tahap preprocessing, chunking, embedding, serta pengujian Dense dan Hybrid Retrieval.

## Catatan kualitas

Jumlah 110 adalah jumlah berkas dokumen, bukan berarti seluruhnya merupakan destinasi wisata yang sudah diverifikasi secara independen. Sebagian dokumen membahas sejarah, budaya, kuliner, penginapan, atau konteks pendukung pariwisata. Periksa `docs/CATATAN_AUDIT.md` dan `docs/catatan_kualitas_data.md` sebelum menggunakan informasi operasional seperti harga tiket, jam buka, fasilitas, dan kontak. Jangan menganggap informasi yang tidak tercantum sebagai fakta.

## Lisensi dan sumber

Sumber dan catatan tiap dokumen tercantum di dalam berkas Markdown. Periksa ketentuan penggunaan sumber sebelum mendistribusikan ulang isi dokumen.
