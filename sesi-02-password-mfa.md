# Audit Akun Prioritas & MFA 


## 1. Daftar 10 Akun Prioritas & Status MFA
*(Diurutkan dari dampak paling fatal jika diambil alih)*

| Prioritas | Akun | Jenis MFA Saat Ini | Status & Target Upgrade | 
|-----------|------|--------------------|-------------------------|
| 1 | Email Utama (Parent Email) | TOTP / Google MFA | Kritis (Parent). harus ganti password acak via Bitwarden, tambah Passkey,simpan recovery code di kertas. |
| 2 | Mobile Banking (bank utama) | OTP | Perlu Cek. harus pastikan notifikasi transaksi aktif, cek daftar trusted devices, dan pasang PIN kartu SIM / whatsapp jika kode OTP nya melalui whatsapp di HP. |
| 3 | VPS (Server / Cloud Hosting) | TOTP | Sudah TOTP. harus pastikan login SSH memakai SSH Key dan simpan kode cadangan. |
| 4 | GitHub | TOTP | Sudah TOTP pakai Google Authenticator. Tambahkan Passkey dan simpan recovery codes GitHub di luar HP. |
| 5 | Email Sekunder (Untuk lain lain) | TOTP | Sudah TOTP pakai MFA Google. harus pastikan juga password berbeda dari email utama dan email pemulihannya mengarah ke Parent Email. |
| 6 | Email Student | TOTP | Sudah TOTP. Pisahkan fungsi (khusus perkuliahan) dan pakai password unik dari Bitwarden / password unik tersendiri. |
| 7 | WhatsApp | OTP SMS saja | Perlu Upgrade. Aktifkan Verifikasi Dua Langkah (PIN 6 digit) dan tautkan ke alamat email yang sudah diamankan. |
| 8 | Discord | TOTP | Sudah TOTP pakai MFA Google. Unduh 8-digit backup codes Discord dan simpan di brankas Bitwarden / kertas. |
| 9 | Instagram | TOTP | Sudah TOTP. Matikan opsi MFA SMS jika masih aktif berdampingan dengan aplikasi autentikator, simpan backup codes. |
| 10 | E-Wallet (Gopay) | PIN + OTP SMS | Perlu Cek. Aktifkan login biometrik opsional, verifikasi email pemulihan, dan pastikan notifikasi transaksi menyala. |




