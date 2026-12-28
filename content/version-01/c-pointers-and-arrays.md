---
date: 2026-12-28
title: "C Pointers and Arrays "
group: "Paket 27"
sorts: 18
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai hubungan antara *pointer* dan *array*, cara mengakses serta mengubah elemen array menggunakan *pointer*."
---

## General

### Pointers & Arrays
Kamu juga dapat menggunakan *pointer* untuk mengakses **array**.

Perhatikan array bilangan bulat berikut:

```c
int myNumbers[4] = {25, 50, 75, 100};
```

Kamu telah belajar dari bab *arrays* bahwa kamu dapat melakukan perulangan melalui elemen-elemen array menggunakan `for` *loop*:

```c
int myNumbers[4] = {25, 50, 75, 100};
int i;

for (i = 0; i < 4; i++) {
  printf("%d\n", myNumbers[i]);
}
```

Hasil:
```text
25
50
75
100
```

Alih-alih mencetak nilai setiap elemen array, mari kita cetak alamat memori dari setiap elemen array:

```c
int myNumbers[4] = {25, 50, 75, 100};
int i;

for (i = 0; i < 4; i++) {
  printf("%p\n", &myNumbers[i]);
}
```

Hasil:
```text
0x7ffe70f9d8f0
0x7ffe70f9d8f4
0x7ffe70f9d8f8
0x7ffe70f9d8fc
```

Perhatikan bahwa angka terakhir dari alamat memori setiap elemen berbeda, dengan penambahan sebesar `4`.

Alamat memori ditulis dalam format heksadesimal, di mana huruf `a` sampai `f` berarti `10` sampai `15`. Jadi `8f8 + 4` adalah `8fc` (`8 + 4 = 12`, yaitu `c`).

Hal ini terjadi karena ukuran tipe data `int` biasanya adalah 4 byte, ingat:

```c
// Create an int variable
int myInt;

// Get the memory size of an int
printf("%zu", sizeof(myInt));
```

Hasil:
```text
4
```

Jadi dari contoh "alamat memori" di atas, kamu dapat melihat bahwa *compiler* memesan 4 byte memori untuk setiap elemen array, yang berarti keseluruhan array memakan 16 byte (`4 * 4`) ruang memori:

```c
int myNumbers[4] = {25, 50, 75, 100};

// Get the size of the myNumbers array
printf("%zu", sizeof(myNumbers));
```

Hasil:
```text
16
```

### Bagaimana Hubungan Pointer dengan Array
Oke, jadi apa hubungan antara *pointer* dan array? Nah, di C, **nama sebuah array** bekerja sebagai ***pointer*** ke **elemen pertama** array tersebut.

Bingung? Mari kita coba pahami ini lebih baik, dan gunakan contoh "alamat memori" di atas lagi.

**Alamat memori** dari **elemen pertama** sama dengan **nama array**:

```c
int myNumbers[4] = {25, 50, 75, 100};

// Get the memory address of the myNumbers array
printf("%p\n", myNumbers);

// Get the memory address of the first array element
printf("%p\n", &myNumbers[0]);
```

Hasil:
```text
0x7ffe70f9d8f0
0x7ffe70f9d8f0
```

Pada dasarnya ini berarti kita bisa bekerja dengan array melalui *pointer*!

Bagaimana caranya? Karena `myNumbers` menunjuk ke elemen pertama dalam array, kamu bisa menggunakan operator `*` untuk mengaksesnya:

```c
int myNumbers[4] = {25, 50, 75, 100};

// Get the value of the first element in myNumbers
printf("%d", *myNumbers);
```

Hasil:
```text
25
```

Untuk mengakses sisa elemen dalam `myNumbers`, kamu dapat menambahkan angka ke *pointer*/array (`+1`, `+2`, dll.):

```c
int myNumbers[4] = {25, 50, 75, 100};

// Get the value of the second element in myNumbers
printf("%d\n", *(myNumbers + 1));

// Get the value of the third element in myNumbers
printf("%d", *(myNumbers + 2));

// and so on..
```

Hasil:
```text
50
75
```

Atau lakukan perulangan melaluinya:

```c
int myNumbers[4] = {25, 50, 75, 100};
int *ptr = myNumbers;
int i;

for (i = 0; i < 4; i++) {
  printf("%d\n", *(ptr + i));
}
```

Hasil:
```text
25
50
75
100
```

Kamu juga bisa mengubah nilai elemen array menggunakan *pointer*:

```c
int myNumbers[4] = {25, 50, 75, 100};

// Change the value of the first element to 13
*myNumbers = 13;

// Change the value of the second element to 17
*(myNumbers + 1) = 17;

// Get the value of the first element
printf("%d\n", *myNumbers);

// Get the value of the second element
printf("%d\n", *(myNumbers + 1));
```

Hasil:
```text
13
17
```

> Cara bekerja dengan array seperti ini mungkin terlihat agak berlebihan, terutama untuk array sederhana seperti pada contoh di atas. Faktanya, `myNumbers[1]` dan `*(myNumbers + 1)` memiliki arti yang persis sama di C.
>
> Namun, ada baiknya mengetahui cara kerjanya, karena banyak program C menggunakan *pointer* untuk bekerja dengan array. Dan karena string sebenarnya adalah array, kamu juga dapat menggunakan *pointer* untuk mengakses **string**.
>
> Untuk saat ini, bagus sekali kamu mengetahui cara kerjanya. Tetapi seperti yang telah kita sebutkan di bab sebelumnya: ***pointer* harus ditangani dengan hati-hati**, karena berpotensi menimpa data lain yang tersimpan di memori.

### Visualisasi Pointer dan Array
Pilih ekspresi untuk melihat bagian array yang dibacanya (`myNumbers`, `*myNumbers`, `myNumbers + 1`, `*(myNumbers + 2)`):

```c
int myNumbers[4] = {25, 50, 75, 100};
printf("%p\n", myNumbers);
```

| Elemen | `[0]` | `[1]` | `[2]` | `[3]` |
| :---: | :---: | :---: | :---: | :---: |
| Nilai | `25` | `50` | `75` | `100` |
| Alamat | `0x7ffe70f9d8f0` | `0x7ffe70f9d8f4` | `0x7ffe70f9d8f8` | `0x7ffe70f9d8fc` |

Nama array, `myNumbers`, memberikan alamat memori dari elemen pertama.

### Latihan
Bagaimana cara mengakses elemen ketiga dalam `myNumbers` menggunakan *pointer*?

```c
int myNumbers[4] = {25, 50, 75, 100};
```

- `myNumbers[3]`
- `*myNumbers + 3`
- `*(myNumbers + 2)`

## Attribute

- Bahasa pemrograman: C
- Topik: Hubungan *pointer* dan *array*, akses dan modifikasi elemen array lewat *pointer*
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};
  int i;

  for (i = 0; i < 4; i++) {
    printf("%p\n", &myNumbers[i]);
  }
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};

  printf("%p\n", myNumbers);
  printf("%p\n", &myNumbers[0]);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};

  printf("%d\n", *myNumbers);
  printf("%d\n", *(myNumbers + 1));
  printf("%d\n", *(myNumbers + 2));
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};
  int *ptr = myNumbers;
  int i;

  for (i = 0; i < 4; i++) {
    printf("%d\n", *(ptr + i));
  }
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};

  *myNumbers = 13;
  *(myNumbers + 1) = 17;

  printf("%d\n", *myNumbers);
  printf("%d\n", *(myNumbers + 1));
  return 0;
}
```

## Security and Privacy

Mengakses atau menulis di luar batas array menggunakan aritmetika *pointer* dapat menimpa data lain di memori dan memicu kerentanan keamanan memori (*out-of-bounds read/write*).

## Technical Summary

- Nama array di C berperilaku sebagai *pointer* menuju elemen pertamanya (`myNumbers == &myNumbers[0]`).
- Elemen ke-`i` dapat diakses dengan `*(myNumbers + i)`, yang setara dengan `myNumbers[i]`.
- Jarak alamat antar elemen `int` biasanya 4 byte (`sizeof(int)`).

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh akses array melalui *pointer* |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Ukuran `int` umumnya 4 byte pada platform 32/64-bit |

## Reference

- W3Schools. (n.d.). *C Pointers and Arrays*. https://www.w3schools.com/c/c_pointers_arrays.php
