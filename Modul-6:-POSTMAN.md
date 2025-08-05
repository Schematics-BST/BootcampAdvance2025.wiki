##Daftar isi
* [6.1 Apa itu Postman](#61-apa-itu-postman)
* [6.2 Struktur Dasar dalam Postman](#62-struktur-dasar-dalam-postman)
* [6.3 Membuat request API](#63-membuat-request-api)
* [6.4 Environment dan Variabel](#64-environment-dan-variabel)
* [6.5 Authorization (Bearer Token)](#65-authorization-bearer-token)

---

## 6.1 Apa itu Postman
**Postman** adalah sebuah platform yang digunakan untuk mengelola dan menguji **API** (*Application Programming Interface*). Alat ini banyak digunakan oleh **developer** karena memungkinkan pengujian berbagai permintaan **HTTP** secara langsung melalui antarmuka grafis yang *user-friendly*, dan juga tanpa perlu menulis kode secara manual.

Melalui **Postman**, kamu bisa dengan mudah mencoba *endpoint* **API**, menambahkan parameter, menyusun *headers*, dan menganalisis respons dari **server**. Tak hanya untuk pengujian, **Postman** juga dilengkapi fitur untuk membuat dokumentasi, melakukan pengujian otomatis, serta mendukung kolaborasi dalam tim.

**Postman** pertama kali dirilis pada tahun 2012 oleh Abhinav Asthana sebagai ekstensi di Google Chrome, dan sejak saat itu berkembang menjadi sebuah perusahaan teknologi global bernama **Postman Inc.** yang berbasis di San Francisco. Kini, **Postman** menjadi salah satu *tools* utama dalam proses pengembangan **API** modern.

**Postman** tidak hanya berfungsi untuk mengirim permintaan ke **API**. Alat ini juga mendukung berbagai tahapan siklus pengembangan **API**: mulai dari desain, pengujian, simulasi, hingga *monitoring*. Fungsionalitasnya yang lengkap menjadikan **Postman** sebagai alat wajib bagi pengembang **back-end** maupun **QA engineer**.

**Fungsi Utama Postman:**
* **Mengirim Permintaan API**: Mendukung permintaan **HTTP** seperti `GET`, `POST`, `PUT`, dan `DELETE`. Permintaan dapat disimpan dalam *collection* untuk digunakan kembali.
* **Pengujian Otomatis**: Menyediakan fitur *scripting* menggunakan JavaScript untuk memverifikasi *response* **API** secara otomatis.
* **Dokumentasi API**: Setiap permintaan yang dibuat bisa diubah menjadi dokumentasi interaktif yang mudah dibagikan ke tim pengembang atau klien.
* **Mock Server**: Membuat simulasi respons **API** untuk membantu pengembangan *frontend* meskipun *backend* belum sepenuhnya selesai.
* **Monitoring**: Permintaan dapat dijadwalkan untuk dijalankan secara otomatis, memantau stabilitas **API**, dan mengirim notifikasi jika terjadi kegagalan.
* **Kolaborasi Tim**: **Postman** menyediakan *workspace* kolaboratif yang memungkinkan anggota tim bekerja secara sinkron terhadap koleksi, *environment*, dan pengujian **API**.

---

## 6.2 Struktur Dasar dalam Postman
Sebelum memasuki struktur dasar dari **Postman**, kamu dapat melakukan *download* melalui *website* resmi berikut : https://www.postman.com/downloads/. Setelah melakukan *download*, lanjut lakukan instalasi dan pembuatan akun (jika perlu). Setelah semuanya berhasil, kamu akan dihadapkan dengan **UI** aplikasi seperti ini :

Agar bisa menggunakan **Postman** secara optimal, penting untuk memahami struktur dasar yang menjadi fondasi kerja di dalamnya. **Postman** dirancang dengan konsep modular, yang memudahkan pengguna dalam mengelola, mengelompokkan, dan menguji berbagai permintaan **API**. Berikut adalah elemen-elemen dasar yang perlu dipahami:

1.  **Workspace**
    * Ruang kerja tempat tim atau individu mengorganisir koleksi **API**, *environment*, dan hasil pengujian.
    * Dapat berupa *personal workspace* (untuk penggunaan pribadi) atau *team workspace* (untuk kolaborasi).
    * Memungkinkan pembagian akses dengan anggota tim.

2.  **Collections (Koleksi)**
    * Grup yang berisi kumpulan *request* **API** terkait (misalnya, semua *endpoint* untuk satu proyek).
    * Berfungsi seperti folder untuk mengelompokkan *request* berdasarkan modul atau fungsionalitas.
    * Dapat diekspor/*impor* dalam format **JSON** untuk berbagi dengan tim.
    * Mendukung penambahan deskripsi dan subfolder untuk organisasi yang lebih rapi.

3.  **Request (Permintaan API)**
    * Inti dari **Postman**, digunakan untuk mengirim **HTTP request** ke **server API**.
    * Setiap *request* terdiri dari:
        * **Method**: `GET`, `POST`, `PUT`, `DELETE`, dll.
        * **URL**: *Endpoint* tujuan (contoh: `https://api.example.com/users`).
        * **Headers**: Informasi tambahan seperti `Content-Type: application/json`.
        * **Body**: Data yang dikirim (untuk method `POST`/`PUT`), bisa dalam format **JSON**, *form-data*, dll.
        * **Params**: *Query parameters* (contoh: `?id=123`).

4.  **Environment (Lingkungan) & Variables (Variabel)**
    * **Environment**: Set variabel yang spesifik untuk lingkungan tertentu (contoh: *Development*, *Production*).
    * Memisahkan konfigurasi seperti *base URL*, *token*, atau kredensial untuk lingkungan yang berbeda.
    * **Variables**: Nilai dinamis yang dapat digunakan di seluruh *request*.
    * Contoh: `{{base_url}}` bisa diisi dengan `https://dev-api.example.com` (dev) atau `https://api.example.com` (prod).
    * Jenis variabel:
        * **Global**: Berlaku untuk semua *request*.
        * **Environment**: Hanya aktif di *environment* tertentu.
        * **Local**: Hanya berlaku untuk satu *request*.
        * **Collection**: Berlaku untuk seluruh *request* dalam koleksi.

5.  **Tests (Skrip Pengujian)**
    * Bagian untuk menulis kode JavaScript guna memvalidasi respons **API**.
    * Contoh pengujian sederhana:
        ```javascript
        pm.test("Status code is 200", function () {
            pm.response.to.have.status(200);
        });
        ```
    * Hasil pengujian ditampilkan di tab *Test Results*.

6.  **History (Riwayat)**
    * Mencatat semua *request* yang pernah dikirim, termasuk *method*, **URL**, dan status respons.
    * Berguna untuk melacak aktivitas *testing* sebelumnya tanpa harus menyimpan *request* ke koleksi.

7.  **API Documentation**
    * Dokumentasi otomatis yang dibuat dari deskripsi dan contoh di koleksi.
    * Dapat dibagikan via *link* atau di-*embed* ke situs web.

8.  **Mock Server**
    * Simulasi **API** yang menghasilkan respons palsu berdasarkan contoh yang ditentukan.
    * Digunakan untuk pengembangan *frontend* saat *backend* belum siap.

9.  **Monitors**
    * Fitur untuk menjalankan koleksi secara terjadwal dan memantau performa **API**.
    * Mengirim notifikasi jika ada *error* (misalnya, respons gagal atau *timeout*).

---

## 6.3 Membuat request API
**Postman** memungkinkan pengguna untuk membuat berbagai jenis **HTTP request** sesuai kebutuhan pengujian **API**. Di mana ada banyak sekali *request* yang disediakan oleh **Postman** seperti pada *drop-down* yang tertera pada gambar.
Namun pada modul kali ini, kita akan belajar mengenai 5 fungsi utama, yaitu `GET`, `POST`, `PUT`, `PATCH` dan `DELETE`. Untuk kali ini, sebagai pembelajaran, kita akan menggunakan **API** gratis yang ada di internet, yaitu `https://simple-books-api.click` kalian juga dapat membaca dokumentasinya di sini. Sebelum memulai semuanya, kalian perlu membuat *collection* dengan klik tanda `+` yang ada di kiri atas untuk menambahkan *new collection*. Dan selanjutnya melakukan *add request* untuk setiap *request* yang akan diminta dengan klik titik tiga yang ada di sebelah kanan *collection* kalian.
Berikut penjelasan mendetail untuk setiap jenis *request* beserta contoh penerapannya:

1.  **GET request**
    * **Fungsi**: Untuk mengambil data dari **server**.
    * **Karakteristik**:
        * Hanya membaca data (tidak mengubah/menghapus).
        * Data dikirim melalui **URL** (*query parameters*).
        * Tidak memiliki *request body*.
    * **Langkah implementasi di Postman**:
        * Tambahkan *request* baru. Pada halaman *request*, pilih metode `GET` yang ada di *dropdown*.
        * Masukkan **URL** *endpoint* (contoh: `https://simple-books-api.click/books`).
        * Klik **Send**. Maka akan keluar *output* sebagai pesan sukses seperti yang ada di bawah.
    * Kalian juga bisa mengganti bagian `/books` pada *link* dengan `/status` untuk melakukan pengujian lainnya (*status*), dan atau menambahkan `/<angka>` setelah `/books` untuk menampilkan informasi dari **ID** buku yang sesuai.

2.  **POST request**
    * **Fungsi**: Mengirim data baru ke **server** untuk diproses (misalnya: membuat *resource* baru).
    * **Karakteristik**:
        * Memiliki *request body* (biasanya **JSON**/*form-data*).
        * Membutuhkan *header* `Content-Type` (contoh: `application/json`).
    * **Langkah implementasi di Postman**:
        * Tambahkan *request* baru. Pada halaman *request*, pilih metode `POST` yang ada di *dropdown*.
        * Masukkan **URL** *endpoint* (contoh: `https://simple-books-api.click/orders`).
        * Klik **Send**. Maka akan keluar *output* seperti di bawah.
    * Tenang saja apabila keluar pesan *error*, karena kita akan membahasnya lebih dalam nanti.

3.  **PUT request**
    * **Fungsi**: Memperbarui seluruh data yang sudah ada di **server** (*full update*).
    * **Karakteristik**:
        * Menggunakan **ID** *resource* di **URL** (contoh: `/users/123`).
        * Mengirim seluruh *field*, bahkan yang tidak berubah.
    * **Langkah implementasi di Postman** (sebagai contoh kita ambil di **API** lain):
        * Tambahkan *request* baru. Pada halaman *request*, pilih metode `PUT` yang ada di *dropdown*.
        * Masukkan **URL** *endpoint* (contoh: `https://jsonplaceholder.typicode.com/posts/1`).
        * Pilih tab **Body**. Lalu pilih opsi `raw`, kemudian ganti format *text* menjadi **JSON**, dan tuliskan struktur **JSON** berikut:
            ```json
            {
                "id": 1,
                "title": "New Title",
                "body": "This is the new content.",
                "userId": 1
            }
            ```
        * Klik **Send**. Maka akan keluar *output* sebagai pesan sukses seperti yang ada di bawah.

4.  **PATCH request**
    * **Fungsi**: Memperbarui sebagian data/*resource* yang sudah ada di **server** (*partial update*).
    * **Perbedaan dengan PUT**:
        * `PUT` → Mengganti seluruh data (*full update*).
        * `PATCH` → Hanya mengubah *field* tertentu.
    * **Karakteristik**:
        * Idempoten: Eksekusi berulang tidak mengubah hasil akhir.
        * Menggunakan **ID** *resource* di **URL** (contoh: `/users/123`).
        * Mengirim hanya *field* yang ingin di-*update*.
    * **Langkah implementasi di Postman** (sebagai contoh kita ambil di **API** lain):
        * Tambahkan *request* baru. Pada halaman *request*, pilih metode `PUT` yang ada di *dropdown*.
        * Masukkan **URL** *endpoint* (contoh: `https://jsonplaceholder.typicode.com/posts/1`).
        * Pilih tab **Body**. Lalu pilih opsi `raw`, kemudian ganti format *text* menjadi **JSON**, dan tuliskan struktur **JSON** berikut:
            ```json
            {
                "title": "Judul baru yang lebih baru",
                "body": "Deskripsi baru yang lebih baru"
            }
            ```
        * Klik **Send**. Maka akan keluar *output* sebagai pesan sukses seperti yang ada di bawah.

5.  **DELETE request**
    * **Fungsi**: Menghapus data tertentu di **server**.
    * **Karakteristik**:
        * Hanya memerlukan **ID** *resource* di **URL**.
        * Tidak membutuhkan *body* (kecuali **API** spesifik memerlukannya).
    * **Langkah implementasi di Postman** (sebagai contoh kita ambil di **API** lain):
        * Tambahkan *request* baru. Pada halaman *request*, pilih metode `PUT` yang ada di *dropdown*.
        * Masukkan **URL** *endpoint* (contoh: `https://jsonplaceholder.typicode.com/posts/1`).
        * Klik **Send**. Maka akan keluar *output* sebagai pesan sukses seperti yang ada di bawah.

---

## 6.4 Environment dan Variabel
Dalam pengujian **API**, kamu akan sering menggunakan alamat *endpoint*, *token*, atau **ID** yang berulang kali muncul di berbagai *request*. Daripada menyalin-tempel secara manual (yang rawan kesalahan), **Postman** menyediakan fitur **Environment** dan **Variable** untuk menyimpan nilai-nilai tersebut secara dinamis dan terorganisir.

**Environment** merupakan kumpulan dari variabel yang dapat digunakan pada *request* di **Postman**. Ketika melakukan pengujian otomatis, terkadang kita perlu menyimpan nilai pada sebuah variabel. Contohnya ketika melakukan *request* menambahkan catatan, kita akan mendapatkan **ID** catatan tersebut dari **server**. **ID** tersebut perlu disimpan pada variabel agar dapat digunakan oleh *request* selanjutnya.

**Variabel** tak hanya digunakan untuk kasus tersebut saja, melainkan dapat juga untuk menyimpan nilai *token*, *auth-key*, atau nilai lainnya yang dipakai selama proses uji.

**Konsep Dasar**
**Environtment (Lingkungan)**
* **Definisi**: Set variabel yang spesifik untuk lingkungan tertentu (*Development*, *Production*, *Staging*).
* **Fungsi**:
    * Memisahkan konfigurasi antar lingkungan (**URL**, kredensial, dll).
    * Memudahkan migrasi antar lingkungan tanpa mengubah manual tiap *request*.
**Variable (Variabel)**
* **Jenis**:
    * **Global**: Berlaku untuk semua *request* di *workspace*.
    * **Environment**: Hanya aktif di *environment* tertentu.
    * **Local**: Hanya berlaku untuk satu *request*.
    * **Collection**: Berlaku untuk seluruh *request* dalam koleksi.
Dapat dikatakan **environment** dan **variabel** ini kita gunakan untuk mempermudah pekerjaaan kita, di mana kita tidak perlu menulis manual sesuatu yang berulang-ulang, juga dapat digunakan untuk menyimpan *token* yang kita perlukan nanti.

**Contoh Penggunaan**
**Membuat Environment**
1.  Klik ikon **Environment** (kiri atas) → **Add**.
2.  Beri nama (contoh: *Simple Books API - Dev*).
3.  Tambahkan variabel sesuai dengan kebetuhan, sebagai contoh:
    
**Menggunakan variabel pada request**
Kita dapat menggunakan variabel pada *request* dengan cara mengakses menggunakan sintaks `{{nama yang diberi}}`. Sebagai contoh:
`{{base_url}}/books`
Maka ini sama saja dengan `https://simple-books-api.click/books` karena variabel yang tersimpan tadi.

**Saran dan Rekomendasi**
* **Naming Convention**:
    * Gunakan nama deskriptif (`api_dev`, `api_prod`).
    * Hindari spasi (`base-url`, bukan `base url`).
* **Security**:
    * Jangan simpan *password* di *Initial Value*.
    * Gunakan variable *type secret* untuk data sensitif.
* **Backup Environment**:
    * Ekspor *environment* (**File** → **Export**) sebagai *backup*.

---

## 6.5 Authorization (Bearer Token)
Banyak **API** modern melindungi aksesnya dengan sistem *authorization*, agar hanya pengguna yang sah yang bisa menggunakan fitur tertentu, terutama yang berkaitan dengan pembuatan, perubahan, atau penghapusan data. Salah satu metode paling umum adalah menggunakan **Bearer Token**.

**Bearer Token** adalah *string* unik yang diberikan setelah kamu berhasil *login* atau mendaftar. **Token** ini harus dikirimkan di setiap *request* yang memerlukan otorisasi, biasanya lewat *header*:
`Authorization: Bearer <acceesToken>`

Di **Postman**, kamu bisa menambahkan *token* ini agar **server** mengenali bahwa kamu adalah pengguna yang sah. Berikut adalah tutorial untuk menggunakan *bearer token* menggunakan **API** `https://simple-books-api.click`
* Tambahkan *request* baru. Pada halaman *request*, pilih metode `POST` yang ada di *dropdown*.
* Masukkan **URL** *endpoint* (contoh: `https://simple-books-api.click/api-clients`).
* Pilih tab **Body**. Lalu pilih opsi `raw`, kemudian ganti format *text* menjadi **JSON**, dan tuliskan struktur **JSON** berikut:
    ```json
    {
        "clientName": "ButkemSCH",
        "clientEmail": "schematics@its.com"
    }
    ```
    Sehingga halaman akan tampak seperti ini
    
* Klik **Send**. Maka akan keluar *output* sebagai pesan sukses yang ada di bawah (*output* mungkin akan berbeda).

Simpan `accesToken` yang muncul pada *collection environment* melalui opsi *edit* yang ada di titik tiga sebelah kanan *collection*, dan menuju opsi variabel. Masukkan *token* dari *output* yang keluar ke bagian **“CURRENT VALUE”**. Selanjutnya, maka akan terlihat seperti berikut.
	
Apabila sudah berhasil sampai sini, maka kamu sudah berhasil membuat *token* yang digunakan untuk *authorization*. Selanjutnya, kita akan mencoba melakukan *request* `POST` dengan menggunakan *orders* melalui *authorization*. Berikut langkah-langkahnya :
* Tambahkan *request* baru. Pada halaman *request*, pilih metode `POST` yang ada di *dropdown*.
* Masukkan **URL** *endpoint* (contoh: `https://simple-books-api.click/orders`).
* Pilih tab **Authorization**. Lalu pada opsi *dropdown* `type` pilih opsi **Bearer Token**, kemudian masukkan *token* yang telah disimpan di variabel `<acceesToken>`. Maka seharusnya akan terlihat sebagai berikut.

* Klik **Send**, maka seharusnya *authorization* berhasil ditambahkan. Kamu dapat memeriksanya di tab **header** dan klik silang pada simbol mata (*hidden*).
* Pilih tab **Body**. Lalu pilih opsi `raw`, kemudian ganti format *text* menjadi **JSON**, dan tuliskan struktur **JSON** berikut:
    ```json
    {
        "bookId": "1",
        "customerName": "Butkem"
    }
    ```
* Klik **Send**. Maka akan keluar *output* sebagai pesan sukses seperti yang ada di bawah.

Apabila sudah berhasil sampai langkah ini, maka selamat kamu telah berhasil melakukan *authorization* menggunakan *bearer token*.