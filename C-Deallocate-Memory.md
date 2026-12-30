---
date: 2026-12-28T09:00:00+07:00
title: "Deallocate Memory"
group: "c"
sorts: 2
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Dokumentasi mengenai proses membebaskan memori yang telah dialokasikan dalam bahasa C."
---

## General

Deallocate Memory adalah proses membebaskan blok memori yang sudah tidak diperlukan lagi. Proses ini juga disebut sebagai *freeing memory*.

Memori dinamis akan tetap dialokasikan sampai memori tersebut dibebaskan atau program berakhir.

Setelah memori dibebaskan, memori tersebut dapat digunakan kembali, misalnya ketika bagian lain dari program melakukan alokasi memori.

### Free Memory

Untuk membebaskan memori, gunakan fungsi `free()`:

```c
free(pointer);
```

Parameter `pointer` merupakan pointer yang menunjuk ke alamat memori yang akan dibebaskan.

Contoh:

```c
int *ptr;
ptr = malloc(sizeof(*ptr));

free(ptr);
ptr = NULL;
```

Merupakan praktik yang baik untuk mengatur pointer menjadi `NULL` setelah memori dibebaskan. Hal ini bertujuan agar pointer tidak digunakan secara tidak sengaja.

Jika tetap menggunakan memori setelah dibebaskan, hal tersebut dapat merusak data di bagian lain program atau menyebabkan program mengalami crash.

## Attribute

- `free()`: Fungsi untuk membebaskan memori yang telah dialokasikan.
- `pointer`: Pointer yang menunjuk ke alamat memori yang akan dibebaskan.
- `NULL`: Nilai yang digunakan untuk menandai bahwa pointer tidak menunjuk ke alamat memori mana pun.
- `malloc()`: Fungsi untuk mengalokasikan memori secara dinamis.
- `calloc()`: Fungsi untuk mengalokasikan memori secara dinamis dan menginisialisasi seluruh byte memori menjadi nol.

## Example

### Code Snippet 1 – Membebaskan Memori

Contoh program yang menggunakan pemeriksaan kesalahan dan membebaskan memori setelah selesai digunakan.

```c
int *ptr;
ptr = malloc(sizeof(*ptr)); // Mengalokasikan memori untuk satu integer

// Jika memori tidak dapat dialokasikan, tampilkan pesan dan akhiri fungsi main()
if (ptr == NULL) {
  printf("Tidak dapat mengalokasikan memori");
  return 1;  // Keluar dari program dengan kode kesalahan
}

// Mengatur nilai integer
*ptr = 20;

// Menampilkan nilai integer
printf("Nilai Integer: %d\n", *ptr);

// Membebaskan memori yang telah dialokasikan
free(ptr);

// Mengatur pointer menjadi NULL agar tidak digunakan secara tidak sengaja
ptr = NULL;
```

### Code Snippet 2 – Memory Leak

*Memory Leak* terjadi ketika memori dinamis telah dialokasikan, tetapi tidak pernah dibebaskan.

Jika *memory leak* terjadi di dalam perulangan atau fungsi yang sering dipanggil, penggunaan memori dapat menjadi terlalu besar dan menyebabkan komputer berjalan lebih lambat.

Risiko *memory leak* dapat terjadi ketika pointer yang menunjuk ke memori dinamis hilang sebelum memori tersebut dibebaskan. Hal ini bisa terjadi secara tidak sengaja, sehingga penting untuk berhati-hati dan mengelola pointer dengan baik.

Berikut beberapa contoh bagaimana pointer ke memori dinamis dapat hilang.

**Contoh 1 – Pointer Ditimpa**

```c
int x = 5;
int *ptr;
ptr = calloc(2, sizeof(*ptr));
ptr = &x;
```

Pada contoh ini, setelah pointer diubah agar menunjuk ke `x`, memori yang sebelumnya dialokasikan oleh `calloc()` tidak dapat diakses lagi.

Ilustrasi:

Sebelum pointer diubah:

```text
ptr = calloc(2, sizeof(*ptr));

ptr
 |
 v
+---+---+
| 0 | 0 |
+---+---+
```

Pointer `ptr` menunjuk ke memori yang dialokasikan oleh `calloc()`.

Setelah pointer diubah:

```text
ptr = &x;

ptr
 |
 v
 x = 5

+---+---+
| 0 | 0 |
+---+---+
```

Sekarang `ptr` menunjuk ke variabel `x`. Memori yang sebelumnya dialokasikan oleh `calloc()` masih digunakan, tetapi tidak ada pointer yang menunjuk ke sana. Akibatnya, memori tersebut tidak dapat dibebaskan lagi.

**Contoh 2 – Pointer Hanya Ada di Dalam Fungsi**

```c
void myFunction() {
  int *ptr;
  ptr = malloc(sizeof(*ptr));
}

int main() {
  myFunction();
  printf("The function has ended");
  return 0;
}
```

Pada contoh ini, memori yang dialokasikan di dalam fungsi tetap dialokasikan meskipun fungsi telah selesai dijalankan. Namun, memori tersebut tidak dapat diakses lagi karena pointer yang menunjuk ke memori tersebut sudah hilang.

Salah satu cara untuk mencegah masalah ini adalah membebaskan memori sebelum fungsi berakhir.

Ketika `myFunction()` dijalankan:

```text
ptr
 |
 v
 ?
```

Pointer `ptr` menunjuk ke memori yang dialokasikan oleh `malloc()`.

Setelah `myFunction()` berakhir:

```text
 ?
```

Memori masih dialokasikan, tetapi pointer yang menunjuk ke memori tersebut sudah hilang.

Hal ini terjadi karena `ptr` merupakan variabel lokal yang akan dihapus ketika fungsi berakhir, sedangkan memori yang dialokasikan tidak ikut dibebaskan.

**Contoh 3 – Pointer Hilang Ketika Realokasi Gagal**

```c
int* ptr;
ptr = malloc(sizeof(*ptr));
ptr = realloc(ptr, 2*sizeof(*ptr));
```

Jika `realloc()` tidak dapat mengalokasikan ulang memori, fungsi tersebut akan mengembalikan pointer `NULL`, sementara memori awal tetap dialokasikan.

Pada contoh ini, jika `realloc()` gagal, pointer `NULL` akan diberikan ke variabel `ptr` dan menimpa alamat memori sebelumnya. Akibatnya, alamat memori awal tidak dapat diakses lagi.

Sebelum realokasi:

```text
ptr = malloc(sizeof(*ptr));

ptr
 |
 v
 ?
```

Pointer `ptr` menunjuk ke memori yang dialokasikan oleh `malloc()`.

Setelah realokasi gagal:

```text
ptr = realloc(ptr, 2*sizeof(*ptr));

ptr = NULL

 ?
```

Jika `realloc()` gagal, fungsi akan mengembalikan `NULL`. Nilai `NULL` disimpan ke dalam `ptr`, sehingga alamat memori awal hilang.

Untuk menghindari masalah ini, simpan hasil `realloc()` ke dalam pointer kedua terlebih dahulu, kemudian periksa apakah pointer tersebut bernilai `NULL`, seperti yang telah dijelaskan pada materi **Reallocate Memory**.

## Security and Privacy

Beberapa hal yang perlu diperhatikan dalam pengelolaan memori:

- Jangan menggunakan memori yang sudah dibebaskan menggunakan `free()`.
- Atur pointer menjadi `NULL` setelah memori dibebaskan untuk mencegah penggunaan pointer secara tidak sengaja.
- Selalu periksa nilai `NULL` untuk memastikan alokasi memori berhasil.
- Hindari *memory leak* dengan membebaskan memori yang sudah tidak digunakan.
- Kelola pointer dengan baik agar alamat memori yang dialokasikan tidak hilang sebelum dibebaskan.

## Technical Summary

Dalam pengelolaan memori pada bahasa C, terdapat beberapa hal penting yang perlu diperhatikan:

1. **Pemeriksaan Kesalahan:** Selalu periksa nilai `NULL` untuk mengetahui apakah proses alokasi memori berhasil atau tidak.
2. **Mencegah Memory Leak:** Selalu bebaskan memori yang sudah tidak digunakan agar program tidak mengalami penurunan kinerja atau crash akibat kehabisan memori.
3. **Mengatur Pointer Menjadi NULL:** Setelah membebaskan memori, atur pointer menjadi `NULL` agar tidak digunakan secara tidak sengaja.

## Specifications

| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | C |
| Fungsi pembebasan memori | `free()` |
| Fungsi alokasi memori | `malloc()` |
| Fungsi alokasi memori dengan inisialisasi nol | `calloc()` |
| Fungsi realokasi memori | `realloc()` |
| Tipe data | Pointer |
| Penanda pointer kosong | `NULL` |
| Satuan ukuran memori | Byte |

## Compatibility

Fungsi `free()` merupakan bagian dari pustaka standar C dan dapat digunakan bersama fungsi alokasi memori lainnya.

| Teknologi | Kompatibilitas |
|---|---|
| C | Didukung |
| GCC | Didukung |
| Clang | Didukung |
| Microsoft Visual C | Didukung |

Untuk menggunakan fungsi `free()`, `malloc()`, dan `calloc()`, sertakan header berikut:

```c
#include <stdlib.h>
```

## Reference

- W3Schools. (n.d.). *C Deallocate Memory*. https://www.w3schools.com/c/c_memory_free.php
