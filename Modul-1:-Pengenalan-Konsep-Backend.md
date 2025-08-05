## Daftar Isi

* [1.1 Definisi Back-End](#11-definisi-back-end)
* [1.2 Jobdesc Back-End Developer](#12-jobdesc-back-end-developer)
* [1.3 Komponen Back-End](#13-komponen-back-end)
  * [1.3.1 Server](#131-server)
  * [1.3.2 API](#132-api)
  * [1.3.3 Database](#133-database)

---

## 1.1 Definisi Back-End
Dalam pengembangan software, kamu pasti tidak asing dengan istilah `Front-End` dan `Back-End.` Kedua istilah ini merujuk pada **dua sisi utama dari sistem aplikasi,** dan sering kali menjadi titik awal bagi siapa pun yang ingin masuk ke dunia `software development.` Keduanya memiliki peran penting namun berbeda, dan pemahaman akan keduanya akan membantumu menentukan jalur karir yang ingin ditempuh.

`Front-End` **adalah bagian dari aplikasi yang langsung berinteraksi dengan pengguna.** Ini mencakup tampilan visual, tata letak, dan bagaimana pengguna berinteraksi dengan fitur yang ada di halaman aplikasi. Seorang `Front-End Developer` bertanggung jawab untuk **membangun antarmuka yang menarik, fungsional, dan user-friendly** di berbagai platform seperti web, mobile, maupun desktop.

Sebaliknya, `Back-End` **adalah bagian dari sistem yang berjalan di balik layar.** Komponen ini tidak terlihat oleh pengguna, tetapi sangat penting karena mengatur alur logika, menyimpan dan mengolah data, serta memastikan bahwa setiap permintaan dari Front-End ditangani dengan baik dan aman. Inilah yang membuat aplikasi berjalan sebagaimana mestinya. Orang yang bekerja di bidang ini disebut sebagai `Back-End Developer,` di mana mereka **fokus pada hal-hal teknis seperti server, database, dan API** untuk memastikan aplikasi berfungsi dengan optimal.

---

## 1.2 Jobdesc Back-End Developer
Seorang `Back-End Developer` memiliki tanggung jawab utama dalam **membangun dan memelihara sistem server-side dari sebuah aplikasi**. Peran ini berfokus pada pengelolaan data, implementasi logika bisnis, pengaturan autentikasi dan otorisasi pengguna, serta integrasi antara Front-End dan berbagai layanan eksternal. Back-End Developer juga bertanggung jawab terhadap keamanan sistem, performa aplikasi, dan efisiensi proses yang berjalan di balik layar.

Tugas sehari-hari seorang Back-End Developer mencakup perancangan arsitektur sistem, pengembangan API untuk komunikasi antar bagian sistem, pemilihan dan konfigurasi database, serta penanganan error dan debugging. Selain itu, mereka juga harus memastikan bahwa sistem dapat menangani permintaan dalam skala besar, terutama untuk aplikasi dengan banyak pengguna.

Dalam praktiknya, `Back-End Developer` bekerja dengan berbagai teknologi seperti bahasa pemrograman **server-side** (misalnya `JavaScript` dengan `Node.js`, `Python`, `Java`, atau `GO`), sistem **manajemen database** (seperti `MySQL`, `PostgreSQL`, atau `MongoDB`), serta **framework atau library yang mendukung pengembangan yang efisien dan modular.** Mereka juga menggunakan alat bantu seperti **version control system** (`Git`), alat **dokumentasi API**, dan **sistem deployment** untuk memastikan aplikasi berjalan dengan baik di lingkungan produksi.

Kolaborasi juga menjadi bagian penting dari pekerjaan seorang `Back-End Developer`. Mereka harus mampu bekerja sama dengan `Front-End Developer` untuk memastikan integrasi fitur berjalan sesuai spesifikasi, serta berkoordinasi dengan tim `DevOps`, `QA` (Quality Assurance), dan `Product Manager` dalam siklus pengembangan software.

Secara keseluruhan, `Back-End Developer` berperan penting dalam **membangun pondasi teknis yang kuat, efisien, dan aman** untuk mendukung performa dan stabilitas sebuah aplikasi

---

## 1.3 Komponen Back-End
`Back-End` **terdiri dari sejumlah komponen utama yang saling terhubung dan bekerja sama untuk menjalankan fungsi sistem aplikasi secara keseluruhan.** Komponen-komponen ini membentuk infrastruktur inti yang mendukung segala aktivitas yang terjadi di balik layar, mulai dari pemrosesan permintaan pengguna, pengelolaan data, hingga pengiriman respons kembali ke sisi Front-End.

**Tiga komponen fundamental dalam sistem Back-End adalah** `server`, `API`, dan `database`. `Server` bertindak sebagai **pusat kendali yang memproses permintaan dari client.** `API` menjadi jembatan **komunikasi antara sistem dan antarmuka pengguna.** Sementara itu, `database` **menyimpan dan menyediakan data yang dibutuhkan oleh aplikasi secara terstruktur dan aman.**

Ketiga komponen ini saling melengkapi dan berperan penting dalam menjaga performa, keandalan, serta skalabilitas aplikasi, baik dalam skala kecil maupun besar. Berikut pembahasan lebih mendalam untuk ketiga komponen tersebut:

### 1.3.1 Server
`Server` **adalah komponen utama dalam sistem Back-End yang bertugas menerima, memproses, dan merespons permintaan dari client (biasanya Front-End atau aplikasi lain).** Server bertindak sebagai pusat kendali logika aplikasi dan bertanggung jawab untuk menjalankan berbagai instruksi berdasarkan permintaan pengguna, seperti menampilkan data, memproses input, atau melakukan fungsi tertentu di sistem.

Dalam konteks `arsitektur client-server`, `client` mengirimkan `request` (permintaan) ke `server`, dan `server` memberikan `response` (respons) sesuai dengan logika yang telah ditentukan. `Server` tidak boleh diakses langsung oleh `end-user`, melainkan hanya merespons permintaan yang telah dirancang secara terstruktur dan melalui jalur komunikasi yang aman, biasanya melalui `API`.

`Server` tidak merujuk pada perangkat keras secara spesifik, tetapi lebih kepada sistem atau software yang menyediakan layanan tertentu. Sebuah komputer fisik atau virtual bisa menjalankan berbagai jenis server tergantung layanan yang disediakan. Beberapa jenis server yang umum dalam pengembangan aplikasi antara lain:

* **Web Server**: Menyediakan layanan akses ke aplikasi berbasis web melalui protokol `HTTP` atau `HTTPS`.
* **Application Server**: Menjalankan logika aplikasi dan mengatur komunikasi antara `web server` dan `database`.
* **Database Server**: Menyediakan akses terhadap sistem penyimpanan data yang terstruktur.
* **File Server**: Menyediakan layanan penyimpanan dan distribusi file.
* **DNS Server**: Mengelola penerjemahan domain ke alamat IP yang dapat dikenali jaringan.

Dalam pengembangan `back-end` modern, server sering dirancang sebagai layanan `RESTful API` atau `RPC` yang berjalan terus-menerus (*long-running service*) di atas protokol `HTTP`. Server ini dapat dikembangkan secara modular dan ringan menggunakan package seperti `net/http` atau framework pihak ketiga seperti `gin`, `echo`, atau `fiber`.

Server juga bertanggung jawab untuk menangani aspek-aspek teknis lain seperti autentikasi, *logging*, validasi input, pengaturan `middleware`, dan pengelolaan *session*. Keandalan dan efisiensi `server` sangat menentukan seberapa cepat dan stabil sebuah aplikasi dapat memberikan layanan kepada penggunanya.

### 1.3.2 API
`API` (*Application Programming Interface*) adalah antarmuka yang memungkinkan satu sistem berkomunikasi dengan sistem lain melalui format dan aturan yang telah ditentukan. Dalam pengembangan `Back-End`, `API` digunakan sebagai **penghubung** utama antara `server` dan `client`, sehingga `Front-End` dapat mengirim permintaan data atau instruksi ke `Back-End` tanpa perlu mengetahui bagaimana sistem internal dijalankan.

`API` menyediakan sekumpulan `endpoint` (alamat dan metode akses) yang dapat digunakan oleh `client` untuk melakukan operasi tertentu, seperti mengambil daftar data, mengirim input, memperbarui informasi, atau menghapus entri. Proses ini umumnya mengikuti protokol komunikasi `HTTP` dan menggunakan struktur data seperti `JSON` dalam *request* maupun *response*.

Salah satu bentuk `API` yang paling umum digunakan saat ini adalah `RESTful API`, di mana operasi-operasi utama `CRUD` (`Create`, `Read`, `Update`, `Delete`) dipetakan pada metode `HTTP` seperti `POST`, `GET`, `PUT`/`PATCH`, dan `DELETE`. Dengan `REST`, sistem menjadi lebih modular, mudah diintegrasikan, dan *scalable*.

`API` juga menjadi titik krusial untuk penerapan berbagai fitur penting dalam aplikasi, seperti:

* **Autentikasi dan otorisasi**: memastikan hanya pengguna yang berwenang dapat mengakses data atau menjalankan tindakan tertentu.
* **Validasi input**: menyaring dan memverifikasi data yang dikirim dari `client` sebelum diproses oleh `server`.
* **Manajemen error**: memberikan pesan responsif dan jelas saat terjadi kesalahan pada sisi `client` maupun `server`.

`API` adalah titik masuk utama ke dalam sistem `Back-End`. Oleh karena itu, desain yang konsisten, aman, dan terdokumentasi dengan baik menjadi kunci dalam membangun layanan Back-End yang handal.

### 1.3.3 Database
`Database` **adalah komponen penting dalam pengembangan back-end yang berfungsi sebagai tempat penyimpanan seluruh data yang digunakan oleh aplikasi.** Di sinilah informasi seperti data pengguna, produk, transaksi, dan konten lainnya disimpan secara terstruktur dan dapat diakses kembali kapan saja sesuai kebutuhan.

`Database` dibedakan menjadi dua jenis utama berdasarkan struktur datanya:

* **Relasional (SQL)**: Menggunakan tabel dengan kolom dan baris untuk menyimpan data, serta menerapkan `relasi` antar tabel. Contoh sistem manajemen database relasional (RDBMS) antara lain `MySQL`, `PostgreSQL`, dan `SQLite`. Sistem ini cocok untuk aplikasi yang memerlukan **konsistensi data tinggi dan struktur data yang jelas.**
* **Non-relasional (NoSQL)**: Menyimpan data dalam format non-tabel seperti dokumen, key-value, atau grafik. Contoh dari database NoSQL adalah `MongoDB` dan `Redis`. Jenis ini **lebih fleksibel** dan cocok untuk data yang dinamis atau tidak memiliki skema tetap.

Dalam konteks `back-end`, interaksi dengan `database` **dilakukan melalui perintah-perintah** seperti `SELECT`, `INSERT`, `UPDATE`, dan `DELETE`. Perintah ini memungkinkan pengambilan, penambahan, perubahan, maupun penghapusan data dalam jumlah besar dengan efisien. Untuk menghindari duplikasi dan memastikan integritas data, *developer* biasanya juga merancang struktur database dengan memperhatikan normalisasi, relasi antar tabel, serta indeks.

Peran `database` **tidak** hanya sebatas penyimpanan. Ia juga memiliki tanggung jawab penting dalam keamanan data, efisiensi akses, serta mendukung logika bisnis yang kompleks melalui penggunaan query dan prosedur tersimpan. Dalam sistem yang berskala besar, optimisasi query dan manajemen beban database menjadi faktor krusial yang menentukan performa aplikasi secara keseluruhan.