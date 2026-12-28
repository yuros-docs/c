---
date: 2026-12-28
title: "C Memory Address "
group: "Paket 27"
sorts: 16
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "okumentasi bahasa pemrograman C mengenai alamat memori (*memory address*), operator referensi (`&`), dan format specifier `%p`."
---

## General

### Alamat Memori
Saat sebuah variabel dibuat di C, nilainya disimpan di suatu tempat di dalam memori komputer.

**Alamat memori (*memory address*)** adalah lokasi tempat variabel tersebut disimpan.

Untuk mendapatkan alamat memori dari sebuah variabel, gunakan ***reference operator*** (`&`), dan cetak menggunakan *format specifier* `%p`:

```c
int myAge = 43;
printf("%p", &myAge); // Outputs 0x7ffe5367e044
```

> **Catatan:** Alamat memori ditulis dalam bentuk heksadesimal (`0x..`). Kamu kemungkinan besar tidak akan mendapatkan hasil yang persis sama pada programmu, karena hal ini bergantung pada di mana variabel disimpan di komputermu.

Kamu dapat membayangkan memori sebagai deretan kotak panjang, di mana setiap kotak memiliki alamatnya sendiri. `myAge` memberikan nilai di dalam kotak, dan `&myAge` memberikan alamat dari kotak tersebut:

| Variabel / Alamat | Kotak Sebelumnya | `myAge` | Kotak Berikutnya |
| :---: | :---: | :---: | :---: |
| Nilai | — | `43` | — |
| Alamat | `0x7ffe5367e040` | `0x7ffe5367e044` | `0x7ffe5367e048` |

> **Tip:** Kamu sudah menggunakan operator `&` pada bab **User Input**: `scanf("%d", &myNum)`. Operator tersebut memberikan alamat memori dari `myNum` kepada `scanf()`, sehingga fungsi tersebut tahu di mana harus menyimpan angka yang diketik pengguna.

Variabel yang menyimpan alamat memori disebut **pointer**. *Pointer* memungkinkanmu bekerja langsung dengan data di dalam memori komputer, dan merupakan salah satu hal yang membuat C menonjol dibandingkan bahasa pemrograman lain, seperti **Python** dan **Java**.

Kamu akan mempelajari lebih lanjut mengenai *pointer* pada bab berikutnya.

## Attribute

- Bahasa pemrograman: C
- Topik: Alamat memori, operator referensi `&`, *format specifier* `%p`
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myAge = 43;
  printf("%p", &myAge);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myAge = 43;
  printf("Nilai: %d\n", myAge);
  printf("Alamat: %p\n", &myAge);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNum;
  printf("Type a number: \n");
  scanf("%d", &myNum);
  printf("Alamat penyimpanan: %p\n", &myNum);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  char grade = 'A';
  printf("%p\n", &grade);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  double score = 95.5;
  printf("%p\n", &score);
  return 0;
}
```

## Security and Privacy

Menampilkan alamat memori mentah ke pengguna akhir tidak disarankan dalam aplikasi produksi karena dapat membantu penyerang memetakan tata letak memori program. Dalam tahap pembelajaran dan *debugging*, penggunaannya tetap aman.

## Technical Summary

- Operator `&` (*reference operator*) digunakan untuk mengambil alamat memori dari sebuah variabel.
- *Format specifier* `%p` digunakan dengan `printf()` untuk menampilkan alamat memori dalam format heksadesimal (`0x..`).
- Nilai alamat memori dapat berbeda setiap kali program dijalankan karena sistem operasi menentukan alokasi memori secara dinamis.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung operator `&` dan format `%p` |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Nilai alamat heksadesimal bergantung pada OS/arsitektur |

## Reference

- W3Schools. (n.d.). *C Memory Address*. https://www.w3schools.com/c/c_memory_address.php
