--
date: 28-12-2026
title: "C Nested Structures"
terms: "programing"
owner: Raden roro azka raihanah (1251170160) 
description: "Penjelasan tentang nested structure dalam bahasa C"
--
## General 
Struct Bersarang (Nested Structs)
Sebuah struktur juga dapat berisi struktur lain sebagai anggotanya. Ini disebut struktur bersarang (nested structure), dan ini berguna ketika kamu ingin mengelompokkan data yang saling berkaitan secara berlapis:

## Attribute
| Elemen | Fungsi |
|--------|--------|
| `struct`    | Mendeklarasikan structure |
| `.`         | Mengakses member, dipakai dua kali untuk struct di dalam struct |
| `{ {...} }` | Mengisi struct bagian dalam secara langsung |

## kode snipet 1
struct Owner {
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

Di sini, struktur Car berisi struktur lain (Owner) di dalamnya. Hal ini memudahkan untuk menata data yang kompleks, misalnya, sebuah mobil dan pemiliknya.
Untuk mengakses anggota dari struktur bagian dalam, gunakan titik . dua kali, seperti car1.owner.firstName:

struct Car car1

brand      "Toyota"    car1.brand
year       2010        car1.year
struct Owner owner
     firstName  "John"  car1.owner.firstName
     lastName   "Doe"   car1.owner.lastName

Membuat Struktur Bagian Dalam Secara Langsung. Kamu juga dapat membuat struktur bagian dalam secara langsung di dalam kurung kurawal, tanpa membuat variabel terpisah untuknya terlebih dahulu:

## kode snipet 2
int main() {
  struct Car car1 = {"Toyota", 2010, {"John", "Doe"}};

  printf("Car: %s (%d)\n", car1.brand, car1.year);
  printf("Owner: %s %s\n", car1.owner.firstName, car1.owner.lastName);

  return 0;
}
 ### Reference 
 W3Schools. (n.d.). C nested structures. https://www.w3schools.com/c/c_structs_nested.php 
