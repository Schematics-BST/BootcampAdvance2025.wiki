# Daftar Isi

1. [Golang _Context_](#1-golang-context)  
   [1.1. Pengertian *Context* pada Go](#11-pengertian-context-pada-go)  
   [1.2. Cara Membuat dan Menggunakan *Context*](#12-cara-membuat-dan-menggunakan-context)  
   [1.3. Integrasi *Context* dengan *Gin*](#13-integrasi-context-dengan-gin)  

2. [Simple *GIN* Server](#2-simple-gin-server)  
   [2.1. Inisialisasi *Router*](#21-inisialisasi-router)  
   [2.2. Menentukan *Rute*](#22-menentukan-rute)  
   [2.3. Mendefinisikan *Handler*](#23-mendefinisikan-handler)  
   [2.4. Menjalankan *Server*](#24-menjalankan-server)  

3. [Binding & Validasi *Request*](#3-binding--validasi-request)  
   [3.1. *Binding* Data](#31-binding-data)  
   [3.2. Validasi Data](#32-validasi-data)  

4. [Routing](#4-routing)  
   [4.1. Definisi *Routing*](#41-definisi-routing)  
   [4.2. Membuat *Router* Dasar](#42-membuat-router-dasar)  
   [4.3. *Routing* dengan Metode *HTTP*](#43-routing-dengan-metode-http)  
   [4.4. *Routing* dengan Parameter](#44-routing-dengan-parameter)  
   [4.5. *Routing Group*](#45-routing-group)  

5. [Middleware (*Built-in* & *Custom*)](#5-middleware-built-in--custom)  
   [5.1. Pengertian *Middleware*](#51-pengertian-middleware)  
   [5.2. *Built-in Middleware*](#52-built-in-middleware)  
   [5.3. *Custom Middleware*](#53-custom-middleware)


# Gin Framework  
Gin adalah ***framework* HTTP web** yang ringan namun sangat cepat di bahasa Go (Golang). Dengan desain minimalis dan performa tinggi, Gin menjadi pilihan populer untuk membangun RESTful API.  

# 1. Golang _Context_
## 1.1. Pengertian _Context_ pada Go  
_Context_ adalah _package_ bawaan dalam Go yang digunakan untuk **mengelola proses komunikasi antar goroutine**, terutama dalam aplikasi HTTP. Context akan menyediakan mekanisme untuk mengontrol **_lifecycle, cancellation_** (pembatalan), dan **_propagation_** (penyebaran permintaan). 	
Fungsi utamanya meliputi:  
* **_Cancelation_**: Memberi sinyal ke goroutine lain untuk menghentikan eksekusi.  
* **_Timeout/Deadline_**: Menghentikan eksekusi jika waktu telah melebihi batas tertentu.  
* **_Passing Value_**: Menyisipkan data seperti userID, traceID antar middleware dan handler tanpa perlu parameter eksplisit.  
  

Context menjadi sangat penting dalam aplikasi _server-side_ agar **proses tidak berjalan terus-menerus tanpa kontrol**, khususnya ketika klien memutus koneksi atau terjadi _error_ internal.

## 1.2. Cara Membuat dan Menggunakan _Context_
Beberapa metode penting untuk membuat context :
### **A. `context.Background()`**  
Dasar dari semua _function context_. Biasanya digunakan di _main function_ atau _root request_. Fungsi ini akan **mengembalikan _empty_ (kosong) dan tidak dapat dibatalkan** karena merupakan root dari context tree.  
### **B. `context.WithTimeout()` / `context.WithDeadline()`**  
Digunakan untuk membuat **_context_ dengan batas waktu**.  
  
Contoh :  
Membuat _context_ dengan batas waktu 2 detik dan menggunakannya untuk menyimulasikan operasi yang perlu waktu.  
```go
package main

import (
 "context"
 "fmt"
 "time"
)

func main() {
 ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
 defer cancel()

 go performTask(ctx)

 select {
 case <-ctx.Done():
  fmt.Println("Task timed out")
 }
}

func performTask(ctx context.Context) {
 select {
 case <-time.After(5 * time.Second):
  fmt.Println("Task completed successfully")
 }
}  
```
Output :   
```go
Task timed out
```  
Dalam hal ini, _function_ `performTask()` menyimulasikan tugas yang berjalan lama dan perlu waktu 5 detik untuk bisa selesai. Namun, karena _context_ membatasi 2 detik, operasi dihentikan sebelum waktunya sehingga `Timed Out`  
  
### **C. `context.WithValue()`**  
Menyisipkan nilai dalam _context_ untuk digunakan di _handler_. Fungsi ini digunakan untuk **_propagating_ (menyebarkan nilai) dan _retrieving values_ (mengambil nilai)**. `context.WithValue()` sebaiknya hanya digunakan untuk data yang berkaitan dengan _request-scoped_ dan **bukan sebagai pengganti parameter eksplisit** atau _global config_.  

#### _**a. Propagating**_  
Kita bisa menyebarkan _context_ ke _function_ atau goroutine dengan **meneruskannya sebagai argumen**. Hal ini memungkinkan untuk bisa berbagi context yang sama dan mengetahui pembatalan atau nilai lainnya. Contoh :  
```go
package main

import (
 "context"
 "fmt"
)

func main() {
 ctx := context.Background()

 ctx = context.WithValue(ctx, "UserID", 888)

 go performTask(ctx)

 // Continue with other operations
}

func performTask(ctx context.Context) {
 userID := ctx.Value("UserID")
 fmt.Println("User ID:", userID)
}
```  
Output :   
```go
User ID: 888
```  
Dalam hal ini, _context_ induk dibuat menggunakan `context.Bacground()`. Kemudian, `context.WithValue()` akan digunakan untuk melampirkan `User ID` ke _context_ tersebut. Selanjutnya akan diteruskan lagi ke `performTask()` goroutine yang mengambil `User ID` menggunakan `ctx.Value()`.  

#### _**b. Retrieving Values**_  
Nilai (_value_) yang tersimpan dalam _context_ bisa diambil, sehingga memungkinkan untuk mengakses data atau parameter penting dalam cakupan goroutine atau function tertentu. Contoh :  
```go
package main

import (
 "context"
 "fmt"
)

func main() {
 ctx := context.WithValue(context.Background(), "UserID", 888)

 processRequest(ctx)
}

func processRequest(ctx context.Context) {
 userID := ctx.Value("UserID").(int)
 fmt.Println("Processing request for User ID:", userID)
}  
```  
Output :  
```go
Processing request for User ID: 888
```  
Dalam contoh, pertama, _context_ dibuat dengan menyimpan `User ID` menggunakan `context.WithValue()`. _Context_ tersebut kemudian akan diteruskan ke function `processRequest()`, tempat untuk mengambil `User ID` menggunakan type assertion dan menggunakannya untuk proses selanjutnya.  

### **D. `context.WithCancel()`**  
_Context_ bisa dibatalkan untuk **menghentikan operasi yang sedang berlangsung sekaligus menyebarkan sinyal pembatalan** ke goroutine terkait. Dengan membatalkan context, maka kebocoran sumber daya dapat dihindari dan memastikan penghentian operasi bersamaan dilakukan tepat waktu. Contoh :  
```go
package main

import (
 "context"
 "fmt"
 "time"
)

func main() {
 ctx, cancel := context.WithCancel(context.Background())

 go performTask(ctx)

 time.Sleep(2 * time.Second)
 cancel()

 time.Sleep(1 * time.Second)
}

func performTask(ctx context.Context) {
 for {
  select {
  case <-ctx.Done():
   fmt.Println("Task cancelled")
   return
  default:
   // Perform task operation
   fmt.Println("Performing task...")
   time.Sleep(500 * time.Millisecond)
  }
 }
}
```  
Output :  
```go
Performing task...
Performing task...
Task cancelled
```  
Dalam hal ini, _context_ dibuat dengan menggunakan `context.WithCancel()` yang akan membatalkan dan menunda. `performTask` goroutine akan terus menjalankan tugas hingga context dibatalkan. Setelah 2 detik, fungsi pembatalan akan memulai proses pembatalan dan goroutine yang mendeteksi sinyal tersebut akan segera menghentikan proses yang berlangsung. Terdapat juga `ctx.Done()`, yaitu channel yang akan tertutup (closed) ketika _context_ dibatalkan atau _timeout_. Hal ini memungkinkan kita mendeteksi kapan harus berhenti bekerja untuk menghindari _resource leak_.  

## 1.3. Integrasi _Context_ dengan Gin  
Dalam framework Gin, terdapat dua jenis _context_ yang sering digunakan yaitu `*gin.Context` yang merupakan **context khusus dari Gin** untuk mengelola HTTP request dan `context.Context` yaitu **context standar dari Go** untuk mengatur _lifecycle, cancelation, timeout,_ dan _passing value_ antar goroutine.  
* Gin secara internal menyematkan context.Context melalui c.Request.Context().
  
* **`*gin.Context`**  
Merupakan _context_ yang hanya berlaku dalam framework Gin. Fungsi utama:
a. Mengakses parameter (_query, path, body_)  
b. Membaca dan menulis _header, status code._ 
c. Binding dan validasi input  
d. Menulis JSON atau HTML response  
e. Menyimpan data lokal dengan set() dan get()  

* **`context.Context`**  
Merupakan **fitur bawaan Go** (context package) yang dirancang untuk :  
a. Pembatalan request (_cancel_)  
b. Pembatasan waktu (_timeout, deadline_)  
c. Penyebaran data (seperti trace ID, user ID, dsb.) antar middleware dan service  
d. Komunikasi antar goroutine secara efisien  
e. _Context_ ini bersifat **immutable**, sehingga tidak bisa diubah, tapi bisa diturunkan atau ditambahkan (_chaining context tree_).  

# 2. Simple GIN server  
Sebelum memahami routing yang lebih kompleks, kita perlu mengetahui bagaimana membuat dan menjalankan server paling dasar menggunakan Gin Framework. Alur kerjanya sebagai berikut :   
**a. Inisialisasi Router**  
Server menyiapkan router untuk menangani request.  
**b. Menentukan Rute**  
Misal `GET /ping` akan merespons permintaan HTTP GET ke path `/ping`.  
**c. Mendefinisikan Handler**  
Handler akan membalas request tersebut dengan data (misalnya string atau JSON).  
**d. Menjalankan Server**  
Server akan mendengarkan di `localhost:8080` dan merespons setiap request yang cocok.  
  
## 2.1. Inisialisasi Router  
Router adalah komponen utama dalam aplikasi web berbasis Gin yang bertanggung jawab **menangani permintaan HTTP**. Gin menyediakan dua cara untuk membuat router:  
* **`gin.Default()`**  
Mengembalikan router dengan middleware Logger dan Recovery secara **otomatis**. Cocok digunakan pada tahap awal.  
* **`gin.New()`**  
Mengembalikan router **tanpa middleware tambahan**. Cocok jika ingin kontrol penuh.  

## 2.2. Menentukan Rute 
Setelah router dibuat, kita menentukan bagaimana server merespons permintaan ke path tertentu.  
Contoh :  
```go
r.GET("/ping", ...)
```  
Permintaan `GET /ping` akan diproses dengan handler yang ditentukan.  

## 2.3. Mendefinisikan Handler  
Handler adalah **fungsi yang dijalankan** ketika suatu rute dipanggil.  
Contohnya :   
```go  
func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
}
```
Fungsi ini menerima _context_ (`*gin.Context`) dan digunakan untuk membalas permintaan, misalnya dengan JSON.   

## 2.4. Menjalankan Server  
Langkah terakhir adalah menjalankan server agar dapat menerima permintaan dari _client_. Secara **default**, Gin akan menggunakan `port 8080`.  
```go
r.Run()
```
Ketika ada permintaan HTTP yang cocok dengan rute, Gin akan mengeksekusi handler dan mengirimkan respons.  


# 3. Binding & Validasi Request  
Saat membuat REST API, kita sering kali menerima input dari pengguna melalui _body, query parameter_, atau _path_. Proses **binding bertugas mengubah data dari request menjadi objek Go**, sedangkan **validasi memastikan data tersebut sesuai aturan** yang ditentukan. Gin mempermudah keduanya dengan mekanisme otomatis dan dukungan `tag`.  

## 3.1. Binding Data  
Binding adalah **proses mengikat data dari request (_query, form,_ JSON, XML, URI) ke struktur struct di Go**. Tujuannya adalah membuat penanganan data input menjadi lebih efisien, terstruktur, dan aman, tanpa parsing manual. Gin menyediakan dua set metode untuk binding :  

### a. Must Bind  
**Metode : `Bind`, `BindJSON`, `BindXML`, `BindQuery`, `BindYAML`.**  
Metode-metode ini menggunakan `MustbindWith` di balik layar. Jika terjadi _error_ saat binding, maka permintaan (_request_) akan langsung dihentikan dengan perintah `c.AbortWithError(400, err).SetType(ErrorTypeBind)`.  
Hal ini akan menetapkan status respons menjadi `400 Bad Request` dan _header_ `Content-Type` akan diatur ke `text/plain;` `charset=utf-8`. Perlu dicatat bahwa jika kamu mencoba mengubah status respons setelah pemanggilan ini, akan muncul peringatan seperti :  
```go
[GIN-debug] [WARNING] Headers were already written. Wanted to override status code 400 with 422.
```  
Jika kamu ingin kontrol lebih besar atas perilaku ini, pertimbangkan untuk menggunakan metode alternatif seperti `ShouldBind`.  

### b. Should Bind  
**Metode : `ShouldBind`, `ShouldBindJSON`, `ShouldBindXML`, `ShouldBindQuery`, `ShouldBindYAML`.**  
Metode-metode ini menggunakan `ShouldBindWith` di balik layar. Jika terjadi _error_ saat binding, maka **_error_ akan dikembalikan (_return_) ke developer** dan menjadi tanggung jawab developer untuk menangani request serta error-nya dengan cara yang sesuai. Cocok dipakai jika ingin menambahkan logika validasi khusus atau memberikan respons yang lebih informatif kepada pengguna.  

## 3.2. Validasi Data  
Pada struct yang dibuat oleh pengguna, biasanya terdapat tag validasi yang sesuai. **Tag validasi membantu kita memastikan bahwa data yang diinputkan mematuhi format yang disyaratkan**. Misalnya input tidak boleh kosong, sesuai format, berada dalam rentang nilai tertentu, atau sesuai kondisi yang ditentukan (custom). Gin memfasilitasi validasi dengan mudah melalui binding tag pada struct, menggunakan library pihak ketiga:[ go-playground/validator](https://github.com/go-playground/validator). Library validasi utama Gin sendiri adalah validator.v10 yang dilakukan secara otomatis saat proses binding data.  

### a. Mendefinisikan Struktur  
Tag `binding:“...”` digunakan untuk menyisipkan validasi langsung pada field struct.  
```go
type User struct {
ID          uint   `json:"id" uri:"details"`
Name        string `json:"name" binding:"required"`
Email       string `json:"email" binding:"required,email"`
Phone       string `json:"phone" binding:"required,e164"`
CountryCode string `json:"countryCode" binding:"required,iso3166_1_alpha2"`
}
```  
Fungsi tag validasi yang ditambahkan pada struct di atas adalah :  
* `binding:"required"`  
Digunakan untuk memastikan bahwa field tidak boleh kosong.  
* `binding:"email"`  
Digunakan untuk memastikan kolom tersebut berisi alamat email yang valid.  
* `binding:"e164"`   
Digunakan untuk memastikan pengisian nomor telepon mengikuti format E.164.  
* `binding:"iso3166_1_alpha2"`  
Digunakan untuk memastikan input  kode negara mengikuti format ISO 3166-1 alpha-2.  
  
Dari beberapa tag di atas, e164 dan iso3166_1_alpha2 bukan bawaan dari validator.v10 sehingga pengguna harus menambahkannya sebagai validasi kustom atau library eksternal.  

### b. Membuat Fungsi `Main()`  
Fungsi `main()` untuk **menyiapkan server Gin dan menentukan titik akhir POST** untuk menerima data pengguna.  
```go
func main() {
r := gin.Default()

    r.POST("/user", func(c *gin.Context) {
        var user User
        if err := c.ShouldBindJSON(&user); err != nil {
            // Penanganan validasi
            if validationErrors, ok := err.(validator.ValidationErrors); ok {
                var messages []string
                for _, ve := range validationErrors {
                    messages = append(messages, fmt.Sprintf("Field %s failed on %s", ve.Field(), ve.Tag()))
                }
                c.JSON(http.StatusBadRequest, gin.H{"errors": messages})
                return
            }

            // Error umum
            c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
            return
        }

        c.JSON(http.StatusOK, gin.H{
            "message": "User created successfully",
            "user":    user,
        })
    })

    r.Run(":3002")
} 
```

### c. Error Handling Validasi  
`ShouldBinJSON` akan mengikat permintaan JSON yang masuk ke struct dan memvalidasinya secara otomatis. Pada bagian fungsi main sebelumnya, kegagalan validasi akan menampilkan `400 Bad Requests Error`. Cara lainnya untuk memudahkan pengguna, bisa juga diatur agar menampilkan detail error dengan cara sebagai berikut :   
```go
import "github.com/go-playground/validator/v10"

if err := c.ShouldBindJSON(&input); err != nil {
    if validationErrors, ok := err.(validator.ValidationErrors); ok {
        var messages []string
        for _, ve := range validationErrors {
            messages = append(messages, fmt.Sprintf("Field %s failed on %s", ve.Field(), ve.Tag()))
        }
        c.JSON(400, gin.H{"errors": messages})
        return
    }
}
```  

### d. Validasi Custom  
Validasi bisa diatur **agar sesuai dengan aturan dari pengguna**, biasanya karena aturan default dianggap tidak cukup. Ada 2 cara dalam membuat validasi custom :  
* **Mendaftarkan Validasi Custom**  
Gunakan `RegisterValidation()`.  
```go
import "github.com/go-playground/validator/v10"

func main() {
    r := gin.Default()

    if v, ok := binding.Validator.Engine().(*validator.Validate); ok {
        v.RegisterValidation("is-cool", func(fl validator.FieldLevel) bool {
            return fl.Field().String() == "cool"
        })
    }

    r.POST("/test", handler)
}
```

* **Menggunakannya di Struct** 
```go
type CoolInput struct {
    Word string `json:"word" binding:"required,is-cool"`
}
```  

# 4. Routing  
## 4.1. Definisi Routing  
**Routing** dalam Gin adalah** proses menentukan endpoint (jalur URL) mana yang akan menangani permintaan HTTP tertentu**. Gin menggunakan metode seperti `GET`, `POST`, `PUT`, `DELETE`, dll., untuk menentukan fungsi mana yang akan dieksekusi saat permintaan datang ke path tertentu. Contoh :  
```go
r := gin.Default()
r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
})
r.Run() // default listen on :8080
```  
Ketika ada request ke `GET /ping`, handler di atas akan dijalankan dan mengembalikan `{"message": "pong"}`.  

## 4.2. Membuat Router Dasar  
Untuk memulai perutean dasar di Gin, pertama-tama kita perlu menyiapkan server Gin. Hal ini dapat dilakukan menggunakan `gin.Default()`, fungsi yang mengembalikan penunjuk ke mesin Gin baru dengan middleware bawaan. 
```go
goCopy codeimport "github.com/gin-gonic/gin"

func main() {
    r := gin.Default()
    r.Run() // listen and serve on 0.0.0.0:8080 (default)
}
```

## 4.3. Routing dengan Metode HTTPS  
Kita dapat menentukan rute menggunakan metode HTTP seperti `GET`, `POST`, `PUT`, dan `DELETE`. Gin menyediakan sintaksis sederhana untuk menentukan rute menggunakan metode-metode ini. Berikut contoh cara menentukan rute yang merespons permintaan `GET` :  
```go
r.GET("/hello", func(c *gin.Context) {
    c.String(http.StatusOK, "Hello, World!")
})
```  
Contoh di atas akan mendefinisikan _route_ untuk `/hello`. Ketika _client_ mengirimkan `GET` request ke `/hello`, fungsi anonymous akan terpanggil. Dalam contoh ini, akan direspon dengan text `Hello, World!` dan status kode `OK`.  

Sintaks untuk mendefinisikan metode HTTPS lain menggunakan Gin Router :  
```go
r.POST("/users", func(c *gin.Context) {
    // create a new user
})

r.PUT("/users/:id", func(c *gin.Context) {
    // update an existing user
})

r.DELETE("/users/:id", func(c *gin.Context) {
    // delete an existing user
})  
```  

## 4.4. Routing dengan Parameter  
### a. Dynamic  
Gin memungkinkan **parameter dinamis** untuk dimasukkan ke dalam rute menggunakan `:param. Hal ini memungkinkan developer untuk menangani permintaan dengan nilai parameter yang berbeda tanpa harus membuat rute terpisah untuk setiap skenario. Contoh :  
```go  
r.GET("/user/:name", func(c *gin.Context) {
    name := c.Param("name")
    c.String(200, "Hello %s", name)
})
```  
Dalam contoh, rute `/user/:name` akan mencocokkan permintaan apapun dengan rute yang dimulai dengan `/user/` diikuti oleh parameter `name`. Misal mengakses `/user/BST`, respons : `Hello BST`.  

### b. Query  
Parameter kueri digunakan untuk **memberikan informasi tambahan** ke server dalam bentuk pasangan `key-value`. Pasangan ini dapat diakses menggunakan `Query()`, metode objek Context. Contoh :  
```go
r.GET("/users", func(c *gin.Context) {
    name := c.Query("name")
    age := c.Query("age")
    // Handle request with name and age query parameters
})
```  
Pada contoh, rute `/users` akan menyocokkan permintaan apapun dengan jalur yang dimulai dengan `/users` serta menyertakan parameter kueri `name` dan `age`.  

## 4.5. Routing Group  
Gin juga memungkinkan pengelompokan rute dengan awalan yang sama menggunakan `Group()`. Hal ini berguna untuk mengatur rute dalam aplikasi yang lebih besar dan untuk menerapkan middleware ke beberapa rute sekaligus. Contoh :   
```go
v1 := r.Group("/v1")
{
    v1.GET("/users", func(c *gin.Context) {
        // Handle request for version 1 of users route
    })
    v1.GET("/articles", func(c *gin.Context) {
        // Handle request for version 1 of articles route
    })
}

v2 := r.Group("/v2")
{
    v2.GET("/users", func(c *gin.Context) {
        // Handle request for version 2 of users route
    })
    v2.GET("/articles", func(c *gin.Context) {
        // Handle request for version 2 of articles route
    })
}
```
Dalam contoh di atas, rute untuk versi 1 dan 2, users dan article dikelompokkan (_group_) menggunakan metode `Group()`. Hal ini mengizinkan **penanganan permintaan untuk beberapa versi rute dalam aplikasi yang sama**.  

# 5. _Middleware (Built in & Custom)_  
## 5.1. Pengertian Middleware  
**Middleware adalah fungsi yang dijalankan sebelum atau sesudah handler utama dipanggil** dalam proses permintaan (_request_). Middleware biasanya digunakan untuk :   
* _Logging_ (mencatat request)  
* _Authentication/Authorization_   
* Validasi data  
* Menangani _panic _ 
* Manipulasi _header/respons_  
Dalam Gin, middleware berbentuk fungsi seperti berikut :  
```go
func(c *gin.Context)
```
Fungsi ini dapat **melanjutkan** eksekusi ke handler berikutnya dengan `c.Next()` atau **menghentikan** eksekusi dengan `c.Abort()`. Middleware juga dapat **membaca** menggunakan `c.Request()` dan **memodifikasi** menggunakan `c.Writer()`.  

## 5.2. Built-in Middleware  
Gin menyediakan beberapa **middleware bawaan** (built-in) yang siap digunakan :
### a. `gin.Logger()`  
* Mencetak log dari setiap request HTTP yang masuk.  
* Log berisi informasi seperti _path_, status, waktu eksekusi, dsb.  
* Cocok digunakan saat _development_ atau _debugging_.  
```go
router:=gin.New()
router.Use(gin.Logger())
```

### b. `gin.Recovery()`  
* Menangkap panic yang terjadi dalam handler, lalu mengembalikan HTTP 500.  
* Mencegah crash dan menampilkan log error yang jelas.  
```go
r := gin.New()
r.Use(gin.Recovery())
```  

## 5.3. Custom Middleware  
Custom middleware memungkinkan kita membuat **logika khusus sesuai kebutuhan aplikasi**. Contoh :  
```go
func LoggerMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        t := time.Now()
        path := c.Request.URL.Path

        // Lanjut ke handler
        c.Next()

        latency := time.Since(t)
        status := c.Writer.Status()
        fmt.Printf("Path: %s | Status: %d | Durasi: %v\n", path, status, latency)
    }
}
```  
Middleware di atas digunakan untuk mencatat informasi setiap permintaan (_request_) yang masuk. Fungsi ini mencatat waktu saat request diterima, melanjutkan proses ke handler berikutnya menggunakan `c.Next()`, lalu menghitung durasi pemrosesan (_latency_) setelah handler selesai. Informasi yang dicatat meliputi path yang diakses, status HTTP yang dikembalikan, dan lama waktu proses. Middleware ini berguna untuk melakukan logging kinerja dan memantau performa server secara manual.








