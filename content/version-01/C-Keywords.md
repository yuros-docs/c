---
date: 2026-12-27T19:16:00+07:00
title: "C Keywords"
group: "C Programming"
sorts: 7
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Daftar kata kunci dalam bahasa C"
---

## General

Keyword adalah kata yang telah dicadangkan oleh bahasa C sehingga tidak dapat digunakan sebagai nama variabel.

| Kelompok | Keyword |
|---|---|
| Tipe data | `char` `int` `float` `double` `void` `_Bool` `_Complex` `_Imaginary` |
| Pengubah tipe | `short` `long` `signed` `unsigned` `const` `volatile` `restrict` `_Atomic` |
| Percabangan | `if` `else` `switch` `case` `default` |
| Perulangan dan lompatan | `for` `while` `do` `break` `continue` `goto` `return` |
| Tipe bentukan | `struct` `union` `enum` `typedef` |
| Penyimpanan | `auto` `register` `static` `extern` `_Thread_local` |
| Lainnya | `sizeof` `inline` `_Alignas` `_Alignof` `_Generic` `_Noreturn` `_Static_assert` |

Daftar ini mengacu pada C11. C23 menambahkan beberapa keyword, misalnya `bool`, `true`, `false`, `nullptr`.

### Penjelasan Kelompok
Keyword tipe data menentukan jenis nilai yang disimpan. Pengubah tipe mengatur sifat atau ukurannya. Keyword percabangan dan perulangan mengatur alur program. Tipe bentukan digunakan untuk membuat tipe sendiri, sedangkan keyword penyimpanan mengatur masa hidup dan jangkauan variabel.

## Attribute

- **Peka huruf besar dan kecil:** `int` berbeda dengan `Int`.

## Example

###  code snipet 1

**const**

```c
#include <stdio.h>

int main(void) {
    const int DENDA = 500;
    printf("Rp%d\n", DENDA * 3);
    return 0;
}
```

Nilai yang dideklarasikan dengan `const` tidak dapat diubah.

###  code snipet 2

**continue dan break**

```c
#include <stdio.h>

int main(void) {
    for (int i = 1; i <= 10; i++) {
        if (i == 2) continue;
        if (i == 5) break;
        printf("%d ", i);
    }
    return 0;
}
```

`continue` melewati satu iterasi, sedangkan `break` menghentikan perulangan.

###  code snipet 3

**typedef**

```c
#include <stdio.h>

int main(void) {
    typedef unsigned int Stok;
    Stok s = 25;
    printf("%u\n", s);
    return 0;
}
```

Memberikan nama lain pada suatu tipe data.

###  code snipet 4

**sizeof**

```c
#include <stdio.h>

int main(void) {
    printf("%zu %zu\n", sizeof(char), sizeof(int));
    return 0;
}
```

Menghitung ukuran tipe data dalam byte.

###  code snipet 5

**_Generic**

```c
#include <stdio.h>

#define JENIS(x) _Generic((x), int: "int", double: "double", default: "lain")

int main(void) {
    printf("%s %s\n", JENIS(1), JENIS(1.5));
    return 0;
}
```

Memilih hasil berdasarkan tipe data.

## Security and Privacy

`const` mencegah perubahan yang tidak disengaja, tetapi bukan bentuk enkripsi. Jangan menyimpan kata sandi di dalam kode.

## Technical Summary

Ukuran `int`, `long`, dan tipe lainnya dapat berbeda antarsistem.

## Spesifications

- Standar acuan: C11
- Keyword tambahan tersedia pada C23

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| C99 | Sebagian | Belum memiliki `_Generic`, `_Atomic`, dan lainnya |
| C11 | Ya | Sesuai dengan daftar |
| C++ | Sebagian | Daftar keyword berbeda |

## Reference

- W3Schools. (n.d.). *C keywords*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_ref_keywords.php
