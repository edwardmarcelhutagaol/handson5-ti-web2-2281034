# Spring MVC Lab — Week 4

Latihan WEB-202: MVC Pattern, @Controller, Model & Thymeleaf.

## Menjalankan Aplikasi

### Opsi 1: IDE (IntelliJ IDEA / Eclipse / VS Code)
1. Buka folder proyek di IDE.
2. Tunggu Gradle/IDE mengimpor dependency.
3. Jalankan class `com.example.springmvclab.SpringMvcLabApplication` (Run).

### Opsi 2: Gradle Wrapper (setelah wrapper ada)
Jika Anda punya Gradle terpasang, generate wrapper dulu:
```bash
gradle wrapper --gradle-version 8.5
```
Lalu jalankan:
```bash
# Windows
gradlew.bat bootRun

# Linux/macOS
./gradlew bootRun
```

### Opsi 3: Unduh project dari start.spring.io
Buat project baru di https://start.spring.io dengan dependency **Spring Web** dan **Thymeleaf**, lalu salin isi folder `src` dari proyek ini ke project tersebut.

---

Setelah aplikasi berjalan, buka: **http://localhost:8080/**

| URL | Keterangan |
|-----|------------|
| http://localhost:8080/ | Home |
| http://localhost:8080/products | Daftar produk |
| http://localhost:8080/products/1 | Detail produk |
| http://localhost:8080/products/category/Elektronik | Filter kategori |
| http://localhost:8080/products/search?keyword=laptop | Pencarian |

## Struktur Proyek

- `model/Product.java` — Data class (POJO)
- `service/ProductService.java` — Layer layanan (data dummy)
- `controller/HomeController.java`, `ProductController.java` — @Controller + Model
- `templates/` — Thymeleaf: home.html, product/list.html, product/detail.html
