# IklimKita

**Membaca pola dari data Anda!**

IklimKita adalah website analisis data iklim. Halaman utamanya menampilkan curah hujan, kelembapan udara, dan suhu udara di 15 kabupaten/kota Provinsi Lampung periode 2023–2025 dari NASA POWER. Pengguna yang sudah login dapat menganalisis data sejenis miliknya.

## Fitur

- Peta interaktif Lampung: pilih tahun dan periode, lalu klik daerah untuk melihat nilai dan cluster.
- Rata-rata keseluruhan, per tahun, dan per wilayah.
- Grafik bulanan dan hasil pengelompokan K-Means.
- Login Google untuk mengunggah data Excel/CSV.
- Unduh hasil analisis data unggahan dalam format Excel.

## Teknologi

| Komponen | Kegunaan |
|---|---|
| HTML, CSS, JavaScript | Seluruh website dalam satu berkas, tanpa server |
| SVG | Peta dan grafik |
| SheetJS 0.18.5 | Membaca dan membuat berkas Excel |
| Firebase Authentication 10.12.2 | Login Google |
| Google Fonts | Huruf judul |

## Format data unggahan

| Kolom | Isi |
|---|---|
| Wilayah (opsional) | Nama daerah |
| Tahun | Contoh: 2024 |
| Bulan / Nomor_Bulan | 1–12 atau nama bulan |
| Variabel | Minimal satu kolom angka |

Baris yang kosong atau tidak valid dilewati. Batasnya 50.000 baris. Peta hanya tampil jika nama wilayah cocok dengan kabupaten/kota di Lampung.

## Cara menggunakan

1. Buka website, lalu jelajahi data Lampung.
2. Untuk data sendiri, gulir ke **Gunakan data Anda sendiri** dan login.
3. Unggah berkas, periksa pilihan kolom, lalu pilih jumlah cluster (2–5).
4. Tekan **Analisis data**, kemudian **Unduh hasil (Excel)**.

## Metode

K-Means dijalankan terpisah untuk setiap tahun dan setiap variabel. Cluster diurutkan dari pusat nilai terendah ke tertinggi. Untuk tiga cluster:

| Cluster | Warna | Arti |
|---|---|---|
| 1 | Hijau | Rendah |
| 2 | Kuning | Sedang |
| 3 | Merah | Tinggi |

- Data Lampung memakai label cluster dari scikit-learn (`random_state=42`, `n_init=10`).
- Data unggahan dihitung dengan K-Means versi JavaScript, sehingga hasilnya bisa sedikit berbeda dari scikit-learn.
- Pada tampilan **Setahun** di peta, cluster yang ditampilkan adalah yang paling sering muncul. Jika seri, dipilih nomor yang lebih tinggi.

## Menjalankan dan hosting

1. Ubah nama `analisis-iklim.html` menjadi `index.html`.
2. Unggah ke repository GitHub publik.
3. Aktifkan **Settings → Pages → Deploy from a branch → main → / (root)**.

### Mengaktifkan login

1. Buat proyek di Firebase Console.
2. Aktifkan **Authentication → Sign-in method → Google**.
3. Tambahkan `namaakun.github.io` pada **Authorized domains**.
4. Daftarkan aplikasi Web, lalu salin `firebaseConfig`.
5. Di `index.html`, ganti `null` pada `const FIREBASE_CONFIG=null;` dengan konfigurasi tersebut.

## Keterbatasan

- Hasil cluster menunjukkan kemiripan nilai, bukan prakiraan cuaca atau penetapan daerah rawan bencana.
- Login hanya membatasi tampilan di peramban, bukan pengamanan ketat.
- Data Lampung tertanam di berkas website, sehingga dapat dibaca siapa saja.
- Batas wilayah pada peta sudah disederhanakan.

## Sumber

- Data iklim: NASA POWER.
- Batas wilayah: data batas desa 2022 dari repository GitHub `ardian28/GeoJson-Indonesia-38-Provinsi`, digabung per kabupaten/kota.
