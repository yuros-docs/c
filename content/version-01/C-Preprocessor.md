---
date: 2026-12-27T19:16:00+07:00
title: "C Preprocessor"
group: "C Programming"
sorts: 8
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Perintah yang diproses sebelum kompilasi"
---

## General

Preprocessor memproses perintah yang diawali tanda `#` sebelum kode dikompilasi.

| Perintah | Fungsi |
|---|---|
| `#include` | Menempelkan isi header |
| `#define` / `#undef` | Membuat / menghapus macro |
| `#ifdef` / `#ifndef` | Jika macro ada / tidak ada |
| `#if` `#elif` `#else` `#endif` | Percabangan sebelum compile |
| `#error` | Menghentikan compile dengan pesan |
| `#pragma` | Instruksi khusus compiler |
| `#line` | Mengubah nomor baris yang dilaporkan |

### Operator Preprocessor
| Operator | Fungsi |
|---|---|
| `defined` | Memeriksa apakah macro telah didefinisikan |
| `#` | Mengubah parameter macro menjadi string |
| `##` | Menggabungkan dua nama menjadi satu |

### Macro Bawaan
| Macro | Isi |
|---|---|
| `__FILE__` | Nama berkas sumber |
| `__LINE__` | Nomor baris saat ini |
| `__DATE__` | Tanggal kompilasi |
| `__TIME__` | Waktu kompilasi |
| `__STDC__` | Bernilai 1 jika compiler mengikuti standar C |
| `__STDC_VERSION__` | Versi standar C |

## Attribute

- **Waktu pemrosesan:** sebelum kompilasi.
- **Sifat macro:** hanya mengganti teks tanpa memeriksa tipe data.

## Example

###  code snipet 1

**define**

```c
#include <stdio.h>
#define MAKS_PINJAM 3

int main(void) {
    printf("%d\n", MAKS_PINJAM);
    return 0;
}
```

Nama macro diganti dengan nilainya sebelum kompilasi.

###  code snipet 2

**ifdef**

```c
#include <stdio.h>
#define DEBUG

int main(void) {
#ifdef DEBUG
    puts("Mode debug");
#endif
    return 0;
}
```

Kode hanya disertakan jika `DEBUG` telah didefinisikan.

###  code snipet 3

**Macro dengan tanda kurung**

```c
#include <stdio.h>
#define KUADRAT(x) ((x) * (x))

int main(void) {
    printf("%d\n", KUADRAT(2 + 3));
    return 0;
}
```

Tanda kurung memastikan hasilnya 25, bukan 11.

###  code snipet 4

**Stringify**

```c
#include <stdio.h>
#define TEKS(x) #x

int main(void) {
    puts(TEKS(Chavia));
    return 0;
}
```

Operator `#` mengubah argumen menjadi teks.

###  code snipet 5

**Lokasi kode**

```c
#include <stdio.h>

int main(void) {
    printf("%s baris %d\n", __FILE__, __LINE__);
    return 0;
}
```

Berguna untuk menelusuri sumber masalah.

## Security and Privacy

Macro dapat mengevaluasi argumen lebih dari sekali, sehingga hindari penulisan seperti `KUADRAT(i++)`. Jangan menyimpan kunci rahasia dalam `#define`.

## Technical Summary

Hasil preprocessing dapat dilihat dengan perintah `gcc -E file.c`.

## Spesifications

- Awalan: `#`
- `#pragma once` didukung banyak compiler, tetapi bukan bagian dari standar

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| GCC | Ya | Mendukung `#pragma once` |
| Clang | Ya | Mendukung `#pragma once` |
| C++ | Ya | Preprocessor serupa |

## Reference

- W3Schools. (n.d.). *C preprocessor directives*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_ref_preprocessor.php
