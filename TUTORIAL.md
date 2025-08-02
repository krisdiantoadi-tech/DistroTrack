# Tutorial Deployment Aplikasi Logistik & Distribusi dengan Google Cloud Shell

Berikut adalah panduan langkah demi langkah untuk men-deploy aplikasi Anda ke internet menggunakan Google Cloud Shell. Anda bisa mengikuti tutorial ini dari browser di komputer atau tablet Anda.

---

### **Tahap 1: Menyiapkan Kode di GitHub**

Sebelum kita bisa men-deploy, kode aplikasi harus berada di tempat yang bisa diakses oleh Cloud Shell. Tempat terbaik untuk ini adalah GitHub.

**1. Buat Repositori Baru di GitHub**
   - Buka [GitHub](https://github.com/) dan login.
   - Klik tombol **"New"** untuk membuat repositori baru.
   - Beri nama repositori (misalnya, `logistik-app`).
   - Pilih **"Private"** jika Anda tidak ingin kode ini bisa dilihat oleh orang lain.
   - Klik **"Create repository"**.

   `[Gambar: Halaman pembuatan repositori baru di GitHub dengan form yang sudah diisi]`

**2. Unggah Kode Proyek Anda**
   - Di halaman repositori yang baru Anda buat, klik link **"uploading an existing file"**.
   - Seret dan lepas (drag and drop) semua file dan folder proyek Anda ke area yang disediakan.
   - Setelah semua file terunggah, tambahkan pesan commit (misalnya, "Initial commit") dan klik **"Commit changes"**.

   `[Gambar: Tampilan fitur upload file di GitHub dengan file proyek yang sedang diunggah]`

**3. Salin URL Repositori Anda**
   - Kembali ke halaman utama repositori Anda.
   - Klik tombol hijau **"< > Code"**.
   - Salin URL HTTPS yang ditampilkan. Ini akan kita gunakan nanti.

   `[Gambar: Tombol "< > Code" di GitHub dengan URL HTTPS yang disorot]`

---

### **Tahap 2: Menggunakan Google Cloud Shell**

Sekarang kita akan menggunakan terminal di browser untuk mengambil kode dan men-deploynya.

**1. Buka Google Cloud Shell**
   - Buka link ini: **[https://shell.cloud.google.com](https://shell.cloud.google.com/)**
   - Login dengan akun Google yang Anda gunakan untuk Firebase.
   - Setelah beberapa saat, sebuah sesi terminal akan muncul di bagian bawah layar. Klik **"Continue"** jika ada pemberitahuan.

   `[Gambar: Tampilan awal Google Cloud Shell yang menampilkan sesi terminal]`

**2. Atur Proyek Firebase yang Aktif**
   - Di dalam terminal Cloud Shell, ketik perintah berikut dan tekan Enter. Ini untuk memastikan Anda bekerja pada proyek yang benar.
     ```bash
     gcloud config set project distrotrack-qrqfx
     ```

**3. Ambil Kode dari GitHub (Clone)**
   - Gunakan URL yang sudah Anda salin dari GitHub pada perintah di bawah ini:
     ```bash
     # Ganti URL_ANDA dengan URL repositori yang sudah Anda salin
     git clone https://github.com/NAMA_ANDA/logistik-app.git
     ```
   - Proses ini akan mengunduh semua kode Anda ke dalam Cloud Shell.

   `[Gambar: Terminal Cloud Shell setelah berhasil menjalankan perintah 'git clone']`

**4. Masuk ke Folder Proyek**
   - Setelah selesai, pindah ke direktori aplikasi Anda dengan perintah `cd` (change directory):
     ```bash
     cd logistik-app
     ```
   - Terminal Anda sekarang akan menunjukkan bahwa Anda berada di dalam folder `logistik-app`.

---

### **Tahap 3: Membangun dan Men-deploy Aplikasi**

Ini adalah tahap terakhir untuk membuat aplikasi Anda online.

**1. Install Ketergantungan Proyek**
   - Jalankan perintah ini untuk menginstal semua paket (seperti React, Next.js, Firebase) yang dibutuhkan oleh aplikasi Anda.
     ```bash
     npm install
     ```
   - Proses ini mungkin memakan waktu beberapa menit.

   `[Gambar: Proses 'npm install' berjalan di terminal Cloud Shell]`

**2. Bangun (Build) Aplikasi**
   - Sekarang, buat versi produksi yang siap di-deploy dengan perintah:
     ```bash
     npm run build
     ```
   - Perintah ini akan mengoptimalkan aplikasi Anda untuk performa terbaik.

   `[Gambar: Output dari perintah 'npm run build' yang berhasil di terminal]`

**3. Deploy ke Firebase!**
   - Terakhir, jalankan perintah ini untuk mengirim aplikasi Anda ke Firebase Hosting.
     ```bash
     firebase deploy --only hosting
     ```
   - Tunggu hingga proses selesai. Setelah berhasil, Cloud Shell akan menampilkan pesan sukses beserta **URL Hosting** Anda.

   `[Gambar: Output dari perintah 'firebase deploy' yang menampilkan "Deploy complete!" dan Hosting URL]`

**Selesai!**

Aplikasi Anda sekarang sudah live dan bisa diakses oleh siapa saja melalui **Hosting URL** yang ditampilkan. Anda bisa menyalin URL tersebut dan membukanya di browser mana pun.
