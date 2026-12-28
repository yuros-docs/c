---
date: 2026-12-26T09:13:47+07:00
title: "C Fixed-width Integers"
group: "C"
sorts: 3
terms: "programming"
owner: Nasywaa Sabina Bashayeva
description: "Tipe bilangan bulat berukuran tetap dari stdint.h."
---
 
## General
 
### Pengertian Fixed-Width Integers
 
Dalam bahasa C, tipe data bilangan bulat seperti `int`, `short`, dan `long` tidak selalu memiliki ukuran yang sama pada setiap komputer atau sistem. Contohnya, ukuran `int` bisa berbeda tergantung sistem yang digunakan.
 
Untuk kebutuhan yang memerlukan ukuran data tertentu, C menyediakan Fixed-Width Integers atau bilangan bulat dengan lebar bit tetap. Tipe data ini tersedia melalui header `<stdint.h>`.
 
Angka pada nama tipe data menunjukkan jumlah bit yang digunakan. Misalnya, `int8_t` berarti bilangan bulat bertanda dengan ukuran 8 bit, sedangkan `uint16_t` berarti bilangan bulat tanpa tanda dengan ukuran 16 bit.
 
Tipe data ini berguna saat program membutuhkan ukuran data yang konsisten, seperti pada pengolahan file, komunikasi jaringan, pemrograman sistem, dan perangkat tertanam.
 
### Signed dan Unsigned Integers
 
Fixed-Width Integers memiliki tipe bertanda (*signed*) dan tanpa tanda (*unsigned*).
 
- **Signed integer:** dapat menyimpan bilangan negatif, nol, dan positif.
- **Unsigned integer:** hanya dapat menyimpan nol dan bilangan positif.
 
Dengan jumlah bit yang sama, unsigned dapat menyimpan nilai positif yang lebih besar karena tidak menyediakan rentang untuk bilangan negatif.
 
### Jenis dan Rentang Nilai
 
| Tipe Data | Ukuran | Rentang Nilai |
|---|---:|---|
| `int8_t` | 8 bit | -128 sampai 127 |
| `uint8_t` | 8 bit | 0 sampai 255 |
| `int16_t` | 16 bit | -32.768 sampai 32.767 |
| `uint16_t` | 16 bit | 0 sampai 65.535 |
| `int32_t` | 32 bit | -2.147.483.648 sampai 2.147.483.647 |
| `uint32_t` | 32 bit | 0 sampai 4.294.967.295 |
| `int64_t` | 64 bit | -9.223.372.036.854.775.808 sampai 9.223.372.036.854.775.807 |
| `uint64_t` | 64 bit | 0 sampai 18.446.744.073.709.551.615 |
 
Tipe seperti `int8_t` dan `uint32_t` tersedia jika implementasi C menyediakan tipe integer dengan lebar tepat tersebut. Pada komputer modern yang umum digunakan, tipe-tipe ini biasanya tersedia.
 
### Menggunakan Fixed-Width Integers
 
Untuk menggunakan tipe data ini, tambahkan header `<stdint.h>`.
 
**Contoh:**
 
```c
#include <stdio.h>
#include <stdint.h>
int main() {
   int8_t umur = 20;
   uint16_t stok = 500;
   int32_t pendapatan = 2000000;
   printf("Umur: %d\n", umur);
   printf("Stok: %u\n", stok);
   printf("Pendapatan: %d\n", pendapatan);
   return 0;
}
```
 
**Output:**
```text
Umur: 20
Stok: 500
Pendapatan: 2000000
```
 
`int8_t` cocok untuk nilai kecil yang bisa positif atau negatif. `uint16_t` cocok untuk jumlah yang tidak membutuhkan nilai negatif. `int32_t` dapat menyimpan bilangan bertanda yang lebih besar.
 
Untuk `uint64_t` dan `int64_t`, format `printf` yang portabel dapat menggunakan macro dari `<inttypes.h>`, misalnya `PRIu64` dan `PRId64`.
 
### Aplikasi dalam Kehidupan Nyata
 
#### 5.1 Persentase Baterai
 
Persentase baterai biasanya berada pada rentang 0 sampai 100. Karena tidak membutuhkan nilai negatif, `uint8_t` dapat digunakan untuk menyimpan nilai persentase.
 
```c
#include <stdio.h>
#include <stdint.h>
int main() {
   uint8_t baterai = 87;
   printf("Persentase baterai: %u%%\n", baterai);
   return 0;
}
```
 
**Output:**
```text
Persentase baterai: 87%
```
 
### Kesimpulan
 
Fixed-Width Integers adalah tipe data bilangan bulat yang memiliki ukuran bit tertentu. Tipe ini membantu programmer memilih ukuran data dan rentang nilai secara lebih jelas, terutama ketika program membutuhkan konsistensi data di berbagai sistem. Tipe `int*_t` digunakan untuk bilangan bertanda, sedangkan `uint*_t` untuk bilangan tanpa tanda. Tipe 8, 16, 32, dan 64 bit dapat dipilih sesuai kebutuhan nilai yang akan disimpan.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `int8_t`, `uint8_t` | 8 bit |
| `int16_t`, `uint16_t` | 16 bit |
| `int32_t`, `uint32_t` | 32 bit |
| `int64_t`, `uint64_t` | 64 bit |
| `PRIu64`, `PRId64` | format cetak 64 bit |
 
## Example
 
###  code snipet 1
 
**Menyimpan Umur Pengguna**
 
**Tujuan:** Menyimpan umur menggunakan integer bertanda 8 bit.
 
```c
#include <stdio.h>
#include <stdint.h>
int main() {
   int8_t umur = 20;
   printf("Umur pengguna: %d tahun\n", umur);
   return 0;
}
```
 
**Output:**
```text
Umur pengguna: 20 tahun
```
 
**Penjelasan:** `int8_t` memiliki rentang -128 sampai 127, sehingga nilai 20 masih bisa disimpan. Contoh ini menunjukkan pemilihan tipe data dengan ukuran yang sesuai untuk bilangan kecil.
 
###  code snipet 2
 
**Mengelola Stok Buku**
 
**Tujuan:** Menjumlahkan stok awal dan buku yang baru masuk menggunakan integer tanpa tanda 16 bit.
 
```c
#include <stdio.h>
#include <stdint.h>
int main() {
   uint16_t stok_awal = 500;
   uint16_t buku_masuk = 150;
   uint16_t total_stok = stok_awal + buku_masuk;
   printf("Stok awal: %u\n", stok_awal);
   printf("Buku masuk: %u\n", buku_masuk);
   printf("Total stok: %u\n", total_stok);
   return 0;
}
```
 
**Output:**
```text
Stok awal: 500
Buku masuk: 150
Total stok: 650
```
 
**Penjelasan:** `uint16_t` dapat menyimpan nilai 0 sampai 65.535. Tipe ini cocok untuk jumlah stok karena jumlah buku tidak perlu bernilai negatif.
 
###  code snipet 3
 
**Menghitung Total Pendapatan**
 
**Tujuan:** Menghitung pendapatan dengan tipe bilangan bulat bertanda 32 bit.
 
```c
#include <stdio.h>
#include <stdint.h>
int main() {
   int32_t pendapatan = 1500000;
   int32_t tambahan = 500000;
   int32_t total = pendapatan + tambahan;
   printf("Pendapatan awal: Rp%d\n", pendapatan);
   printf("Tambahan: Rp%d\n", tambahan);
   printf("Total: Rp%d\n", total);
   return 0;
}
```
 
**Output:**
```text
Pendapatan awal: Rp1500000
Tambahan: Rp500000
Total: Rp2000000
```
 
**Penjelasan:** `int32_t` memiliki rentang nilai yang cukup besar untuk angka pendapatan pada contoh ini. Program menjumlahkan dua nilai dan menampilkan hasilnya.
 
###  code snipet 4
 
**Menghitung Ukuran File Digital**
 
**Tujuan:** Menjumlahkan ukuran file yang besar menggunakan integer tanpa tanda 64 bit.
 
```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>
int main() {
   uint64_t file1 = 5000000000ULL;
   uint64_t file2 = 2000000000ULL;
   uint64_t total = file1 + file2;
   printf("File pertama: %" PRIu64 " byte\n", file1);
   printf("File kedua: %" PRIu64 " byte\n", file2);
   printf("Total ukuran: %" PRIu64 " byte\n", total);
   return 0;
}
```
 
**Output:**
```text
File pertama: 5000000000 byte
File kedua: 2000000000 byte
Total ukuran: 7000000000 byte
```
 
**Penjelasan:** `uint64_t` dapat menyimpan angka yang sangat besar dan tidak membutuhkan nilai negatif. Macro `PRIu64` dari `<inttypes.h>` digunakan agar format penampilan nilai 64 bit lebih portabel.
 
###  code snipet 5
 
**Menggabungkan Komponen Warna RGB**
 
**Tujuan:** Menyimpan komponen warna merah, hijau, dan biru dengan integer 8 bit, lalu menggabungkannya ke satu nilai 32 bit.
 
```c
#include <stdio.h>
#include <stdint.h>
int main() {
   uint8_t merah = 255;
   uint8_t hijau = 100;
   uint8_t biru = 50;
   uint32_t warna;
   warna = ((uint32_t)merah << 16) |
   ((uint32_t)hijau << 8) |
   biru;
   printf("Merah: %u\n", merah);
   printf("Hijau: %u\n", hijau);
   printf("Biru: %u\n", biru);
   printf("Kode warna: #%06X\n", warna);
   return 0;
}
```
 
**Output:**
```text
Merah: 255
Hijau: 100
Biru: 50
Kode warna: #ff6432
```
 
**Penjelasan:** Setiap komponen warna memiliki rentang 0 sampai 255, sehingga dapat disimpan menggunakan `uint8_t`. Ketiga komponen kemudian digeser ke posisi bit yang sesuai dan digabungkan dengan OR. `uint32_t` digunakan untuk menyimpan hasil gabungan tersebut.
 
## Security and Privacy
 
- Cek rentang input sebelum disimpan ke tipe yang lebih kecil.
- Hindari overflow: pada tipe bertanda bisa menimbulkan perilaku tidak terdefinisi.
- Gunakan macro dari `<inttypes.h>` agar format cetak cocok dengan tipe.
 
## Technical Summary
 
Ukuran tipe tetap, misalnya `uint32_t` selalu 32 bit jika tersedia. Operasi aritmetika dasarnya `O(1)`.
 
## Spesifications
 
-
 
## Compability
 
Tipe fixed-width tersedia sejak C99 melalui stdint.h. Tipe dengan ukuran pasti, seperti int32_t, hanya tersedia apabila perangkat mendukung ukuran tersebut.
 
## Reference
- W3Schools. (2026). *C fixed-width integers*. https://www.w3schools.com/c/c_fixed_width_ints.php
 