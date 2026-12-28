---
date: 2026-12-26T08:30:00+07:00
title: "C Bitwise Operators"
group: "C"
sorts: 2
terms: "programming"
owner: Nasywaa Sabina Bashayeva
description: "Operator AND, OR, XOR, NOT, dan shift untuk mengolah bit."
---
 
## General
 
### Pengertian Bitwise Operators
 
Operator Bitwise adalah operator dalam bahasa C yang bekerja langsung pada bit-bit di dalam bilangan. Komputer menyimpan dan mengolah data dalam bentuk biner, yaitu angka 0 dan 1. Dengan operator Bitwise, kita dapat membandingkan, menggabungkan, membalik, atau menggeser bit.
 
Operator Bitwise umumnya digunakan pada tipe data bilangan bulat, misalnya `int`, `unsigned int`, dan tipe integer lainnya. Operator ini banyak ditemukan pada pemrograman sistem, pengaturan flag, manipulasi data, dan pekerjaan yang membutuhkan pengolahan bit.
 
### Jenis-Jenis Operator Bitwise
 
| Operator | Nama | Cara kerja |
|---|---|---|
| `&` | AND | Bit hasil 1 jika kedua bit sama-sama 1 |
| `|` | OR | Bit hasil 1 jika salah satu atau kedua bit bernilai 1 |
| `^` | XOR | Bit hasil 1 jika kedua bit berbeda |
| `~` | NOT | Membalik setiap bit |
| `<<` | Left Shift | Menggeser bit ke kiri |
| `>>` | Right Shift | Menggeser bit ke kanan |
 
### Contoh Operasi Bitwise
 
Misalnya:
```c
int a = 6; // biner 0110
int b = 3; // biner 0011
```
 
#### 3.1 Bitwise AND (`&`)
 
Operator AND menghasilkan 1 hanya jika kedua bit yang dibandingkan sama-sama 1.
 
```text
 0110
& 0011
------
 0010
```
 
Hasilnya adalah 2 dalam desimal.
 
#### 3.2 Bitwise OR (`|`)
 
Operator OR menghasilkan 1 jika salah satu atau kedua bit bernilai 1.
 
```text
 0110
| 0011
------
 0111
```
 
Hasilnya adalah 7 dalam desimal.
 
#### 3.3 Bitwise XOR (`^`)
 
Operator XOR menghasilkan 1 jika kedua bit berbeda, dan 0 jika keduanya sama.
 
```text
 0110
^ 0011
------
 0101
```
 
Hasilnya adalah 5 dalam desimal.
 
#### 3.4 Bitwise NOT (`~`)
 
Operator NOT membalik semua bit: 0 menjadi 1 dan 1 menjadi 0. Karena bilangan `int` memiliki banyak bit, hasilnya bukan sekadar membalik empat bit yang terlihat pada contoh biner pendek.
 
Pada sistem yang menggunakan representasi komplemen dua, `~5` menghasilkan `-6`. Untuk memahami hasil NOT, ukuran tipe data dan representasi bilangan bertanda perlu diperhatikan.
 
**Contoh:**
```c
#include <stdio.h>
int main() {
   int a = 5;
   printf("Hasil NOT: %d\n", ~a);
   return 0;
}
```
 
**Output pada sistem umum:**
```text
Hasil NOT: -6
```
 
#### 3.5 Left Shift (`<<`)
 
Operator Left Shift menggeser bit ke arah kiri. Untuk bilangan positif, pergeseran satu posisi dapat setara dengan mengalikan 2, selama hasilnya masih dapat direpresentasikan oleh tipe data dan tidak terjadi overflow.
 
```c
int a = 3;
int hasil = a << 2;
```
 
Biner 3 adalah `0011`. Setelah digeser dua posisi ke kiri, nilainya menjadi 12.
 
#### 3.6 Right Shift (`>>`)
 
Operator Right Shift menggeser bit ke arah kanan. Pada bilangan positif, pergeseran satu posisi biasanya setara dengan membagi 2 dan membuang sisa pecahan.
 
```c
int a = 12;
int hasil = a >> 2;
```
 
Biner 12 adalah `1100`. Setelah digeser dua posisi ke kanan, hasilnya 3.
 
Perilaku right shift pada bilangan negatif bergantung pada aturan implementasi C, jadi contoh pembagian dengan shift sebaiknya menggunakan bilangan positif.
 
### Operator Bitwise dalam Pengaturan Flag
 
Bitwise dapat dipakai untuk menyimpan beberapa status dalam satu variabel. Contohnya, hak akses file bisa diwakili oleh bit berbeda:
 
```c
#define READ  1  // 0001
#define WRITE 2  // 0010
#define EXEC  4  // 0100
```
 
Hak akses dapat digabungkan dengan OR:
 
```c
int akses = READ | WRITE;
```
 
Kemudian diperiksa dengan AND:
 
```c
if (akses & READ) {
   printf("Boleh membaca\n");
}
```
 
Cara ini berguna karena satu variabel bisa menyimpan beberapa pilihan atau status sekaligus.
 
### Kesimpulan
 
Operator Bitwise mengolah bit secara langsung. AND digunakan untuk memeriksa bit, OR untuk menggabungkan bit, XOR untuk membalik status bit tertentu, NOT untuk membalik seluruh bit, sedangkan Left Shift dan Right Shift menggeser posisi bit. Operator Bitwise umumnya digunakan untuk pengaturan flag, pemeriksaan bilangan, manipulasi data biner, dan pemrograman yang membutuhkan pengolahan bit secara langsung.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `&` | AND |
| `|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<`, `>>` | geser kiri dan kanan |
 
## Example
 
###  code snipet 1
 
**Menentukan Bilangan Genap atau Ganjil**

```c
#include <stdio.h>
int main() {
   int angka;
   printf("Masukkan bilangan: ");
   scanf("%d", &angka);
   if (angka & 1) {
       printf("%d adalah bilangan ganjil\n", angka);
   } else {
       printf("%d adalah bilangan genap\n", angka);
   }
   return 0;
}
```
 
**Contoh output:**
```text
Masukkan bilangan: 7
7 adalah bilangan ganjil
```
 
**Penjelasan:** Bilangan ganjil memiliki bit terakhir 1, sedangkan bilangan genap memiliki bit terakhir 0. Operasi `angka & 1` memeriksa bit terakhir tersebut.
 
###  code snipet 2
 
**Mengalikan Bilangan dengan 4**
 
```c
#include <stdio.h>
int main() {
   int angka = 5;
   int hasil = angka << 2;
   printf("Angka awal: %d\n", angka);
   printf("Hasil dikali 4: %d\n", hasil);
   return 0;
}
```
 
**Output:**
```text
Angka awal: 5
Hasil dikali 4: 20
```
 
**Penjelasan:** Pergeseran bit ke kiri dua posisi setara dengan perkalian 2² atau 4, selama hasilnya masih dalam rentang tipe data.
 
###  code snipet 3
 
**Membagi Bilangan dengan 8**
  
```c
#include <stdio.h>
int main() {
   int angka = 40;
   int hasil = angka >> 3;
   printf("Angka awal: %d\n", angka);
   printf("Hasil dibagi 8: %d\n", hasil);
   return 0;
}
```
 
**Output:**
```text
Angka awal: 40
Hasil dibagi 8: 5
```

**Penjelasan:** Pergeseran bit ke kanan tiga posisi pada bilangan positif setara dengan pembagian 2³ atau 8. Sisa pembagian dibuang.
 
###  code snipet 4
 
**Mengatur Hak Akses Pengguna**
 
**Tujuan:** Menggabungkan hak akses dan mengecek hak yang dimiliki menggunakan OR dan AND.
 
```c
#include <stdio.h>
#define READ  1
#define WRITE 2
#define EXEC  4
int main() {
   int akses = READ | WRITE;
   printf("Hak akses pengguna:\n");
   if (akses & READ) {
       printf("Boleh membaca\n");
   }
   if (akses & WRITE) {
       printf("Boleh menulis\n");
   }
   if (akses & EXEC) {
       printf("Boleh menjalankan\n");
   }
   return 0;
}
```
 
**Output:**
```text
Hak akses pengguna:
Boleh membaca
Boleh menulis
```
 
**Penjelasan:** OR menggabungkan hak membaca dan menulis. AND digunakan untuk mengecek apakah bit hak akses tertentu aktif. Hak `EXEC` tidak diaktifkan, sehingga pesannya tidak muncul.
 
###  code snipet 5
 
**Mengubah Status Lampu**
```c
#include <stdio.h>
int main() {
   int lampu = 0;
   printf("Status awal: %d\n", lampu);
   lampu = lampu ^ 1;
   printf("Setelah tombol ditekan: %d\n", lampu);
   lampu = lampu ^ 1;
   printf("Setelah tombol ditekan lagi: %d\n", lampu);
   return 0;
}
```
 
**Output:**
```text
Status awal: 0
Setelah tombol ditekan: 1
Setelah tombol ditekan lagi: 0
```
 
**Penjelasan:** XOR dengan 1 membalik bit terakhir. Jadi nilai 0 berubah menjadi 1, lalu 1 berubah menjadi 0. Contoh ini menggambarkan logika tombol untuk mengubah status lampu.
 
## Security and Privacy
 
- Jangan menggeser sebanyak atau melebihi lebar tipe, karena perilakunya tidak terdefinisi.
- Gunakan tipe `unsigned` untuk manipulasi bit.
- XOR sederhana bukan enkripsi yang aman.
 
## Technical Summary
 
Tiap operator bekerja pada bit bilangan bulat. Pada tipe dasar, operasinya berjalan dalam waktu `O(1)`.
 
## Spesifications
 
 -
 
## Compability
 
Operator bitwise dapat digunakan di berbagai platform, termasuk mikrokontroler. Hasil operasi geser kanan pada bilangan negatif dapat berbeda antar compiler.
 
## Reference
- W3Schools. (2026). *C bitwise operators*. https://www.w3schools.com/c/c_bitwise_operators.php