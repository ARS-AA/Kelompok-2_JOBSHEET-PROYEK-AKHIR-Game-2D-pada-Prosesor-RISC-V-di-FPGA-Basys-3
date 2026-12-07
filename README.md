# Kelompok-2_JOBSHEET-PROYEK-AKHIR-Game-2D-pada-Prosesor-RISC-V-di-FPGA-Basys-3
<div align="center">

# 🚀 SPACE RV32

### Game 2D pada Prosesor RISC-V (RV32I) di FPGA Basys 3

![RISC-V](https://img.shields.io/badge/ISA-RISC--V%20RV32I-283272?style=for-the-badge)
![FPGA](https://img.shields.io/badge/FPGA-Basys%203%20(Artix--7)-0A7E8C?style=for-the-badge)
![Vivado](https://img.shields.io/badge/Vivado-2026.1-D9534F?style=for-the-badge)
![Clock](https://img.shields.io/badge/Clock-25%20MHz-6C757D?style=for-the-badge)
![Tampilan](https://img.shields.io/badge/VGA-640%C3%97480%20%4060%20Hz-2E8B57?style=for-the-badge)

**Proyek Akhir Mata Kuliah Sistem Tertanam**
Program Studi Sarjana Terapan Teknik Elektronika · Fakultas Vokasi · Universitas Negeri Yogyakarta
Semester Gasal 2026/2027

**Kelas C1 · Kelompok 02**

[🎬 Video Demo](LINK_YOUTUBE_DI_SINI) · [📊 Laporan Timing](release/timing_summary.txt) · [📈 Utilisasi FPGA](release/utilization.txt)

<br>

<img src="Menu%20Utama.png" width="30%" alt="Menu utama">&nbsp;
<img src="Mode%20Classic.png" width="30%" alt="Bermain">&nbsp;

</div>

---

## 👥 Anggota Kelompok

| No | Nama | NIM | Peran |
|:--:|---|:--:|---|
| 1 | Ibnu Fikri Ardiansyah | 25090620001 | Integrasi game, build di Vivado dan pembuatan bitstream,  Pengujian di Board Basys 3,Pengelolaan Repositori GitHub |
| 2 | Maulana Marsaa | 25090620005 |Integrasi game, build di Vivado dan pembuatan bitstream|
| 3 | Ahmad Khoir Mustajib | 25090620009 | Dokumentasi: screenshot, foto kegiatan, dan pengisian tabel hasil pengamatan dan penyusunan Laporan |
| 4 | Azalia Kayana Pasha | 25090620007 | Dokumentasi: screenshot, foto kegiatan, dan pengisian tabel hasil pengamatan dan Penyusunan Laporan  |

## 📸 Tampilan

<div align="center">

| Menu utama | Hangar (Pilihan Model Pesawat) |
|:--:|:--:|
| <img src="Menu%20Utama.png" width="360" alt="Menu utama"> | <img src="Hangar.png" width="360" alt="Hangar"> |

| Mode Classic | Mode Boss Rush |
|:--:|:--:|
| <img src="Mode%20Classic.png" width="360" alt="Classic"> | <img src="Boss%20Rush.png" width="360" alt="Boss Rush"> |

| Power-up dan Ulti | Jeda |
|:--:|:--:|
| <img src="Ulti.png" width="360" alt="Ulti"> | <img src="Pause.png" width="360" alt="Jeda"> |

|**Victory** |**Game Over** |
|:--:|:--:|
| <img src="Victory.png" width="360" alt="Victory"> | <img src="Game_Over.png" width="360" alt="Game Over"> |

</div>

## ✨ Fitur - Fitur Yang Ada di Game

<table>
<tr>
<td width="50%" valign="top">

### Fitur Wajib 
- 🎮 Kontrol keyboard: **panah** atau **WASD** untuk gerak, **Spasi** untuk menembak
- ⏱️ Gerak sinkron **60 FPS** lewat `wait_vsync()`
- 👾 **3 baris × 7 musuh** bergerak berbaris kiri-kanan dan **turun saat menyentuh tepi**
- 💥 Peluru menghancurkan musuh dan menambah skor
- 🔢 Skor di layar **VGA** dan **7-segment**
- ☠️ Kalah bila nyawa habis atau musuh mencapai garis perisai; menang bila semua musuh hancur
- 🔁 Main lagi tanpa reset board

</td>
<td width="50%" valign="top">
