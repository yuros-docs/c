---
date: 2026-12-28
title: "C Pointers"
group: "Paket 27"
sorts: 17
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: " Dokumentasi bahasa pemrograman C mengenai konsep *pointer*, cara membuat dan melakukan *dereference*, dua cara deklarasi, serta catatan penting penggunaan *pointer*."
---


## General

### Membuat Pointer
Kamu telah belajar pada bab sebelumnya bahwa kita bisa mendapatkan **alamat memori** dari sebuah variabel dengan *reference operator* `&`:

```c
int myAge = 43; // an int variable

printf("%d", myAge);  // Outputs the value of myAge (43)
printf("%p", &myAge); // Outputs the memory address of myAge (0x7ffe5367e044)
```

**Pointer** adalah sebuah variabel yang menyimpan **alamat memori** dari variabel lain sebagai nilainya.

Variabel *pointer* menunjuk ke sebuah variabel dengan **tipe data** tertentu (seperti `int`), dan dibuat menggunakan operator `*`.

Alamat dari variabel yang sedang digunakan ditetapkan ke *pointer*:

```c
int myAge = 43;     // An int variable
int* ptr = &myAge;  // A pointer variable, with the name ptr, that stores the address of myAge

// Output the value of myAge (43)
printf("%d\n", myAge);

// Output the memory address of myAge (0x7ffe5367e044)
printf("%p\n", &myAge);

// Output the memory address of myAge with the pointer (0x7ffe5367e044)
printf("%p\n", ptr);
```

#### Penjelasan Contoh (*Example explained*)
Buat sebuah variabel *pointer* dengan nama `ptr`, yang **menunjuk ke** sebuah variabel `int` (`myAge`). Perhatikan bahwa tipe *pointer* harus cocok dengan tipe variabel yang digunakan (`int` pada contoh kita).

Gunakan operator `&` untuk mendapatkan alamat memori dari variabel `myAge`, lalu tetapkan ke *pointer*.

Sekarang, `ptr` menyimpan nilai alamat memori milik `myAge`.

### Dereferensi (Dereference)
Pada contoh di atas, kita menggunakan variabel *pointer* untuk mendapatkan alamat memori sebuah variabel (digunakan bersama *reference operator* `&`).

Kamu juga bisa mendapatkan nilai dari variabel yang ditunjuk oleh *pointer* dengan menggunakan operator `*` (***dereference operator***):

```c
int myAge = 43;     // Variable declaration
int* ptr = &myAge;  // Pointer declaration

// Reference: Output the memory address of myAge with the pointer (0x7ffe5367e044)
printf("%p\n", ptr);

// Dereference: Output the value of myAge with the pointer (43)
printf("%d\n", *ptr);
```

Kamu juga dapat menggunakan *dereference operator* untuk **mengubah** nilai dari variabel yang ditunjuk oleh *pointer*:

```c
int myAge = 43;     // Variable declaration
int* ptr = &myAge;  // Pointer declaration

// Change the value of myAge with the pointer
*ptr = 50;

// Output the new value of myAge (50)
printf("%d\n", myAge);
```

> **Catatan:** Tanda `*` bisa sedikit membingungkan di sini, karena melakukan dua hal berbeda dalam kode kita:
> - Saat digunakan dalam deklarasi (`int* ptr`), tanda ini membuat sebuah **variabel pointer**.
> - Saat tidak digunakan dalam deklarasi, tanda ini bertindak sebagai ***dereference operator***.

### Visualisasi Pointer
Pilih ekspresi untuk melihat bagian memori yang dibacanya (`myAge`, `&myAge`, `ptr`, `*ptr`):

```c
int myAge = 43;
int* ptr = &myAge;
printf("%d\n", myAge);
```

| Variabel | Nilai di Memori | Alamat Memori |
| :---: | :---: | :---: |
| `int* ptr` | `0x7ffe5367e044` | `0x7ffe5367e048` |
| `int myAge` | `43` | `0x7ffe5367e044` |

`myAge` memberikan nilai yang tersimpan di dalam variabel: `43`.

### Dua Cara Mendeklarasikan Pointer
Ada dua cara untuk mendeklarasikan variabel *pointer* di C:

```c
int* myNum;
int *myNum;
```

Kedua cara tersebut melakukan hal yang persis sama, jadi terserah kamu ingin memakai yang mana. Gunakan saja gaya yang sama di seluruh kodemu.

> **Catatan:** Jika kamu mendeklarasikan lebih dari satu variabel dalam satu baris, tanda `*` hanya berlaku untuk variabel yang pertama. `int* a, b;` membuat sebuah *pointer* bernama `a`, dan sebuah `int` biasa bernama `b`. Untuk membuat dua *pointer*, tulis `int *a, *b;`.

### Catatan tentang Pointer
*Pointer* adalah salah satu hal yang membuat C menonjol dibandingkan bahasa pemrograman lain, seperti **Python** dan **Java**.

*Pointer* sangat penting di C, karena memungkinkanmu bekerja langsung dengan data di dalam memori komputer. Sebagai contoh, sebuah fungsi dapat mengubah nilai suatu variabel jika menerima *pointer* ke variabel tersebut. Inilah cara `scanf()` menyimpan input pengguna ke dalam variabelmu. Kamu akan mempelajari cara melakukannya sendiri pada bab **Pass By Reference**.

*Pointer* juga digunakan untuk membangun struktur data seperti *list*, *tree*, dan *graph*. Terkadang kamu bahkan wajib menggunakan *pointer*, misalnya saat bekerja dengan **file** dan **manajemen memori (*memory management*)**.

**Namun berhati-hatilah:** *pointer* harus ditangani dengan hati-hati, karena berpotensi merusak data yang tersimpan di alamat memori lain.

### Latihan
Bagaimana cara mendeklarasikan sebuah *pointer* ke variabel `int`?

- `int* ptr;`
- `int ptr*;`
- `*int ptr;`

## Attribute

- Bahasa pemrograman: C
- Topik: *Pointer*, operator referensi `&`, operator *dereference* `*`, deklarasi *pointer*
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myAge = 43;
  printf("%d\n", myAge);
  printf("%p\n", &myAge);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myAge = 43;
  int* ptr = &myAge;

  printf("%d\n", myAge);
  printf("%p\n", &myAge);
  printf("%p\n", ptr);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myAge = 43;
  int* ptr = &myAge;

  printf("%p\n", ptr);
  printf("%d\n", *ptr);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int myAge = 43;
  int* ptr = &myAge;

  *ptr = 50;
  printf("%d\n", myAge);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int x = 10;
  int y = 20;
  int *a = &x, *b = &y;

  printf("%d %d\n", *a, *b);
  return 0;
}
```

## Security and Privacy

Penanganan *pointer* yang tidak hati-hati dapat menyebabkan *segmentation fault*, kerusakan memori, atau kerentanan keamanan serius seperti *dangling pointer* dan akses memori tidak sah.

## Technical Summary

- *Pointer* menyimpan alamat memori variabel lain dengan tipe data yang sesuai.
- Operator `&` mengambil alamat memori, sedangkan operator `*` di luar deklarasi membaca atau mengubah nilai pada alamat tersebut (*dereference*).
- Untuk mendeklarasikan beberapa *pointer* dalam satu baris, tulis tanda `*` pada setiap nama variabel (`int *a, *b;`).

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh fitur *pointer* bahasa C |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Format alamat memori bergantung pada OS/arsitektur |

## Reference

- W3Schools. (n.d.). *C Pointers*. https://www.w3schools.com/c/c_pointers.php
