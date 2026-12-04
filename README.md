# Simulasi Overspeed Turbin Uap saat Lepas Beban dengan Metode Monte Carlo

**Model first principles untuk menilai kecukupan proteksi overspeed turbin uap**

| | |
|---|---|
| **Nama** | Ulil Amrie ZA |
| **NPM** | 2506564292 |
| **Program** | Magister Teknik Kimia, Peminatan Manajemen Keselamatan Proses, Universitas Indonesia |
| **Mata kuliah** | Analisis Data dalam Keselamatan Proses 2026 |
| **Dosen** | Ir. Riezqa Andika, Ph.D. |
| **Tugas** | Tugas pengganti UAS: pembuatan satu model |
| **Versi** | v2 (4 Desember 2026) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sambildzikir/simulasi-overspeed-turbin/blob/main/simulasi_overspeed.ipynb)

---

## Ringkasan

Repo ini berisi model simulasi kenaikan putaran (overspeed) turbin uap ketika generator tiba-tiba lepas dari jaringan dan turbin diperintahkan trip. Model dibangun dari prinsip dasar fisika (bukan machine learning), lalu dipakai dalam simulasi Monte Carlo untuk menghitung peluang putaran melewati batas aman.

**Temuan utama (dengan parameter tipikal dari literatur publik):**

- Dengan katup sehat (menutup dalam 0,3 detik), puncak putaran sekitar **108,2%** dari nominal (3.247 rpm). Dengan katup lambat (2,4 detik), puncak mencapai **121,3%** (3.639 rpm), melewati batas desain 120%.
- Pada kasus dasar, katup boleh menutup paling lambat sekitar **2,2 detik** agar puncak tetap di bawah 120%. Angka seperti ini bisa langsung dibandingkan dengan hasil uji trip.
- Dari 100.000 simulasi Monte Carlo, **overspeed di atas 120% hanya terjadi ketika katup lambat**. Dengan asumsi peluang katup lambat 2%, peluang melewati 120% adalah **1,32%**.
- **Waktu tunda sistem trip dua kali lebih berpengaruh daripada waktu tutup katup** untuk durasi yang sama.

> Semua angka di repo ini berasal dari parameter tipikal literatur publik, **bukan data unit pembangkit tertentu**. Hasilnya bermakna sebagai perbandingan antar skenario, bukan sebagai angka risiko absolut.

---

## Daftar isi

1. [Latar belakang](#1-latar-belakang)
2. [Pertanyaan yang dijawab](#2-pertanyaan-yang-dijawab)
3. [Cara kerja model](#3-cara-kerja-model)
4. [Parameter dan sumbernya](#4-parameter-dan-sumbernya)
5. [Metode Monte Carlo](#5-metode-monte-carlo)
6. [Hasil](#6-hasil)
7. [Tutorial menjalankan model](#7-tutorial-menjalankan-model)
8. [Panduan membaca kode](#8-panduan-membaca-kode)
9. [Struktur repo](#9-struktur-repo)
10. [Asumsi dan keterbatasan](#10-asumsi-dan-keterbatasan)
11. [Referensi](#11-referensi)
12. [Pernyataan penggunaan AI](#12-pernyataan-penggunaan-ai)

---

## 1. Latar belakang

Turbin uap di pembangkit listrik berputar pada kecepatan tetap (3.000 rpm untuk jaringan 50 Hz) karena tenaga dari uap diimbangi oleh beban listrik generator. Jika generator tiba-tiba lepas dari jaringan, beban itu hilang seketika, sementara uap masih terus masuk. Akibatnya rotor berakselerasi. Jika katup uap tidak menutup cukup cepat, putaran bisa melewati batas kekuatan material rotor, dan dalam kasus terburuk rotor bisa pecah.

Untuk mencegahnya, turbin memiliki beberapa lapis proteksi: governor yang menutup katup kontrol, lalu sistem trip overspeed yang menutup katup stop. Dokumen evaluasi keselamatan dari regulator nuklir Amerika Serikat (NRC) untuk PLTN South Texas Project menggambarkan lapisan ini: kontrol putaran normal memotong uap pada sekitar 103% putaran nominal; jika gagal, perangkat trip overspeed menutup katup pada sekitar 111%, dengan proteksi cadangan pada sekitar 112%; dan putaran tidak boleh melebihi 120%.

Kejadian overspeed nyata pernah terjadi. Contohnya, NRC menerbitkan laporan publik NUREG-1275 Vol. 11 yang membahas kejadian overspeed turbin di PLTN Salem Unit 2 pada 9 November 1991, termasuk kelemahan desain, perawatan, pengujian, dan faktor manusia pada sistem proteksi overspeed.

Model ini dibuat untuk menjawab pertanyaan yang sering muncul saat menilai proteksi overspeed: **seberapa cepat katup harus menutup agar turbin tetap aman?**

---

## 2. Pertanyaan yang dijawab

1. Ketika generator lepas dari jaringan dan turbin trip, **seberapa tinggi putaran turbin naik?**
2. **Berapa waktu tutup katup maksimum** agar puncak putaran tetap di bawah batas aman?
3. Jika parameter tidak diketahui pasti, **berapa peluang puncak putaran melewati 120%?**
4. **Parameter mana yang paling berpengaruh?**

**Batas yang dipakai:**

| Batas | Putaran | Arti |
|---|---|---|
| 110% | 3.300 rpm | Kisaran setting trip overspeed. Dipakai sebagai pembanding. |
| **120%** | **3.600 rpm** | **Batas desain. Kriteria utama di model ini.** |

---

## 3. Cara kerja model

### Urutan kejadian yang dimodelkan

```mermaid
flowchart LR
    A["t = 0<br/>Beban hilang<br/>sinyal trip dikirim"] --> B["Selama Td<br/>katup belum bergerak<br/>uap masuk penuh"]
    B --> C["Selama Tv<br/>katup menutup<br/>aliran uap berkurang"]
    C --> D["Setelah tertutup<br/>uap terperangkap (τ)<br/>masih mendorong rotor"]
    D --> E["Energi uap habis<br/>putaran mencapai puncak"]
```

### Lima parameter yang dibutuhkan

| Simbol | Arti dalam bahasa sederhana |
|---|---|
| **L** | Seberapa besar beban generator sebelum lepas (1 = beban penuh) |
| **H** | Konstanta inersia: seberapa "berat" rotor untuk dipercepat. Makin besar H, makin lambat putaran naik |
| **Td** | Waktu tunda: dari sinyal trip dikirim sampai katup mulai bergerak |
| **Tv** | Waktu tutup: dari katup mulai bergerak sampai tertutup penuh |
| **τ** | Seberapa lama uap yang terperangkap di dalam turbin masih mendorong rotor setelah katup tertutup |

### Persamaan

Semua besaran dalam **per unit (pu)**: putaran ω = 1 berarti 3.000 rpm, daya 1 berarti daya nominal unit.

**(1) Gerak katup.** Katup terbuka penuh selama Td, lalu menutup secara linier selama Tv:

$$
v(t) = \begin{cases} 1 & t < T_d \\ 1 - \dfrac{t - T_d}{T_v} & T_d \le t < T_d + T_v \\ 0 & t \ge T_d + T_v \end{cases}
$$

**(2) Daya uap dan uap terperangkap.** Daya uap tertinggal dari posisi katup karena masih ada uap di dalam turbin dan pipa:

$$
\tau \frac{dP_m}{dt} = L \cdot v(t) - P_m, \qquad P_m(0) = L
$$

**(3) Gerak rotor (swing equation).** Hukum Newton untuk benda berputar. Setelah lepas beban, daya listrik nol, sehingga seluruh daya uap mempercepat rotor:

$$
2H\,\omega \frac{d\omega}{dt} = P_m, \qquad \omega(0) = 1
$$

**(4) Rumus cepat dari keseimbangan energi.** Seluruh energi uap yang masuk setelah lepas beban berubah menjadi energi kinetik rotor, sehingga puncak putaran bisa dihitung langsung:

$$
E = L\left(T_d + \frac{T_v}{2} + \tau\right), \qquad \omega_{puncak} = \sqrt{1 + \frac{E}{H}}
$$

Dari rumus (4) terlihat bahwa **waktu tunda Td dihitung penuh, sedangkan waktu tutup Tv hanya dihitung setengah**. Rumus ini juga dibalik untuk menghitung waktu tutup maksimum:

$$
T_{v,\,kritis} = 2\left(\frac{H(\omega_b^2 - 1)}{L} - T_d - \tau\right)
$$

dengan $\omega_b$ adalah batas putaran (misalnya 1,2 untuk 120%).

Persamaan (2) dan (3) diselesaikan secara numerik dengan `scipy.integrate.solve_ivp`. Hasilnya dibandingkan dengan rumus (4) pada 30 kombinasi parameter acak, dan selisih terbesarnya hanya sekitar 0,0000015 poin persen. Ini membuktikan kode menyelesaikan persamaan dengan benar.

---

## 4. Parameter dan sumbernya

| Simbol | Nilai dasar | Jenis | Sumber |
|---|---|---|---|
| L | 1,0 pu | Asumsi | Beban penuh dipilih sebagai kasus terburuk |
| H | 3,5 s | Literatur | 2,5–6 s untuk unit termal 2 kutub; contoh unit uap 130 MW = 4 s dan 60 MW = 3,3 s [2]. Rentang 2,9–4,5 s untuk PLTU batu bara di ERCOT [3] |
| Td | 0,15 s | Asumsi | Bagian elektronik sistem trip sekitar 35–50 ms [6, 7]. Sisanya (pembuangan oli hidraulik) diasumsikan |
| Tv | 0,30 s | Literatur | Katup stop dan intercept menutup dalam sekitar 0,30 s [4] |
| τ | 0,30 s | Literatur dan asumsi | Nilai tipikal konstanta waktu turbine bowl pada model IEEEG1 = 0,3 s [5]. Dipakai sebagai wakil seluruh uap terperangkap |

Daftar lengkap beserta sebaran Monte Carlo ada di [`parameter_literatur.csv`](parameter_literatur.csv).

---

## 5. Metode Monte Carlo

Dalam kenyataan, nilai parameter tidak pasti: waktu tunda dan waktu tutup berbeda sedikit dari satu kejadian ke kejadian lain, inersia dan uap terperangkap untuk unit tertentu tidak diketahui persis, dan sesekali katup bisa lambat.

**Monte Carlo** menangani ketidakpastian ini dengan cara sederhana:

1. Ambil nilai acak untuk setiap parameter sesuai sebarannya.
2. Hitung puncak putaran dengan rumus (4).
3. Ulangi 100.000 kali.
4. Hitung berapa persen hasilnya yang melewati batas.

| Parameter | Sebaran | Alasan |
|---|---|---|
| L | Tetap 1,0 | Kasus terburuk |
| H | Uniform 3,0–4,5 s | Rentang literatur |
| τ | Uniform 0,2–0,5 s | Asumsi di sekitar nilai tipikal |
| Td | Normal (rata-rata 0,15 s; simpangan baku 0,03 s) | Asumsi variasi antar kejadian |
| Tv (katup sehat) | Normal (rata-rata 0,30 s; simpangan baku 0,06 s) | Rata-rata dari literatur, variasi diasumsikan |
| Katup lambat | Peluang 2%; jika terjadi, Tv uniform 1–5 s | **Asumsi skenario**, diuji untuk beberapa nilai peluang |

---

## 6. Hasil

### Simulasi satu kejadian

![Simulasi satu kejadian](figures/1_simulasi_satu_kejadian.png)

| Kasus | Puncak | % nominal |
|---|---|---|
| Katup sehat (Tv = 0,3 s) | 3.247 rpm | 108,2% |
| Katup lambat (Tv = 2,4 s) | 3.639 rpm | 121,3% |

Grafik bawah menunjukkan daya uap (garis penuh) selalu tertinggal dari bukaan katup (garis putus-putus). Selisih itu adalah efek uap terperangkap.

### Batas waktu tutup katup

| Waktu tunda Td | Tv maksimum agar < 110% | Tv maksimum agar < 120% |
|---|---|---|
| 0,10 s | 0,67 s | 2,28 s |
| 0,15 s (dasar) | 0,57 s | 2,18 s |
| 0,20 s | 0,47 s | 2,08 s |
| 0,30 s | 0,27 s | 1,88 s |
| 0,50 s | tidak mungkin | 1,48 s |

"Tidak mungkin" berarti energi uap selama waktu tunda saja sudah cukup untuk melewati batas, bahkan jika katup menutup seketika.

### Monte Carlo

![Histogram Monte Carlo](figures/2_histogram_monte_carlo.png)

| Peluang katup lambat (asumsi) | Peluang > 110% | Peluang > 120% |
|---|---|---|
| 0% | 16,29% | 0,00% |
| 0,5% | 16,68% | 0,30% |
| 1% | 17,09% | 0,64% |
| **2% (dasar)** | **17,91%** | **1,32%** |
| 5% | 20,40% | 3,34% |

**Pembacaan:**

- Tanpa katup lambat, tidak satu pun dari 100.000 simulasi melewati 120%. **Batas desain hanya terlampaui ketika katup bermasalah.**
- Sekitar dua pertiga (67,7%) kejadian katup lambat berakhir di atas 120%.
- Sekitar 16% simulasi melewati 110% bahkan dengan katup sehat, terutama pada kombinasi inersia kecil dan uap terperangkap besar. Karena turbin dalam skenario ini sudah trip sejak awal, ini **bukan kegagalan**, melainkan tanda bahwa margin terhadap setting trip pada unit seperti itu tipis.

### Analisis sensitivitas

![Analisis sensitivitas](figures/3_sensitivitas.png)

Setiap parameter dinaikkan dan diturunkan 20% satu per satu. Inersia H dan beban L paling berpengaruh. Di antara parameter proteksi, uap terperangkap τ paling berpengaruh. Td dan Tv terlihat sama besar (±0,4 poin) karena perubahan 20% pada Td (0,03 s) dihitung penuh, sedangkan perubahan 20% pada Tv (0,06 s) dihitung setengah. Per detik yang sama, waktu tunda dua kali lebih berpengaruh.

---

## 7. Tutorial menjalankan model

### Tutorial A: menjalankan di Google Colab (disarankan)

Tidak perlu memasang apa pun. Cukup akun Google.

**Langkah 1 — Di GitHub (web):** di halaman repo ini, klik tombol **Open in Colab** di bagian atas README.

**Langkah 2 — Di Google Colab:** login dengan akun Google jika diminta. Jika muncul peringatan bahwa notebook tidak dibuat oleh Google, klik **Run anyway** (Tetap jalankan). Notebook ini hanya memakai library standar dan tidak mengakses file Anda.

**Langkah 3 — Di Google Colab:** klik menu **Runtime → Run all** (atau tekan **Ctrl + F9**). Tunggu sampai semua sel selesai, biasanya kurang dari satu menit.

**Langkah 4 — Di Google Colab:** gulir ke bawah dan baca hasil per bagian:

| Bagian | Yang dilihat |
|---|---|
| 2 | Tabel parameter dan sumbernya |
| 4 | Grafik putaran: katup sehat vs katup lambat |
| 5 | Selisih simulasi numerik vs rumus (harus sangat kecil) |
| 6 | Tabel waktu tutup katup maksimum |
| 7 | Histogram dan peluang melewati 120% |
| 8 | Grafik sensitivitas |

**Langkah 5 — Di Google Colab:** coba skenario sendiri di **Bagian 9 (Coba sendiri)**. Ubah angka di antara tanda `# ====== UBAH ANGKA DI SINI ======`, lalu tekan **Shift + Enter** pada sel itu. Contoh yang bisa dicoba:

| Coba ubah | Pertanyaan yang dijawab |
|---|---|
| `Tv = 1.0` | Bagaimana jika katup agak lambat? |
| `H = 2.8` | Bagaimana jika rotor lebih ringan? |
| `L = 0.5` | Bagaimana jika lepas beban terjadi saat beban setengah? |
| `Td = 0.5` | Bagaimana jika sistem trip lambat merespons? |

Di bawah grafik, notebook menampilkan status (di bawah 110%, antara 110–120%, atau melewati 120%) dan waktu tutup katup maksimum untuk kombinasi yang Anda masukkan.

**Langkah 6 (opsional) — Di Google Colab:** untuk menyimpan perubahan Anda, klik **File → Save a copy in Drive**. Perubahan di Colab **tidak** otomatis masuk ke repo GitHub ini.

### Tutorial B: memperbarui repo dari Colab (opsional)

Jika Anda pemilik repo dan ingin menyimpan perubahan notebook kembali ke GitHub:

**Langkah 1 — Di Google Colab:** klik **File → Save a copy in GitHub**.

**Langkah 2 — Di Google Colab:** izinkan Colab mengakses akun GitHub jika diminta. Pilih repo `sambildzikir/simulasi-overspeed-turbin`, branch `main`, dan biarkan nama file `simulasi_overspeed.ipynb`.

**Langkah 3 — Di Google Colab:** isi pesan commit singkat, misalnya "Ubah parameter H", lalu klik **OK**.

**Langkah 4 — Di GitHub (web):** buka repo dan pastikan notebook sudah berubah. Catatan: gambar di folder `figures/` tidak ikut diperbarui oleh cara ini.

### Tutorial C: menjalankan di komputer sendiri (opsional)

Memerlukan Python 3.10 atau lebih baru.

**Langkah 1 — Di terminal:** unduh repo dan masuk ke foldernya.

```bash
git clone https://github.com/sambildzikir/simulasi-overspeed-turbin.git
cd simulasi-overspeed-turbin
```

**Langkah 2 — Di terminal:** pasang library yang dibutuhkan.

```bash
pip install -r requirements.txt
```

**Langkah 3 — Di terminal:** buka Jupyter, lalu klik `simulasi_overspeed.ipynb` di browser yang terbuka.

```bash
jupyter notebook
```

**Langkah 4 — Di Jupyter (browser):** klik **Kernel → Restart & Run All**.

---

## 8. Panduan membaca kode

Setiap fungsi di notebook mewakili satu bagian persamaan:

| Fungsi | Persamaan | Bagian notebook | Fungsinya |
|---|---|---|---|
| `katup(t, Td, Tv)` | (1) | 3 | Bukaan katup pada waktu t |
| `simulasi(L, H, Td, Tv, tau)` | (2) dan (3) | 3 | Menyelesaikan persamaan diferensial secara numerik, menghasilkan kurva putaran terhadap waktu |
| `puncak_rumus(L, H, Td, Tv, tau)` | (4) | 3 | Menghitung puncak putaran langsung dari keseimbangan energi |
| `tv_kritis(batas, L, H, Td, tau)` | Kebalikan (4) | 6 | Waktu tutup katup maksimum agar tidak melewati batas |
| `monte_carlo(N, p_lambat)` | (4) diulang N kali | 7 | Mengambil sampel parameter acak dan menghitung puncak untuk setiap sampel |
| `peluang(x, batas)` | Statistik | 7 | Peluang melewati batas beserta selang kepercayaan 95% |

---

## 9. Struktur repo

```
simulasi-overspeed-turbin/
├── README.md                    Penjelasan dan tutorial (file ini)
├── simulasi_overspeed.ipynb     Notebook model, siap dijalankan di Google Colab
├── parameter_literatur.csv      Daftar parameter, sebaran Monte Carlo, dan sumbernya
├── requirements.txt             Library Python yang dibutuhkan
└── figures/                     Grafik hasil yang ditampilkan di README
    ├── 1_simulasi_satu_kejadian.png
    ├── 2_histogram_monte_carlo.png
    └── 3_sensitivitas.png
```

---

## 10. Asumsi dan keterbatasan

1. **Uap terperangkap diwakili satu konstanta waktu.** Turbin nyata dengan reheater memiliki beberapa volume uap dengan perilaku berbeda.
2. **Rugi-rugi gesekan dan angin diabaikan.** Akibatnya puncak sedikit dilebih-lebihkan, sehingga hasilnya berada di sisi aman (konservatif).
3. **Hanya satu lapis proteksi.** Turbin dianggap trip seketika saat lepas beban. Kejadian nyata dapat melibatkan governor yang bekerja lebih dulu.
4. **Sebaran Monte Carlo dan peluang katup lambat sebagian besar asumsi.** Hasil peluang hanya bermakna sebagai perbandingan antar skenario.
5. **Belum divalidasi terhadap data uji trip unit nyata.** Validasi di repo ini hanya membuktikan kode konsisten dengan persamaannya.

**Pengembangan berikutnya:** kalibrasi Td, Tv, dan τ dengan data uji trip unit nyata (misalnya sesuai ASME PTC 20.2); menambahkan lapisan governor dan beberapa volume uap mengikuti struktur model IEEEG1; dan mengganti asumsi peluang katup lambat dengan data keandalan katup dari literatur.

---

## 11. Referensi

Semua sumber di bawah dapat diakses publik, kecuali yang ditandai berbayar.

1. PSERC Education. *Inertia in Power Systems* (modul kuliah, persamaan gerak rotor dan konstanta inersia). https://documents.pserc.wisc.edu/documents/pserc_education/sloan/module2/1_InertiaInPowerSystems/1_InertiaInPowerSystems_2022_02_7.pdf
2. Fernández-Guillamón, A. dkk. *Power systems with high renewable energy sources: A review of inertia and frequency control strategies over time* (tabel nilai H). arXiv:2004.02951. https://arxiv.org/pdf/2004.02951
3. ERCOT (2018). *Inertia: Basic Concepts and Impacts on the ERCOT Grid*. https://www.ercot.com/files/docs/2018/04/04/Inertia_Basic_Concepts_Impacts_On_ERCOT_v0.pdf
4. U.S. NRC. *U.S. EPR Final Safety Analysis Report, Tier 2, Section 10.2 Turbine-Generator* (waktu tutup katup sekitar 0,30 s). https://www.nrc.gov/docs/ML1025/ML102571224.pdf
5. GridKit. *IEEE Type 1 Speed-Governor Model (IEEEG1)* (nilai tipikal konstanta waktu turbin). https://gridkit.readthedocs.io/en/latest/models/generated/phasor-dynamics/governor/ieeeg1/index.html
6. Emerson. *Electronic Turbine Overspeed Protection* (waktu respons sistem trip elektronik). https://d1-auth.emerson.com/documents/automation/electronic-turbine-overspeed-protection-en-861784.pdf
7. Woodward. *QuickTrip trip block assembly* (solenoid trip < 50 ms). https://www.woodward.com/products/publication-asset/03415
8. U.S. NRC. *Safety Evaluation Report, South Texas Project Units 3 and 4, Section 10.2* (setting 103%, 111%, 112%, dan batas 120%). https://www.nrc.gov/docs/ML1106/ML110610124.pdf
9. U.S. NRC. *NUREG-1275 Vol. 11: Operating Experience Feedback Report — Turbine-Generator Overspeed Protection Systems*. https://www.nrc.gov/docs/ML0635/ML063560418.pdf
10. IEEE PES (2013). *Dynamic Models for Turbine-Governors in Power System Studies* (PES-TR1). https://site.ieee.org/fw-pes/files/2013/01/PES_TR1.pdf
11. US Patent 4,398,393. *Steam turbine control apparatus* (penjelasan kenaikan putaran akibat uap terperangkap). https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4398393
12. EPRI (2006). *Turbine Overspeed Trip Modernization: Requirements and Implementation Guidance* (1013461). https://restservice.epri.com/publicdownload/000000000001013461/0/Product
13. API Standard 612 (metode analisis overspeed berbasis energi). Berbayar, hanya dirujuk.
14. ASME PTC 20.2 (pengujian sistem proteksi overspeed). Berbayar, hanya dirujuk.

---

## 12. Pernyataan penggunaan AI

Kode, notebook, dan README di repo ini disusun dengan bantuan asisten AI (Claude, Anthropic), sesuai izin dosen untuk menggunakan AI dalam pembuatan kode dan README. Pemilihan topik dan arah model ditentukan oleh penulis. Penulis bertanggung jawab penuh atas isi dan interpretasi model ini.
