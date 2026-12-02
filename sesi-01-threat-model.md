# Threat Model Kantor Akuntan 3 Orang
Tanggal: 02/12/2026
Disusun oleh: Muhandis Jundi Rabbani
 
## 1. Ringkasan skenario
Sebuah kantor akuntan yang beranggotakan 3 staff mengelola data keuangan, laporan pajak, dan dokumen data klien nya.
Seluruh data sensitif klien nya disimpan terpusat di dalam satu laptop operasional tanpa adanya backup yang terpisah.
Untuk pengiriman dokumen ke klien maupun antar staf, kantor ini menggunakan satu akun email barsama.

 
## 2. Empat pertanyaan threat model
### 2.1 Apa yang dilindungi?
- Data dan laporan keuangan milik klien
- Satu laptop yang dipakai bersama sebagai penyimpanan data klien
- Akses ke akun email bersama dan juga data kredensial atau password yang digunakan bersama juga

### 2.2 Dari siapa?
- Ransomware yang menargetkan lock data untuk meminta tebusan karena semua data disimpan terpusat di satu device
- Pelaku atau orang yang menyebar email phishing yang menyamar sebagai klien atau otoritas terkait
- Hacker yang memanfaatkan kebocoran password dari layanan lain

### 2.3 Apa yang bisa salah?
- Jika hacker yang menggunakan Ransomware memanfaatkan kerentanan pada penyimpanan data klien yang tidak menggunakan backup terpisah, 
  maka Seluruh data klien akan terenskripsi dan operasional kantor lumpuh
- Jika penipu memanfaatkan penggunaan satu email tanpa MFA, maka pelaku dapat mengambil alih akun dan mencuri data kredensialdari email dan aplikasi yang terhubung
- Jika hacker memanfaatkan penggunaan password yang sama dari platform yang pernah jebol atau becor,
  maka akun email dan penyimpanan data kantor dapat di akses secara ilegal
- Jika ada orang yang merusak satu-satunya device kantor yang tidak memiliki cadangan pada penyimpanan data nya,
  maka seluruh arsip data perusahaaan dan klien akan hilang

### 2.4 Apa yang kita lakukan?
- Bisa menerapkan strategi 3-2-1 (3 salinan data, 2 media penyimpanan berbeda, 1 salinan disimpan terpisah)
- Mengaktifkan MFA pada akun email dan semua layanan yang digunakan
- Menggunakan password manager untuk generate password unik di setiap layanan untuk mengurangi penggunaan password yang sama
- Menggunakan dan Mengaktifkan enskripsi pada disk penyimpanan dan juga memisahkan akun dari masing masing 3 staf
- Melakukan maintanance rutin
 
## 3. Daftar aset
| Aset | Dampak (1-5) | Alasan |
|------|--------------|--------|
| laptop operasional utama  | 5 | Menyimpan seluruh data file dan arsip klien secara terpusat, jika hilang atau rusak, bisnis bisa berhenti dan kepercayaan klien hilang |
| Data keuangan perusahaan dan klien | 5 | Karena bersifat sangat rahasia dan dilindungi hukum, jika ada kebocoran atau kerusakan maka akan menghancurkan reputasi dan bisa berhubungan dengan hukum |
| perangkat autentikasi | 4 | karena digunakan untuk menerima kode OTP atau MFA dan untuk komunikasi dengan klien |

## 4. Tabel risiko
| No | Risiko | Peluang | Dampak | Skor | Tindakan murah |
|----|--------|---------|--------|------|----------------|
| 1  | Infeksi Ransomware melalui platform tertentu yang mengenkripsi data di laptop tanpa ada backup nya | 4 | 5 | 20 | Bisa menerapkan backup 3-2-1 menggunakan hard disk eksternal setelah backup dan cloud yang terenkripsi |
| 2  | Pengambilalihan akun email akibat penggunaan password yang sama di banyak layanan tanpa pakai MFA | 4 | 5 | 20 | Aktifkan MFA dan ganti password dengan password unik di semua layanan |
| 3  | pencurian atau perusakan fisik pada laptop satu-satunya | 3 | 5 | 15 | Aktifkan enskripsidisk bawaan OS dan jadwalkan sinkronisasi untuk backup harian |
| 4  | penipuan Phising yang bisa mengelabui salah satu staf untuk mengirim data kredensial atau tindakan berbahaya | 4 | 4 | 16 | Buat SOP verifikasi dua jalur sebelum mengirim atau mengubah data sensitif |
| 5  | kebocoran data akibat akses yang tidak terkontrol karena 3 orang  memakai satu akun laptop dan email yang sama tanpa jejak audit | 3 | 4 | 12 | buat 3 akun terpisah di laptop untuk staf dan email individual yang bisa akses platform yang sama |

## 5. Tiga risiko teratas dan tindakannya (tugas mandiri)
### Risiko 1: Infeksi ransomware tanpa adanya backup data
- Skor: 20
- Mengapa tinggi: kantor setiap harinya menerima dokumen  dari klien salah satunya adri email. Klik pada file berbahaya bisa mengunci seluruh data klien di satu-satunya penyimpanan pusah tanpa adanya cara pemulihan
- Tindakan murah: menerapkan backup 3-2-1 dengan jadwal pencadangan rutin ke cloud serta mencadangkan manual ke drive eksternal yang bisa offline
- Siapa dan kapan: penanggung jawab operasional IT/admin kantor, dimulai sekarang juga dan dievaluasi pada waktu tertentu secara berkala
- Titik rantai serangan yang diputus: pada tahap impact, sehingga pelaku tidak bisa pemerasan lebih lanjut
- Tanda tindakan berhasil: tersedia minimal satu salinan backup offlineyang terisolasi dan dapat dipulihkan
 
### Risiko 2: Pengambilalihan akun email bersama
- Skor: 20
- Mengapa tinggi: satu akun email dipakai 3 staf dan menggunakan password yang sama di semua layanan tanpa MFA. Jika bocor, pelaku bisa menguasai seluruh data kredensial
- Tindakan murah: Mengaktifkan MFA menggunakan aplikasi autentikator gratis dan mengganti password menggunakan Bitwarden
- Siapa dan kapan: Seluruh 3 anggota kantor akuntan, wajib bisa selesai dalam 24 jam kedepan
- Titik rantai serangan yang diputus: Tahap akses awal meskipun password utama diketahui pihak luar
- Tanda tindakan berhasil: Setiap percobaan login dari perangkat baru, harus meminta kode MFA dan email kantor tidak lagi pakai passwordyang sama dengan platform lain

### Risiko 3: Email Phising 
- Skor: 16
- Mengapa tinggi: Karena pakai satu email bersama, staf mudah berasumsi kalau rekannya yang memverifikasi pengirim email, sehingga rawan terjebak email palsu
- Tindakan murah: Menyusun aturan verifikasi wajib, seperti alamat pengirim asli, konfirmasi via telepon, dan dilarang membuka file mencurigakan
- Siapa dan kapan: Ketiga staf kantor akuntan, bisa berlaku ketika briefing kantor selanjutnya
- Titik rantai serangan yang diputus: Tahap eksekusi data (execution dan collection), melalui social engineering
- Tanda tindakan berhasil: Tidak klik satupun link mencurigakan  dan setiap pengiriman dokumen penting tercatat konfirmasi verifikasinya

## 6. Catatan belajar
- Hal baru yang saya pelajari: saya belajar threat modelling sederhana dengan pertanyaan ini seperti aset, anacaman, kerentanan, tindakan yang membantu memetakan risiko nyata tanpa harus bergantung pada perangkat keamanan yang mahal
- Yang masih membingungkan: sejauh ini masih cukup paham karena baru seputar identifikasi kerentanan dan ancaman dari kasus nyata yang ada.
