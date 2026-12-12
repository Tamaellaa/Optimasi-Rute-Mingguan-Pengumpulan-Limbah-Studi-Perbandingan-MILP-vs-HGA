# Optimasi Rute Mingguan Pengumpulan Limbah: MILP vs Hybrid Genetic Algorithm

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Solver](https://img.shields.io/badge/Solver-HiGHS-1f6feb)
![Notebook](https://img.shields.io/badge/Notebook-Jupyter%20%2F%20Colab-F37626?logo=jupyter&logoColor=white)
![Data](https://img.shields.io/badge/Data-CC%20BY%204.0-lightgrey)

Studi perbandingan **Mixed-Integer Linear Programming (MILP)** dan **Hybrid Genetic Algorithm (HGA)** untuk merencanakan rute seminggu sebuah truk tangki pengumpul limbah cair, dengan kendala kapasitas tangki, jam kerja, dan tenggat layanan. Tugas Proyek UAS mata kuliah Teknik Optimasi, S1 Sains Data, FMIPA, Universitas Negeri Surabaya, 2026/2027.

## Masalahnya

Setiap minggu ada daftar pesanan baru. Satu truk harus mendatangi semua pelanggan dalam lima hari kerja minggu berikutnya. **Pelanggan mana didatangi hari apa, dan urutannya bagaimana, supaya total jarak tempuh seminggu paling pendek?**

| Kendala | Nilai |
|---|---|
| Kapasitas tangki | 12.000 L per rute |
| Jam kerja harian | 525 menit (Senin sampai Kamis), 480 menit (Jumat) |
| Jam kerja mingguan | 2.460 menit |
| Tenggat layanan | 7 hari kerja sejak pesanan |

Data: 22 instans nyata (2 pengemudi × 11 minggu), masing-masing 9 sampai 27 lokasi pelanggan, dari dataset Keskin dkk. ([Mendeley Data v3](https://doi.org/10.17632/5p5sv8hshj.3), CC BY 4.0).

## Dua metode yang dibandingkan

| | MILP | HGA |
|---|---|---|
| Sifat | Eksak, bisa membuktikan optimal | Metaheuristik, cepat, tanpa jaminan optimal |
| Rincian | Formulasi aliran muatan (utama) dan MTZ (pembanding), solver HiGHS, batas 600 detik | Giant tour + Split berlabel, seleksi roulette, crossover PMX, mutasi inversi, local search; 20 detik per run; parameter disetel dengan Taguchi L16 |

Satu fungsi `evaluate()` menilai semua solusi (MILP, HGA, heuristik, enumerasi), sehingga perbandingan adil. HGA berhenti hanya karena waktu habis, tidak pernah karena optimum MILP.

<p align="center"><img src="assets/flowchart_penelitian.png" width="48%" alt="Diagram alir penelitian"> <img src="assets/flowchart_hga.png" width="48%" alt="Diagram alir HGA"></p>

## Hasil utama (profil `full`)

- **Validasi:** MILP aliran muatan, MILP MTZ, enumerasi, dan HGA konsisten pada **18 dari 18** instans kecil, termasuk 9 instans tekanan.
- **MILP terbukti optimal pada 16 dari 18** minggu uji dalam 10 menit (sampai n = 25). Formulasi aliran muatan memberi batas bawah LP lebih kuat daripada MTZ di semua instans.
- **HGA** rata-rata hanya **0,48%** di atas optimum pada 16 instans tersebut, dengan 89% pengulangan mencapai optimum dalam 20 detik. Solusi dalam 1% dari terbaik dicapai dalam median kurang dari 0,5 detik pada hampir semua instans.
- Pada **2 instans** yang tidak terbukti optimal (D1 minggu 1 dan 9), HGA menemukan rute **lebih pendek** daripada solusi terbaik MILP. Ini bukan klaim melampaui optimum, karena optimumnya belum diketahui.
- Heuristik penyisipan termurah rata-rata 31,9% di atas solusi terbaik.
- **Kapasitas tangki** adalah faktor paling berpengaruh: tangki 10.000 L menambah jarak 18% sampai 25% (satu instans menjadi tidak layak), tangki 14.000 L menghemat 4% sampai 16%. Tenggat berpengaruh sedang (0% sampai 11%), jam kerja harian kecil.

<p align="center"><img src="assets/E1_hga_boxplot.png" width="48%" alt="Sebaran HGA"> <img src="assets/E3_konvergensi.png" width="48%" alt="Konvergensi"></p>
<p align="center"><img src="assets/E2_skala.png" width="48%" alt="Uji skala"> <img src="assets/E5_sensitivitas.png" width="48%" alt="Sensitivitas"></p>

### Temuan yang kurang menguntungkan (dilaporkan apa adanya)

- HGA paling lemah pada D2 minggu 6 (n = 25): rata-rata 7,3% di atas optimum, hanya 2 dari 30 pengulangan mencapai optimum. Ablasi menunjukkan local search sangat membantu, sedangkan inisialisasi penyisipan tidak membantu dan diduga memicu konvergensi prematur (dugaan, belum terbukti).
- **Uji konfirmasi tidak mendukung penyetelan Taguchi:** konfigurasi terpilih (populasi 60, pc 0,9, pm 0,10, pls 0,2) rata-rata 0,27% di atas terbaik, konfigurasi bawaan 0,21%. Keduanya praktis setara.

## Eksperimen

| Kode | Tujuan |
|---|---|
| T | Penyetelan parameter HGA (Taguchi L16, instans terpisah dari instans uji) |
| E0 | Validasi terhadap enumerasi pada instans kecil |
| E1 | Perbandingan utama MILP vs HGA pada 18 instans uji |
| E2 | Uji skala (n = 8 sampai 24) |
| E3 | Konvergensi |
| E4 | Ablasi komponen HGA (GA, GA+LS, HGA) |
| E5, E5b | Sensitivitas terhadap tenggat, kapasitas, jam kerja, tujuan; instans tidak layak diselesaikan dengan ρ = 0 |

## Cara menjalankan

### Google Colab

1. Unduh repositori ini (Code → Download ZIP) lalu unggah isinya ke Google Drive. Folder `data/` sudah berisi `Instances_Driver1.xlsx` dan `Instances_Driver2.xlsx`.
2. Buka `TO_VRP_MILP_vs_HGA.ipynb`, pilih runtime **CPU** (GPU tidak diperlukan).
3. Ubah hanya sel konfigurasi (sel 3): `DRIVE_OUTPUT_DIR`, `DATA_DIR`, `PROFILE`.
4. Uji dulu dengan `PROFILE = "smoke"` (sekitar 4 menit), lalu `"full"` (sekitar 10 jam). Jika sesi terputus, jalankan ulang *Run all*; unit yang selesai dilewati otomatis.

| Profil | MILP E1 | HGA | Pengulangan E1 | Waktu | Kegunaan |
|---|---|---|---|---|---|
| `smoke` | 10 s | 1 s | 2 | ±4 menit | Memastikan kode jalan |
| `quick` | 60 s | 4 s | 5 | ±1 jam | Pratinjau |
| `full` | 600 s | 20 s | 30 | ±10 jam | Hasil untuk laporan |

### Komputer sendiri (Python 3.10+)

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export DRIVE_OUTPUT_DIR="$PWD/output"
export DATA_DIR="$PWD/data"
export TOVRP_PROFILE=smoke                           # lalu ganti ke full

jupyter lab TO_VRP_MILP_vs_HGA.ipynb                 # Run All
```

## Struktur repositori

```
.
├── TO_VRP_MILP_vs_HGA.ipynb   notebook utama
├── README.md
├── requirements.txt
├── LICENSE
├── data/                      Instances_Driver1.xlsx dan Instances_Driver2.xlsx
├── docs/
│   ├── Laporan_Project_UAS.pdf / .docx   laporan lengkap
│   └── PANDUAN.md             panduan rinci: peta sel notebook, glosarium, tabel E1 penuh
├── assets/                    gambar untuk README
└── results/                   dibuat saat notebook dijalankan (smoke/, full/)
```

Panduan rinci dan laporan lengkap ada di folder [`docs/`](docs/).

## Reproduktibilitas

- Seed HGA: uji 0 sampai 29, penyetelan 10.000+, konfirmasi 20.000+. HiGHS: 1 *thread*, `random_seed = 0`.
- Versi pustaka dan SHA-256 data tercatat di `results/full/audit/environment.json`.
- Hasil di atas berasal dari Google Colab (2 inti CPU, Python 3.13, highspy 1.16.1, numba 0.64.0), 9 Desember 2026.
- HGA dibatasi **waktu**, sehingga jumlah generasi bergantung pada kecepatan CPU dan hasil tidak identik bit demi bit antar komputer. Untuk hasil identik, isi `HGA_MAX_GENERATIONS` di sel konfigurasi.

## Keterbatasan

1. Model mingguan, bukan harian bergulir; total jarak tidak bisa dibandingkan langsung dengan angka di paper sumber.
2. 25% sampai 30% pesanan tidak punya lokasi di matriks sehingga tidak dirutekan.
3. Waktu tempuh dan layanan dianggap pasti; tafsir tenggat (ρ) tidak jelas di sumber sehingga kedua tafsir dilaporkan.
4. Penyetelan dan uji berasal dari dataset yang sama, sehingga kesimpulan berlaku untuk data ini.
5. Uji statistik memakai 10 pengulangan, jadi kekuatan ujinya terbatas.

## Rujukan

- M. Keskin, J. Branke, V. Deineko, and A. K. Strauss, "Dynamic multi-period vehicle routing with touting," *Eur. J. Oper. Res.*, vol. 310, no. 1, pp. 168–184, 2023, doi: 10.1016/j.ejor.2023.02.037.
- A. Maroof, B. Ayvaz, and K. Naeem, "Logistics optimization using hybrid genetic algorithm (HGA): A solution to the vehicle routing problem with time windows (VRPTW)," *IEEE Access*, vol. 12, pp. 36974–36989, 2024, doi: 10.1109/ACCESS.2024.3373699.
- T. Vidal, "Hybrid genetic search for the CVRP: Open-source implementation and SWAP∗ neighborhood," *Comput. Oper. Res.*, vol. 140, Art. no. 105643, 2022, doi: 10.1016/j.cor.2021.105643.
- Dataset: Keskin, Branke, Deineko, & Strauss, *Dataset for a Dynamic Multi-Period Vehicle Routing Problem*, v3, Mendeley Data, 2020, doi: 10.17632/5p5sv8hshj.3.

## Tim

Kelompok 3, kelas 2024D. Dosen pengampu: Moh. Khoridatul Huda, S.Pd., M.Si., Ph.D.

| Nama | NIM |
|---|---|
| Andika Febrianto | 24031554018 |
| Tamaela Nurandyapasa | 24031554044 |
| Ilmin Nur Lailiyah | 24031554135 |

## Lisensi

Kode: [MIT](LICENSE). Data: CC BY 4.0 (Keskin dkk.), disertakan di `data/` dengan atribusi pada tautan Mendeley Data di atas.
