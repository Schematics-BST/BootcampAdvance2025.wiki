# BAB 3: REST API dalam Golang

## Daftar Isi
- [3.1 Definisi REST API](#31-definisi-rest-api)
- [3.2 Method REST API](#32-method-rest-api)
- [3.3 Package net/http](#33-package-nethttp)
- [3.4 Simple HTTP Server](#34-simple-http-server)
- [3.5 Request & Response (net/http)](#35-request--response-nethttp)
- [3.6 Routing dengan net/http](#36-routing-dengan-nethttp)
- [3.7 Middleware (net/http)](#37-middleware-nethttp)

---

## 3.1 Definisi REST API
REST API (Representational State Transfer API) adalah gaya arsitektur untuk membangun layanan web berbasis HTTP. API ini memungkinkan client (frontend/mobile) berkomunikasi dengan server (backend). Contoh analogi sederhananya adalah ketika kamu membuka aplikasi ojek online, aplikasi tersebut mengakses REST API untuk mendapatkan data lokasi driver, memesan ojek, dan lain sebagainya.

Karakteristik utama:
- Stateless
- Berbasis resource (URL merepresentasikan data)
- Format ringan (umumnya JSON)

## 3.2 Method REST API

| Method | Deskripsi |
|--------|-----------|
| GET    | Mengambil data dari server |
| POST   | Menambahkan data ke server |
| PUT    | Memperbarui data yang ada |
| DELETE | Menghapus data dari server |

Contoh endpoint:
- `GET /produk`
- `POST /produk`
- `PUT /produk/1`
- `DELETE /produk/1`

## 3.3 Package net/http

Package `net/http` adalah package standar Golang untuk membangun server HTTP.

Fungsi dasar:
```go
import "net/http"
````

## 3.4 Simple HTTP Server

Contoh server dasar:

```go
package main

import (
	"fmt"
	"net/http"
)

func helloHandler(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, "Halo dari REST API Go!")
}

func main() {
	http.HandleFunc("/", helloHandler)
	http.ListenAndServe(":8080", nil)
}
```

## 3.5 Request & Response (net/http)

Contoh membaca query parameter:

```go
func handler(w http.ResponseWriter, r *http.Request) {
	nama := r.URL.Query().Get("nama")
	fmt.Fprintf(w, "Halo %s", nama)
}
```

Contoh mengirim response JSON:

```go
func jsonResponse(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	fmt.Fprint(w, `{"pesan": "Berhasil"}`)
}
```

## 3.6 Routing dengan net/http

Contoh routing:

```go
http.HandleFunc("/produk", produkHandler)
```

Untuk routing dinamis disarankan menggunakan:

* `github.com/gorilla/mux`
* `github.com/go-chi/chi`

## 3.7 Middleware (net/http)

Middleware digunakan untuk logging, autentikasi, dll.

Contoh:

```go
func loggingMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		log.Printf("Request: %s %s", r.Method, r.URL.Path)
		next.ServeHTTP(w, r)
	})
}
```
