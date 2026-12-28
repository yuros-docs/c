| title | C Array Size |
| :--- | :--- |
|date | 2026-12-28 |
| group | Paket 27 |
| sorts | 2 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai cara mengetahui ukuran dan jumlah elemen array menggunakan operator sizeof. |

## General

### Get Array Size
Untuk mendapatkan ukuran sebuah array, Anda dapat menggunakan operator `sizeof`:

**Contoh**

```c
int myNumbers[] = {10, 25, 50, 75, 100};
printf("%zu", sizeof(myNumbers));  // Prints 20
```

> **Catatan:** Mengapa hasilnya menunjukkan `20` alih-alih `5`, padahal array tersebut berisi 5 elemen?

Itu karena operator `sizeof` mengembalikan ukuran suatu tipe dalam satuan **byte**.

Anda telah belajar dari bab *Data Types* bahwa tipe `int` biasanya berukuran 4 byte, sehingga dari contoh di atas, `4 x 5` (*4 byte x 5 elemen*) = **20 byte**.

Gambar di bawah menunjukkan array di dalam memori. Setiap kotak adalah satu byte, dan setiap elemen menggunakan 4 kotak:

| Nilai | `10` | `25` | `50` | `75` | `100` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Byte** | 4 byte | 4 byte | 4 byte | 4 byte | 4 byte |
| **Indeks** | `[0]` | `[1]` | `[2]` | `[3]` | `[4]` |

`5 elements x 4 bytes = 20 bytes`

Mengetahui ukuran memori sebuah array sangat berguna saat Anda bekerja dengan program yang lebih besar yang membutuhkan manajemen memori yang baik.

Namun bagaimana jika Anda hanya ingin mengetahui berapa banyak elemen yang disimpan oleh array tersebut?

### Get the Number of Elements
Jika Anda ingin mengetahui berapa banyak elemen yang dimiliki sebuah array, Anda dapat menggunakan rumus berikut, yang membagi total ukuran array dengan ukuran satu elemen:

**Contoh**

```c
int myNumbers[] = {10, 25, 50, 75, 100};
int length = sizeof(myNumbers) / sizeof(myNumbers[0]);

printf("%d", length);  // Prints 5
```

Rumus `sizeof` bekerja untuk array dengan tipe apa pun dan ukuran berapa pun:

**Contoh**

```c
double myValues[] = {1.1, 2.2, 3.3};
int length = sizeof(myValues) / sizeof(myValues[0]);

printf("%d", length);  // Prints 3
```

> Di bab berikutnya, Anda akan melihat cara menggunakan rumus ini untuk membuat perulangan yang secara otomatis menyesuaikan dengan ukuran array.

## Attribute

- Bahasa pemrograman: C
- Topik: Operator `sizeof` pada array
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {10, 25, 50, 75, 100};
  printf("%zu", sizeof(myNumbers));  // Prints 20
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {10, 25, 50, 75, 100};
  int length = sizeof(myNumbers) / sizeof(myNumbers[0]);

  printf("%d", length);  // Prints 5
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  double myValues[] = {1.1, 2.2, 3.3};
  int length = sizeof(myValues) / sizeof(myValues[0]);

  printf("%d", length);  // Prints 3
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};
  printf("%zu", sizeof(myNumbers));
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};
  printf("%zu", sizeof(myNumbers[0]));
  return 0;
}
```

## Security and Privacy

Menghitung jumlah elemen array dengan benar menggunakan `sizeof` membantu mencegah kesalahan akses memori di luar batas array (*index out of bounds*).

## Technical Summary

- `sizeof(array)` mengembalikan total ukuran memori dalam byte.
- Jumlah elemen array dihitung dengan rumus `sizeof(array) / sizeof(array[0])` dan bekerja untuk semua tipe data.

## Spesifications

- Standar bahasa: C
- Format specifier untuk mencetak hasil `sizeof` pada contoh terbaru W3Schools adalah `%zu`.

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Ukuran `int` umumnya 4 byte pada arsitektur modern |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Array Size*. https://www.w3schools.com/c/c_arrays_size.php
