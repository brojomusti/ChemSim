# Chemsim — Process, GHG, NEK & TEA Simulator

![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-CDN-38B2AC?logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-Client--Side-F7DF1E?logo=javascript&logoColor=black)
![ISO 14064-1](https://img.shields.io/badge/GHG-ISO_14064--1-10B981)
![License](https://img.shields.io/badge/License-MIT-blue)

**Chemsim ** adalah simulator proses teknik kimia, energi, dan lingkungan berbasis browser (*single-file, client-side*). Dirancang untuk berjalan langsung tanpa instalasi maupun backend server, aplikasi ini menggabungkan pemodelan **Process Flow Diagram (PFD)** interaktif, **GHG Inventory (ISO 14064-1)**, valuasi **Nilai Ekonomi Karbon (NEK / SPE-GRK)**, serta **Techno-Economic Analysis (TEA)** dalam satu antarmuka terpadu.

---

## Fitur Utama

### 1. Interactive PFD Canvas & Flowsheet Editor
* **Drag-and-Drop Unit & Stream**: Tambahkan unit dari *Object Palette*, geser posisi dengan opsi **Snap-to-Grid (24px)**, dan sambungkan aliran secara visual dengan menarik titik hijau (outlet) ke titik biru (inlet).
* **Navigasi ala CAD**: *Pan* (klik-tahan background kosong), *Scroll-Zoom* mengikuti kursor, **Mini-Map** interaktif di sudut kanan bawah, serta tombol *Auto-Layout*.
* **Undo / Redo & Hapus Cepat**: Mendukung `Ctrl+Z`, `Ctrl+Y` (`Ctrl+Shift+Z`), dan tombol `Delete`.
* **Export PFD**: Unduh diagram ke vektor **SVG** atau gambar **PNG Resolusi Tinggi (3×)** dengan *auto-fit bounding box* dan judul otomatis.

### 2. Termodinamika & 19 Studi Kasus Siap Pakai
* **25 Komponen Industri & Bio-Proses**: Hidrokarbon ($C_1$–$C_6$, Crude Oil), gas asam ($CO_2, H_2S, SO_2, NO_2$), hidrogen, amina (MEA), hingga komponen agroindustri (*Biomass/FFB/EFB, CPO/Triolein, FAME, Glycerol, FFA*).
* **Fluid Package**: Peng-Robinson (PR), Soave-Redlich-Kwong (SRK), NRTL, dan Ideal/Combustion/Steam, dilengkapi *Thermodynamic Property Table Generator*.
* **19 Studi Kasus + Blank Case**:
  * **Agroindustri, Sawit & Bioenergi**: PKS POME Biogas & Methane Capture (60 TPH), Full PKS Mass & Energy Balance, Biogas Upgrading ke Bio-CNG (PSA 200 bar), Biomass Gasification (EFB & Shell Syngas), Biodiesel Transesterification (FAME), CPO Physical Refinery & Bleaching.
  * **Dekarbonisasi & CCUS**: Post-Combustion $CO_2$ Capture (MEA Absorber-Stripper), Green $H_2$ & Methanol Synthesis.
  * **Utilitas & Lingkungan**: PKS Biomass Boiler Flue Gas & APC (*Permen LH No. 07/2007*), Steam Power Plant / Rankine Cycle, WTP & Demineralisasi BFW (RO + Demin), IPAL Domestik / WWTP (*Permen LHK No. P.68/2016*).
  * **Proses Kimia & Migas**: LNG Liquefaction / Cryogenic $N_2$ Rejection, Crude Distillation Unit (CDU), Gas-Oil Separation Plant (GOSP), Natural Gas Pipeline Hydraulics (Darcy-Weisbach), Heat Exchanger Network (Pinch), Natural Gas Sweetening, Atmospheric Light Ends Distillation.

### 3. Optimization & Pinch Analysis
* **Sensitivity Sweep**: Analisis sensitivitas variabel independen unit operasi terhadap KPI (GHG, Power/Duty, Efisiensi, atau Suhu).
* **Pinch Analysis**: Kurva komposit *Hot vs Cold (T-Q)* otomatis untuk estimasi *Pinch Temperature*, *Min Hot Utility*, dan *Min Cold Utility*.

### 4. Economics (TEA) — USD / IDR
* Kalkulasi otomatis **CAPEX** (*Lang Factor* per unit), **OPEX** (listrik, termal, maintenance), **Revenue / Savings**, **Simple Payback Period**, **NPV**, dan **IRR**.
* **Konversi Mata Uang USD / IDR** dengan kurs yang dapat diedit dan tersinkronisasi dua arah dengan panel NEK.
* **Grafik Proyeksi Cumulative Cash Flow** dan **Financial Sensitivity Analysis** (*dual-axis* NPV & IRR terhadap fluktuasi Harga Karbon atau Harga Listrik).

### 5. Deliverables, GHG ISO 14064-1 & NEK
* **GHG Inventory (ISO 14064-1)**: Perhitungan otomatis **Scope 1** (*Combustion, Flaring/Slip, Vented, Thermal Duty*), **Scope 2** (*Net Grid Electricity Import*), **Biogenic $CO_2$** (*Memo Item*), dan total **Mitigation / Captured** (IPCC AR5, GWP $CH_4 = 28$).
* **Nilai Ekonomi Karbon (NEK)**: Estimasi *Net Carbon Credit* (SPE-GRK / IDXCarbon) setelah *buffer/fee*, nilai tahunan (USD & IDR), serta akumulasi 10 tahun.
* **Export Lengkap**:
  * **Excel (`.xlsx`) 5 Sheet**: `HMB`, `Equipment`, `GHG_ISO14064`, `NEK_Carbon_Credit`, dan `TEA_Economics`.
  * **PDF / Print Report** & **Save/Load Project (`.json`)**.
  * **Dark Mode / Light Mode** untuk kenyamanan kerja maupun kebutuhan cetak/presentasi.

---

## Cara Menjalankan

### 1. Menjalankan Secara Lokal
1. Unduh file `web-hysys-ai.html`.
2. Klik ganda file tersebut untuk membukanya langsung di browser modern (Chrome, Edge, Firefox, atau Safari).
3. Tidak memerlukan Node.js, Python, atau web server lokal.

### 2. Deploy ke GitHub Pages
1. Upload `web-hysys-ai.html` dan `README.md` ke repositori GitHub Anda.
2. *(Opsional)* Ubah nama `web-hysys-ai.html` menjadi `index.html` agar langsung terbuka di URL utama.
3. Masuk ke **Settings → Pages → Build and deployment → Source: Deploy from a branch** (`main` / `/root`), lalu klik **Save**.

---

## Pintasan Keyboard (Shortcuts)

| Pintasan | Fungsi |
| :--- | :--- |
| `Drag Background` / `Middle Click` | Geser (*Pan*) PFD Canvas |
| `Mouse Scroll` | Zoom In / Zoom Out mengikuti posisi kursor |
| `Drag Titik Hijau → Biru` | Sambungkan stream baru antar unit |
| `Ctrl + Z` | Undo perubahan PFD |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Redo perubahan PFD |
| `Delete` | Hapus unit atau stream yang sedang dipilih |

---

## Teknologi yang Digunakan

* **UI & Styling**: HTML5, [Tailwind CSS](https://tailwindcss.com/) (CDN)
* **Visualisasi Grafik**: [Chart.js 4.4](https://www.chartjs.org/)
* **Ekspor Spreadsheet**: [SheetJS (xlsx)](https://sheetjs.com/)
* **Diagram PFD**: Native SVG + Canvas 2D API (Hi-Res PNG export)

---

## Catatan Teknis (Disclaimer)

Model termodinamika, neraca massa/energi, faktor emisi, dan estimasi biaya (CAPEX/OPEX) pada simulator ini menggunakan korelasi teknik standar (*shortcut models*) yang ditujukan untuk **pra-desain (*scoping / conceptual study*), edukasi, dan simulasi cepat**. Untuk keperluan *Front-End Engineering Design (FEED)* atau audit verifikasi resmi, lakukan validasi lanjutan dengan data aktual lapangan dan perangkat lunak simulasi detail.

---

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).License.txt
