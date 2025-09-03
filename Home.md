# # Modul *Schematics BST Advance* 2025

# Daftar Isi

### [Modul 1: Pengenalan Konsep Backend](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend)
- [1.1 Definisi Back-End](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend#11-definisi-back-end)
- [1.2 Jobdesc Back-End Developer](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend#12-jobdesc-back-end-developer)
- [1.3 Komponen Back-End](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend#13-komponen-back-end)
  - [1.3.1 Server](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend#131-server)
  - [1.3.2 API](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend#132-api)
  - [1.3.3 Database](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-1:-Pengenalan-Konsep-Backend#133-database)

### [Modul 2: Pengenalan Bahasa Golang](https://github.com/Schematics-BST/BootcampAdvance2025/wiki/Modul-2:-Pengenalan-bahasa-Golang)
- [2.1 Go Modules](#21-go-modules)  
   - [2.1.1 Pengertian](#211-pengertian)  
   - [2.1.2 Inisialisasi Module/Project Dengan Go Module](#212-inisialisasi-moduleproject-dengan-go-module)  

- [2.2 Go Command](#22-go-command)  
   - [2.2.1 go mod](#221-go-mod)  
   - [2.2.2 go run](#222-go-run)  
   - [2.2.3 go get](#223-go-get)  

- [2.3 Go Routines](#23-go-routines)  

- [2.4 Struktur Umum Folder Proyek](#24-struktur-umum-folder-proyek)  
   - MVC  
      - [2.4.A.1 Controller](#24a1-controller)  
      - [2.4.A.2 Models](#24a2-models)  
      - [2.4.A.3 Routes](#24a3-routes)  
      - [2.4.A.4 Database](#24a4-database)  
      - [2.4.A.5 DTO](#24a5-dto)  
      - [2.4.A.6 Middleware](#24a6-middleware)  
   - Common Folder Structures in Go  
      - Flat Structure  
      - Layered Structure  
      - Domain-Driven Design (DDD)  
      - Clean Architecture  
      - Modular Structure  

- [2.5 Variable](#25-variable)  
   - [2.5.1 Deklarasi Variabel Beserta Tipe Data](#251-deklarasi-variabel-beserta-tipe-data)  
   - [2.5.2 Deklarasi Variabel Menggunakan Keyword var](#252-deklarasi-variabel-menggunakan-keyword-var)   
   - [2.5.3 Deklarasi Variabel Tanpa Tipe Data](#253-deklarasi-variabel-tanpa-tipe-data)  
   - [2.5.4 Deklarasi Multi Variabel](#254-deklarasi-multi-variabel)  
   - [2.5.5 Variabel Underscore _](#255-variabel-underscore-)  
   - [2.5.6 Deklarasi Variabel Menggunakan Keyword new](#256-deklarasi-variabel-menggunakan-keyword-new)  
   - [2.5.7 Deklarasi Variabel Menggunakan Keyword make](#257-deklarasi-variabel-menggunakan-keyword-make)  

- [2.6 Tipe Data](#26-tipe-data)  
   - [2.6.1 Tipe Data Numerik Non-Desimal](#261-tipe-data-numerik-non-desimal)  
   - [2.6.2 Tipe Data Numerik Desimal](#262-tipe-data-numerik-desimal)  
   - [2.6.3 Tipe Data bool (Boolean)](#263-tipe-data-bool-boolean)  
   - [2.6.4 Tipe Data string](#264-tipe-data-string)  
   - [2.6.5 Nilai nil & Zero Value](#265-nilai-nil--zero-value)  

- [2.7 Operator](#27-operator)  
   - [2.7.1 Operator Aritmatika](#271-operator-aritmatika)  
   - [2.7.2 Operator Perbandingan](#272-operator-perbandingan)  
   - [2.7.3 Operator Logika](#273-operator-logika)  

- [2.8 Percabangan](#28-percabangan)  
   - [2.8.1 Percabangan Keyword if, else if, & else](#281-percabangan-keyword-if-else-if--else)  
   - [2.8.2 Variabel Temporary Pada if - else](#282-variabel-temporary-pada-if---else)  
   - [2.8.3 Percabangan Keyword switch - case](#283-percabangan-keyword-switch---case)  
   - [2.8.4 Pemanfaatan case Untuk Banyak Kondisi](#284-pemanfaatan-case-untuk-banyak-kondisi)  
   - [2.8.5 Kurung Kurawal Pada Keyword case & default](#285-kurung-kurawal-pada-keyword-case--default)  
   - [2.8.6 Switch Dengan Gaya if - else](#286-switch-dengan-gaya-if---else)  
   - [2.8.7 Penggunaan Keyword fallthrough Dalam switch](#287-penggunaan-keyword-fallthrough-dalam-switch)  
   - [2.8.8 Percabangan Bersarang](#288-percabangan-bersarang)  

- [2.9 Loop](#29-loop)  
   - [2.9.1 Loop Menggunakan Keyword for](#291-loop-menggunakan-keyword-for)  
   - [2.9.2 Keyword for Dengan Argumen Hanya Kondisi](#292-keyword-for-dengan-argumen-hanya-kondisi)  
   - [2.9.3 Penggunaan Keyword for Tanpa Argumen](#293-penggunaan-keyword-for-tanpa-argumen)  
   - [2.9.4 Penggunaan Keyword for - range](#294-penggunaan-keyword-for---range)  
   - [2.9.5 Penggunaan Keyword break & continue](#295-penggunaan-keyword-break--continue)  
   - [2.9.6 Loop Bersarang](#296-loop-bersarang)  
   - [2.9.7 Pemanfaatan Label Dalam Loop](#297-pemanfaatan-label-dalam-loop)  

- [2.10 Fungsi](#210-fungsi)  
    - [2.10.1 Penerapan Fungsi](#2101-penerapan-fungsi)  
    - [2.10.2 Fungsi Dengan Return Value / Nilai Balik](#2102-fungsi-dengan-return-value--nilai-balik)  
    - [2.10.3 Penggunaan Fungsi rand.New()](#2103-penggunaan-fungsi-randnew)  
    - [2.10.4 Import Banyak Package](#2104-import-banyak-package)  
    - [2.10.5 Deklarasi Parameter Bertipe Data Sama](#2105-deklarasi-parameter-bertipe-data-sama)  
    - [2.10.6 Penggunaan Keyword return Untuk Menghentikan Proses Dalam Fungsi](#2106-penggunaan-keyword-return-untuk-menghentikan-proses-dalam-fungsi)  

- [2.11 Pointer](#211-pointer)  
    - [2.11.1 Penerapan Pointer](#2111-penerapan-pointer)  
    - [2.11.2 Efek Perubahan Nilai Pointer](#2112-efek-perubahan-nilai-pointer)  
    - [2.11.3 Parameter Pointer](#2113-parameter-pointer)  

- [2.12 Struct & Interface](#212-struct--interface)    
        **Struct**
      - [2.12.A.1 Deklarasi Struct](#212a1-deklarasi-struct)  
      - [2.12.A.2 Penerapan Struct Untuk Membuat Object](#212a2-penerapan-struct-untuk-membuat-object)  
      - [2.12.A.3 Inisialisasi Object Struct](#212a3-inisialisasi-object-struct)  
      - [2.12.A.4 Variabel Objek Pointer](#212a4-variabel-objek-pointer)  
      - [2.12.A.5 Embedded Struct](#212a5-embedded-struct)  
      - [2.12.A.6 Embedded Struct Dengan Nama Property Yang Sama](#212a6-embedded-struct-dengan-nama-property-yang-sama)  
      - [2.12.A.7 Pengisian Nilai Sub-Struct](#212a7-pengisian-nilai-sub-struct)  
      - [2.12.A.8 Anonymous Struct](#212a8-anonymous-struct)  
      - [2.12.A.9 Kombinasi Slice & Struct](#212a9-kombinasi-slice--struct)  
      - [2.12.A.10 Inisialisasi Slice Anonymous Struct](#212a10-inisialisasi-slice-anonymous-struct)  
      - [2.12.A.11 Deklarasi Anonymous Struct Menggunakan Keyword var](#212a11-deklarasi-anonymous-struct-menggunakan-keyword-var)  
      - [2.12.A.12 Nested struct](#212a12-nested-struct)  
      - [2.12.A.13 Deklarasi Dan Inisialisasi Struct Secara Horizontal](#212a13-deklarasi-dan-inisialisasi-struct-secara-horizontal)  
      - [2.12.A.14 Tag property dalam struct](#212a14-tag-property-dalam-struct)  
      - [2.12.A.15 Type Alias](#212a15-type-alias)  
        **Interface**
      - [2.12.B.1 Penerapan Interface](#212b1-penerapan-interface)  
      - [2.12.B.2 Embedded Interface](#212b2-embedded-interface)  



