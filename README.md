# AI & Cyber Security Portfolio

Halo! Repositori ini berisi dokumentasi proyek portofolioku di irisan **Cybersecurity (SOC)**, **Artificial Intelligence (NLP/ML)**, dan **Data Privacy / Automation**.

Berangkat dari pengalaman mengelola data sensitif dalam skala besar serta pengembangan sistem berbasis **NLP, REST API (FastAPI), dan Streamlit**[cite: 1], fokus proyek di sini adalah membangun alat bantu keamanan siber dan privasi data yang praktis dan siap pakai.

---

## 📂 Daftar Proyek Utama

| No | Proyek | Deskripsi & Tech Stack | Status |
| :--- | :--- | :--- | :--- |
| 1 | **NLP-Powered Phishing & Log Anomaly Detector** | Sistem klasifikasi email/pesan *phishing* dan anomali log berbasis **Scikit-Learn (TF-IDF)** yang dikemas sebagai **REST API (FastAPI)** dan antarmuka **Streamlit** untuk mempercepat triase awal (*alert triage*). | Sedang Dikerjakan |
| 2 | **PII Data Masking & Audit API** | Layanan **FastAPI** untuk mendeteksi dan menyamarkan data sensitif (NIK, email, nomor telepon, rekening) pada teks bebas atau CSV sebelum dikirim ke pihak ketiga/LLM, lengkap dengan *audit log*. | Rencana |
| 3 | **Automated Financial Reconciliation & Anomaly Checker** | Aplikasi **Streamlit** berbasis Python untuk otomatisasi rekonsiliasi transaksi (menggantikan proses manual Excel) sekaligus mendeteksi anomali seperti nominal tidak wajar atau duplikasi data[cite: 1]. | Rencana |
| 4 | **Network Diagnostics & Threat Triage Dashboard** | Dashboard interaktif (**Streamlit + FastAPI**) yang membungkus perintah diagnostik jaringan (`ping`, `nslookup`/`dig`, `tracert`, `netstat`) menjadi ringkasan visual status konektivitas dan *port* aktif[cite: 8]. | Rencana |

---

## 🧪 Arsip Latihan Dasar SOC Tier 1

Sebagai fondasi analisis insiden manual, berikut beberapa studi kasus dasar yang sudah aku kerjakan:

* **[Investigasi Email Phishing](./phishing-investigation)** — Membaca header email (`SPF`, `DKIM`, `DMARC`), mengecek `Reply-To`, domain utama tautan, dan *defanging* IoC[cite: 3].
* **[Analisis Log Brute Force SSH](./ssh-brute-force-analysis)** — Membaca `/var/log/auth.log`, menghitung percobaan login gagal per IP, menyusun *timeline*, dan menentukan status insiden[cite: 3].

---

## 🛠️ Tech Stack & Keahlian Utama

* **Bahasa & ML/NLP:** Python, Scikit-Learn, TensorFlow/Keras, TF-IDF, Data Preprocessing[cite: 1].
* **Backend & Web App:** FastAPI, Flask, Streamlit, OpenAPI/Swagger[cite: 1].
* **Data & Operasional:** Advanced Excel (Pivot Tables, VLOOKUP/XLOOKUP), Data Verification, Local Data Masking[cite: 1].
* **Jaringan & Keamanan:** Analisis Header Email, Analisis Log Linux, Perintah Jaringan Dasar (`ipconfig`/`ip addr`, `ping`, `tracert`/`traceroute`, `nslookup`/`dig`, `netstat`, `nmap`)[cite: 3, 8].

---

## 📌 Catatan Keamanan Data
Seluruh sampel email, log, transaksi keuangan, dan data pribadi (PII) yang digunakan dalam repositori ini adalah **data simulasi** atau indikator yang sudah di-*defang* sehingga aman untuk dipublikasikan[cite: 3].