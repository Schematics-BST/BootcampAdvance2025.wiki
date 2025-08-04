
# REST API dengan Golang

REST API (Representational State Transfer API) adalah salah satu komponen inti dalam pengembangan backend aplikasi modern. REST API memungkinkan komunikasi antara client (seperti aplikasi web atau mobile) dengan server backend, biasanya menggunakan protokol HTTP. Konsep REST API sangat cocok diterapkan di banyak skenario seperti pengiriman data dinamis, sinkronisasi antar sistem, hingga layanan pihak ketiga yang bersifat publik. Saat kamu membuka aplikasi cuaca dan langsung melihat prediksi hujan, atau scroll Instagram dan melihat feed terbaru, sebenarnya kamu sedang berinteraksi dengan REST API di balik layar. REST API membuat pertukaran data menjadi cepat, efisien, dan terstruktur.

REST API merupakan implementasi dari arsitektur REST yang diperkenalkan oleh Roy Fielding. REST adalah gaya arsitektur komunikasi berbasis protokol HTTP yang menekankan prinsip sederhana seperti statelessness, penggunaan resource URI, serta format pertukaran data yang ringan seperti JSON. Dalam praktiknya, REST API menggunakan berbagai HTTP method seperti GET, POST, PUT, dan DELETE untuk mengakses atau memanipulasi resource di server. Resource ini biasanya direpresentasikan dalam bentuk JSON karena mudah dibaca manusia dan juga ringan untuk dikirimkan. Secara sederhana, analogi REST API bisa dibayangkan seperti saat kita memesan makanan di restoran. Kita memesan ke pelayan (client membuat request), pesanan disampaikan ke dapur (server memproses permintaan), lalu makanan disajikan ke meja kita (server mengirimkan response).

Dalam komunikasi REST API, method HTTP bertindak sebagai instruksi yang menjelaskan tindakan yang ingin dilakukan pada data. Beberapa method yang paling umum digunakan adalah:

- **GET**: Mengambil data dari server (misalnya daftar user)
- **POST**: Mengirim data baru ke server (misalnya membuat akun baru)
- **PUT**: Memperbarui data yang sudah ada (misalnya mengedit profil)
- **DELETE**: Menghapus data dari server (misalnya menghapus postingan)

Metode-metode ini seperti kata kerja dalam komunikasi antar sistem. Masing-masing memberikan arti terhadap apa yang akan dilakukan terhadap suatu resource. Dalam praktiknya, method ini bisa dikombinasikan dengan endpoint seperti:
- `GET /produk` – Menampilkan semua produk
- `POST /produk` – Menambahkan produk baru
- `PUT /produk/1` – Mengupdate produk dengan ID 1
- `DELETE /produk/1` – Menghapus produk dengan ID 1

Go menyediakan package bawaan bernama `net/http` untuk menangani komunikasi HTTP baik dari sisi client maupun server. Dengan package ini, kita dapat:
- Membuat dan menjalankan HTTP server
- Menentukan routing dan endpoint
- Menangani request dan mengembalikan response
- Membuat middleware sederhana

Untuk menggunakannya, cukup import:

```go
import "net/http"
````

Package ini sangat ringan dan efisien. Sangat cocok untuk yang benar-benar ingin memahami cara kerja dasar dari server HTTP di Go.

Contoh sederhana HTTP server menggunakan Go dan `net/http`:

```go
package main

import (
	"fmt"
	"net/http"
)

func helloHandler(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "Halo dari REST API Go!")
}

func main() {
	http.HandleFunc("/", helloHandler)
	http.ListenAndServe(":8080", nil)
}
```

Penjelasan:

* `http.HandleFunc("/")`: menghubungkan path root ke fungsi `helloHandler`
* `http.ListenAndServe(":8080", nil)`: menjalankan server di port 8080

Ketika kita membuka `http://localhost:8080`, akan muncul tulisan "Halo dari REST API Go!" di browser.

Dalam REST API, kita akan berurusan dengan dua objek utama:

* `http.Request`: objek permintaan dari client
* `http.ResponseWriter`: objek untuk menuliskan respons ke client

Contoh membaca query string dari URL:

```go
func handler(w http.ResponseWriter, r *http.Request) {
	nama := r.URL.Query().Get("nama")
	fmt.Fprintf(w, "Halo, %s!", nama)
}
```

Jika kita akses URL: `http://localhost:8080?nama=Ayu`, maka akan menghasilkan output: `Halo, Ayu!`

Contoh mengirim JSON response:

```go
func jsonHandler(w http.ResponseWriter, r *http.Request) {
	data := map[string]string{"pesan": "Selamat datang di REST API"}
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(data)
}
```

Anggaplah `Request` adalah surat permintaan dari user, dan `ResponseWriter` adalah amplop balasan yang dikirim kembali oleh server.

Routing adalah proses menentukan fungsi mana yang akan menangani permintaan ke URL tertentu. Dalam `net/http`, routing bisa dilakukan secara manual dengan `http.HandleFunc()`.

Contoh:

```go
http.HandleFunc("/users", usersHandler)
http.HandleFunc("/produk", produkHandler)
```

Jika kamu ingin routing yang lebih fleksibel (misalnya path dinamis seperti `/users/:id`), kamu bisa gunakan router pihak ketiga seperti:

* `github.com/gorilla/mux`
* `github.com/go-chi/chi`

Middleware adalah fungsi perantara yang dijalankan sebelum (atau sesudah) handler utama. Middleware sangat berguna untuk:

* Logging (mencatat setiap request)
* Autentikasi (cek token/jwt)
* Penanganan error/panic
* Manipulasi header

Contoh middleware logging dan penggunaannya:

```go
func loggingMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		log.Println("Request masuk:", r.Method, r.URL.Path)
		next.ServeHTTP(w, r)
	})
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/", helloHandler)

	loggedMux := loggingMiddleware(mux)
	http.ListenAndServe(":8080", loggedMux)
}
```

Middleware itu seperti “satpam” yang menjaga gerbang. Semua permintaan masuk dicek dulu, baru boleh lanjut ke ruang utama (handler).


