---
date: 2026-12-28
title: "C Pointers Code Challenge"
group: "Paket 27"
sorts: 21
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Tantangan pemrograman bahasa C untuk membuat variabel *pointer* dan mencetak nilainya melalui *dereference*."
---

## General

### Tantangan: Membuat Sebuah Pointer (*Challenge: Create a Pointer*)
Uji pemahamanmu mengenai ***pointer* di C** dengan menyelesaikan tantangan kode kecil ini.

#### Instruksi (*Instructions*)
Di dalam `main()`, selesaikan langkah-langkah berikut:
1. Deklarasikan sebuah variabel `int` bernama `x` dan simpan nilai `10` di dalamnya
2. Deklarasikan sebuah *pointer* bernama `ptr` yang menunjuk ke `x`
3. Cetak nilai `x` dengan melakukan *dereference* pada `ptr`

```c
#include <stdio.h>

int main() {
  // Write your code here

  return 0;
}
```

## Attribute

- Bahasa pemrograman: C
- Topik: Latihan dasar *pointer* dan *dereference*
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  // Write your code here

  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int x = 10;
  int *ptr = &x;
  printf("%d", *ptr);

  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int x = 10;
  int *ptr = &x;
  printf("Value: %d\n", *ptr);

  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int x = 10;
  int *ptr = &x;
  printf("Address: %p\n", ptr);
  printf("Value: %d\n", *ptr);

  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int x = 10;
  int *ptr = &x;
  *ptr = 25;
  printf("%d\n", *ptr);

  return 0;
}
```

## Security and Privacy

Tidak ada risiko keamanan khusus pada latihan ini karena hanya melibatkan satu variabel lokal dan satu *pointer* yang terinisialisasi dengan benar.

## Technical Summary

- Variabel `x` dideklarasikan bertipe `int` dengan nilai `10`.
- *Pointer* `ptr` menyimpan alamat memori dari `x` menggunakan `&x`.
- Operator `*` (*dereference*) digunakan untuk membaca nilai `x` melalui `ptr`.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Pointer Code Challenge*. https://www.w3schools.com/c/c_challenges_pointers.php
