---
date: 2026-12-28T09:00:00+07:00
title: "Reallocate Memory"
group: "c"
sorts: 1
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Dokumentasi mengenai fungsi realloc() untuk mengubah ukuran memori yang telah dialokasikan dalam bahasa C."
---

## General

Reallocate Memory adalah proses mengalokasikan ulang memori yang sebelumnya telah dialokasikan. Jika jumlah memori yang tersedia tidak mencukupi, kita dapat memperbesar ukurannya dengan tetap mempertahankan data yang tersimpan di dalamnya.

Dalam bahasa C, proses ini dilakukan menggunakan fungsi `realloc()`.

## Attribute

Fungsi `realloc()` memiliki dua parameter:

```c
int *ptr2 = realloc(ptr1, size);
```

- `ptr1`: Pointer ke memori yang ukurannya akan diubah.
- `size`: Ukuran baru memori yang dialokasikan dalam satuan byte.
- `ptr2`: Pointer yang menerima alamat memori hasil realokasi.

Fungsi `realloc()` akan mencoba mengubah ukuran memori pada alamat yang sama. Jika tidak memungkinkan, sistem akan mengalokasikan memori di alamat yang berbeda dan mengembalikan alamat baru tersebut.

## Example

### Code Snippet 1 – Mengalokasikan Ulang Memori

Contoh memperbesar ukuran memori yang sebelumnya dialokasikan untuk empat integer menjadi enam integer.

```c
int *ptr1, *ptr2, size;

// Mengalokasikan memori untuk empat integer
size = 4 * sizeof(*ptr1);
ptr1 = malloc(size);

printf("%d bytes allocated at address %p \n", size, ptr1);

// Mengubah ukuran memori menjadi enam integer
size = 6 * sizeof(*ptr1);
ptr2 = realloc(ptr1, size);

printf("%d bytes reallocated at address %p \n", size, ptr2);
```

### Code Snippet 2 – Memeriksa NULL Pointer

Fungsi `realloc()` akan mengembalikan pointer `NULL` jika gagal mengalokasikan memori tambahan.

```c
int *ptr1, *ptr2;

// Mengalokasikan memori
ptr1 = malloc(4);

// Mencoba mengubah ukuran memori
ptr2 = realloc(ptr1, 8);

// Memeriksa apakah realloc berhasil
if (ptr2 == NULL) {
  printf("Failed. Unable to resize memory");
} else {
  printf("Success. 8 bytes reallocated at address %p \n", ptr2);
  ptr1 = ptr2;
}
```

### Code Snippet 3 – Membebaskan Memori

Setelah selesai menggunakan memori yang telah dialokasikan, gunakan fungsi `free()` untuk membebaskannya.

```c
// Membebaskan memori yang telah dialokasikan
free(ptr1);
```

## Security and Privacy

- Selalu lakukan pemeriksaan `NULL` setelah proses alokasi atau realokasi memori.
- Jangan menggunakan pointer lama jika `realloc()` berhasil memindahkan memori ke alamat baru.
- Pastikan memori yang sudah tidak digunakan dibebaskan menggunakan `free()`.
- Hindari penggunaan pointer yang menunjuk ke memori yang sudah dibebaskan karena dapat menyebabkan kesalahan program.

## Technical Summary

Fungsi `realloc()` digunakan untuk mengubah ukuran memori yang telah dialokasikan sebelumnya.

Beberapa hal teknis yang perlu diperhatikan:

- `realloc()` dapat memperbesar maupun memperkecil ukuran memori.
- Data yang sudah tersimpan sebelumnya tetap dipertahankan hingga ukuran yang lebih kecil jika memori diperkecil.
- Jika memungkinkan, memori akan diubah pada alamat yang sama.
- Jika tidak memungkinkan, memori akan dipindahkan ke alamat baru.
- Jika realokasi gagal, fungsi akan mengembalikan `NULL`.
- Gunakan `free()` untuk membebaskan memori setelah selesai digunakan.

## Specifications

| Komponen | Keterangan |
|---|---|
| Bahasa pemrograman | C |
| Fungsi utama | `realloc()` |
| Fungsi alokasi | `malloc()` |
| Fungsi pembebasan memori | `free()` |
| Tipe data pointer | Pointer |
| Satuan ukuran memori | Byte |
| Nilai kegagalan | `NULL` |

## Compatibility

Fungsi `realloc()` merupakan bagian dari pustaka standar C (`stdlib.h`) dan dapat digunakan pada berbagai compiler C.

| Teknologi | Kompatibilitas |
|---|---|
| C | Didukung |
| GCC | Didukung |
| Clang | Didukung |
| Microsoft Visual C | Didukung |

Untuk menggunakan fungsi `realloc()`, `malloc()`, dan `free()`, sertakan header berikut:

```c
#include <stdlib.h>
```

## Reference

- W3Schools. (n.d.). *C Reallocate Memory*. https://www.w3schools.com/c/c_memory_reallocate.php
