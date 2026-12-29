---
date: 2026-12-28T09:00:00+07:00
title: "C typedef"
group: C
sorts: 5
terms: "programing"
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang typedef dalam bahasa C"
---

## General
C typedef
Kata kunci typedef memungkinkan kamu membuat nama baru (alias) untuk tipe yang sudah ada. Ini dapat membuat deklarasi yang kompleks lebih mudah dibaca, dan kodemu lebih mudah dipelihara.
Contohnya, alih-alih selalu menulis float, kita dapat membuat tipe baru bernama Temperature untuk membuat kode lebih jelas:

## Attribute
|   Elemen  | Fungsi |
|-----------|--------|
| `typedef` | Membuat nama baru untuk suatu tipe |
| `struct`  | Bisa digabung agar tidak perlu menulis `struct` berulang |
| `enum`    | Bisa digabung agar tidak perlu menulis `enum` berulang |
| `(*Nama)` | Memberi nama pada pointer fungsi |

## Example
```
#include <stdio.h>

typedef float Harga;          // alias untuk float

typedef struct {
  char nama[30];
  Harga harga;
} Produk;                     // tidak perlu menulis "struct" lagi

int main() {
  Produk p1 = {"Buku", 12500};
  Produk p2 = {"Pulpen", 3000};

  printf("%s: Rp%.0f\n", p1.nama, p1.harga);
  printf("%s: Rp%.0f\n", p2.nama, p2.harga);

  return 0;
}
```
Hasil
Buku: Rp12500
Pulpen: Rp3000

### code snipet 1
```
#include <stdio.h>

typedef float Temperature;

int main() {
  Temperature today = 25.5;
  Temperature tomorrow = 18.6;

  printf("Today: %.1f C\n", today);
  printf("Tomorrow: %.1f C\n", tomorrow);

  return 0;
}
```
Di sini, Temperature hanyalah nama lain untuk float. Namun, kodenya menjadi lebih ekspresif: ia memberi tahu kita bahwa angka-angka ini adalah suhu, bukan sekadar angka floating-point biasa.
Mengapa Menggunakan typedef?
** Menyederhanakan kode: Nama tipe yang lebih pendek dan lebih mudah dibaca.
** Meningkatkan kejelasan: Menyatakan maksud dengan lebih baik (contohnya, Age alih-alih hanya int). Juga membantu menghindari kebingungan ketika banyak variabel memiliki tipe dasar yang sama (seperti float atau double).

Perlu Diketahui: Dalam C modern, typedef sering digunakan bersama struct, enum, dan pointer fungsi untuk menjaga kode tetap bersih dan lebih mudah dibaca.
typedef dengan struct
typedef dapat berguna dengan struct, karena memungkinkan kamu untuk tidak menulis struct setiap saat:

### code snipet 2
```
#include <stdio.h>

// Tanpa typedef:
struct Car {
  char brand[30];
  int year;
};

// Dengan typedef:
typedef struct {
  char brand[30];
  int year;
} Car;

int main() {
  struct Car car1 = {"BMW", 1999}; // membutuhkan "struct"
  Car car2 = {"Ford", 1969}; // lebih pendek dengan typedef

  printf("%s %d\n", car1.brand, car1.year);
  printf("%s %d\n", car2.brand, car2.year);
  return 0;
}
```
Catatan: Dalam program nyata, kamu akan memilih salah satu dari dua cara tersebut. Dalam contoh ini, struct Car dan Car adalah dua tipe terpisah yang hanya terlihat sama.
Contoh ini menunjukkan bagaimana typedef memudahkan bekerja dengan banyak variabel struct, seperti model mobil yang berbeda:

### code snipet 3
```
#include <stdio.h>

// Dengan typedef
typedef struct {
  char brand[30];
  char model[30];
  int year;
} Car;

int main() {
  Car car1 = {"BMW", "X5", 1999};
  Car car2 = {"Ford", "Mustang", 1969};
  Car car3 = {"Toyota", "Corolla", 2011};

  printf("%s %s %d\n", car1.brand, car1.model, car1.year);
  printf("%s %s %d\n", car2.brand, car2.model, car2.year);
  printf("%s %s %d\n", car3.brand, car3.model, car3.year);

  return 0;
}
```
Di sini kamu dapat melihat bagaimana typedef menjaga kode tetap bersih ketika struct bersarang di dalam struct lain:

### code snipet 4
```
#include <stdio.h>

// Definisikan tiga struct dengan typedef
typedef struct {
  char firstName[20];
  char lastName[20];
} Owner;

typedef struct {
  char brand[20];
  int year;
  Owner owner;
} Car;

typedef struct {
  char name[30];
  Car featuredCar;
} Dealership;

int main() {
  Owner person = {"John", "Doe"};
  Car car1 = {"Toyota", 2010, person};
  Dealership d = {"City Motors", car1};
  printf("Dealership: %s\n", d.name);
  printf("Featured Car: %s (%d), owned by %s %s\n",
    d.featuredCar.brand,
    d.featuredCar.year,
    d.featuredCar.owner.firstName,
    d.featuredCar.owner.lastName);

  return 0;
}
``` 
typedef dengan Pointer Fungsi
typedef juga berguna dengan pointer fungsi, yang bisa jadi sulit dibaca. Alih-alih menulis int (*op)(int, int) setiap saat, kamu dapat memberi tipe tersebut nama yang pendek:

### code snipet 5
```
// Operation adalah nama baru untuk pointer ke fungsi
// yang menerima dua nilai int dan mengembalikan sebuah int
typedef int (*Operation)(int, int);

int add(int a, int b) {
  return a + b;
}

int multiply(int a, int b) {
  return a * b;
}

int main() {
  Operation op = add;
  printf("%d\n", op(5, 3)); // 8

  op = multiply;
  printf("%d\n", op(5, 3)); // 15

  return 0;
}
```
Di sini, Operation adalah nama baru untuk "pointer ke fungsi yang menerima dua nilai int dan mengembalikan sebuah int". Sekarang kamu dapat menulis Operation op alih-alih int (*op)(int, int).
Terserah kamu apakah ingin menggunakan typedef atau tidak. Kodemu akan bekerja sama saja tanpanya. Namun, dalam C modern ia sering digunakan untuk membuat kode lebih pendek, lebih jelas, dan lebih mudah dipelihara

## Security and Privacy
`typedef` tidak berdampak langsung pada keamanan atau privasi. Namun, nama alias yang menyembunyikan pointer bisa membingungkan dan memicu kesalahan.

## Technical Summary
`typedef` diproses saat kompilasi dan tidak menambah pemakaian memori saat program berjalan

## Spesifications
`typedef` merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
| Teknologi | Dukungan typedef |
|-----------|------------------|
| C89/C90   | Didukung |
| C99 dan setelahnya | Didukung |
| C++       | Didukung, C++11 juga menyediakan `using` |

## Reference
W3Schools. (n.d.). *C typedef*. https://www.w3schools.com/c/c_typedef.php
