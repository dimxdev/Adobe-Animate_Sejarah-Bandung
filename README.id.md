[English](README.md) | **Bahasa Indonesia**

# Sejarah Bandung (Adobe Animate)

Sejarah Bandung adalah animasi interaktif tentang sejarah Kota Bandung yang dibuat dengan Adobe Animate. Proyek ini disiapkan sebagai tugas besar mata kuliah ("TUBES") dan menyajikan materi sejarah dalam bentuk aplikasi belajar beranimasi yang dapat diklik, dengan menu, halaman materi, video, dan kuis.

Interaksi dan animasinya dibuat langsung di Adobe Animate, bukan dengan kode aplikasi web.

## Isi proyek

Repositori ini berisi berkas kerja yang dihasilkan Adobe Animate untuk dokumen bernama `TUBES SEJARAH BANDUNG`. Repositori ini tidak memuat dokumen sumber asli beserta linimasa dan pustakanya, sehingga proyek tidak dapat dibuka kembali dan disunting hanya dari repositori ini.

Berdasarkan nama simbol yang tercatat di cache dependensi Animate (`bin/SymDepend.cache`), proyek ini tersusun dari bagian berikut:

- Animasi intro dengan judul dan logo.
- Menu utama dengan tombol Materi, Quiz, Petunjuk, Informasi, Musik (nyala dan mati), dan Keluar.
- Halaman materi, antara lain "asal usul nama Bandung", "Bandung zaman purba", dan "Bandung Lautan Api", dengan pemutar video (`FLVPlayback`) pada beberapa halaman.
- Beberapa layar kuis dengan umpan balik jawaban benar dan salah serta tombol mulai ulang.
- Halaman informasi dan karakter pemandu, dengan efek suara untuk klik, hover, serta jawaban benar dan salah.

Nama-nama di atas hanya berasal dari nama simbol dan berkas. Animasinya sendiri tidak dibuka atau dimainkan saat README ini disusun.

## Isi repositori

```
META-INF/metadata.xml          # berkas metadata Animate yang kosong
TUBES SEJARAH BANDUNG.xfl      # stub dokumen XFL (hanya berisi "PROXY-CS5")
bin/
├── 5992u73bc2.swf             # keluaran Flash (SWF) hasil kompilasi
├── 5992u73bc21.swf            # keluaran Flash (SWF) hasil kompilasi
├── 5fekc73bk1.swc             # pustaka komponen (komponen video FLVPlayback)
├── SymDepend.cache            # cache dependensi simbol
└── M *.dat                    # berkas media yang di-cache Animate (gambar dan audio)
```

## Teknologi

- Adobe Animate (format dokumen XFL)
- Komponen ActionScript yang dikompilasi ke SWF (komponen tombol dan pemutar video)

## Cara melihat

Berkas `.swf` hasil kompilasi memakai format Flash, yang tidak lagi diputar oleh peramban modern. Untuk melihatnya diperlukan pemutar yang kompatibel dengan Flash, seperti Flash Player projector mandiri, atau emulator seperti [Ruffle](https://ruffle.rs). Menerbitkan ulang animasi memerlukan dokumen Animate asli, yang tidak termasuk dalam repositori ini.

## Konteks

Proyek akademik, tugas besar mata kuliah tentang sejarah Kota Bandung. Berkas cache di `bin/` memiliki cap waktu dari November sampai Desember 2025.
