# BAB 5: Database & GORM

# 5.1 Jenis-jenis Database (Relasional dan Non Relasional)

Secara umum, database dibagi menjadi dua jenis utama, yaitu **database relasional** dan **database non relasional (NoSQL)**.

#### **1. Database Relasional**

Database relasional menyimpan data dalam bentuk tabel dan menggunakan **SQL (Structured Query Language)** untuk mengelola data. Setiap tabel memiliki baris dan kolom yang terstruktur dengan relasi antar tabel.

Contoh: MySQL, PostgreSQL, SQLite, SQL Server

#### **2. Database Non Relasional (NoSQL)**

Database non relasional menyimpan data dalam format yang lebih fleksibel, seperti dokumen, key-value, graf, atau kolom lebar. Biasanya tidak menggunakan skema tetap dan tidak menggunakan SQL.

Contoh: MongoDB (document-based), Redis (key-value), Cassandra (wide-column), Neo4j (graph-based).

# 5.2 Definisi ORM

ORM (Object-Relational Mapping) dalam konteks Go adalah sebuah teknik yang memungkinkan pengembang untuk berinteraksi dengan database menggunakan objek-objek dalam bahasa pemrograman, tanpa harus menulis query SQL secara langsung. Dalam Go, ORM seperti GORM (Go ORM) menyediakan berbagai fungsi untuk mempermudah operasi database seperti membuat, membaca, memperbarui, dan menghapus data (CRUD) serta mengelola relasi antar tabel.

# 5.3 Declaring model 

Model didefinisikan menggunakan struct biasa. Struct ini dapat berisi field dengan tipe dasar Go, pointer atau alias dari tipe itu, atau bahkan tipe custom, selama tetap mengimplementasikan Scanner dan Valuer interface dari database/sql package. Perhatikan contoh model User dibawah ini:

```go
type User struct {
  ID           uint           // Standard field for the primary key
  Name         string         // A regular string field
  Email        *string        // A pointer to a string, allowing for null values
  Age          uint8          // An unsigned 8-bit integer
  Birthday     *time.Time     // A pointer to time.Time, can be null
  MemberNumber sql.NullString // Uses sql.NullString to handle nullable strings
  ActivatedAt  sql.NullTime   // Uses sql.NullTime for nullable time fields
  CreatedAt    time.Time      // Automatically managed by GORM for creation time
  UpdatedAt    time.Time      // Automatically managed by GORM for update time
  ignored      string         // fields that aren't exported are ignored
}
```
Dalam model ini:

1. Tipe data dasar seperti uint, string, dan uint8 digunakan secara langsung.

2. Sebuah pointer ke tipe seperti *string dan *time.Time mengindikasikan bidang yang dapat bernilai null.

3. sql.NullString dan sql.NullTime dari package database/sql digunakan untuk bidang yang dapat bernilai null dengan kontrol yang lebih luas.

4. CreatedAt dan UpdatedAt adalah bidang khusus yang secara otomatis diisi oleh GORM dengan waktu saat ini ketika record dibuat atau diperbarui.

5. Ignore adalah field yang berisi hal yang ingin diabaikan (tidak dimasukkan)

## 5.3.1 Convention

1. **Primary Key**: GORM menggunakan field bernama ID sebagai primary key default untuk setiap model.

```go
type User struct {
  ID   string // field named `ID` used as a primary field by default
  Name string
}
```
Namun, bisa juga menggunakan nama selain ‘ID’ dengan cara menambahkan tag “primaryKey” seperti berikut

```go
// Set field `UUID` as primary field
type Animal struct {
  ID     int64
  UUID   string `gorm:"primaryKey"`
  Name   string
  Age    int64
}
```
2. **Table Names**: Secara default, GORM akan mengubah nama dari sebuah struct menjadi style  snake_case. Sebagai contoh nama struct User akan menjadi users di dalam database, dan nama seperti  GormUserName akan menjadi  gorm_user_names. Namun, hal ini juga bisa dilakukan secara manual jika kita ingin dengan menggunakan Tabler interface, seperti berikut

```go
type Tabler interface {
  TableName() string
}

// TableName overrides the table name used by User to `profiles`
func (User) TableName() string {
  return "profiles"
}
```
TableName ini tidak mengizinkan pengubahan nama secara dynamic, hasilnya hanya berupa cache yang akan digunakan di masa depan, jika ingin dynamic bisa menggunakan [Scope](https://gorm.io/docs/conventions.html). GORM mengizinkan user untuk membuat nama custom menggunakan NamingStrategy, yang digunakan seperti TableName, ColumnName, JoinTableName, RelationshipFKName, CheckerName, IndexName.

3. **Column Names**: GORM juga secara otomatis mengubah nama field menjadi style snake_case untuk nama kolom di database. Kita bisa melakukan kustomisasi nama menggunakan NamingStrategy maupun menggunakan tag seperti dibawah ini
```go
type Animal struct {
  AnimalID int64     <code>gorm:"column:beast_id"</code>        
  Birthday time.Time <code>gorm:"column:day_of_the_beast"</code> 
  Age      int64     <code>gorm:"column:age_of_the_beast"</code> 
}
```
**Timestamp Fields**: GORM menggunakan field bernama CreatedAt dan UpdatedAt untuk mendeteksi secara otomatis kapan terjadinya creation dan update di dalam records. Timestamps otomatis ini juga dapat dimatikan jika kita menginginkannya menggunakan tag seperti dibawah ini 
```go
type User struct{

  CreatedAt time.Time gorm:"autoCreateTime:false"
}
```
Syntax diatas juga berlaku untuk UpdateAt. Dengan mengikuti konvensi ini kita dapat mengurangi jumlah konfigurasi atau kode yang harus kita buat.

5.3.2 gorm.Model

GORM menyediakan sebuah struktur bawaan bernama gorm.Model yang sudah mencakup field (kolom) yang umum digunakan:

```go
// definisi gorm.Model
type Model struct {
  ID        uint           `gorm:"primaryKey"`
  CreatedAt time.Time
  UpdatedAt time.Time
  DeletedAt gorm.DeletedAt `gorm:"index"`
}
```
Kamu bisa langsung menyisipkan gorm.Model ke dalam struct milikmu agar field-field tersebut otomatis tersedia. Contoh cara penyisipan adalah

```go
type Author struct {
    Name  string
    Email string
}

type Blog struct {
  ID      int
  Author  Author `gorm:"embedded"`
  Upvotes int32
}
// equals
type Blog struct {
    ID    int64
    Name  string
    Email string
    Upvotes  int32
}
```

Cara diatas dapat diterapkan juga untuk gorm.Model cukup sisipkan “gorm.Model” dan itu akan langsung menambahkan field: ID, CreatedAt, UpdatedAt, DeletedAt dalam struct. Ini sangat berguna untuk menjaga konsistensi di antara berbagai model dan juga memanfaatkan aturan otomatis dari GORM. Penjelasan Field:

**ID**: Penanda unik untuk tiap data (sebagai *primary key*).

**CreatedAt**: Otomatis diisi dengan waktu saat data dibuat.

**UpdatedAt**: Otomatis diperbarui dengan waktu saat data diubah.

**DeletedAt**: Digunakan untuk *soft delete*, yaitu menandai data sebagai terhapus tanpa benar-benar menghapus dari database. \


# 5.4 Koneksi ke Database

GORM secara resmi mendukung beberapa basis data seperti MySQL, PostgreSQL, GaussDB, SQLite, SQL Server, TiDB. Dibawah ini contoh cara koneksi ke beberapa database

## 1. MySQL

```go
import (
    "gorm.io/driver/mysql"
    "gorm.io/gorm"
)


func main() {
//Lihat https://github.com/go-sql-driver/mysql#dsn-data-source-name untuk detail format koneksi
    dsn := "user:pass@tcp(127.0.0.1:3306)/dbname?charset=utf8mb4&parseTime=True&loc=Local"
    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
}
```
Untuk menangani time.Time dengan benar, kamu **perlu menambahkan parameter **parseTime. Jika ingin UTF-8 full encoding kite perlu ubah charset=utf8 menjadi charset=utf8mb4. Lihat artikel terkait untuk penjelasan lengkap. Driver MySQL juga menyediakan beberapa pengaturan lanjutan saat inisialisasi, contoh:

```go
db, err := gorm.Open(mysql.New(mysql.Config{
  DSN: "gorm:gorm@tcp(127.0.0.1:3306)/gorm?charset=utf8&parseTime=True&loc=Local", // data source name
  DefaultStringSize: 256, // default size for string fields
  DisableDatetimePrecision: true, // disable datetime precision, which not supported before MySQL 5.6
  DontSupportRenameIndex: true, // drop & create when rename index, rename index not supported before MySQL 5.7, MariaDB
  DontSupportRenameColumn: true, // `change` when rename column, rename column not supported before MySQL 8, MariaDB
  SkipInitializeWithVersion: false, // auto configure based on currently MySQL version
}), &gorm.Config{})
```

GORM juga memungkinkan kamu untuk menggunakan driver MySQL kustom dengan opsi DriverName, misalnya:

```go
import (
  _ "example.com/my_mysql_driver"
  "gorm.io/driver/mysql"
  "gorm.io/gorm"
)

db, err := gorm.Open(mysql.New(mysql.Config{
  DriverName: "my_mysql_driver",
  DSN: "gorm:gorm@tcp(localhost:9910)/gorm?charset=utf8&parseTime=True&loc=Local", //https://github.com/go-sql-driver/mysql#dsn-data-source-name
}), &gorm.Config{})
```
Jika kamu sudah punya koneksi *sql.DB sebelumnya, GORM bisa langsung menggunakan koneksi tersebut:

```go
import (
  "database/sql"
  "gorm.io/driver/mysql"
  "gorm.io/gorm"
)

sqlDB, err := sql.Open("mysql", "mydb_dsn")
gormDB, err := gorm.Open(mysql.New(mysql.Config{
  Conn: sqlDB,
}), &gorm.Config{})
```
## 2. PostgreSQL

```go
import (
  "gorm.io/driver/postgres"
  "gorm.io/gorm"
)

dsn := "host=localhost user=gorm password=gorm dbname=gorm port=9920 sslmode=disable TimeZone=Asia/Shanghai"
db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
```
Secara default, GORM menggunakan pgx sebagai driver PostgreSQL, yang mendukung cache prepared statement. Jika ingin menonaktifkan fitur ini:

```go
db, err := gorm.Open(postgres.New(postgres.Config{
  DSN: "user=gorm password=gorm dbname=gorm port=9920 sslmode=disable TimeZone=Asia/Shanghai",
  PreferSimpleProtocol: true,
}), &gorm.Config{})
```
Kamu juga bisa menggunakan driver khusus untuk PostgreSQL, misalnya yang disediakan oleh Google Cloud:

```go
import (
  _ "github.com/GoogleCloudPlatform/cloudsql-proxy/proxy/dialers/postgres"
  "gorm.io/gorm"
)

db, err := gorm.Open(postgres.New(postgres.Config{
  DriverName: "cloudsqlpostgres",
  DSN: "host=project:region:instance user=postgres dbname=postgres password=password sslmode=disable",
}))
```
Koneksi Database yang Sudah Ada seperti berikut

```go
import (
  "database/sql"
  "gorm.io/driver/postgres"
  "gorm.io/gorm"
)

sqlDB, err := sql.Open("pgx", "mydb_dsn")
gormDB, err := gorm.Open(postgres.New(postgres.Config{
  Conn: sqlDB,
}), &gorm.Config{})
```
# 3. GaussDB

```go
import (
  "gorm.io/driver/gaussdb"
  "gorm.io/gorm"
)

dsn := "host=localhost user=gorm password=gorm dbname=gorm port=8000 sslmode=disable TimeZone=Asia/Shanghai"
db, err := gorm.Open(gaussdb.Open(dsn), &gorm.Config{})
```
GORM menggunakan gaussdb-go sebagai driver GaussDB dan secara default mengaktifkan cache prepared statement. Kamu bisa menonaktifkannya seperti ini:

```go
db, err := gorm.Open(gaussdb.New(gaussdb.Config{
  DSN: "user=gorm password=gorm dbname=gorm port=8000 sslmode=disable TimeZone=Asia/Shanghai",
  PreferSimpleProtocol: true,
}), &gorm.Config{})
```
Contoh driver yang dikustomisasi seperti dibawah ini

```go
import (
  _ "github.com/GoogleCloudPlatform/cloudsql-proxy/proxy/dialers/gaussdb"
  "gorm.io/gorm"
)

db, err := gorm.Open(gaussdb.New(gaussdb.Config{
  DriverName: "cloudsqlgaussdb",
  DSN: "host=project:region:instance user=gaussdb dbname=gaussdb password=password sslmode=disable",
}))
```
 \
Koneksi ke database yang sudah ada dapat dilakukan seperti berikut

```go
import (
  "database/sql"
  "gorm.io/driver/gaussdb"
  "gorm.io/gorm"
)

sqlDB, err := sql.Open("gaussdbgo", "mydb_dsn")
gormDB, err := gorm.Open(gaussdb.New(gaussdb.Config{
  Conn: sqlDB,
}), &gorm.Config{})
```
Selengkapnya dapat kamu pelajari di dokumentasi resmi [GORM](https://gorm.io/docs/connecting_to_the_database.html).

# 5.5 CRUD

## A.CREATE

### 1. Create Record

#### a. Generic API

```
user := User{Name: "Jinzhu", Age: 18, Birthday: time.Now()}
// Membuat satu record
ctx := context.Background()
err := gorm.G[User](db).Create(ctx, &user) // kirim pointer data ke Create

result := gorm.WithResult()
err := gorm.G[User](db, result).Create(ctx, &user)
user.ID             // mengembalikan primary key dari data yang dimasukkan
result.Error        // mengembalikan error
result.RowsAffected // jumlah record yang dimasukkan
```
#### b. Traditional API

```
user := User{Name: "Jinzhu", Age: 18, Birthday: time.Now()}

result := db.Create(&user) // kirim pointer data ke Create

user.ID             // mengembalikan primary key dari data yang dimasukkan
result.Error        // mengembalikan error
result.RowsAffected // jumlah record yang dimasukkan
```
### 2. Membuat Banyak Record (Batch Create)

```
users := []*User{
  {Name: "Jinzhu", Age: 18, Birthday: time.Now()},
  {Name: "Jackson", Age: 19, Birthday: time.Now()},
}

result := db.Create(users) // kirim slice untuk memasukkan beberapa baris

result.Error        // mengembalikan error
result.RowsAffected // jumlah record yang dimasukkan
```
Anda tidak bisa mengirim struct langsung ke Create, jadi pastikan untuk mengirim pointer ke data.

### 3. Membuat Record dengan Field Tertentu

#### 1. Hanya Memilih Field Tertentu
```go
db.Select("Name", "Age", "CreatedAt").Create(&user)
// INSERT INTO users (name,age,created_at) VALUES ("jinzhu", 18, "2020-07-04 11:05:21.775")
```
#### 2. Melewati Field Tertentu (Omit)
```go
db.Omit("Name", "Age", "CreatedAt").Create(&user)
// INSERT INTO users (birthday,updated_at) VALUES ("2020-01-01 00:00:00.000", "2020-07-04 11:05:21.775")
```
### 4. Batch Insert (Masukkan Banyak Data Sekaligus)

Untuk memasukkan banyak data secara efisien, kirimkan slice ke metode Create. GORM akan membuat satu pernyataan SQL untuk semua data dan mengisi kembali nilai primary key. Metode hook juga akan dipanggil. Transaksi akan digunakan jika data dipecah dalam beberapa batch.

```go
var users = []User{{Name: "jinzhu1"}, {Name: "jinzhu2"}, {Name: "jinzhu3"}}
db.Create(&users)

for _, user := range users {
  user.ID // hasil: 1, 2, 3
}
```
Ukuran Batch juga bisa ditentukan dengan

```go
var users = []User{{Name: "jinzhu_1"}, ..., {Name: "jinzhu_10000"}}

// ukuran batch: 100
db.CreateInBatches(users, 100)
```
### 5. Create Hooks (Fungsi yang Dipanggil Otomatis Sebelum/Sesudah Create)

GORM mendukung hook yang bisa Anda definisikan sendiri seperti: BeforeSave, BeforeCreate, AfterSave, AfterCreate. Fungsi-fungsi ini akan dipanggil saat membuat record.

```go
func (u *User) BeforeCreate(tx *gorm.DB) (err error) {
  u.UUID = uuid.New()

  if u.Role == "admin" {
    return errors.New("invalid role")
  }
  return
}
```
Jika kamu ingin **melewati hook**, gunakan SkipHooks:
```go
DB.Session(&gorm.Session{SkipHooks: true}).Create(&user)
DB.Session(&gorm.Session{SkipHooks: true}).Create(&users)
DB.Session(&gorm.Session{SkipHooks: true}).CreateInBatches(users, 100)
```

### 6. Membuat dari Map (Create from Map)

GORM mendukung pembuatan dari map[string]interface{} atau []map[string]interface{}{}.

```go
db.Model(&User{}).Create(map[string]interface{}{
  "Name": "jinzhu", "Age": 18,
})

// batch insert dari slice of map
db.Model(&User{}).Create([]map[string]interface{}{
  {"Name": "jinzhu_1", "Age": 18},
  {"Name": "jinzhu_2", "Age": 20},
})
```
### 7. Create From SQL Expression/Context Valuer

GORM juga memungkinkan membuat data dari ekspresi SQL, melalui map[string]interface{} atau tipe data yang dikustomisasi (customized data types)
```go
`db.Model(&User{}).Create(map[string]interface{}{
  "Name": gorm.Expr("UPPER(?)", "jinzhu"),
})
```
## B.QUERY

### 1. Mengambil Satu Data

GORM menyediakan metode seperti First, Take, dan Last untuk mengambil satu objek dari database. Ketiganya akan otomatis menambahkan kondisi LIMIT 1 pada query, dan akan menghasilkan error ErrRecordNotFound jika tidak ditemukan data.

#### 1. Generic API

```go
ctx := context.Background()

user, err := gorm.G[User](db).First(ctx) // ambil data pertama berdasarkan primary key (biasanya id ASC)
user, err := gorm.G[User](db).Take(ctx)  // ambil satu data tanpa urutan khusus
user, err := gorm.G[User](db).Last(ctx)  // ambil data terakhir berdasarkan primary key (biasanya id DESC)

errors.Is(err, gorm.ErrRecordNotFound) // cek apakah error-nya karena tidak ada data
```
#### 2. **Traditional API**

```go
db.First(&user)
db.Take(&user)
db.Last(&user)

result := db.First(&user)
result.RowsAffected // jumlah baris yang ditemukan
result.Error        // error (jika ada)
```
Jika ingin menghindari error ErrRecordNotFound, bisa gunakan Find dengan Limit(1), tapi perlu diingat Find akan tetap mengembalikan slice atau struct yang diisi meskipun tidak ditemukan (tanpa error).

### 2. Mengambil Berdasarkan Primary Key

Bisa menggunakan nilai langsung atau kondisi Where, baik angka maupun string:

#### 1. Generic API

```go
ctx := context.Background()

// Using numeric primary key
user, err := gorm.G[User](db).Where("id = ?", 10).First(ctx)
// SELECT * FROM users WHERE id = 10;

// Using string primary key
user, err := gorm.G[User](db).Where("id = ?", "10").First(ctx)
// SELECT * FROM users WHERE id = 10;

// Using multiple primary keys
users, err := gorm.G[User](db).Where("id IN ?", []int{1,2,3}).Find(ctx)
// SELECT * FROM users WHERE id IN (1,2,3);

// If the primary key is a string (for example, like a uuid)
user, err := gorm.G[User](db).Where("id = ?", "1b74413f-f3b8-409f-ac47-e8c062e3472a").First(ctx)
// SELECT * FROM users WHERE id = "1b74413f-f3b8-409f-ac47-e8c062e3472a";
```
#### 2. Traditional API


```go
db.First(&user, 10)                          // ambil user dengan id 10
db.First(&user, "10")                        // sama saja, karena string tetap di-cast ke angka
db.Find(&users, []int{1, 2, 3})              // ambil banyak user dengan id 1, 2, dan 3
db.First(&user, "id = ?", "uuid-value")      // jika primary key berupa string seperti UUID
```
Jika struct sudah punya nilai ID, maka saat First dipanggil, GORM akan otomatis pakai nilai tersebut.
```go
user := User{ID: 10}
db.First(&user) // SELECT * FROM users WHERE id = 10
```
Jika model punya field DeletedAt, GORM akan otomatis menambahkan filter deleted_at IS NULL.

### 3. Mengambil Semua Data
```go
db.Find(&users) // ambil semua data dari tabel users
```
### 4. String Conditions

Contoh penggunaan kondisi umum:

```go
db.Where("name = ?", "jinzhu").First(&user)
db.Where("name IN ?", []string{"a", "b"}).Find(&users)
db.Where("name LIKE ?", "%jin%").Find(&users)
db.Where("age BETWEEN ? AND ?", 20, 30).Find(&users)
```
Kalau kamu mengisi primary key (ID) di struct user, maka .Where() tidak akan override, tapi malah jadi tambahan kondisi. Contoh:

```go
user := User{ID: 10}
db.Where("id = ?", 20).First(&user)
// Query jadi: WHERE id = 10 AND id = 20
// Tidak akan ketemu (karena id tidak bisa 10 dan 20 sekaligus)
```
### 5. Struct & Map Conditions

#### 1. Struct
```go
db.Where(&User{Name: "jinzhu", Age: 20}).First(&user)
// SELECT * FROM users WHERE name = 'jinzhu' AND age = 20
```
#### 2. Map
```go
db.Where(map[string]interface{}{"name": "jinzhu", "age": 20}).Find(&users)
// SELECT * FROM users WHERE name = 'jinzhu' AND age = 20
```
#### 3. Slice of ID
```go
db.Where([]int64{20, 21, 22}).Find(&users)

// SELECT * FROM users WHERE id IN (20, 21, 22)
Kalau pakai struct, field kosong seperti 0, "", false tidak dianggap sebagai kondisi.

db.Where(&User{Name: "jinzhu", Age: 0}).Find(&users)

// SELECT * FROM users WHERE name = "jinzhu";  (Age = 0 tidak dipakai)
```
### 6. Specify Struct Fields
```go
db.Where(&User{Name: "jinzhu"}, "name", "Age").Find(&users)

// SELECT * FROM users WHERE name = "jinzhu" AND age = 0
db.Where(&User{Name: "jinzhu"}, "Age").Find(&users)

// SELECT * FROM users WHERE age = 0
```
### 7. Inline Condition (kondisi langsung dalam fungsi Find/First)

```go
db.First(&user, "id = ?", "abc-uuid")
// SELECT * FROM users WHERE id = 'abc-uuid'

db.Find(&users, "name <> ? AND age > ?", "jinzhu", 20)
// SELECT * FROM users WHERE name <> 'jinzhu' AND age > 20

db.Find(&users, User{Age: 20})
// SELECT * FROM users WHERE age = 20

db.Find(&users, map[string]interface{}{"age": 20})
// SELECT * FROM users WHERE age = 20
```
### 8. Not Condition (kondisi pengecualian)

```go
// NOT string
db.Not("name = ?", "jinzhu").First(&user)
// SELECT * FROM users WHERE NOT name = 'jinzhu' LIMIT 1

// NOT IN map
db.Not(map[string]interface{}{"name": []string{"a", "b"}}).Find(&users)
// SELECT * FROM users WHERE name NOT IN ('a','b')

// NOT struct
db.Not(User{Name: "jinzhu", Age: 18}).First(&user)
// SELECT * FROM users WHERE name <> 'jinzhu' AND age <> 18 LIMIT 1

// NOT ID
db.Not([]int64{1, 2, 3}).First(&user)
// SELECT * FROM users WHERE id NOT IN (1,2,3) LIMIT 1
```
### 9. Or Condition

```go
db.Where("role = ?", "admin").Or("role = ?", "super_admin").Find(&users)
// SELECT * FROM users WHERE role = 'admin' OR role = 'super_admin'

db.Where("name = 'jinzhu'").Or(User{Name: "jinzhu 2", Age: 18}).Find(&users)
// SELECT * FROM users WHERE name = 'jinzhu' OR (name = 'jinzhu 2' AND age = 18)

db.Where("name = 'jinzhu'").Or(map[string]interface{}{"name": "jinzhu 2", "age": 18}).Find(&users)
// SELECT * FROM users WHERE name = 'jinzhu' OR (name = 'jinzhu 2' AND age = 18)
```
### 10. Selecting Specific Fields

```go
db.Select("name", "age").Find(&users)
// SELECT name, age FROM users;

db.Select([]string{"name", "age"}).Find(&users)
// SELECT name, age FROM users;

db.Table("users").Select("COALESCE(age,?)", 42).Rows()
// SELECT COALESCE(age,'42') FROM users;
```
### 11. Order

```
db.Order("age desc, name").Find(&users)
// SELECT * FROM users ORDER BY age desc, name;


// Multiple orders
db.Order("age desc").Order("name").Find(&users)
// SELECT * FROM users ORDER BY age desc, name;

db.Clauses(clause.OrderBy{
  Expression: clause.Expr{SQL: "FIELD(id,?)", Vars: []interface{}{[]int{1, 2, 3}}, WithoutParentheses: true},
}).Find(&User{})
// SELECT * FROM users ORDER BY FIELD(id,1,2,3)
```
### 12. Limit & Offset

**Limit** menentukan jumlah maksimum data yang akan diambil.

**Offset** menentukan jumlah data yang akan dilewati sebelum mulai mengambil data.

```go
db.Limit(3).Find(&users)
// SELECT * FROM users LIMIT 3;

// Cancel limit condition with -1
db.Limit(10).Find(&users1).Limit(-1).Find(&users2)
// SELECT * FROM users LIMIT 10; (users1)
// SELECT * FROM users; (users2)

db.Offset(3).Find(&users)
// SELECT * FROM users OFFSET 3;

db.Limit(10).Offset(5).Find(&users)
// SELECT * FROM users OFFSET 5 LIMIT 10;

// Cancel offset condition with -1
db.Offset(10).Find(&users1).Offset(-1).Find(&users2)
// SELECT * FROM users OFFSET 10; (users1)
// SELECT * FROM users; (users2)
```
### 13. Group By & Having

```go
type result struct {
  Date  time.Time
  Total int
}
db.Model(&User{}).Select("name, sum(age) as total").Where("name LIKE ?", "group%").Group("name").First(&result)
// SELECT name, sum(age) as total FROM `users` WHERE name LIKE "group%" GROUP BY `name` LIMIT 1

db.Model(&User{}).Select("name, sum(age) as total").Group("name").Having("name = ?", "group").Find(&result)
// SELECT name, sum(age) as total FROM `users` GROUP BY `name` HAVING name = "group"

rows, err := db.Table("orders").Select("date(created_at) as date, sum(amount) as total").Group("date(created_at)").Rows()
defer rows.Close()
for rows.Next() {
  ...
}

rows, err := db.Table("orders").Select("date(created_at) as date, sum(amount) as total").Group("date(created_at)").Having("sum(amount) > ?", 100).Rows()
defer rows.Close()
for rows.Next() {
  ...
}

type Result struct {
  Date  time.Time
  Total int64
}
db.Table("orders").Select("date(created_at) as date, sum(amount) as total").Group("date(created_at)").Having("sum(amount) > ?", 100).Scan(&results)
```
### 14. Distinct
```go
db.Distinct("name", "age").Order("name, age desc").Find(&results)
```
### 15. Join

```go
type result struct {
  Name  string
  Email string
}

db.Model(&User{}).Select("users.name, emails.email").Joins("left join emails on emails.user_id = users.id").Scan(&result{})
// SELECT users.name, emails.email FROM `users` left join emails on emails.user_id = users.id

rows, err := db.Table("users").Select("users.name, emails.email").Joins("left join emails on emails.user_id = users.id").Rows()
for rows.Next() {
  ...
}

db.Table("users").Select("users.name, emails.email").Joins("left join emails on emails.user_id = users.id").Scan(&results)

// multiple joins with parameter
db.Joins("JOIN emails ON emails.user_id = users.id AND emails.email = ?", "jinzhu@example.org").Joins("JOIN credit_cards ON credit_cards.user_id = users.id").Where("credit_cards.number = ?", "411111111111").Find(&user)
```
### 16. Scan

```go
type Result struct {
  Name string
  Age  int
}

var result Result
db.Table("users").Select("name", "age").Where("name = ?", "Antonio").Scan(&result)

// Raw SQL
db.Raw("SELECT name, age FROM users WHERE name = ?", "Antonio").Scan(&result)
```
## C.UPDATE

### 1. Save All Data

#### 1. Traditional API

```go
db.First(&user)

user.Name = "jinzhu 2"
user.Age = 100
db.Save(&user)
// UPDATE users SET name='jinzhu 2', age=100, birthday='2016-01-01', updated_at = '2013-11-17 21:34:10' WHERE id=111;
```
Save is an upsert function:

If the value contains no primary key, it performs Create

If the value has a primary key, it first executes Update (all fields, by Select(*)).

If rows affected = 0 after Update, it automatically falls back to Create.

### 2. Update SIngle Column

#### 1. Generic API

```go
ctx := context.Background()
// Update with conditions
err := gorm.G[User](db).Where("active = ?", true).Update(ctx, "name", "hello")
// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE active=true;

// Update with ID condition
err := gorm.G[User](db).Where("id = ?", 111).Update(ctx, "name", "hello")
// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE id=111;

// Update with multiple conditions
err := gorm.G[User](db).Where("id = ? AND active = ?", 111, true).Update(ctx, "name", "hello")
// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE id=111 AND active=true;
```
#### 2. Traditional API

```go
// Update with conditions
db.Model(&User{}).Where("active = ?", true).Update("name", "hello")
// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE active=true;

// User's ID is `111`:
db.Model(&user).Update("name", "hello")
// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE id=111;

// Update with conditions and model value
db.Model(&user).Where("active = ?", true).Update("name", "hello")
// UPDATE users SET name='hello', updated_at='2013-11-17 21:34:10' WHERE id=111 AND active=true;
```
### 3. Update Multiple Column

#### 1. Generic API

```go
ctx := context.Background()

// Update attributes with `struct`, will only update non-zero fields
err := gorm.G[User](db).Where("id = ?", 111).Updates(ctx, User{Name: "hello", Age: 18, Active: false})
// UPDATE users SET name='hello', age=18, updated_at = '2013-11-17 21:34:10' WHERE id = 111;

// Update attributes with `map`
err := gorm.G[User](db).Where("id = ?", 111).Updates(ctx, map[string]interface{}{"name": "hello", "age": 18, "active": false})
// UPDATE users SET name='hello', age=18, active=false, updated_at='2013-11-17 21:34:10' WHERE id=111;
```
#### 2. Traditional API

```go
// Update attributes with `struct`, will only update non-zero fields
db.Model(&user).Updates(User{Name: "hello", Age: 18, Active: false})
// UPDATE users SET name='hello', age=18, updated_at = '2013-11-17 21:34:10' WHERE id = 111;

// Update attributes with `map`
db.Model(&user).Updates(map[string]interface{}{"name": "hello", "age": 18, "active": false})
// UPDATE users SET name='hello', age=18, active=false, updated_at='2013-11-17 21:34:10' WHERE id=111;
```
### 4. Update Selected Field

#### 1. Generic API

```go
ctx := context.Background()

// Select with Map
err := gorm.G[User](db).Where("id = ?", 111).Select("name").Updates(ctx, map[string]interface{}{"name": "hello", "age": 18, "active": false})
// UPDATE users SET name='hello' WHERE id=111;

err := gorm.G[User](db).Where("id = ?", 111).Omit("name").Updates(ctx, map[string]interface{}{"name": "hello", "age": 18, "active": false})
// UPDATE users SET age=18, active=false, updated_at='2013-11-17 21:34:10' WHERE id=111;

// Select with Struct (select zero value fields)
err := gorm.G[User](db).Where("id = ?", 111).Select("Name", "Age").Updates(ctx, User{Name: "new_name", Age: 0})
// UPDATE users SET name='new_name', age=0 WHERE id=111;

// Select all fields (select all fields include zero value fields)
err := gorm.G[User](db).Where("id = ?", 111).Select("*").Updates(ctx, User{Name: "jinzhu", Role: "admin", Age: 0})

// Select all fields but omit Role (select all fields include zero value fields)
err := gorm.G[User](db).Where("id = ?", 111).Select("*").Omit("Role").Updates(ctx, User{Name: "jinzhu", Role: "admin", Age: 0})
```
#### 2. Traditional API

```go
// Select with Map
// User's ID is `111`:
db.Model(&user).Select("name").Updates(map[string]interface{}{"name": "hello", "age": 18, "active": false})
// UPDATE users SET name='hello' WHERE id=111;

db.Model(&user).Omit("name").Updates(map[string]interface{}{"name": "hello", "age": 18, "active": false})
// UPDATE users SET age=18, active=false, updated_at='2013-11-17 21:34:10' WHERE id=111;

// Select with Struct (select zero value fields)
db.Model(&user).Select("Name", "Age").Updates(User{Name: "new_name", Age: 0})
// UPDATE users SET name='new_name', age=0 WHERE id=111;

// Select all fields (select all fields include zero value fields)
db.Model(&user).Select("*").Updates(User{Name: "jinzhu", Role: "admin", Age: 0})

// Select all fields but omit Role (select all fields include zero value fields)
db.Model(&user).Select("*").Omit("Role").Updates(User{Name: "jinzhu", Role: "admin", Age: 0})
```
### 5. Update Hooks

```go
func (u *User) BeforeUpdate(tx *gorm.DB) (err error) {
 if u.Role == "admin" {
   return errors.New("admin user not allowed to update")
 }
 return
}
```
### 6. Batch Update

```go
// Update with struct
db.Model(User{}).Where("role = ?", "admin").Updates(User{Name: "hello", Age: 18})
// UPDATE users SET name='hello', age=18 WHERE role = 'admin';

// Update with map
db.Table("users").Where("id IN ?", []int{10, 11}).Updates(map[string]interface{}{"name": "hello", "age": 18})
// UPDATE users SET name='hello', age=18 WHERE id IN (10, 11);
```
### 7. Block Global Update

```go
db.Model(&User{}).Update("name", "jinzhu").Error // gorm.ErrMissingWhereClause

db.Model(&User{}).Where("1 = 1").Update("name", "jinzhu")
// UPDATE users SET `name` = "jinzhu" WHERE 1=1

db.Exec("UPDATE users SET name = ?", "jinzhu")
// UPDATE users SET name = "jinzhu"

db.Session(&gorm.Session{AllowGlobalUpdate: true}).Model(&User{}).Update("name", "jinzhu")
// UPDATE users SET `name` = "jinzhu"
```
### 8. Update Record Count

```go
// Get updated records count with `RowsAffected`
result := db.Model(User{}).Where("role = ?", "admin").Updates(User{Name: "hello", Age: 18})
// UPDATE users SET name='hello', age=18 WHERE role = 'admin';

result.RowsAffected // returns updated records count
result.Error        // returns updating error
```
```
ctx := context.Background()

// Delete by ID
err := gorm.G[Email](db).Where("id = ?", 10).Delete(ctx)
// DELETE from emails where id = 10;

// Delete with additional conditions
err := gorm.G[Email](db).Where("id = ? AND name = ?", 10, "jinzhu").Delete(ctx)
// DELETE from emails where id = 10 AND name = "jinzhu";
```
## D.DELETE

### 1. Delete Record

#### 1. Generic API

```go
ctx := context.Background()

// Delete by ID
err := gorm.G[Email](db).Where("id = ?", 10).Delete(ctx)
// DELETE from emails where id = 10;

// Delete with additional conditions
err := gorm.G[Email](db).Where("id = ? AND name = ?", 10, "jinzhu").Delete(ctx)
// DELETE from emails where id = 10 AND name = "jinzhu";
```
#### 2. Traditional API

```go
// Email's ID is `10`
db.Delete(&email)
// DELETE from emails where id = 10;

// Delete with additional conditions
db.Where("name = ?", "jinzhu").Delete(&email)
// DELETE from emails where id = 10 AND name = "jinzhu";
```
### 2. Delete With Primary Key

```go
db.Delete(&User{}, 10)
// DELETE FROM users WHERE id = 10;

db.Delete(&User{}, "10")
// DELETE FROM users WHERE id = 10;

db.Delete(&users, []int{1,2,3})
// DELETE FROM users WHERE id IN (1,2,3);
```
### 3. Delete Hooks

```go
func (u *User) BeforeDelete(tx *gorm.DB) (err error) {
 if u.Role == "admin" {
   return errors.New("admin user not allowed to delete")
 }
 return
}
```
### 4. Batch Delete

#### 1. Generic API


```go
ctx := context.Background()

// Batch delete with conditions
err := gorm.G[Email](db).Where("email LIKE ?", "%jinzhu%").Delete(ctx)
// DELETE from emails where email LIKE "%jinzhu%";
```
#### 2. Traditional API

```go
db.Where("email LIKE ?", "%jinzhu%").Delete(&Email{})
// DELETE from emails where email LIKE "%jinzhu%";

db.Delete(&Email{}, "email LIKE ?", "%jinzhu%")
// DELETE from emails where email LIKE "%jinzhu%";
```

**ATAU**


```go
var users = []User{{ID: 1}, {ID: 2}, {ID: 3}}
db.Delete(&users)
// DELETE FROM users WHERE id IN (1,2,3);

db.Delete(&users, "name LIKE ?", "%jinzhu%")
// DELETE FROM users WHERE name LIKE "%jinzhu%" AND id IN (1,2,3);
```
### 5. Block Global Delete

#### 1. Generic API

```go
ctx := context.Background()
// These will return error
err := gorm.G[User](db).Delete(ctx) // gorm.ErrMissingWhereClause
// These will work
err := gorm.G[User](db).Where("1 = 1").Delete(ctx)
// DELETE FROM `users` WHERE 1=1
```
#### 2. Traditional API

```go
db.Delete(&User{}).Error // gorm.ErrMissingWhereClause
db.Delete(&[]User{{Name: "jinzhu1"}, {Name: "jinzhu2"}}).Error // gorm.ErrMissingWhereClause
db.Where("1 = 1").Delete(&User{})
// DELETE FROM `users` WHERE 1=1
db.Exec("DELETE FROM users")
// DELETE FROM users
db.Session(&gorm.Session{AllowGlobalUpdate: true}).Delete(&User{})
// DELETE FROM users
```
### 6. Returning Data From Deleted Rows

```go
// return all columns
var users []User
DB.Clauses(clause.Returning{}).Where("role = ?", "admin").Delete(&users)
// DELETE FROM `users` WHERE role = "admin" RETURNING *
// users => []User{{ID: 1, Name: "jinzhu", Role: "admin", Salary: 100}, {ID: 2, Name: "jinzhu.2", Role: "admin", Salary: 1000}}

// return specified columns
DB.Clauses(clause.Returning{Columns: []clause.Column{{Name: "name"}, {Name: "salary"}}}).Where("role = ?", "admin").Delete(&users)
// DELETE FROM `users` WHERE role = "admin" RETURNING `name`, `salary`
// users => []User{{ID: 0, Name: "jinzhu", Role: "", Salary: 100}, {ID: 0, Name: "jinzhu.2", Role: "", Salary: 1000}}
```
### 7. Soft Delete

**	**Sempat disinggung pada pembahasa model yakni di gorm.Model

#### 1. Find Soft Deleted Records

```go
db.Unscoped().Where("age = 20").Find(&users)
// SELECT * FROM users WHERE age = 20;
```
#### 2. Delete Permanently

```go
db.Unscoped().Delete(&order)
// DELETE FROM orders WHERE id=10;
```

# 5.6 Assosiasi (has one, has many, many to many)

## 5.6.1 Has One

Asosiasi Has One menetapkan hubungan satu-ke-satu dengan model lain, tetapi dengan semantik (dan konsekuensi) yang sedikit berbeda. Asosiasi ini menunjukkan bahwa setiap instance dari suatu model memiliki atau menguasai satu instance dari model lain.

Contoh: jika aplikasi kamu memiliki entitas *User* dan *CreditCard*, dan setiap pengguna hanya bisa memiliki satu kartu kredit.

### 1. Declaration

```go
// User has one CreditCard, UserID is the foreign key
type User struct {
 gorm.Model
 CreditCard CreditCard
}

type CreditCard struct {
 gorm.Model
 Number string
 UserID uint
}
```
### 2. Retrieve

```go
// Retrieve user list with eager loading credit card
func GetAll(db *gorm.DB) ([]User, error) {
 var users []User
 err := db.Model(&User{}).Preload("CreditCard").Find(&users).Error
 return users, err
}
```
### 3. Menimpa Foreign Key

Untuk hubungan has one, kolom foreign key harus ada, dan entitas pemilik akan menyimpan primary key dari model yang dimilikinya ke dalam kolom ini.

Nama kolom tersebut biasanya dihasilkan dari **tipe model has one** ditambah dengan primary key-nya, misalnya pada contoh di atas menjadi UserID.

Ketika kamu memberikan kartu kredit ke pengguna, maka ID dari pengguna akan disimpan ke kolom UserID.

Jika kamu ingin menggunakan kolom lain sebagai foreign key, kamu bisa mengubahnya dengan tag foreignKey, contohnya:

```go
type User struct {
 gorm.Model
 CreditCard CreditCard `gorm:"foreignKey:UserName"`
 // use UserName as foreign key
}

type CreditCard struct {
 gorm.Model
 Number   string
 UserName string
}
```
### 4. Menimpa Referensi

Secara default, entitas yang dimiliki akan menyimpan primary key dari model yang memilikinya ke dalam foreign key. Kamu bisa mengubahnya agar menyimpan nilai dari kolom lain, seperti menggunakan Name pada contoh berikut:

```go
type User struct {
 gorm.Model
 Name       string     `gorm:"index"`
 CreditCard CreditCard `gorm:"foreignKey:UserName;references:Name"`
}

type CreditCard struct {
 gorm.Model
 Number   string
 UserName string
}
```
### 5. FOREIGN KEY Constrain

Kamu bisa mengatur batasan **OnUpdate** dan **OnDelete** menggunakan tag constraint. Ini akan diterapkan saat melakukan migrasi dengan GORM, contohnya:

```go
type User struct {
  gorm.Model
  CreditCard CreditCard `gorm:"constraint:OnUpdate:CASCADE,OnDelete:SET NULL;"`
}

type CreditCard struct {
  gorm.Model
  Number string
  UserID uint
}
```
## 5.6.2. Has Many

Has Many adalah asosiasi yang menetapkan hubungan satu-ke-banyak dengan model lain. Berbeda dengan Has One, pemiliknya bisa memiliki nol atau banyak instance dari model terkait. Misalnya, jika aplikasi Anda memiliki entitas *User* dan *CreditCard*, dan setiap *User* bisa memiliki banyak *CreditCard*.

### 1. Declare

```go
// User has many CreditCards, UserID is the foreign key
type User struct {
  gorm.Model
  CreditCards []CreditCard
}
type CreditCard struct {
  gorm.Model
  Number string
  UserID uint
}
```
### 2. Retrieve

```go
// Retrieve user list with eager loading credit cards
func GetAll(db *gorm.DB) ([]User, error) {
   var users []User
   err := db.Model(&User{}).Preload("CreditCards").Find(&users).Error
   return users, err
}
```
### 3. Override Foreign Key

Untuk mendefinisikan hubungan **has many**, sebuah *foreign key* harus ada. Secara default, nama *foreign key* adalah gabungan dari nama tipe pemilik dan nama primary key-nya. Sebagai contoh, untuk mendefinisikan model yang *belongs to* User, maka foreign key-nya adalah UserID.

Jika ingin menggunakan field lain sebagai *foreign key*, Anda bisa menyesuaikannya dengan tag foreignKey, contohnya:

```go
type User struct {
 gorm.Model
 CreditCards []CreditCard `gorm:"foreignKey:UserRefer"`
}

type CreditCard struct {
 gorm.Model
 Number    string
 UserRefer uint
}
```
### 4. Override References

Secara default, GORM menggunakan primary key dari pemilik sebagai nilai dari foreign key. Pada contoh di atas, GORM akan menyimpan User.ID ke field UserID milik CreditCard.

Namun, Anda bisa menggantinya dengan tag references, contohnya:

```go
type User struct {
  gorm.Model
  MemberNumber string
  CreditCards  []CreditCard `gorm:"foreignKey:UserNumber;references:MemberNumber"`
}

type CreditCard struct {
  gorm.Model
  Number 	string
  UserNumber string
}
```
### 5. FOREIGN KEY Constrain

```go
type User struct {
  gorm.Model
  CreditCards []CreditCard `gorm:"constraint:OnUpdate:CASCADE,OnDelete:SET NULL;"`
}

type CreditCard struct {
  gorm.Model
  Number string
  UserID uint
}
```
## 5.6.3 Many2Many

Relasi **many to many** (banyak ke banyak) menambahkan *join table* (tabel penghubung) antara dua model.

Contoh: jika aplikasi kamu memiliki users dan languages, di mana satu user bisa berbicara banyak bahasa, dan satu bahasa bisa digunakan oleh banyak user:

```go
// User memiliki banyak Language melalui tabel user_languages
type User struct {
  gorm.Model
  Languages []Language `gorm:"many2many:user_languages;"`
}

type Language struct {
  gorm.Model
  Name string
}
```
Saat menggunakan AutoMigrate, GORM akan secara otomatis membuat tabel user_languages sebagai *join table*.

### 1. Back_Reference Declare

```go
type User struct {
  gorm.Model
  Languages []*Language `gorm:"many2many:user_languages;"`
}

type Language struct {
  gorm.Model
  Name  string
  Users []*User `gorm:"many2many:user_languages;"`
}
```
### 2. Back_Reference Retrieve

```go
// Retrieve user list with eager loading languages
func GetAllUsers(db *gorm.DB) ([]User, error) {
 var users []User
 err := db.Model(&User{}).Preload("Languages").Find(&users).Error
 return users, err
}

// Retrieve language list with eager loading users
func GetAllLanguages(db *gorm.DB) ([]Language, error) {
 var languages []Language
 err := db.Model(&Language{}).Preload("Users").Find(&languages).Error
 return languages, err
}
```
### 3. Override Foreign Key

```go
type User struct {
  gorm.Model
  Profiles []Profile `gorm:"many2many:user_profiles;foreignKey:Refer;joinForeignKey:UserReferID;References:UserRefer;joinReferences:ProfileRefer"`
  Refer	uint  	`gorm:"index:,unique"`
}

type Profile struct {
  gorm.Model
  Name  	string
  UserRefer uint `gorm:"index:,unique"`
}
```
### 4. Self-Referential

```go
type User struct {
  gorm.Model
  Friends []*User `gorm:"many2many:user_friends"`
}
```
### 5. FOREIGN KEY Constrain

```go
type User struct {
  gorm.Model
  Languages []Language `gorm:"many2many:user_speaks;"`
}

type Language struct {
  Code string `gorm:"primaryKey"`
  Name string
}
```
### 6. Composite Foreign Key

Jika kamu menggunakan **primary key gabungan** (lebih dari satu kolom), GORM akan secara otomatis membuat foreign key gabungan. Contoh:

```go
type Tag struct {
  ID 	uint   `gorm:"primaryKey"`
  Locale string `gorm:"primaryKey"`
  Value  string
}

type Blog struct {
  ID     	uint   `gorm:"primaryKey"`
  Locale 	string `gorm:"primaryKey"`
  Subject	string
  Body   	string
  Tags   	[]Tag `gorm:"many2many:blog_tags;"`
  LocaleTags []Tag `gorm:"many2many:locale_blog_tags;ForeignKey:id,locale;References:id"`
  SharedTags []Tag `gorm:"many2many:shared_blog_tags;ForeignKey:id;References:id"`
}
```
# 5.7 Migrate

## 5.7.1 Auto Migration

AutoMigrate akan membuat tabel, foreign key yang hilang, constraints, kolom, dan index. Ini akan mengubah tipe kolom yang sudah ada jika ukuran atau presisinya berubah, atau jika berubah dari non-nullable menjadi nullable. TIDAK akan menghapus kolom yang tidak digunakan untuk melindungi data kamu.

```go
db.AutoMigrate(&User{})

db.AutoMigrate(&User{}, &Product{}, &Order{})

// Add table suffix when creating tables
db.Set("gorm:table_options", "ENGINE=InnoDB").AutoMigrate(&User{})
```
AutoMigrate akan membuat foreign key constraint secara otomatis. Kamu bisa menonaktifkan fitur ini saat inisialisasi:

```go
db, err := gorm.Open(sqlite.Open("gorm.db"), &gorm.Config{
 DisableForeignKeyConstraintWhenMigrating: true,
})
```
## 5.7.2 Migrator Interface

GORM menyediakan **interface migrator**, yang berisi API terpadu untuk setiap jenis database, yang bisa digunakan untuk membuat migrasi lintas-database, contohnya: SQLite tidak mendukung ALTER COLUMN, DROP COLUMN. GORM akan membuat tabel baru, menyalin data, menghapus tabel lama, lalu mengganti nama tabel baru. MySQL juga tidak mendukung rename kolom/index pada beberapa versi, GORM akan menyesuaikan perintah SQL sesuai versi MySQL.

```go
type Migrator interface {
 // AutoMigrate
 AutoMigrate(dst ...interface{}) error

 // Database
 CurrentDatabase() string
 FullDataTypeOf(*schema.Field) clause.Expr

 // Tables
 CreateTable(dst ...interface{}) error
 DropTable(dst ...interface{}) error
 HasTable(dst interface{}) bool
 RenameTable(oldName, newName interface{}) error
 GetTables() (tableList []string, err error)

 // Columns
 AddColumn(dst interface{}, field string) error
 DropColumn(dst interface{}, field string) error
 AlterColumn(dst interface{}, field string) error
 MigrateColumn(dst interface{}, field *schema.Field, columnType ColumnType) error
 HasColumn(dst interface{}, field string) bool
 RenameColumn(dst interface{}, oldName, field string) error
 ColumnTypes(dst interface{}) ([]ColumnType, error)

 // Views
 CreateView(name string, option ViewOption) error
 DropView(name string) error

 // Constraints
 CreateConstraint(dst interface{}, name string) error
 DropConstraint(dst interface{}, name string) error
 HasConstraint(dst interface{}, name string) bool

 // Indexes
 CreateIndex(dst interface{}, name string) error
 DropIndex(dst interface{}, name string) error
 HasIndex(dst interface{}, name string) bool
 RenameIndex(dst interface{}, oldName, newName string) error
}
```
## 5.7.3 CurrentDatabase

Mengembalikan nama database yang sedang digunakan:

```go
db.Migrator().CurrentDatabase()
```
## 5.7.4 Table

```go
// Membuat tabel untuk User
db.Migrator().CreateTable(&User{})

// Tambahkan opsi ENGINE
db.Set("gorm:table_options", "ENGINE=InnoDB").Migrator().CreateTable(&User{})

// Cek apakah tabel ada
db.Migrator().HasTable(&User{})
db.Migrator().HasTable("users")

// Hapus tabel jika ada
db.Migrator().DropTable(&User{})
db.Migrator().DropTable("users")

// Ganti nama tabel lama ke yang baru
db.Migrator().RenameTable(&User{}, &UserInfo{})
db.Migrator().RenameTable("users", "user_infos")
```
## 5.7.5 Columns

```go
type User struct {
 Name string
}

// Add name field
db.Migrator().AddColumn(&User{}, "Name")
// Drop name field
db.Migrator().DropColumn(&User{}, "Name")
// Alter name field
db.Migrator().AlterColumn(&User{}, "Name")
// Check column exists
db.Migrator().HasColumn(&User{}, "Name")

type User struct {
 Name    string
 NewName string
}

// Rename column to new name
db.Migrator().RenameColumn(&User{}, "Name", "NewName")
db.Migrator().RenameColumn(&User{}, "name", "new_name")

// ColumnTypes
db.Migrator().ColumnTypes(&User{}) ([]gorm.ColumnType, error)

type ColumnType interface {
 Name() string
 DatabaseTypeName() string                 // varchar
 ColumnType() (columnType string, ok bool) // varchar(64)
 PrimaryKey() (isPrimaryKey bool, ok bool)
 AutoIncrement() (isAutoIncrement bool, ok bool)
 Length() (length int64, ok bool)
 DecimalSize() (precision int64, scale int64, ok bool)
 Nullable() (nullable bool, ok bool)
 Unique() (unique bool, ok bool)
 ScanType() reflect.Type
 Comment() (value string, ok bool)
 DefaultValue() (value string, ok bool)
}
```
Ada juga ColumnType yang menyediakan informasi seperti Nama kolom (Name), Tipe data (DatabaseTypeName), Panjang (Length), Nullable, Unique, DefaultValue, dll.

```go
db.Migrator().ColumnTypes(&User{}) ([]gorm.ColumnType, error)
```
## 5.7.6 Views

SQLite belum mendukung opsi Replace pada ViewOption

```go
query := db.Model(&User{}).Where("age > ?", 20)

// Create View
db.Migrator().CreateView("users_pets", gorm.ViewOption{Query: query})
// CREATE VIEW `users_view` AS SELECT * FROM `users` WHERE age > 20

// Create or Replace View
db.Migrator().CreateView("users_pets", gorm.ViewOption{Query: query, Replace: true})
// CREATE OR REPLACE VIEW `users_pets` AS SELECT * FROM `users` WHERE age > 20

// Create View With Check Option
db.Migrator().CreateView("users_pets", gorm.ViewOption{Query: query, CheckOption: "WITH CHECK OPTION"})
// CREATE VIEW `users_pets` AS SELECT * FROM `users` WHERE age > 20 WITH CHECK OPTION

// Drop View
db.Migrator().DropView("users_pets")
// DROP VIEW IF EXISTS "users_pets"
```
## 5.7.7 Constrain

```go
type UserIndex struct {
 Name  string `gorm:"check:name_checker,name <> 'jinzhu'"`
}

// Create constraint
db.Migrator().CreateConstraint(&User{}, "name_checker")

// Drop constraint
db.Migrator().DropConstraint(&User{}, "name_checker")

// Check constraint exists
db.Migrator().HasConstraint(&User{}, "name_checker")
```
Buat FOREIGN KEY untuk relasi

```go
type User struct {
 gorm.Model
 CreditCards []CreditCard
}

type CreditCard struct {
 gorm.Model
 Number string
 UserID uint
}

// create database foreign key for user & credit_cards
db.Migrator().CreateConstraint(&User{}, "CreditCards")
db.Migrator().CreateConstraint(&User{}, "fk_users_credit_cards")
// ALTER TABLE `credit_cards` ADD CONSTRAINT `fk_users_credit_cards` FOREIGN KEY (`user_id`) REFERENCES `users`(`id`)

// check database foreign key for user & credit_cards exists or not
db.Migrator().HasConstraint(&User{}, "CreditCards")
db.Migrator().HasConstraint(&User{}, "fk_users_credit_cards")

// drop database foreign key for user & credit_cards
db.Migrator().DropConstraint(&User{}, "CreditCards")
db.Migrator().DropConstraint(&User{}, "fk_users_credit_cards")
```
## 5.7.8 Indexes

```go
type User struct {
 gorm.Model
 Name string `gorm:"size:255;index:idx_name,unique"`
}

// Create index for Name field
db.Migrator().CreateIndex(&User{}, "Name")
db.Migrator().CreateIndex(&User{}, "idx_name")

// Drop index for Name field
db.Migrator().DropIndex(&User{}, "Name")
db.Migrator().DropIndex(&User{}, "idx_name")

// Check Index exists
db.Migrator().HasIndex(&User{}, "Name")
db.Migrator().HasIndex(&User{}, "idx_name")

type User struct {
 gorm.Model
 Name  string `gorm:"size:255;index:idx_name,unique"`
 Name2 string `gorm:"size:255;index:idx_name_2,unique"`
}
// Rename index name
db.Migrator().RenameIndex(&User{}, "Name", "Name2")
db.Migrator().RenameIndex(&User{}, "idx_name", "idx_name_2")
```
