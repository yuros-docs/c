---
date: 2026-12-24T09:00:00+07:00
title: "C Nested Structures"
terms: "programing"
short: 1
owner: Raden roro azka raihanah (1251170160) 
description: "Penjelasan tentang nested structure dalam bahasa C"
---
## General 
Struct Bersarang (Nested Structs)
Sebuah struktur juga dapat berisi struktur lain sebagai anggotanya. Ini disebut struktur bersarang (nested structure), dan ini berguna ketika kamu ingin mengelompokkan data yang saling berkaitan secara berlapis:

## Example
```
#include <stdio.h>

struct Alamat {
  char kota[30];
  int kodePos;
};

struct Siswa {
  char nama[30];
  struct Alamat alamat;  // struct di dalam struct
};

int main() {
  struct Siswa s1 = {"Budi", {"Bandung", 40111}};

  printf("Nama: %s\n", s1.nama);
  printf("Kota: %s\n", s1.alamat.kota);
  printf("Kode Pos: %d\n", s1.alamat.kodePos);

  return 0;
}
hasil 
Nama=Budi
Kota=Bandung 
Kode Pos=40111
```
## Attribute
|    Elemen   |          Fungsi           |
|-------------|---------------------------|
| `struct`    | Mendeklarasikan structure |
| `.`         | Mengakses member, dipakai dua kali untuk struct di dalam struct |
| `{ {...} }` | Mengisi struct bagian dalam secara langsung |

## code snipet 1
```struct Owner {
   char firstName[30];
   char lastName[30];
};

struct Car {
  char brand[30];
  int year;
  struct Owner owner; // Struktur bersarang
};

int main() {
  struct Owner owner = {"John", "Doe"};
  struct Car car1 = {"Toyota", 2010, owner};

  printf("Car: %s (%d)\n", car1.brand, car1.year);
  printf("Owner: %s %s\n", car1.owner.firstName, car1.owner.lastName);

  return 0;
}
```
Di sini, struktur Car berisi struktur lain (Owner) di dalamnya. Hal ini memudahkan untuk menata data yang kompleks, misalnya, sebuah mobil dan pemiliknya.
Untuk mengakses anggota dari struktur bagian dalam, gunakan titik . dua kali, seperti car1.owner.firstName:

struct Car car1

brand      "Toyota"    car1.brand
year       2010        car1.year
struct Owner owner
     firstName  "John"  car1.owner.firstName
     lastName   "Doe"  car1.owner.lastName

Membuat Struktur Bagian Dalam Secara Langsung. Kamu juga dapat membuat struktur bagian dalam secara langsung di dalam kurung kurawal, tanpa membuat variabel terpisah untuknya terlebih dahulu:

## code snipet 2
```int main() {
   struct Car car1 = {"Toyota", 2010, {"John", "Doe"}};

  printf("Car: %s (%d)\n", car1.brand, car1.year);
  printf("Owner: %s %s\n", car1.owner.firstName, car1.owner.lastName);

  return 0;
}  
``` 

## Security and Privacy
Data pemilik seperti nama termasuk data pribadi, jadi jangan ditampilkan atau disimpan tanpa keperluan. Saat memakai `strcpy()`, pastikan teks tidak melebihi ukuran array agar tidak terjadi buffer overflow.

## Technical Summary
Struct bagian dalam disimpan sebagai bagian dari struct luar, sehingga ikut tersalin ketika struct luar disalin

## Spesifications
Struct merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
| Teknologi | Dukungan nested structure |
|-----------|---------------------------|
| C89/C90            | Didukung |
| C99 dan setelahnya | Didukung, ditambah designated initializer |
| C++                | Didukung |

### Reference 
 W3Schools. (n.d.). C nested structures. https://www.w3schools.com/c/c_structs_nested.php
