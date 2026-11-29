# Indonesian Emoji Emotion Comments

Dataset komentar YouTube dan TikTok berbahasa Indonesia yang memuat emoji, dengan label emosi (7 kategori).

Dataset dan data anotasi untuk tesis:
**"Penerapan Representasi Semantik Emoji sebagai Pendekatan Input Enrichment pada Model IndoBERT untuk Klasifikasi Emosi Teks Bahasa Indonesia"**
Dimas Rafi (2602654811), Magister Teknik Informatika, BINUS Graduate Program, Universitas Bina Nusantara, 2026.

Kode training: `[ISI: URL repo kode, menyusul]`

Catatan: karena mention disamarkan, teks di sini sedikit berbeda dari data yang dipakai saat training (preprocessing tetap membuang mention, sehingga pengaruhnya ke hasil diperkirakan sangat kecil).

## Isi
| Path | Isi |
|---|---|
| `data/dataset_v6_master.xlsx` | Dataset final: 13.074 komentar, setiap komentar memuat minimal satu emoji. 10.630 non-netral dipakai untuk klasifikasi 6 kelas |
| `data/splits/v6/` | Pembagian train/val/test dataset utuh (10.459 / 1.307 / 1.308) |
| `data/splits/short_th{3,5,7,9}/` | Subset komentar pendek (<=3/5/7/9 kata) |
| `data/splits/long/` | Subset komentar panjang (>9 kata) |
| `data/analysis/v6_{conflicting,reinforcing}/` | Pemilahan komentar menurut keselarasan emosi emoji dengan label. Untuk analisis deskriptif, bukan untuk training |

## Kolom
`comment` (teks asli, belum diproses), `emoji_count`, `nama_channel`, `emotion_label`.

## Label
Tujuh kategori: senang, sedih, marah, jijik, terkejut, takut, netral.
Klasifikasi pada tesis memakai 6 kelas (tanpa netral).

| Label | Jumlah (v6) |
|---|---|
| netral | 2.444 |
| senang | 2.432 |
| terkejut | 1.994 |
| sedih | 1.714 |
| takut | 1.586 |
| jijik | 1.453 |
| marah | 1.451 |

## Pelabelan
- **Fase 1** (7.546 komentar awal): dua anotator melabeli secara independen tanpa melihat label satu sama lain. Beda label ditetapkan oleh peneliti sebagai adjudicator.
  Cohen's Kappa = 0,7771 (agreement 84,32%, n = 7.495); pada komentar yang masuk v6 dan 6 kelas: kappa 0,8448.
- **Fase 2** (sisa komentar): konsensus langsung dua orang. Label per orang tidak dicatat, sehingga IAA tidak dapat dihitung. Ini keterbatasan yang dinyatakan dalam tesis.
- File anotasi per anotator tidak dipublikasikan; tersedia atas permintaan.

## Pengumpulan data
Komentar dikumpulkan sekitar pertengahan 2026 dari 74 channel/akun, tanpa penyaringan kata kunci emosi:
- **YouTube:** YouTube Data API v3, sekitar 15-20 video.
- **TikTok:** scraping melalui layanan pihak ketiga / API tidak resmi (berbasis cookies sesi); jumlah video bervariasi per akun.

Hanya komentar yang memuat minimal satu emoji yang disimpan.

## Privasi dan etika
Teks komentar tidak diproses, kecuali penyamaran identitas: setiap mention `@username` diganti `@user` dan alamat email diganti `[email]`. Kolom `nama_channel` berisi nama kanal/akun publik pembuat video, bukan penulis komentar.
Dataset ini hanya untuk keperluan penelitian. Komentar dimiliki penulis aslinya.
Kalau kamu penulis komentar dan ingin komentarmu dihapus, buka issue atau hubungi `dimasbkt7@gmail.com`.

## Lisensi
Label dan anotasi: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (boleh dipakai dan diubah dengan menyebut sumber, bukan untuk tujuan komersial). Teks komentar tetap tunduk pada ketentuan platform asalnya.

## Sitasi
```
Rafi, D. (2026). Penerapan Representasi Semantik Emoji sebagai Pendekatan Input Enrichment pada Model IndoBERT
untuk Klasifikasi Emosi Teks Bahasa Indonesia [Tesis]. Universitas Bina Nusantara.
```
