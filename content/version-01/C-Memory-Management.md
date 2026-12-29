---
date: 2026-12-29T21:40:00+07:00
title: "C Memory Management"
group: C
sorts: 8
terms: "programming"
owner: Raden Roro Azka Raihanah (1251770160)
description: Penjelasan tentang manajemen memori dalam bahasa C
--- 

## General
Manajemen Memori C (C Memory Management)
Coba Mode Petualangan
Manajemen memori adalah proses menangani seberapa banyak memori yang digunakan program melalui berbagai operasi.

Memori dalam C
Memahami cara kerja memori dalam C itu penting. Ketika kamu membuat variabel dasar, C akan secara otomatis memesan ruang untuk variabel tersebut. Variabel int misalnya, biasanya akan menempati 4 byte memori, sedangkan variabel double akan menempati 8 byte memori. Kamu dapat menggunakan operator sizeof untuk mencari ukuran dari tipe yang berbeda:

## Attribute
|  Elemen | Fungsi |
|---------|--------|
| `sizeof | Mengetahui ukuran tipe data atau variabel |
|`malloc()| Mengalokasikan memori |
|`calloc()| Mengalokasikan memori berisi nol |
|`realloc()|Mengubah ukuran memori |
| `free() | Membebaskan memori |

## Example

### code snipet 1
```
int myInt;
float myFloat;
double myDouble;
char myChar;

printf("%zu\n", sizeof(myInt));      // 4 byte
printf("%zu\n", sizeof(myFloat));    // 4 byte
printf("%zu\n", sizeof(myDouble));   // 8 byte
printf("%zu\n", sizeof(myChar));     // 1 byte
```

Mengapa ini penting untuk diketahui? Jika kamu membuat program yang menempati memori terlalu banyak, atau tidak diperlukan, hal itu dapat mengakibatkan performa yang lambat dan buruk.
Dalam C, kamu harus mengelola memori sendiri. Ini adalah tugas yang rumit, tetapi juga cukup ampuh bila digunakan dengan benar: Mengelola memori komputer dengan tepat akan mengoptimalkan performa program, sehingga berguna jika kamu tahu cara melepaskan memori ketika sudah tidak dibutuhkan lagi dan hanya menggunakan sesedikit yang diperlukan untuk tugas tersebut.
Di bab-bab sebelumnya kamu telah belajar tentang alamat memori dan pointer. Keduanya memiliki peran penting dalam manajemen memori, karena memungkinkan untuk bekerja langsung dengan memori melalui pointer.
Tetapi berhati-hatilah; pointer harus ditangani dengan cermat, karena ada kemungkinan merusak data yang tersimpan di alamat memori lain.

Manajemen Memori
Manajemen memori adalah proses menangani seberapa banyak memori yang digunakan program melalui alokasi, realokasi, dan dealokasi (sering disebut sebagai "membebaskan" atau freeing). Kami akan memperkenalkan masing-masing topik ini di bab-bab berikut.
Berikut adalah langkah-langkah ketika kamu bekerja dengan memori dinamis:

### code snipet 2
```
int *ptr = malloc(sizeof(*ptr));
```
###  code snipet 3
```
ptr[0] = 12;
```
###  code snipet 4
```
ptr = realloc(ptr, 2 * sizeof(*ptr));
```
###  code snipet 5
```
free(ptr);
```

1. Alokasi (Allocate)
   malloc() / calloc()
        ↓
2. Akses (Access)
   ptr[0] = 12;
        ↓
3. Realokasi (Reallocate)
   realloc()
        ↓
4. Bebaskan (Free)
   free()

## Security and Privacy
Kesalahan mengelola memori dapat menyebabkan memory leak, buffer overflow, atau pemakaian memori yang sudah dibebaskan. Data sensitif juga bisa tertinggal di memori, jadi hapus sebelum memori dibebaskan.

## Technical Summary
Memori dinamis tetap terpakai sampai dibebaskan dengan free() atau program berakhir.

## Spesifications
'malloc()', calloc(), realloc(), dan free() merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
|  Teknologi |  Keterangan  |
|------------|--------------|
|   C89/C90  |  Didukung    |
|C99 & setelahnya |Didukung |
|     C++    |   Didukung, tetapi lebih sering memakai 'new', 'delete, dan smart pointer |

## Reference
W3Schools. (n.d.). C memory management. https://www.w3schools.com/c/c memory management.php
