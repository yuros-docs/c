---
date: 2026-12-28
title: "C Functions"
group: "Paket 27"
sorts: 22
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai konsep fungsi (*function*), fungsi bawaan (*predefined functions*), cara membuat dan memanggil fungsi, serta contoh perhitungan sederhana."
---

## General

### Fungsi
Sebuah **fungsi (*function*)** adalah blok kode yang hanya berjalan ketika dipanggil.

Kamu dapat meneruskan data, yang dikenal sebagai *parameter*, ke dalam sebuah fungsi.

Fungsi digunakan untuk melakukan tindakan tertentu, dan penting untuk menggunakan kembali kode (*reusing code*): **Definisikan kode sekali, dan gunakan berkali-kali**.

### Fungsi Bawaan
Ternyata kamu sudah tahu apa itu fungsi. Kamu sudah menggunakannya selama mempelajari tutorial ini!

Sebagai contoh, `main()` adalah sebuah fungsi yang digunakan untuk mengeksekusi kode, dan `printf()` adalah fungsi yang digunakan untuk menampilkan/mencetak teks ke layar:

```c
int main() {
  printf("Hello World!");
  return 0;
}
```

### Membuat Fungsi
Untuk membuat fungsimu sendiri, tentukan nama fungsi, diikuti oleh tanda kurung `()` dan tanda kurung kurawal `{}`:

#### Sintaks (*Syntax*)
```c
void myFunction() {
  // code to be executed
}
```

#### Penjelasan Contoh (*Example Explained*)
- `myFunction()` adalah nama dari fungsi.
- `void` berarti fungsi tersebut tidak memiliki nilai kembalian (*return value*). Kamu akan mempelajari lebih lanjut mengenai *return value* pada bab berikutnya.
- Di dalam fungsi (bagian *body*), tambahkan kode yang mendefinisikan apa yang harus dilakukan oleh fungsi tersebut.

### Memanggil Fungsi
Fungsi yang telah dideklarasikan tidak langsung dieksekusi. Fungsi tersebut "disimpan untuk digunakan nanti", dan akan dieksekusi saat dipanggil.

Untuk memanggil sebuah fungsi, tulis nama fungsi diikuti oleh dua tanda kurung `()` dan titik koma `;`.

Pada contoh berikut, `myFunction()` digunakan untuk mencetak sebuah teks (tindakan) ketika dipanggil:

Di dalam `main()`, panggil `myFunction()`:

```c
// Create a function
void myFunction() {
  printf("I just got executed!");
}

int main() {
  myFunction(); // call the function
  return 0;
}

// Outputs "I just got executed!"
```

Sebuah fungsi dapat dipanggil berkali-kali:

```c
void myFunction() {
  printf("I just got executed!\n");
}

int main() {
  myFunction();
  myFunction();
  myFunction();
  return 0;
}

// I just got executed!
// I just got executed!
// I just got executed!
```

### Visualisasi Pemanggilan Fungsi
Ikuti langkah-langkah kode di bawah ini untuk melihat bagaimana program melompat ke fungsi saat dipanggil, dan kembali lagi setelah fungsi selesai:

```c
void myFunction() {
  printf("I just got executed!\n");
}

int main() {
  myFunction();
  myFunction();
  return 0;
}
```

Program selalu dimulai di `main()`. Fungsi di atas belum berjalan: sebuah fungsi hanya berjalan ketika dipanggil.

### Menghitung Jumlah Angka
Kamu dapat menaruh hampir apa saja di dalam sebuah fungsi. Tujuan fungsi adalah menyimpan kode, dan mengeksekusinya saat kamu membutuhkannya.

Seperti pada contoh di bawah ini, kita membuat sebuah fungsi untuk menghitung penjumlahan dua angka. Kapan pun kamu siap mengeksekusi fungsi (dan melakukan perhitungan), kamu cukup memanggilnya:

```c
void calculateSum() {
  int x = 5;
  int y = 10;
  int sum = x + y;
  printf("The sum of x + y is: %d", sum);
}

int main() {
  calculateSum();  // call the function
  return 0;
}

// Outputs The sum of x + y is: 15
```

Ini hanyalah contoh untuk mendemonstrasikan fungsi sederhana dengan beberapa pernyataan di C. Kekuatan sebenarnya dari sebuah fungsi akan terlihat pada bab berikutnya, saat kita meneruskan "*parameters*" ke dalamnya. Hal ini memungkinkan fungsi menghitung jumlah dari **angka apa saja**, alih-alih terbatas pada nilai tetap `5` dan `10`.

### Latihan
Apa yang ditunjukkan oleh kata kunci `void` saat digunakan bersama sebuah fungsi di C?

- *The function returns an integer*
- *The function can only be called once*

## Attribute

- Bahasa pemrograman: C
- Topik: Pembuatan dan pemanggilan fungsi, fungsi bawaan (`main()`, `printf()`), tipe `void`
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  printf("Hello World!");
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

void myFunction() {
  printf("I just got executed!");
}

int main() {
  myFunction();
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

void myFunction() {
  printf("I just got executed!\n");
}

int main() {
  myFunction();
  myFunction();
  myFunction();
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

void calculateSum() {
  int x = 5;
  int y = 10;
  int sum = x + y;
  printf("The sum of x + y is: %d", sum);
}

int main() {
  calculateSum();
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

void greet() {
  printf("Welcome to C Functions!\n");
}

int main() {
  greet();
  greet();
  return 0;
}
```

## Security and Privacy

Tidak ada risiko keamanan khusus dari penggunaan fungsi sederhana. Pastikan setiap fungsi tetap terstruktur jelas dan tidak melakukan operasi memori yang tidak aman.

## Technical Summary

- Fungsi memungkinkan kode ditulis sekali dan dipanggil berulang kali.
- Eksekusi program C selalu dimulai dari fungsi `main()`.
- Kata kunci `void` menandakan fungsi tidak mengembalikan nilai.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh fungsi standar C |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Functions*. https://www.w3schools.com/c/c_functions.php
