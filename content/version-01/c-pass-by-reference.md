---
date: 2026-12-28
title: "C Pass By Reference"
group: "Paket 27"
sorts: 24
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai perbedaan *pass by value* dan *pass by reference* menggunakan *pointer*, menukar dua variabel, dan contoh nyata mengembalikan banyak hasil (`minMax`)."
---

## General

### Penerusan Berdasarkan Nilai (Pass By Value)
Pada bab sebelumnya, kamu telah belajar cara meneruskan nilai ke fungsi sebagai parameter.

Ketika melakukan hal ini, fungsi mendapatkan **salinan (*copy*)** dari nilainya. Ini disebut ***pass by value***. Jika fungsi mengubah salinan tersebut, variabel aslinya tidak berubah:

```c
void addTen(int x) {
  x = x + 10;
}

int main() {
  int myNum = 5;
  addTen(myNum);
  printf("%d\n", myNum); // 5
  return 0;
}
```

Fungsi menambahkan `10` ke `x`, tetapi `x` hanyalah salinan dari `myNum`. Jadi `myNum` tetap bernilai `5`.

Begini cara kerjanya: saat kamu memanggil `addTen(myNum)`, nilai dari `myNum` (`5`) disalin ke dalam parameter `x`. `x` adalah variabel baru yang hanya ada di dalam fungsi, dan dihapus ketika fungsi selesai (kamu akan mempelajari lebih lanjut tentang ini di bab **Scope**).

Begini tampilan memori saat `addTen()` berjalan:

| Variabel | `int myNum` | `int x` |
| :---: | :---: | :---: |
| Nilai | `5` | `15` |
| Alamat | `0x7ffe5367e044` | `0x7ffe5367e01c` |

Ini bukanlah masalah. Beginilah cara kerja C secara normal, dan sering kali memang itulah yang kamu inginkan: fungsi dapat menggunakan nilainya, tetapi tidak bisa mengubah variabelmu secara tidak sengaja.

Jika fungsi perlu mengembalikan hasil, fungsi tersebut dapat menggunakan `return`:

```c
int addTen(int x) {
  return x + 10;
}

int main() {
  int myNum = 5;
  myNum = addTen(myNum);
  printf("%d\n", myNum); // 15
  return 0;
}
```

Gunakan *pass by reference* (di bawah) hanya ketika fungsi harus mengubah variabel asli secara langsung, atau mengembalikan lebih dari satu hasil.

### Penerusan Berdasarkan Referensi (Pass By Reference)
Terkadang kamu ingin sebuah fungsi mengubah variabel aslinya. Untuk melakukan ini, berikan fungsi **alamat memori** dari variabel tersebut, alih-alih salinan nilainya. Ini sering disebut ***pass by reference***:

```c
void addTen(int *x) {
  *x = *x + 10;
}

int main() {
  int myNum = 5;
  addTen(&myNum);
  printf("%d\n", myNum); // 15
  return 0;
}
```

Dibandingkan dengan contoh *pass by value*, ada tiga hal yang berbeda:
- Parameternya adalah sebuah *pointer* (`int *x`): menyimpan alamat memori dari `myNum`.
- Pemanggilan fungsi menggunakan `&` untuk meneruskan alamat memori: `addTen(&myNum)`.
- Di dalam fungsi, `*x` adalah `myNum` itu sendiri, sehingga `*x = *x + 10;` mengubah `myNum` menjadi `15`.

Begini tampilan memori saat `addTen()` berjalan:

| Variabel | `int myNum` | `int *x` |
| :---: | :---: | :---: |
| Nilai | `15` | `0x7ffe5367e044` |
| Alamat | `0x7ffe5367e044` | `0x7ffe5367e01c` |

Inilah cara kerja `scanf()`: pada `scanf("%d", &myNum)`, kamu memberikan `scanf()` alamat memori dari `myNum`, sehingga dapat menyimpan angka yang diketik pengguna di sana.

> **Catatan:** Array bekerja dengan cara ini secara otomatis. Saat kamu meneruskan sebuah array ke fungsi, fungsi menerima alamat memori dari elemen pertama, bukan salinan dari array (lihat **Pointers and Arrays**). Jadi sebuah fungsi dapat mengubah elemen-elemen array tanpa menggunakan `&`.

### Menukar Dua Variabel
Pada bab *Change Values*, kamu telah belajar cara menukar nilai dua variabel dengan variabel ketiga. Dengan *pointer*, kamu dapat meletakkan proses penukaran tersebut di dalam sebuah fungsi:

```c
void swap(int *a, int *b) {
  int temp = *a;
  *a = *b;
  *b = temp;
}

int main() {
  int x = 5;
  int y = 10;

  swap(&x, &y);

  printf("x is %d, y is %d\n", x, y); // x is 10, y is 5
  return 0;
}
```

Tanpa *pointer*, fungsi hanya akan menukar salinannya sendiri, dan `x` serta `y` tidak akan berubah.

### Contoh Kehidupan Nyata
Sebuah fungsi hanya dapat me-`return` satu nilai. Dengan *pointer*, sebuah fungsi dapat mengembalikan lebih dari satu hasil.

Fungsi ini mencari umur terendah sekaligus tertinggi di dalam sebuah array:

```c
void minMax(int ages[], int length, int *min, int *max) {
  *min = ages[0];
  *max = ages[0];
  for (int i = 1; i < length; i++) {
    if (ages[i] < *min) {
      *min = ages[i];
    }
    if (ages[i] > *max) {
      *max = ages[i];
    }
  }
}

int main() {
  int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
  int lowest, highest;

  minMax(ages, 8, &lowest, &highest);

  printf("Lowest age: %d\n", lowest);
  printf("Highest age: %d\n", highest);
  return 0;
}
```

#### Penjelasan Contoh (*Example Explained*)
- Fungsi menerima empat parameter: array (`ages`), panjangnya (`8`), dan dua *pointer* (`int *min` dan `int *max`).
- `*min` dan `*max` keduanya dimulai dengan umur pertama dalam array (`20`).
- *Loop* memeriksa sisa umur. Jika ada umur yang lebih rendah dari `*min`, nilai itu menjadi umur terendah baru. Jika lebih tinggi dari `*max`, nilai itu menjadi umur tertinggi baru.
- Di dalam `main()`, `&lowest` dan `&highest` meneruskan alamat memori kedua variabel tersebut, sehingga fungsi menyimpan hasilnya langsung ke dalamnya.
- Setelah pemanggilan fungsi, `lowest` adalah `18` dan `highest` adalah `87`.

### Latihan
Apa yang akan dicetak oleh kode ini?

```c
void addTen(int x) {
  x = x + 10;
}

int main() {
  int myNum = 5;
  addTen(myNum);
  printf("%d", myNum);
  return 0;
}
```

## Attribute

- Bahasa pemrograman: C
- Topik: *Pass by value*, *pass by reference*, *pointer* sebagai parameter, `swap`, mengembalikan banyak hasil
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

void addTen(int x) {
  x = x + 10;
}

int main() {
  int myNum = 5;
  addTen(myNum);
  printf("%d\n", myNum);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int addTen(int x) {
  return x + 10;
}

int main() {
  int myNum = 5;
  myNum = addTen(myNum);
  printf("%d\n", myNum);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

void addTen(int *x) {
  *x = *x + 10;
}

int main() {
  int myNum = 5;
  addTen(&myNum);
  printf("%d\n", myNum);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

void swap(int *a, int *b) {
  int temp = *a;
  *a = *b;
  *b = temp;
}

int main() {
  int x = 5;
  int y = 10;

  swap(&x, &y);
  printf("x is %d, y is %d\n", x, y);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

void minMax(int ages[], int length, int *min, int *max) {
  *min = ages[0];
  *max = ages[0];
  for (int i = 1; i < length; i++) {
    if (ages[i] < *min) {
      *min = ages[i];
    }
    if (ages[i] > *max) {
      *max = ages[i];
    }
  }
}

int main() {
  int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
  int lowest, highest;

  minMax(ages, 8, &lowest, &highest);

  printf("Lowest age: %d\n", lowest);
  printf("Highest age: %d\n", highest);
  return 0;
}
```

## Security and Privacy

Saat menggunakan *pass by reference*, pastikan *pointer* yang dikirim valid (bukan `NULL`) sebelum di-*dereference* di dalam fungsi untuk menghindari *crash*.

## Technical Summary

- *Pass by value* mengirim salinan nilai sehingga variabel asli aman dari perubahan.
- *Pass by reference* menggunakan *pointer* dan `&` agar fungsi dapat memodifikasi variabel asli secara langsung atau menghasilkan lebih dari satu output.
- Array di C secara otomatis diteruskan sebagai alamat memori elemen pertamanya.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh *pointer* dan parameter referensi |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Pass By Reference*. https://www.w3schools.com/c/c_functions_reference.php
