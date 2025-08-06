## Instalasi GO
## Instalasi PostgreSQL
## Instalasi Postman
Berikut ini langkah-langkah yang harus dilakukan untuk melakukan instalasi `Postman` beserta persyaratan minimum agar postman berjalan dengan lancar.
### Persyaratan Sistem
- **Sistem Operasi**:
  - Windows 10/11 (64-bit)
  - macOS 10.13 (High Sierra) atau versi lebih baru
  - Linux (Ubuntu 16.04+/Debian 9+/Fedora 30+)
- **Spesifikasi Minimum**:
  - RAM: 4GB (disarankan 8GB)
  - Penyimpanan: 500MB ruang kosong

---

### Langkah 1: Download Postman
1. Buka browser dan kunjungi [website resmi Postman](https://www.postman.com/downloads/)
2. Pilih versi yang sesuai dengan sistem operasi Anda:
   - Untuk Windows: Klik **Download for Windows**
   - Untuk macOS: Klik **Download for macOS**
   - Untuk Linux: Pilih distribusi yang sesuai

   ![Download Page](ini link gambar)

3. Tunggu hingga file download selesai (ukuran file ±150MB)

---

### Langkah 2: Proses Instalasi

#### Untuk Windows
1. Buka file `.exe` yang telah didownload
2. Jika muncul **User Account Control**, klik **Yes**
3. Ikuti wizard instalasi:
   - Pilih lokasi instalasi (biarkan default jika tidak ada kebutuhan khusus)
   - Centang opsi "Create a desktop shortcut" untuk membuat shortcut
   - Klik **Install**

   ![Windows Installation](ini nanti gambar)

4. Tunggu hingga proses selesai (≈2 menit)
5. Klik **Finish**

#### Untuk macOS
1. Buka file `.dmg` yang didownload
2. Drag ikon Postman ke folder Applications
3. Buka Applications dan klik ikon Postman
4. Jika muncul pesan keamanan:
   - Buka **System Preferences** → **Security & Privacy**
   - Klik **Open Anyway** pada bagian General

#### Untuk Linux (Debian/Ubuntu)
```bash
# Ekstrak file
sudo tar -xzf Postman-linux-x64.tar.gz -C /opt

# Buat shortcut
sudo ln -s /opt/Postman/Postman /usr/bin/postman

# Buat desktop entry
cat > ~/.local/share/applications/postman.desktop <<EOL
[Desktop Entry]
Name=Postman
Exec=/opt/Postman/Postman
Icon=/opt/Postman/app/resources/app/assets/icon.png
Terminal=false
Type=Application
Categories=Development;
EOL
```

---

### Langkah 3: Konfigurasi Awal
1. Buka Postman dari menu aplikasi atau desktop shortcut
2. Pada layar welcome:
   - Pilih **Create Account** jika ingin membuat akun (**sangat disarankan**)
   - Atau pilih **Skip and go to app** untuk versi lokal

3. Jika membuat akun:
   - Isi form registrasi dengan email valid
   - Verifikasi email melalui inbox Anda

ini nanti gabar

4. Pilih workspace type (Personal/Team/Public)

---

### Langkah 4: Verifikasi Instalasi
1. Coba buat request pertama:
   - Klik tombol + untuk new tab
   - Masukkan `URL` untuk *endpoint*: `https://jsonplaceholder.typicode.com/todos/1`
   - Klik **Send**
2. Jika muncul response JSON seperti berikut, instalasi berhasil:
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```