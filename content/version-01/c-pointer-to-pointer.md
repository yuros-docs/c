---
date: 2026-12-28
title: "C Pointer to Pointer"
group: "Paket 27"
sorts: 20
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai *pointer to pointer* (*double pointer* `**pptr`) untuk menyimpan alamat dari *pointer* lain."
---

## General

### Pointer to Pointer
Kamu juga dapat memiliki sebuah ***pointer* yang menunjuk ke *pointer* lain**. Ini disebut ***pointer to pointer*** (atau "*double pointer*").

Ini mungkin terdengar membingungkan pada awalnya, tetapi sebenarnya hanya satu langkah tambahan: sebuah *pointer* yang menyimpan *alamat dari pointer lain*.

> **Bayangkan seperti ini:** Sebuah *pointer* biasa seperti sebuah catatan dengan alamat di atasnya. *Pointer to pointer* seperti catatan lain yang memberi tahumu di mana catatan pertama itu disimpan.
>
> **Catatan:** *Pointer to pointer* bukanlah sesuatu yang perlu sering kamu gunakan sebagai pemula. Namun, kamu mungkin akan melihatnya di program yang lebih lanjut, jadi ada baiknya memahami artinya dan cara kerjanya.

Mari kita lihat contoh sederhana untuk memahami cara kerjanya:

```c
int myNum = 10;       // normal variable
int *ptr = &myNum;    // pointer to int
int **pptr = &ptr;    // pointer to pointer

printf("myNum = %d\n", myNum);
printf("*ptr = %d\n", *ptr);
printf("**pptr = %d\n", **pptr);
```

Hasil:
```text
myNum = 10
*ptr = 10
**pptr = 10
```

Inilah yang terjadi langkah demi langkah:
- `myNum` menyimpan nilai `10`.
- `ptr` menyimpan alamat dari `myNum`.
- `pptr` menyimpan alamat dari `ptr`.
- `*ptr` memberikan nilai dari `myNum`.
- `**pptr` juga memberikan nilai dari `myNum`, dengan mengikuti kedua *pointer*.

Jadi:
- `*ptr` = nilai dari `myNum`
- `**pptr` = nilai dari `myNum` melalui kedua level

### Visualize a Pointer to Pointer
Pilih ekspresi untuk melihat bagian memori yang dibacanya (`pptr`, `*pptr`, `**pptr`):

```c
int myNum = 10;
int *ptr = &myNum;
int **pptr = &ptr;
printf("%p\n", pptr);
```

| Variabel | Nilai di Memori | Alamat Memori |
| :---: | :---: | :---: |
| `int** pptr` | `0x7ffe5367e048` | `0x7ffe5367e050` |
| `int* ptr` | `0x7ffe5367e044` | `0x7ffe5367e048` |
| `int myNum` | `10` | `0x7ffe5367e044` |

`pptr` memberikan nilai yang tersimpan di dalam `pptr`: alamat memori dari `ptr`.

### Changing Values Through a Pointer to Pointer
Karena `**pptr` mengakses variabel aslinya, kamu juga dapat menggunakannya untuk mengubah nilai variabel tersebut:

```c
int myNum = 5;
int *ptr = &myNum;
int **pptr = &ptr;

**pptr = 20; // changes myNum

printf("myNum = %d\n", myNum); // prints 20
```

### Summary
- ***Pointer to pointer*** menyimpan alamat dari *pointer* lain.
- `*ptr` memberikan nilai dari sebuah variabel.
- `**pptr` memberikan nilai yang sama dengan mengikuti kedua *pointer*.
- Ini dapat berguna saat **meneruskan *pointer* ke fungsi** atau bekerja dengan struktur data yang kompleks.

### Exercise
Apa yang disimpan oleh sebuah *pointer to pointer*?

- *The value of a variable*
- *The memory address of another pointer*
- *Two values*
- *The size of a pointer*

## Attribute

- Bahasa pemrograman: C
- Topik: *Pointer to pointer* (*double pointer* `**`)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNum = 10;
  int *ptr = &myNum;
  int **pptr = &ptr;

  printf("myNum = %d\n", myNum);
  printf("*ptr = %d\n", *ptr);
  printf("**pptr = %d\n", **pptr);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNum = 10;
  int *ptr = &myNum;
  int **pptr = &ptr;

  printf("%p\n", pptr);
  printf("%p\n", *pptr);
  printf("%d\n", **pptr);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNum = 5;
  int *ptr = &myNum;
  int **pptr = &ptr;

  **pptr = 20;
  printf("myNum = %d\n", myNum);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int x = 7;
  int *p = &x;
  int **pp = &p;

  printf("x before: %d\n", x);
  **pp = 99;
  printf("x after: %d\n", x);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  char letter = 'C';
  char *p = &letter;
  char **pp = &p;

  printf("%c\n", **pp);
  return 0;
}
```

## Security and Privacy

*Double pointer* menambah tingkat indireksi memori; pastikan setiap level *pointer* sudah diinisialisasi dengan valid sebelum dilakukan *dereference* agar tidak memicu *crash* atau *undefined behavior*.

## Technical Summary

- Deklarasi *pointer to pointer* menggunakan dua tanda bintang (`int **pptr`).
- `pptr` berisi alamat `ptr`, `*pptr` berisi alamat `myNum`, dan `**pptr` mengakses nilai `myNum`.
- Modifikasi melalui `**pptr` langsung mengubah nilai variabel asli.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh *multi-level pointers* |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Format alamat memori bergantung pada arsitektur |

## Reference

- W3Schools. (n.d.). *C Pointer to Pointer*. https://www.w3schools.com/c/c_pointer_to_pointer.php
