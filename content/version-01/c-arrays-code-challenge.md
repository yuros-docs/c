| title | C Arrays Code Challenge |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 6 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Tantangan kode (Code Challenge) materi C Arrays berdasarkan W3Schools. |

## General

### Tantangan: Membuat Array Sederhana
Uji pemahaman Anda tentang **C arrays** dengan menyelesaikan tantangan koding kecil berikut.

### Instruksi
Di dalam `main()`, selesaikan langkah-langkah berikut:

1. Deklarasikan sebuah array `int` bernama `numbers` dengan 5 elemen
2. Tetapkan elemen pertama (`numbers[0]`) ke `10`
3. Tetapkan elemen terakhir (`numbers[4]`) ke `50`
4. Cetak elemen pertama dan terakhir menggunakan `printf`

```c
#include <stdio.h>

int main() {
  // 1) Declare an int array named numbers with 5 elements

  // 2) Set numbers[0] to 10
  // 3) Set numbers[4] to 50

  // 4) Print numbers[0]
  // 5) Print numbers[4]

  return 0;
}
```

## Attribute

- Bahasa pemrograman: C
- Topik: Latihan / Code Challenge materi C Arrays
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int numbers[5];

  numbers[0] = 10;
  numbers[4] = 50;

  printf("%d\n", numbers[0]);
  printf("%d\n", numbers[4]);

  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int numbers[5] = {10, 0, 0, 0, 50};
  printf("%d\n%d\n", numbers[0], numbers[4]);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int numbers[5];
  numbers[0] = 10;
  numbers[4] = 50;
  printf("First: %d\n", numbers[0]);
  printf("Last: %d\n", numbers[4]);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int numbers[5] = {10, 20, 30, 40, 50};
  printf("%d\n", numbers[0]);
  printf("%d\n", numbers[4]);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int numbers[5] = {10, 20, 30, 40, 50};
  int length = sizeof(numbers) / sizeof(numbers[0]);
  printf("%d\n", numbers[0]);
  printf("%d\n", numbers[length - 1]);
  return 0;
}
```

## Security and Privacy

Pastikan indeks yang diakses berada dalam rentang `0` sampai `4` untuk array berukuran `5` agar tidak terjadi akses memori di luar batas (*out-of-bounds*).

## Technical Summary

- Array dengan 5 elemen memiliki indeks dari `[0]` (pertama) sampai `[4]` (terakhir).

## Spesifications

- Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Arrays Code Challenge*. https://www.w3schools.com/c/c_challenges_arrays.php
