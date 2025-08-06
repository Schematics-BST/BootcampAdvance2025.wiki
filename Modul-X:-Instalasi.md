## Daftar Isi

* [Instalasi GO](#instalasi-go)
  * [Persyaratan Sistem](#persyaratan-sistem)
  * [Langkah 1: Download Golang](#langkah-1-download-golang)
  * [Langkah 2: Instalasi Golang](#langkah-2-instalasi-golang)
    * [Untuk Windows](#untuk-windows)
    * [Untuk macOS](#untuk-macos)
    * [Untuk Linux (Debian/Ubuntu)](#untuk-linux-debianubuntu)
  * [Langkah 3: Verifikasi Instalasi](#langkah-3-verifikasi-instalasi)
  * [Langkah 4: Konfigurasi VS Code](#langkah-4-konfigurasi-vs-code)
    * [1. Instal Ekstensi Go di VS Code](#1-instal-ekstensi-go-di-vs-code)
    * [2. Instal Tools Tambahan (Otomatis)](#2-instal-tools-tambahan-otomatis)
  * [Langkah 5: Uji Coba Kode Go di VS Code](#langkah-5-uji-coba-kode-go-di-vs-code)
  * [Bantuan](#bantuan)
* [Instalasi PostgreSQL](#instalasi-postgresql)
  * [Persyaratan Sistem](#persyaratan-sistem-1)
  * [Langkah 1: Download PostgreSQL](#langkah-1-download-postgresql)
  * [Langkah 2: Instalasi PostgreSQL](#langkah-2-instalasi-postgresql)
    * [Untuk Windows](#untuk-windows-1)
    * [Untuk macOS](#untuk-macos-1)
    * [Untuk Linux (Ubuntu/Debian)](#untuk-linux-ubuntudebian)
  * [Langkah 3: Verifikasi dan Konfigurasi Awal PostgreSQL](#langkah-3-verifikasi-dan-konfigurasi-awal-postgresql)
  * [Langkah 4: Penyelesaian instalasi PostgreSQL](#langkah-4-penyelesaian-instalasi-postgresql)
  * [Bantuan](#bantuan-1)
* [Instalasi Postman](#instalasi-postman)
  * [Persyaratan Sistem](#persyaratan-sistem-2)
  * [Langkah 1: Download Postman](#langkah-1-download-postman)
  * [Langkah 2: Proses Instalasi](#langkah-2-proses-instalasi)
    * [Untuk Windows](#untuk-windows-2)
    * [Untuk macOS](#untuk-macos-2)
    * [Untuk Linux (Debian/Ubuntu)](#untuk-linux-debianubuntu-1)
  * [Langkah 3: Konfigurasi Awal](#langkah-3-konfigurasi-awal)
  * [Langkah 4: Verifikasi Instalasi](#langkah-4-verifikasi-instalasi)
  * [Bantuan](#bantuan-2)

---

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

---

### Bantuan
Untuk lebih memudahkan dalam instalasi `GO`, kalian dapat menyimak video pada tautan [berikut](https://www.youtube.com/watch?v=DFiXJKIF2ss)

---

## Instalasi PostgreSQL
Berikut ini adalah langkah-langkah untuk meng-*install* sistem manajemen basis data relasional `PostgreSQL` pada berbagai sistem operasi serta konfigurasi awal untuk memastikan PostgreSQL dapat dijalankan dengan baik.

### Persyaratan Sistem
- **Sistem Operasi**:
  - Windows 10/11 (64-bit)
  - macOS 10.13 atau lebih baru
  - Linux (Ubuntu 18.04+/Debian 10+/Fedora 32+)
- **Spesifikasi Minimum**:
  - RAM: 2GB (disarankan 4GB)
  - Penyimpanan: 1GB ruang kosong

---

### Langkah 1: Download PostgreSQL
1. Kunjungi [website resmi PostgreSQL](https://www.postgresql.org/download/)
2. Pilih sistem operasi yang digunakan:
   - Windows: klik **Windows installers**
   - macOS: klik **macOS installers**
   - Linux: pilih distribusi Linux yang sesuai

   ![pg-download](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/s1.png)

3. Klik link yang mengarah ke **EnterpriseDB** untuk versi GUI Installer, lalu pilih versi PostgreSQL yang ingin diunduh (disarankan versi LTS terbaru)

---

### Langkah 2: Instalasi PostgreSQL

#### Untuk Windows
1. Jalankan file installer `.exe` yang telah diunduh
2. Ikuti langkah-langkah berikut dalam wizard:
   - Pilih lokasi instalasi (biarkan default jika tidak ada kebutuhan khusus)
   - Pilih komponen yang ingin diinstal (**biarkan default**: `PostgreSQL Server`, `pgAdmin`, `StackBuilder`, `Command Line Tools`)
   - Masukkan password untuk user `postgres` (**Harus diingat!**)
   - Pilih port default `5432`
   - Klik **Next** hingga selesai
3. Setelah instalasi selesai, PostgreSQL akan otomatis terpasang dan berjalan di latar belakang

#### Untuk macOS
1. Jalankan file `.dmg` hasil unduhan dari EnterpriseDB
2. Ikuti wizard instalasi seperti di Windows (termasuk membuat `postgres`password)
3. PostgreSQL dan pgAdmin akan terinstal di folder Applications

#### Untuk Linux (Ubuntu/Debian)
```bash
# Tambahkan repository resmi
sudo apt update
sudo apt install postgresql postgresql-contrib

# Aktifkan service PostgreSQL
sudo systemctl enable postgresql
sudo systemctl start postgresql
```

---

### Langkah 3: Verifikasi dan Konfigurasi Awal PostgreSQL

1. Setelah instalasi selesai, buka Command Prompt (CMD) atau PowerShell
2. Jalankan perintah berikut untuk memverifikasi instalasi:
   ```bash
   psql --version
   ```
   Maka, akan keluar output seperti berikut:
   ```bash
   psql (PostgreSQL) 17.5
   ```

---

### Langkah 4: Penyelesaian instalasi PostgreSQL
1. Buka aplikasi `pgAdmin 4`
2. Buat koneksi baru:
   - Klik kanan "Servers" → Create → Server
   - Isi detail:
     - Name: `ButkemSCH`
     - Host: `localhost`
     - Port: `5432`
     - Maintenance DB: `postgres`
     - Username: `postgres`
     - Password: (password yang dibuat saat instalasi)
     ![server-connection](https://github.com/Schematics-BST/BootcampAdvance2025/blob/main/assets/s2.png)
Maka **PostgreSQL siap digunakan!** 

---

### Bantuan
Untuk lebih memudahkan dalam instalasi `PostgreSQL`, kalian dapat menyimak video pada tautan [berikut](https://www.youtube.com/watch?v=SBEtF7EfY6w)

---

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

---

### Bantuan
Untuk lebih memudahkan dalam instalasi `Postman`, kalian dapat menyimak video pada tautan [berikut](https://www.youtube.com/watch?v=q8fHowK_qHQ)

---