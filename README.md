# Praktikum 1: Orientasi, Pipeline Visi Komputer, dan Struktur Citra Digital

| Keterangan | Isi |
|---|---|
| Mata kuliah | Computer Vision |
| Studi kasus | SIMUTEH (deteksi bercak daun) |
| Nama | Siti Aisah Riski Amanda |
| NIM | 2330521007 |
| SEED | 1007 (4 digit terakhir NIM) |

## Deskripsi

Praktikum ini mengenalkan alur kerja visi komputer dan struktur citra digital sebagai larik NumPy: ukuran, kanal, tipe data, urutan warna BGR, akses piksel, region of interest (ROI), serta penyimpanan citra. Hasilnya dipakai untuk mengamati foto proyek bercak daun.


## Berkas

- `P01_Pengenalan_CV_2330521007.ipynb`: notebook utama
- `Kode_P01_2330521007.zip`: arsip folder kerja, dibuat oleh sel terakhir
- Laporan praktikum
- `README.md`: dokumen ini

## Kebutuhan

Notebook dijalankan di Google Colab dengan versi berikut:

| Pustaka | Versi |
|---|---|
| Python | 3.13.18 |
| OpenCV | 5.1.0 |
| NumPy | 2.4.6 |
| Matplotlib | 3.10.0 |
| scikit-image | 0.25.2 |

Pandas juga diperlukan untuk tabel B1.

```bash
pip install opencv-python numpy matplotlib scikit-image pandas
```

## Cara Menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Periksa variabel `NAMA` pada sel identitas.
3. Pilih **Runtime > Restart session and run all** (di Jupyter: **Restart Kernel and Run All Cells**).
4. Ambil berkas ZIP yang dibuat oleh sel terakhir.

Peringatan `can't open/read file` untuk `nama_salah.png` memang disengaja pada TUGAS A2.

## Daftar Tugas

| Tugas | Topik | Temuan utama |
|---|---|---|
| 1 | Pemeriksaan lingkungan | Versi pustaka dicatat agar hasil dapat direproduksi. |
| 2 | Membaca citra | Citra 400 × 600, 3 kanal, `uint8`. Nama berkas yang salah menghasilkan `None` tanpa galat. |
| 3 | Urutan kanal BGR | Tanpa konversi ke RGB, warna merah dan biru tertukar saat ditampilkan. |
| 4 | Struktur larik dan piksel | 720.000 elemen sama dengan 720.000 byte. Akses piksel memakai `[baris, kolom]`. |
| 5 | ROI: view dan salinan | Mengubah view ikut mengubah citra asli; `.copy()` tidak. |
| 6 | Anotasi dan penyimpanan | `kopi.png` 449,0 KB, `kopi_q90.jpg` 70,6 KB, selisih rata-rata piksel 2,89. |
| 1 | Foto proyek | 6 foto 640 × 480. Kanal G memiliki rerata tertinggi pada semua foto. |

## Data

- Data contoh berasal dari `skimage.data.coffee()`.
- Secara bawaan, foto proyek adalah **foto sintetis** dari SEED (3 terkendali dan 3 alami), bukan foto daun asli.

### Memakai foto sendiri

1. Hapus foto sintetis di `kerja_p01/data/raw` bila sudah pernah dibuat.
2. Ubah `UNGGAH_FOTO_SENDIRI = True` (Colab), atau salin minimal 2 foto ke `kerja_p01/data/raw`.
3. Periksa ulang kalimat analisis B1, karena sebagian kesimpulannya ditulis tetap di kode.
4. Sebelum mengunggah foto asli, pastikan ada izin pemilik lahan, tidak ada wajah, dan data GPS sudah dihapus.

## Struktur Keluaran

```
kerja_p01/
├── data/
│   ├── raw/                        # foto masukan
│   └── acuan/                      # mask bercak (hanya untuk foto sintetis)
├── kopi.png
├── kopi_q90.jpg
├── kopi_gray.png
├── kopi_roi.png
└── tabel_pengamatan_citra.csv
```

## Keterbatasan

Praktikum ini baru membaca dan mengamati citra, belum mendeteksi bercak. Foto sintetis juga belum mewakili kondisi lapangan.
