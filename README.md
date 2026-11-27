# Semarang Tourism Insight — Vercel App (Kelompok 15)

## Isi paket
- `index.html`: website dashboard statis yang siap di-deploy ke Vercel.
- `kunjungan_wisatawan_semarang_clean.csv`: data kunjungan wisatawan BPS 2019–2023 dari file pengguna.
- `tpk_hotel_bintang_semarang_clean.csv`: data bulanan TPK hotel berbintang BPS 2019–2023 dari file pengguna.
- `objek_wisata_per_kecamatan_2025.csv`: data pendukung sebaran objek wisata 2025 menurut kecamatan.
- `Dataset_Kunjungan_Wisatawan_dan_TPK_Semarang_2019-2023.xlsx`: workbook bersih yang diberikan pengguna.

## Visualisasi utama
1. Choropleth Map — jumlah objek wisata menurut kecamatan (2025). Batas kelurahan diambil dari layanan RBI administrasi dan diwarnai berdasarkan agregat kecamatan. Klik area untuk menyorot kecamatan pada bar chart.
2. Multi-Line Trend — TPK bulanan menurut kelas hotel (Bintang 1–5 dan Total), filter tahun 2019–2023. Nilai yang tidak tersedia tetap menjadi gap, bukan nol.
3. Horizontal Bar Chart — peringkat jumlah objek wisata menurut kecamatan (2025), terkoordinasi dengan pilihan di peta.

## Data dan catatan
- Kunjungan wisatawan dan TPK hotel: BPS Kota Semarang, periode 2019–2023.
- Objek wisata menurut kecamatan: Monografi Kota Semarang / SILAKER, periode 2025; total yang ditampilkan pada sumber adalah 433 objek wisata untuk 16 kecamatan.
- Batas administratif: Esri-hosted RBI10K Administrasi AR Desa layer, geodatabase administrasi edisi 2022, data layer terakhir diperbarui 7 Juni 2025. Layer batas dimuat saat halaman dibuka, sehingga koneksi internet diperlukan.
- Data objek wisata 2025 adalah data pelengkap dan jangan dicampur dengan periode BPS 2019–2023.
- Kategori subjenis yang tersedia dalam tabel Monografi (Kuliner, Alam/Bahari, Religi/Sejarah) tidak selalu menjumlah ke total kecamatan; aplikasi menggunakan kolom Total saja.

## Sumber
- BPS kunjungan: https://semarangkota.bps.go.id/id/statistics-table/2/MjU4IzI%3D/jumlah-kunjungan-wisatawan-menurut-jenis-wisatawan-di-kota-semarang.html
- BPS TPK: https://semarangkota.bps.go.id/id/statistics-table/2/MjMzIzI%3D/tingkat-penghunian-kamar-hotel--tpk--hotel-bintang.html
- Monografi Kota Semarang: https://silaker.semarangkota.go.id/monografi.php
- Batas RBI: https://services5.arcgis.com/h1YxcBX0SJlA4Mtf/arcgis/rest/services/KOTA_SEMARANG/FeatureServer/0
- Peta dasar: OpenStreetMap contributors.

## Deploy ke Vercel
1. Ekstrak ZIP ini.
2. Buka folder hasil ekstrak dan pastikan `index.html` berada tepat di dalam folder tersebut.
3. Di Vercel, buat deployment baru dengan cara drag-and-drop folder (atau unggah melalui fitur file/folder).
4. Setelah selesai, buka URL Production dan periksa apakah peta muncul. Peta memerlukan akses internet ke layanan batas RBI dan tile OpenStreetMap.
