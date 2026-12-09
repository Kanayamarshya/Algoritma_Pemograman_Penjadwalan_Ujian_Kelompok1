# Perbandingan DSATUR, Genetic Algorithm, dan Simulated Annealing pada Penjadwalan Ujian

Analisis perbandingan algoritma **DSATUR**, **Genetic Algorithm (GA)**, dan **Simulated Annealing (SA)** untuk optimasi penjadwalan ujian Kelas A dan B Angkatan 2025, Program Studi D3 Teknik Informatika, Fakultas Vokasi, Universitas Sumatera Utara.

Proyek ini disusun untuk tugas mata kuliah Algoritma Pemrograman (Kelompok 1, KOM A1'25).

## Isi Repositori

| Berkas | Keterangan |
|---|---|
| `Perbandingan_DSATUR_GA_SA_Jadwal_Ujian.ipynb` | Notebook utama: data, ketiga algoritma, pengujian, grafik, dan ekspor hasil |
| `Dataset_Jadwal.xlsx` | Dataset masukan: jadwal perkuliahan Kelas A dan B (mata kuliah, dosen, jumlah mahasiswa, dan ruang) |
| `hasil_penjadwalan_ujian.xlsx` | Hasil notebook: jadwal Kelas A dan B, ringkasan, seluruh percobaan, dan tabel pengujian tambahan |

## Gambaran Masalah

- **Data:** 12 mata kuliah (TIK2101–TIK2112, termasuk 4 praktikum), Kelas A (37 mahasiswa) dan Kelas B (44 mahasiswa), sehingga terdapat **24 sesi ujian**. Dosen pengampu berjumlah 9 orang.
- **Kalender:** 2 minggu, Senin–Jumat, 3 sesi per hari (08:00–09:40, 10:30–12:10, 14:00–15:40), total **30 slot**.
- **Ruang:** 6 ruang (4 ruang kelas dan 2 laboratorium komputer). Ujian praktikum hanya di laboratorium.
- **Batasan wajib (hard constraint):** tidak ada bentrokan kelas atau dosen pada slot yang sama, tidak ada pemakaian ruang ganda, jenis dan kapasitas ruang sesuai.
- **Batasan lunak (soft constraint):** sebaran ujian per hari, jarak antarsesi, dan kesamaan hari ujian Kelas A dan B untuk mata kuliah yang sama.

Fungsi biaya yang diminimalkan:

```
E = 1000(H1 + H2) + 10·S1 + 3·S2 + 4·S3 + 2·S4
```

| Komponen | Arti |
|---|---|
| H1 | Pasangan sesi bentrok (kelas atau dosen sama pada slot yang sama) |
| H2 | Kelebihan sesi pada pasangan slot-ruang yang sama |
| S1 | Ujian lebih dari 2 per hari untuk satu kelas |
| S2 | Ujian satu kelas pada sesi berurutan di hari yang sama |
| S3 | Kuadrat selisih jumlah ujian per hari terhadap rata-rata (1,2) |
| S4 | Mata kuliah yang sama di Kelas A dan B jatuh pada hari berbeda |

Batas bawah (optimum) nilai E pada 24 sesi adalah **12,8**.

## Dataset

Dataset tersedia pada berkas **`Dataset_Jadwal.xlsx`** di repositori ini. Isinya adalah jadwal perkuliahan Kelas A dan B Angkatan 2025 yang menjadi sumber data mata kuliah, dosen, jumlah mahasiswa, dan ruang. Jadwal ujian sebenarnya tidak tersedia, sehingga sesi ujian dibentuk dari mata kuliah tersebut.

Notebook memuat data yang sama pada **bagian 2. Data** dan **3. Konfigurasi** (ditulis langsung di dalam kode), sehingga notebook dapat dijalankan tanpa membaca berkas Excel tersebut.

### Mata kuliah dan dosen pengampu

Setiap mata kuliah diujikan satu kali untuk Kelas A dan satu kali untuk Kelas B (12 × 2 = 24 sesi).

| Kode | Mata Kuliah | Jenis | Dosen Pengampu |
|---|---|---|---|
| TIK2101 | Organisasi dan Arsitektur Komputer | Teori | Dr. Syahriol Sitorus, S.Si., M.IT. |
| TIK2102 | Aljabar Linier | Teori | Asima Manurung, S.Si., M.Si. |
| TIK2103 | Struktur Data | Teori | Dr. Mohammad Andri Budiman, S.T., M.Comp.Sc., M.E.M. |
| TIK2104 | Praktikum Struktur Data | Praktikum | Dr. Mohammad Andri Budiman, S.T., M.Comp.Sc., M.E.M. |
| TIK2105 | Pemrograman Web | Teori | Yudhistira Adhitya Pratama, S.Kom., M.Kom.; Padlian Chairi |
| TIK2106 | Praktikum Pemrograman Web | Praktikum | Yudhistira Adhitya Pratama, S.Kom., M.Kom. |
| TIK2107 | Algoritma dan Pemrograman | Teori | Ade Maulana, S.Kom., M.T.I. |
| TIK2108 | Praktikum Algoritma dan Pemrograman | Praktikum | Ade Maulana, S.Kom., M.T.I. |
| TIK2109 | Pengantar Sistem Operasi | Teori | Dra. Normalina Napitupulu, M.Sc. |
| TIK2110 | Interaksi Manusia dan Komputer | Teori | Reza Taqyuddin, M.Kom. |
| TIK2111 | Manajemen Proyek TI | Teori | Zulhamsyah Fachrurrazi Nasution, S.Kom., M.MSI. |
| TIK2112 | Praktikum Manajemen Proyek TI | Praktikum | Zulhamsyah Fachrurrazi Nasution, S.Kom., M.MSI. |

### Ringkasan data

| Item | Nilai |
|---|---|
| Kelas A | 37 mahasiswa |
| Kelas B | 44 mahasiswa |
| Mata kuliah | 12 (8 teori dan 4 praktikum) |
| Sesi ujian | 24 (16 teori dan 8 praktikum) |
| Dosen | 9 orang |
| Slot ujian | 30 (10 hari × 3 sesi) |

### Ruang (asumsi)

| Ruang | Jenis | Kapasitas |
|---|---|---|
| R.B.2, R.B.3, I05.2.1.7, I09.3.2.3 | Ruang kelas | 50 |
| Laboratorium Komputer, Lab Komputer A | Laboratorium | 45 |

Kapasitas ditetapkan sebagai asumsi. Ujian teori hanya boleh memakai ruang kelas, dan ujian praktikum hanya boleh memakai laboratorium. Jadwal perkuliahan memuat 11 nama ruang, tetapi pengujian memakai 6 ruang di atas.

### Graf konflik

Setiap sesi ujian menjadi satu simpul. Dua simpul dihubungkan oleh sisi apabila kedua sesi tidak boleh berada di slot yang sama, yaitu:

1. kedua sesi berasal dari **kelas yang sama** (mahasiswanya sama), atau
2. kedua sesi diampu oleh **dosen yang sama**, termasuk mata kuliah yang sama di Kelas A dan B.

Hasilnya graf dengan **24 simpul, 152 sisi, dan kepadatan 0,551** (132 sisi antarsesi satu kelas, ditambah 20 sisi karena dosen yang sama).

### Data simulasi untuk pengujian ukuran

Pengujian ukuran data memakai 24 sesi (data nyata) serta **48, 72, dan 96 sesi (data simulasi)**. Data simulasi dibentuk dengan mengulang mata kuliah, dosen, ruang, dan kalender yang sama untuk kelas tambahan (C sampai H), dengan jumlah mahasiswa bergantian 37 dan 44.

| Sesi | Sisi konflik | Kepadatan | Batas bawah E |
|---|---|---|---|
| 24 | 152 | 0,551 | 12,8 |
| 48 | 384 | 0,340 | 25,6 |
| 72 | 696 | 0,272 | 38,4 |
| 96 | 1.088 | 0,239 | 51,2 |

Pada data simulasi, batas bawah tersebut belum tentu dapat dicapai karena jumlah ruang dan slot tetap.

## Parameter

| Algoritma | Parameter |
|---|---|
| DSATUR | Simpul dipilih berdasarkan saturasi tertinggi, lalu derajat tertinggi, lalu indeks terkecil; slot terkecil yang sah dan ruang kosong pertama |
| GA | Populasi 100, 30.000 evaluasi, crossover seragam (pc 0,9), mutasi 0,04 per gen, turnamen 3, elitisme 2 |
| SA | 30.000 evaluasi, T0 = 100, T akhir = 0,1, pendinginan geometrik, 70% pindah satu sesi dan 30% tukar slot dua sesi |

GA dan SA dijalankan **30 kali** dengan seed 0–29 dan anggaran evaluasi yang sama. DSATUR deterministik.

## Cara Menjalankan

Kebutuhan: Python 3 dan pustaka `numpy`, `pandas`, `networkx`, `matplotlib`, `scipy`, `openpyxl`.

```bash
pip install numpy pandas networkx matplotlib scipy openpyxl jupyter
jupyter notebook Perbandingan_DSATUR_GA_SA_Jadwal_Ujian.ipynb
```

Pilih **Run All**. Seluruh pengujian memerlukan sekitar **12–15 menit**. Hasil ditulis ke `hasil_penjadwalan_ujian.xlsx`.

## Struktur Notebook

| Bagian | Isi |
|---|---|
| 1–13 | Data, graf konflik, fungsi biaya, DSATUR, GA, SA, pemeriksaan validitas, studi kasus utama, perbandingan, kurva konvergensi, uji Mann-Whitney U, jadwal terbaik |
| 14 | Analisis Big-O: best, average, dan worst case, serta pengukuran operasi DSATUR |
| 15 | Pengaruh urutan masukan (kode, derajat naik, derajat turun, acak) |
| 16 | Pengaruh ukuran data (24, 48, 72, dan 96 sesi) |
| 17 | Grafik pertumbuhan waktu, penalti, dan operasi DSATUR |
| 18 | Ekspor hasil ke Excel |

## Ringkasan Hasil (24 Sesi, 30 Percobaan)

| Indikator | DSATUR | GA | SA |
|---|---|---|---|
| Jadwal valid | 100% | 100% | 100% |
| Nilai E terbaik | 318,8 | 12,8 | 12,8 |
| Nilai E rata-rata | 318,8 | 18,13 | 12,87 |
| Simpangan baku | 0 | 3,65 | 0,37 |
| Mencapai optimum 12,8 | 0/30 | 5/30 | 29/30 |
| Waktu rata-rata (detik) | 0,0003 | 0,77 | 0,54 |

Perbedaan GA dan SA signifikan (Mann-Whitney U = 821,5; p = 1,18 × 10⁻⁹).

Pada pengujian ukuran data, SA terbaik di semua ukuran. GA tidak menghasilkan jadwal valid pada 96 sesi dengan anggaran 30.000 evaluasi.

## Asumsi dan Keterbatasan

- Jam sesi ujian, kapasitas ruang (50 untuk ruang kelas, 45 untuk laboratorium), pemakaian 6 dari 11 ruang, dan bobot penalti adalah **asumsi penelitian**.
- Data 48, 72, dan 96 sesi adalah **data simulasi**, bukan data nyata.
- Notebook tidak memisahkan minggu pelaksanaan ujian teori dan praktikum.
- Tidak dilakukan tuning parameter, variasi anggaran evaluasi, analisis sensitivitas, maupun pengukuran memori.
- Waktu komputasi bergantung pada komputer. Waktu pada README ini diukur di lingkungan penulis, sedangkan nilai penalti bersifat tetap karena seed tetap.
- Waktu komputasi tidak mencakup pembentukan graf konflik.
- Hasil tidak dapat digeneralisasi bahwa SA selalu lebih baik daripada algoritma lain.

## Anggota Kelompok

| Nama | NIM |
|---|---|
| Faizun Aslam | 251712012 |
| Kanaya Marshya Saleha | 251712016 |
| Reno Alensky Simamora | 251712019 |
| Alya Dafany | 251712013 |
| M Daffa Alkholik | 251712018 |
| Ridho Robbi Pasi | 251712005 |
| Maslia Tumanggor | 251712002 |
