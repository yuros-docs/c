---
date: 28-12-2026
title: "C Structs & Pointers"
sorts: 3
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang struct dan pointer dalam bahasa C"
---

## General
Struktur dan Pointer (Structures and Pointers)
Kamu dapat menggunakan pointer dengan struct untuk membuat kodemu lebih efisien, terutama saat mengoper struct ke fungsi atau mengubah nilainya. Untuk menggunakan pointer ke struct, cukup tambahkan simbol *, seperti yang kamu lakukan pada tipe data lainnya.
Untuk mengakses anggotanya, kamu harus menggunakan operator -> sebagai ganti sintaks titik .:

## Attribute
| Elemen | Fungsi |
|--------|--------|
| `*`    | Mendeklarasikan pointer |
| `&`    | Mengambil alamat variabel |
| `->`   | Mengakses member lewat pointer |
| `malloc()` | Mengalokasikan memori (dari `<stdlib.h>`) |

## Example
```
#include <stdio.h>

struct Barang {
  char nama[30];
  int stok;
};

// Menerima alamat struct, jadi data asli ikut berubah
void tambahStok(struct Barang *b, int jumlah) {
  b->stok += jumlah;
}

int main() {
  struct Barang barang = {"Pensil", 10};
  struct Barang *ptr = &barang;  // pointer ke struct

  printf("%s: %d\n", ptr->nama, ptr->stok);

  tambahStok(&barang, 5);

  printf("%s: %d\n", barang.nama, barang.stok);

  return 0;
}
```
Hasil
Pensil : 10
Pensil : 15

### code snipet 1
```
// Definisikan sebuah struct
struct Car {
  char brand[30];
  int year;
};

int main() {
  struct Car car = {"Toyota", 2020};

  // Deklarasikan pointer ke struct
  struct Car *ptr = &car;

  // Akses anggota menggunakan operator ->
  printf("Brand: %s\n", ptr->brand);
  printf("Year: %d\n", ptr->year);

  return 0;
}
```
ptr->brand adalah cara yang lebih singkat untuk menulis (*ptr).brand: ia menuju ke struct yang ditunjuk oleh ptr, dan mengambil anggota brand miliknya.

Mengoper Pointer Struct ke Fungsi
Sama seperti di bab Pass By Reference, kamu dapat mengoper pointer ke struct ke sebuah fungsi, sehingga fungsi tersebut dapat mengubah struct aslinya:

### code snipet 2
```struct Car {
   char brand[30];
   int year;
};

// Fungsi yang menerima pointer ke struct Car dan memperbarui tahunnya
void updateYear(struct Car *c) {
  c->year = 2025;  // Ubah tahun
}

int main() {
  struct Car myCar = {"Toyota", 2020};

  updateYear(&myCar);  // Oper pointer agar fungsi dapat mengubah tahun

  printf("Brand: %s\n", myCar.brand);
  printf("Year: %d\n", myCar.year);

  return 0;
}
```
Mengapa Menggunakan Pointer Struct? Menggunakan pointer dengan struct sangat membantu ketika:
Kamu ingin menghindari penyalinan data dalam jumlah besar. Alih-alih menyalin seluruh struct, kamu cukup mengoper pointer. Ini membuat programmu lebih cepat dan menggunakan lebih sedikit memori.

Kamu ingin mengubah nilai di dalam fungsi.
Jika kamu mengoper pointer ke struct ke dalam sebuah fungsi, fungsi tersebut dapat mengubah nilai aslinya.

Kamu ingin membuat struct secara dinamis menggunakan alokasi memori.
Dengan pointer, kamu dapat menggunakan malloc() untuk membuat struct saat program sedang berjalan.
Kamu akan mempelajari lebih lanjut tentang manajemen memori di bab selanjutnya.

Tips: Jika kamu bekerja dengan program besar atau banyak nilai, pointer struct dapat membantu membuat kodemu lebih bersih dan lebih efisien. 

## Security and Privacy
Pointer yang kosong (`NULL`) atau sudah di-`free()` tidak boleh dipakai karena dapat membuat program crash atau membuka celah keamanan. Selalu periksa hasil `malloc()` dan bebaskan memori setelah selesai.

## Technical Summary
Mengirim pointer hanya menyalin alamat, bukan seluruh isi struct, sehingga lebih hemat untuk struct yang besar.

## Spesifications
Pointer, struct, dan operator `->` merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
| Teknologi | Dukungan struct pointer |
|-----------|-------------------------|
| C89/C90   | Didukung |
| C99 dan setelahnya | Didukung |
| C++       | Didukung, `malloc()` perlu casting dan lebih sering memakai `new` |

## Reference
W3Schools. (n.d.). *C structures and pointers*. https://www.w3schools.com/c/c_structs_pointers.php
