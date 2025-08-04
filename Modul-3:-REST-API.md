# BAB 3: REST API dalam Golang

## Daftar Isi
- [3.1 Definisi REST API](#31-definisi-rest-api)
- [3.2 Method REST API](#32-method-rest-api)
- [3.3 Package net/http](#33-package-nethttp)
- [3.4 Simple HTTP Server](#34-simple-http-server)
- [3.5 Request & Response (net/http)](#35-request--response-nethttp)
- [3.6 Routing dengan net/http](#36-routing-dengan-nethttp)
- [3.7 Middleware (net/http)](#37-middleware-nethttp)
- [3.8 REST API dengan Gin dan GORM](#38-rest-api-dengan-gin-dan-gorm)
  - [3.8.1 Instalasi Gin](#381-instalasi-gin)
  - [3.8.2 Hello World dengan Gin](#382-hello-world-dengan-gin)
  - [3.8.3 Routing dan CRUD](#383-routing-dan-crud)
  - [3.8.4 Definisi Struct Produk](#384-definisi-struct-produk)
  - [3.8.5 Instalasi GORM & MySQL Driver](#385-instalasi-gorm--mysql-driver)
  - [3.8.6 Koneksi Database](#386-koneksi-database)
  - [3.8.7 CRUD dengan GORM](#387-crud-dengan-gorm)
- [3.9 Testing API dengan Postman](#39-testing-api-dengan-postman)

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

---

## 3.8 REST API dengan Gin dan GORM

### 3.8.1 Instalasi Gin

```bash
go get -u github.com/gin-gonic/gin
```

### 3.8.2 Hello World dengan Gin

```go
package main

import "github.com/gin-gonic/gin"

func main() {
	r := gin.Default()
	r.GET("/", func(c *gin.Context) {
		c.JSON(200, gin.H{"pesan": "Halo dunia dengan Gin"})
	})
	r.Run(":8080")
}
```

### 3.8.3 Routing dan CRUD

```go
r.GET("/produk", GetAllProduk)
r.GET("/produk/:id", GetProdukByID)
r.POST("/produk", CreateProduk)
r.PUT("/produk/:id", UpdateProduk)
r.DELETE("/produk/:id", DeleteProduk)
```

### 3.8.4 Definisi Struct Produk

```go
type Produk struct {
	ID    uint   `json:"id" gorm:"primaryKey"`
	Nama  string `json:"nama"`
	Harga int    `json:"harga"`
}
```

### 3.8.5 Instalasi GORM & MySQL Driver

```bash
go get -u gorm.io/gorm
go get -u gorm.io/driver/mysql
```

### 3.8.6 Koneksi Database

```go
import (
	"gorm.io/driver/mysql"
	"gorm.io/gorm"
)

var DB *gorm.DB

func InitDB() {
	dsn := "root:@tcp(127.0.0.1:3306)/tokoku?charset=utf8mb4&parseTime=True&loc=Local"
	database, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
	if err != nil {
		panic("Gagal koneksi database")
	}

	database.AutoMigrate(&Produk{})
	DB = database
}
```

### 3.8.7 CRUD dengan GORM

**Tambah Produk**

```go
func CreateProduk(c *gin.Context) {
	var produk Produk
	if err := c.ShouldBindJSON(&produk); err != nil {
		c.JSON(400, gin.H{"error": err.Error()})
		return
	}
	DB.Create(&produk)
	c.JSON(201, produk)
}
```

**Ambil Semua Produk**

```go
func GetAllProduk(c *gin.Context) {
	var produk []Produk
	DB.Find(&produk)
	c.JSON(200, produk)
}
```

**Ambil Produk Berdasarkan ID**

```go
func GetProdukByID(c *gin.Context) {
	id := c.Param("id")
	var produk Produk

	if err := DB.First(&produk, id).Error; err != nil {
		c.JSON(404, gin.H{"error": "Produk tidak ditemukan"})
		return
	}
	c.JSON(200, produk)
}
```

**Update Produk**

```go
func UpdateProduk(c *gin.Context) {
	id := c.Param("id")
	var produk Produk

	if err := DB.First(&produk, id).Error; err != nil {
		c.JSON(404, gin.H{"error": "Produk tidak ditemukan"})
		return
	}

	if err := c.ShouldBindJSON(&produk); err != nil {
		c.JSON(400, gin.H{"error": err.Error()})
		return
	}

	DB.Save(&produk)
	c.JSON(200, produk)
}
```

**Hapus Produk**

```go
func DeleteProduk(c *gin.Context) {
	id := c.Param("id")
	var produk Produk

	if err := DB.Delete(&produk, id).Error; err != nil {
		c.JSON(404, gin.H{"error": "Produk tidak ditemukan"})
		return
	}

	c.JSON(200, gin.H{"pesan": "Produk berhasil dihapus"})
}
```

---

## 3.9 Testing API dengan Postman

Gunakan Postman untuk mengetes API:

1. **GET** `http://localhost:8080/produk` — Ambil semua produk
2. **POST** `http://localhost:8080/produk` — Tambah produk:

```json
{
  "nama": "Mouse Wireless",
  "harga": 150000
}
```

3. **PUT** `http://localhost:8080/produk/1` — Update produk
4. **DELETE** `http://localhost:8080/produk/1` — Hapus produk
