# Project Portofolio Cyber Secsurity

Halo! Repositori ini adalah catatan perjalanan belajarku di bidang keamanan siber dari nol, dengan fokus ke alur kerja harian **SOC Analyst Tier 1**.

Setiap folder di sini berisi latihan yang benar-benar aku bedah sendiri, mulai dari membaca bukti mentah, menentukan apakah suatu kejadian berbahaya atau aman, sampai menulis ringkasan dan langkah penanganannya. Semua sampel yang dipakai di sini adalah data simulasi atau indikator yang sudah di-*defang* supaya aman dibuka publik.

## Daftar Proyek

| No | Proyek | Yang Dipelajari | Status |
| :--- | :--- | :--- | :--- |
| 1 | [Investigasi Email Phishing](./phishing-investigation) | Membaca header email (`SPF`, `DKIM`, `DMARC`), mengecek `Reply-To`, membaca domain utama tautan, dan melakukan *defanging* IoC | Selesai |
| 2 | Analisis Log Brute Force SSH | Membaca `/var/log/auth.log`, menghitung percobaan login gagal per IP, menyusun *timeline*, dan menentukan status insiden | Berikutnya |
| 3 | Analisis Lalu Lintas Jaringan (Wireshark) | Menyaring paket `.pcap` (`dns`, `http`), mencari pola komunikasi janggal, dan mencatat IoC | Rencana |
| 4 | Home Lab Deteksi Serangan (Wazuh) | Mengirim log dari *endpoint* ke SIEM, membaca alert, dan membedakan *false positive* | Rencana |

## Cara Aku Menulis Tiap Proyek

Supaya gampang diikuti (baik buat diriku sendiri saat mengulang materi maupun buat yang mampir membaca), tiap folder proyek memakai pola yang sama:

- Ringkasan singkat dan keputusan akhir (*true positive* atau *false positive*)
- Bukti teknis dan sampel data yang sudah aman / di-*defang*
- Langkah penanganan yang masuk akal untuk kasus tersebut