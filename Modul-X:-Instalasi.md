## Instalasi GO
Berikut ini adalah langkah-langkah untuk meng-*install* bahasa pemrograman `GO (Golang)` serta konfigurasi agar dapat digunakan dan dikompilasi menggunakan Visual Studio Code.

### Persyaratan Sistem
- **Sistem Operasi**:
  - Windows 10/11 (64-bit)
  - macOS 10.13 atau lebih baru
  - Linux (Ubuntu 16.04+/Debian 9+/Fedora 30+)
- **Spesifikasi Minimum**:
  - RAM: 2GB (disarankan 4GB)
  - Penyimpanan: 500MB ruang kosong

---

### Langkah 1: Download Golang
1. Kunjungi [website resmi Go](https://go.dev/dl/)
2. Pilih installer sesuai sistem operasi Anda:
   - Windows: `goX.X.X.windows-amd64.msi`
   - macOS: `goX.X.X.darwin-amd64.pkg`
   - Linux: `goX.X.X.linux-amd64.tar.gz`

   ![go-download](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/g1.png)

3. Unduh file dan tunggu hingga selesai (±130MB)

---

### Langkah 2: Instalasi Golang

#### Untuk Windows
1. Jalankan file `.msi` yang telah diunduh
2. Ikuti wizard instalasi:
   - Pilih lokasi instalasi (biarkan default jika tidak ada kebutuhan khusus)
   - Klik **Next** dan tunggu hingga selesai
3. Secara otomatis Go akan menambahkan PATH di environment variables

#### Untuk macOS
1. Buka file `.pkg` dan ikuti langkah instalasi
2. Setelah selesai, jalankan terminal dan verifikasi dengan perintah:
   ```bash
   go version
   ```

#### Untuk Linux (Debian/Ubuntu)
```bash
# Hapus Go lama jika ada
sudo rm -rf /usr/local/go

# Ekstrak file hasil unduhan
sudo tar -C /usr/local -xzf goX.X.X.linux-amd64.tar.gz

# Tambahkan ke PATH (tambahkan ke ~/.bashrc atau ~/.zshrc)
export PATH=$PATH:/usr/local/go/bin

# Terapkan perubahan
source ~/.bashrc
```

---

### Langkah 3: Verifikasi Instalasi

1. Buka terminal/command prompt  
2. Ketik:
   ```bash
   go version
   ```
   Maka, akan keluar output seperti berikut:
   ```bash
   go version go1.24.5 windows/amd64
   ```
---

### Langkah 4: Konfigurasi VS Code

> Langkah ini **diasumsikan Visual Studio Code sudah terpasang**. Jika belum, silakan download dari https://code.visualstudio.com

#### 1. Instal Ekstensi Go di VS Code
1. Buka **VS Code**
2. Tekan tab **Extensions** atau ketik `Ctrl+Shift+X` untuk membuka panel **Extensions**
3. Cari **"Go"** lalu pilih ekstensi resmi dari `Go Team at Google`
4. Klik **Install**

   ![vs-code-go](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/g2.png)

#### 2. Instal Tools Tambahan (Otomatis)
- Setelah ekstensi terpasang dan file `.go` dibuka pertama kali, VS Code akan menampilkan notifikasi untuk menginstal tools tambahan.
- Klik **Install All** agar fitur seperti IntelliSense, debugging, dan linting dapat digunakan.

---

### Langkah 5: Uji Coba Kode Go di VS Code

1. Buat file bernama `main.go`
2. Isi file `test.go` dengan kode berikut:
   ```go
   package main

   import "fmt"

   func main() {
       fmt.Println("Hello, World!")
   }
   ```
3. `Compile and run` kode tersebut dengan menggunakn VSCode
4. Maka akan keluar output seperti berikut sebagai tanda telah berhasil
   ```bash
   Hello, World!
   ```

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

   ![Download Page](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/p1.png)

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
4. Tunggu hingga proses selesai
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
![layar-awal](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/p2.png)
   - Pilih **Create Account** jika ingin membuat akun (**sangat disarankan**)
   - Atau pilih **Continue without an account** untuk versi lokal

3. Jika membuat akun:
   - Akan di arahkan ke sebuah tauatan resmi `Postman` untuk pembuatan akun.
   - Isi form registrasi dengan email valid
   - Verifikasi email melalui inbox Anda
![Create-acc](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/p3.png)
4. Pilih workspace type (Personal/Team/Public)

---

### Langkah 4: Verifikasi Instalasi
1. Coba buat request pertama:
   - Klik tombol + untuk new tab
   - Masukkan `URL` untuk *endpoint*: `https://jsonplaceholder.typicode.com/todos/1`
![testing](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/p4.png)
   - Klik **Send**
2. Jika muncul response JSON seperti berikut, maka instalasi berhasil:
```json
{
  "userId": 1,
  "id": 1,
  "title": "delectus aut autem",
  "completed": false
}
```