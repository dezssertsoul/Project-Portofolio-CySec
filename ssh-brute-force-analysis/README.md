# Analisis Log Brute Force SSH (Linux)

Catatan latihan membaca log autentikasi SSH (`/var/log/auth.log`) pada server simulasi `web-srv` untuk membedakan percobaan *brute force* yang berhasil masuk dari aktivitas login admin yang normal. Semua alamat IP dalam sampel ini menggunakan blok IP dokumentasi RFC 5737 agar aman dipublikasikan.

## Ringkasan Temuan

Ditemukan **6 baris `Failed password`** dari dua alamat IP berbeda:

- **`203.0.113.55` (*True Positive* / Berbahaya):** Melakukan 5 percobaan login gagal beruntun dalam rentang 11 detik (`02:14:01`–`02:14:12`) ke akun `admin` (`invalid user`, 2 kali), `root` (2 kali), dan `deploy` (1 kali), lalu berhasil masuk lewat `Accepted password` ke akun `deploy` (`uid=1001`) pada `02:14:15` dan membuka sesi pada `02:14:40`.
- **`198.51.100.18` (*False Positive* / Perlu Verifikasi Pemilik IP):** Gagal 1 kali saat mencoba login kata sandi ke akun `ops` pada `02:20:10`, lalu berhasil masuk memakai kunci SSH (`Accepted publickey`) pada `02:20:28`.

## Timeline Kejadian

| Waktu | IP Sumber | Akun Target | Status Log | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| `02:14:01`–`02:14:03` | `203.0.113.55` | `admin` | `Failed password` (2x) | Akun tidak terdaftar (`invalid user`) |
| `02:14:06`–`02:14:09` | `203.0.113.55` | `root` | `Failed password` (2x) | Akun bawaan Linux terdaftar |
| `02:14:12` | `203.0.113.55` | `deploy` | `Failed password` (1x) | Akun terdaftar (`uid=1001`) |
| `02:14:15` | `203.0.113.55` | `deploy` | `Accepted password` | Login kata sandi berhasil setelah rangkaian gagal |
| `02:14:40` | `203.0.113.55` | `deploy` | `session opened` | Sesi PAM terbuka untuk `deploy(uid=1001)` |
| `02:20:10` | `198.51.100.18` | `ops` | `Failed password` (1x) | Akun terdaftar |
| `02:20:28` | `198.51.100.18` | `ops` | `Accepted publickey` | Login berhasil menggunakan kunci SSH |

## Indikator Kompromi (Defanged)

- `203[.]0[.]113[.]55` (sumber *brute force* dan login kata sandi ke `deploy`)
- Akun terdampak: `deploy` (`uid=1001`) pada host `web-srv`

## Langkah Penanganan

- Blokir IP `203[.]0[.]113[.]55` di firewall dan akhiri sesi aktif milik `deploy` yang berasal dari IP tersebut.
- Reset kata sandi akun `deploy`, periksa apakah ada perubahan file, *cron job*, atau penambahan SSH key baru (`~/.ssh/authorized_keys`).
- Matikan autentikasi kata sandi di `/etc/ssh/sshd_config` (`PasswordAuthentication no`) dan wajibkan login memakai kunci SSH.
- Konfirmasi ke tim operasional apakah IP `198[.]51[.]100[.]18` memang milik admin yang sah.