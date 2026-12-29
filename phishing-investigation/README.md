# Investigasi Email Phishing (SOC Tier 1)

## Ringkasan
Analisis dua sampel simulasi email (satu kasus phishing dan satu kasus sah/false positive) berdasarkan header autentikasi (`SPF`, `DKIM`, `DMARC`), kesesuaian `Reply-To`, serta domain utama tautan.

## Tabel Perbandingan Kasus

| Indikator | Kasus 1: Slip Gaji | Kasus 2: Jadwal Pemeliharaan |
| :--- | :--- | :--- |
| Domain `From` | `portal-hr[.]co[.]id` | `vendor-cloud[.]co[.]id` |
| `SPF` / `DKIM` / `DMARC` | `pass` (tidak selaras) / `pass` (tidak selaras) / `fail` | `pass` (selaras) / `pass` (selaras) / `pass` |
| Domain `Reply-To` | `inbox-cepat[.]org` | `vendor-cloud[.]co[.]id` |
| Domain Utama Tautan | `unduh-dokumen[.]org` | `vendor-cloud[.]co[.]id` |
| Keputusan | Phishing (*True Positive*) | Sah (*False Positive*) |

## Indikator Kompromi (Defanged)
- `hxxps://portal-hr[.]co[.]id[.]unduh-dokumen[.]org/slip-desember`
- `unduh-dokumen[.]org`
- `inbox-cepat[.]org`

## Rekomendasi Tindakan (Kasus 1)
- Blokir domain `unduh-dokumen[.]org` dan `inbox-cepat[.]org` pada gateway email dan filter DNS/proxy.
- Cari di log email apakah ada penerima lain yang menerima pesan serupa dan hapus dari kotak masuk.
- Jika ada pengguna yang telanjur mengklik tautan atau mengisi data, segera reset kata sandi dan cabut sesi aktif.