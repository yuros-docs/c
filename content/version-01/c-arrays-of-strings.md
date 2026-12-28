---
date: 2026-12-28
title: "C Arrays of Strings"
group: "Paket 27"
sorts: 13
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai array yang menyimpan beberapa string berdasarkan W3Schools."
---

## General

Angka pertama (`3`) adalah berapa banyak string yang dapat ditampung oleh array. Angka kedua (`10`) adalah ukuran setiap string, termasuk `\0` di bagian akhir (lihat *The Null Character*). Jadi setiap buah dapat memiliki hingga 9 huruf.

Anda dapat membayangkannya seperti sebuah tabel, di mana setiap baris adalah satu string:

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `fruits[0]` | A | p | p | l | e | `\0` | | | | |
| `fruits[1]` | B | a | n | a | n | a | `\0` | | | |
| `fruits[2]` | C | h | e | r | r | y | `\0` | | | |

Setiap baris adalah satu string. `\0` menunjukkan di mana string berakhir, dan sisa baris tidak digunakan.

### Melakukan Perulangan Melalui Array of Strings
Gunakan perulangan `for` untuk mencetak semua string di dalam array:

**Contoh**

```c
char fruits[3][10] = {"Apple", "Banana", "Cherry"};
int i;

for (i = 0; i < 3; i++) {
  printf("%s\n", fruits[i]);
}
```

> **Catatan:** Jangan menggunakan `strlen()` di sini. `strlen()` menghitung jumlah karakter dalam **satu** string, bukan jumlah string di dalam array.

Untuk mendapatkan jumlah string, gunakan `sizeof(fruits) / sizeof(fruits[0])` (`30 / 10 = 3`):

**Contoh**

```c
char fruits[3][10] = {"Apple", "Banana", "Cherry"};
int count = sizeof(fruits) / sizeof(fruits[0]);
int i;

printf("Number of strings: %d\n", count);

for (i = 0; i < count; i++) {
  printf("%s\n", fruits[i]);
}
```

### Mengakses Satu Karakter
Untuk mengakses satu karakter, gunakan dua indeks: indeks pertama memilih string-nya, dan indeks kedua memilih karakter di dalam string tersebut.

Sebagai contoh, `fruits[1][0]` adalah karakter pertama dari string kedua:

**Contoh**

```c
char fruits[3][10] = {"Apple", "Banana", "Cherry"};

printf("%c\n", fruits[1][0]);  // B
```

### Mengubah Sebuah String
Anda tidak dapat menggunakan `=` untuk memberikan nilai baru pada sebuah string di dalam array:

**Contoh**

```c
fruits[0] = "Mango";  // Error
```

Gunakan fungsi `strcpy()` sebagai gantinya (lihat *String Functions*):

**Contoh**

```c
char fruits[3][10] = {"Apple", "Banana", "Cherry"};

strcpy(fruits[0], "Mango");
printf("%s\n", fruits[0]);
```

> **Catatan:** String baru harus muat di dalam baris tersebut. `"Mango"` membutuhkan 6 karakter (5 huruf dan `\0`), sehingga muat di dalam ukuran 10. `"Watermelon"` membutuhkan 11, sehingga tidak muat.

### Contoh Kehidupan Nyata
Periksa apakah sebuah nama ada di dalam daftar tamu. Pada contoh ini, kita memeriksa apakah `"Jenny"` ada di dalam daftar.

Program membandingkan nama tersebut dengan setiap string di dalam array menggunakan `strcmp()`.

Fungsi tersebut mengembalikan `0` ketika dua string sama:

**Contoh**

```c
char guests[4][20] = {"Liam", "Anja", "Jenny", "Olivia"};
char name[] = "Jenny";
int found = 0;
int i;

for (i = 0; i < 4; i++) {
  if (strcmp(guests[i], name) == 0) {
    found = 1;
    break;
  }
}

if (found) {
  printf("%s is on the guest list\n", name);
} else {
  printf("%s is not on the guest list\n", name);
}
```

## Attribute

- Bahasa pemrograman: C
- Topik: Array 2D karakter (array of strings)
- Header yang dibutuhkan: `<stdio.h>` dan `<string.h>` (untuk `strcpy()` dan `strcmp()`)

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  char fruits[3][10] = {"Apple", "Banana", "Cherry"};
  int i;

  for (i = 0; i < 3; i++) {
    printf("%s\n", fruits[i]);
  }
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  char fruits[3][10] = {"Apple", "Banana", "Cherry"};
  int count = sizeof(fruits) / sizeof(fruits[0]);
  int i;

  printf("Number of strings: %d\n", count);

  for (i = 0; i < count; i++) {
    printf("%s\n", fruits[i]);
  }
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  char fruits[3][10] = {"Apple", "Banana", "Cherry"};
  printf("%c\n", fruits[1][0]);  // B
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>
#include <string.h>

int main() {
  char fruits[3][10] = {"Apple", "Banana", "Cherry"};
  strcpy(fruits[0], "Mango");
  printf("%s\n", fruits[0]);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>
#include <string.h>

int main() {
  char guests[4][20] = {"Liam", "Anja", "Jenny", "Olivia"};
  char name[] = "Jenny";
  int found = 0;
  int i;

  for (i = 0; i < 4; i++) {
    if (strcmp(guests[i], name) == 0) {
      found = 1;
      break;
    }
  }

  if (found) {
    printf("%s is on the guest list\n", name);
  } else {
    printf("%s is not on the guest list\n", name);
  }
  return 0;
}
```

## Security and Privacy

Saat mengubah string dengan `strcpy()`, pastikan panjang string baru (termasuk `\0`) tidak melebihi ukuran kolom array agar tidak terjadi *buffer overflow*.

## Technical Summary

- Gunakan `sizeof(array) / sizeof(array[0])` untuk menghitung jumlah string, bukan `strlen()`.
- Untuk mengubah isi string pada array, gunakan `strcpy()`.
- Untuk membandingkan string, gunakan `strcmp()`.

## Spesifications

- Standar bahasa: C
- Memerlukan header `<string.h>` untuk `strcpy()` dan `strcmp()`.

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Arrays of Strings*. https://www.w3schools.com/c/c_strings_arrays.php
