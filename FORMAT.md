# Format cadangan `ukur-tangga` versi 2

JSON UTF-8. Panjang dalam **cm** (satu desimal); belum diukur = `null`.

```text
{
  "format": "ukur-tangga",
  "versi": 2,
  "diekspor": "2026-10-04T09:30:00.000Z",     // ISO 8601 UTC
  "satuan": "cm",
  "keterangan": "...",
  "lokasi": [
    {
      "nama": "Gedung F",
      "id_studio": "T01",                      // ID tangga fisik di Studio RGB-D, atau null
      "dibuat": "ISO", "diubah": "ISO",
      "tangga": [                              // dipisah bordes, urut dari bawah
        {
          "ke": 1,
          "anak_tangga": [                     // nomor mulai dari 1 di setiap tangga, 1 = paling bawah
            {"nomor": 1, "tinggi_riser_cm": 17.5, "panjang_tread_cm": 30.0},
            {"nomor": 2, "tinggi_riser_cm": 17.0, "panjang_tread_cm": 30.5}
          ],
          "bordes_sesudah": {"panjang_cm": 120.0},  // null untuk tangga terakhir / tanpa bordes
          "foto": [                            // boleh kosong; gambarnya ada di ZIP "Foto (.zip)"
            {"berkas": "Gedung_F_tangga1_foto01_a3f9.jpg", "anak_tangga": 3,   // null = seluruh tangga
             "keterangan": "meteran di riser 3", "dibuat": "ISO",
             "id": "f_1b2c3d4a3f9", "drive_id": "1AbC..."}       // drive_id null = belum di Google Drive
          ]
        },
        {"ke": 2, "anak_tangga": [ ... ], "bordes_sesudah": null}
      ]
    }
  ]
}
```

- `tinggi_riser_cm`: jarak tegak dari permukaan injakan di bawahnya (atau
  lantai) ke permukaan injakan anak tangga ini.
- `panjang_tread_cm`: kedalaman injakan, dari muka riser ke tepi depan anak
  tangga berikutnya. Anak tangga teratas sebelum bordes/lantai biasanya hanya
  punya riser.
- `tiga_titik` (tangga, opsional, sejak v14 aplikasi; tread sejak v16): riser dan tread diukur di tiga tempat sepanjang
  lebar anak tangga. `tinggi_riser_cm` dan `panjang_tread_cm` = tengah; `riser_kiri_cm`, `riser_kanan_cm`, `tread_kiri_cm`,
  `tread_kanan_cm` = 15 cm dari tepi kiri dan kanan, dilihat dari bawah tangga. Dipakai memeriksa beda ukuran kiri-kanan
  dan batas aman (tinggi riser terbesar ketiganya). `ukuran.csv` di Drive mendapat kolom `Riser kiri (cm)`, `Riser kanan (cm)`,
  `Tread kiri (cm)`, `Tread kanan (cm)` di akhir hanya untuk tangga ini.
- Nomor sama dengan nomor pelacak sistem RGB-D, yang juga mulai dari 1 lagi
  untuk setiap tangga baru.

- `foto`: keterangan foto tangga ini. Gambarnya (JPEG, sisi terpanjang 2048
  px) tidak ikut di JSON; ekspor **Foto (.zip)** berisi berkas dengan nama
  `berkas` yang sama dan `foto.csv`. Memulihkan cadangan JSON memulihkan
  catatan fotonya; gambarnya lalu diambil dari Google Drive (`drive_id`) atau
  dicocokkan dengan ZIP lewat `berkas`.

Versi 1 (gedung → tangga → bagian) masih bisa dipulihkan; aplikasi
mengubahnya ke versi 2 (setiap bordes memulai tangga baru).

## Excel

Lembar **Data**: Lokasi, Tangga, No., Tinggi riser (cm), Panjang tread (cm),
Panjang bordes (cm); baris bordes berlatar kuning dengan No. = "bordes".
Lembar **Ringkasan**: per lokasi dan tangga, jumlah anak tangga serta
rata-rata, min, dan maks riser dan tread.
