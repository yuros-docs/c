---
date: 2026-12-28T09:00:00+07:00
title: "C Structures and Dynamic Memory"
group: "c"
sorts: 3
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Dokumentasi mengenai penggunaan memori dinamis pada structures dalam bahasa C."
---

## General

Memori dinamis juga dapat digunakan bersama dengan `struct` (structures).

Hal ini berguna ketika kita tidak mengetahui berapa banyak `struct` yang dibutuhkan sebelumnya, atau ingin menghemat penggunaan memori dengan hanya mengalokasikan memori sesuai kebutuhan.

Contohnya, dalam program penjualan mobil, jumlah mobil yang tersedia tidak selalu tetap.

## Attribute

Beberapa fungsi dan operator yang digunakan dalam pengelolaan memori dinamis pada `struct`:

- `malloc()`: Mengalokasikan memori untuk sebuah `struct` atau beberapa `struct`.
- `sizeof()`: Menghitung ukuran memori yang dibutuhkan oleh `struct`.
- `strcpy()`: Menyalin string ke dalam field atau anggota `struct`.
- `->`: Digunakan untuk mengakses anggota `struct` melalui pointer.
- `free()`: Membebaskan memori yang telah dialokasikan.
- `realloc()`: Mengubah ukuran memori yang telah dialokasikan sebelumnya.
- `calloc()`: Mengalokasikan memori dan menginisialisasi seluruh byte memori menjadi nol.

## Example

### Code Snippet 1 – Mengalokasikan Memori untuk Struct

Kita dapat menggunakan fungsi `malloc()` untuk mengalokasikan memori bagi sebuah pointer `struct`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Car {
  char brand[50];
  int year;
};

int main() {
  // Mengalokasikan memori untuk satu struct Car
  struct Car *ptr = malloc(sizeof(struct Car));

  // Memeriksa apakah alokasi berhasil
  if (ptr == NULL) {
    printf("Alokasi memori gagal.\n");
    return 1; // Keluar dari program dengan kode kesalahan
  }

  // Mengatur nilai
  strcpy(ptr->brand, "Honda");
  ptr->year = 2022;

  // Menampilkan nilai
  printf("Brand: %s\n", ptr->brand);
  printf("Year: %d\n", ptr->year);

  // Membebaskan memori
  free(ptr);

  return 0;
}
```

**Penjelasan:**

- `malloc()` mengalokasikan memori untuk satu `struct`.
- `strcpy()` digunakan untuk menyalin string ke dalam field `brand`.
- Operator `->` digunakan untuk mengakses anggota melalui pointer.
- `free()` digunakan di akhir program untuk membebaskan memori.

**Catatan:** `malloc()` mengalokasikan memori yang belum diinisialisasi. Isinya belum memiliki nilai yang ditentukan sampai kita memberikan nilai ke dalamnya. Jika ingin memori diinisialisasi dengan nilai nol, kita dapat menggunakan `calloc()`.

### Code Snippet 2 – Menggunakan Array of Structs

Kita juga dapat mengalokasikan memori untuk beberapa `struct` sekaligus, seperti sebuah array.

**Contoh: Mengalokasikan memori untuk 3 mobil.**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Car {
  char brand[50];
  int year;
};

int main() {
  struct Car *cars = malloc(3 * sizeof(struct Car));

  if (cars == NULL) {
    printf("Alokasi memori gagal.\n");
    return 1; // Keluar dari program dengan kode kesalahan
  }

  // Mengisi data
  strcpy(cars[0].brand, "Ford");
  cars[0].year = 2015;

  strcpy(cars[1].brand, "BMW");
  cars[1].year = 2018;

  strcpy(cars[2].brand, "Volvo");
  cars[2].year = 2023;

  // Menampilkan data
  for (int i = 0; i < 3; i++) {
    printf("%s - %d\n", cars[i].brand, cars[i].year);
  }

  free(cars);
  return 0;
}
```

### Code Snippet 3 – Memperbesar Array Menggunakan realloc()

Jika membutuhkan lebih banyak elemen, kita dapat mengubah ukuran array dinamis menggunakan `realloc()`.

Fungsi ini dapat memindahkan blok memori ke lokasi baru dan mengembalikan pointer yang baru.

Selalu simpan hasil `realloc()` ke dalam pointer sementara terlebih dahulu agar alamat memori awal tidak hilang jika proses realokasi gagal.

**Contoh: Memperbesar array of structs.**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Car {
  char brand[50];
  int year;
};

int main() {
  int count = 2;
  struct Car *cars = malloc(count * sizeof(struct Car));

  if (cars == NULL) {
    printf("Alokasi awal gagal.\n");
    return 1;
  }

  // Menginisialisasi 2 mobil pertama
  strcpy(cars[0].brand, "Toyota");
  cars[0].year = 2010;

  strcpy(cars[1].brand, "Audi");
  cars[1].year = 2019;

  // Membutuhkan satu mobil tambahan -> memperbesar menjadi 3
  int newCount = 3;
  struct Car *tmp = realloc(cars, newCount * sizeof(struct Car));

  if (tmp == NULL) {
    // 'cars' masih valid di sini; bebaskan untuk menghindari memory leak
    free(cars);
    printf("Realokasi gagal.\n");
    return 1;
  }

  cars = tmp; // Menggunakan blok memori hasil realokasi

  // Menginisialisasi elemen baru pada indeks 2
  strcpy(cars[2].brand, "Kia");
  cars[2].year = 2022;

  // Menampilkan semua data mobil
  for (int i = 0; i < newCount; i++) {
    printf("%s - %d\n", cars[i].brand, cars[i].year);
  }

  free(cars);
  return 0;
}
```

**Catatan:** Ruang memori baru yang ditambahkan oleh `realloc()` belum diinisialisasi. Pastikan untuk memberikan nilai pada elemen baru sebelum menggunakannya.

Contohnya:

```c
strcpy(cars[2].brand, "Kia");
cars[2].year = 2022;
```

## Security and Privacy

Beberapa hal yang perlu diperhatikan dalam penggunaan memori dinamis pada `struct`:

- Selalu periksa pointer `NULL` setelah melakukan alokasi memori.
- Pastikan pointer yang digunakan masih menunjuk ke alamat memori yang valid.
- Gunakan pointer sementara ketika melakukan realokasi menggunakan `realloc()`.
- Inisialisasi elemen baru sebelum digunakan.
- Gunakan `free()` setelah selesai menggunakan memori untuk menghindari *memory leak*.
- Hindari menggunakan pointer yang sudah dibebaskan.

## Technical Summary

Memori dinamis pada `struct` memungkinkan program mengelola data dengan jumlah yang tidak tetap.

Beberapa hal penting:

1. **Alokasi Struct:** Menggunakan `malloc()` untuk menyediakan memori bagi satu `struct`.
2. **Array of Structs:** Menggunakan `malloc()` untuk mengalokasikan memori bagi beberapa `struct` sekaligus.
3. **Memperbesar Array:** Menggunakan `realloc()` untuk menambah kapasitas array ketika dibutuhkan.
4. **Mengakses Anggota:** Menggunakan operator `->` untuk mengakses anggota `struct` melalui pointer.
5. **Membebaskan Memori:** Menggunakan `free()` setelah memori tidak diperlukan lagi.

## Specifications

| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | C |
| Struktur Data | `struct` |
| Alokasi Memori | `malloc()` |
| Alokasi Memori Nol | `calloc()` |
| Realokasi Memori | `realloc()` |
| Pembebasan Memori | `free()` |
| Penyalinan String | `strcpy()` |
| Operator Pointer Struct | `->` |
| Satuan Ukuran Memori | Byte |

## Compatibility

Fungsi pengelolaan memori dinamis dan `struct` merupakan bagian dari bahasa C dan dapat digunakan pada berbagai compiler.

| Teknologi | Kompatibilitas |
|---|---|
| C | Didukung |
| GCC | Didukung |
| Clang | Didukung |
| Microsoft Visual C | Didukung |

Header yang digunakan dalam contoh program:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
```

Keterangan:
- `stdio.h`: Untuk fungsi input dan output seperti `printf()`.
- `stdlib.h`: Untuk fungsi pengelolaan memori seperti `malloc()`, `realloc()`, dan `free()`.
- `string.h`: Untuk fungsi pengolahan string seperti `strcpy()`.

## Reference

- W3Schools. (n.d.). *C Structures and Dynamic Memory*. https://www.w3schools.com/c/c_structs_memory.php
