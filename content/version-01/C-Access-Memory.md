---
date: 2026-12-29T21:30:00+07:00
title: "C Access Memory"
group: C
sorts: 10
terms: "programing"
owner: Raden Roro Azka Raihanah (1251170160)
description: "Mengakses memori dinamis"
---

## General
Memori dinamis berperilaku seperti array, dengan tipe datanya ditentukan oleh tipe pointer.
Seperti halnya array, untuk mengakses sebuah elemen di memori dinamis, rujuk nomor indeksnya. Kamu juga dapat melakukan dereference pada pointer untuk mengakses elemen pertama.

`ptr[3]` mencetak 0, karena `calloc()` menuliskan angka nol ke seluruh memori yang dialokasikannya.

Memori dinamis tidak memiliki tipe datanya sendiri, ia hanyalah urutan byte. Data di dalam memori dapat diartikan sebagai suatu tipe berdasarkan tipe data dari pointer.
Dalam contoh ini, pointer ke empat byte dapat diartikan sebagai satu nilai int (4 byte) atau sebagai array berisi 4 nilai char (masing-masing 1 byte).

Pada sebagian besar komputer, empat byte dari angka 1684234849 adalah kode karakter untuk a, b, c, dan d. Itulah sebabnya memori yang sama dapat dibaca sebagai satu int, atau sebagai empat nilai char.

## Attribute
| Elemen | Fungsi |
|--------|--------|
| `ptr[0]` | Mengakses elemen berdasarkan nomor indeks |
| `*ptr` | Mengakses elemen pertama |
| `calloc()` | Mengalokasikan memori dan mengisinya dengan nol |
| `malloc()` | Mengalokasikan memori |

## Example

###  code snipet 1
```c
ptr[0] = 12;
```

###  code snipet 2
```c
*ptr = 12;
```

###  code snipet 3
```c
// Alokasikan memori
int *ptr;
ptr = calloc(4, sizeof(*ptr));

// Tulis ke memori
*ptr = 2;
ptr[1] = 4;
ptr[2] = 6;
```

###  code snipet 4
```c
// Baca dari memori
printf("%d\n", *ptr);
printf("%d %d %d", ptr[1], ptr[2], ptr[3]);
```

###  code snipet 5
```c
int *ptr1 = malloc(4);
char *ptr2 = (char*) ptr1;
ptr1[0] = 1684234849;
printf("%d is %c %c %c %c", *ptr1, ptr2[0], ptr2[1], ptr2[2], ptr2[3]);
```
## Security and Privacy

## Technical Summary
Tipe pointer menentukan cara data di memori dibaca.

## Spesifications
Akses memori dengan pointer merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
| Teknologi | Keterangan |
|-----------|------------|
| C89/C90 | Didukung |
| C99 dan setelahnya | Didukung |
| C++ | Didukung, hasil `malloc()` dan `calloc()` perlu casting |

## Reference
W3Schools. (n.d.). *C access memory*. https://www.w3schools.com/c/c_memory_access.php
