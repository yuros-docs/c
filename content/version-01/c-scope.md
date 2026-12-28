---
date: 2026-12-28
title: "C Variable Scope"
group: "Paket 27"
sorts: 25 
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai ruang lingkup variabel (*variable scope*): *local scope*, *block scope*, *global scope*, dan penamaan variabel."
---

## General

### Ruang Lingkup (Scope)
Sekarang setelah kamu memahami cara kerja fungsi, penting untuk mempelajari bagaimana variabel berperilaku di dalam dan di luar fungsi.

Di C, variabel hanya dapat diakses di dalam wilayah tempat variabel tersebut dibuat. Hal ini disebut ***scope***.

### Ruang Lingkup Lokal
Variabel yang dibuat di dalam sebuah fungsi termasuk dalam *local scope* dari fungsi tersebut, dan hanya dapat digunakan di dalam fungsi itu:

```c
void myFunction() {
  // Local variable that belongs to myFunction
  int x = 5;

  // Print the variable x
  printf("%d", x);
}

int main() {
  myFunction();
  return 0;
}
```

Sebuah **variabel lokal (*local variable*)** tidak dapat digunakan di luar fungsi tempatnya berada.

Jika kamu mencoba mengaksesnya di luar fungsi, akan terjadi *error*:

```c
void myFunction() {
  // Local variable that belongs to myFunction
  int x = 5;
}

int main() {
  myFunction();

  // Print the variable x in the main function
  printf("%d", x);
  return 0;
}
```

> **Catatan:** Parameter fungsi juga merupakan variabel lokal. Parameter dibuat ketika fungsi dipanggil, dan dihapus ketika fungsi selesai (seperti parameter `x` pada bab **Pass By Reference**).

### Ruang Lingkup Blok
Sebuah **blok (*block*)** kode adalah kode di dalam tanda kurung kurawal `{}`, seperti kode di dalam pernyataan `if` atau sebuah *loop*.

Variabel yang dibuat di dalam sebuah blok hanya dapat digunakan di dalam blok tersebut:

```c
int main() {
  int age = 20;

  if (age >= 18) {
    // message only exists inside this block
    char message[] = "You can vote!";
    printf("%s", message);
  }

  // message cannot be used here
  return 0;
}
```

> **Tip:** Ini juga berlaku untuk *loop*, seperti `for (int i = 0; i < 5; i++)`, di mana variabel `i` hanya ada di dalam *loop*.

### Ruang Lingkup Global
Variabel yang dibuat di luar fungsi disebut **variabel global (*global variable*)** dan termasuk dalam *global scope*.

Variabel global tersedia dari dalam *scope* mana pun, baik global maupun lokal:

```c
// Global variable x
int x = 5;

void myFunction() {
  // We can use x here
  printf("%d\n", x);
}

int main() {
  myFunction();

  // We can also use x here
  printf("%d\n", x);
  return 0;
}
```

### Penamaan Variable
Jika kamu menggunakan nama variabel yang sama di dalam dan di luar fungsi, C akan memperlakukannya sebagai dua variabel terpisah: satu tersedia di *global scope* (di luar fungsi) dan satu tersedia di *local scope* (di dalam fungsi):

```c
// Global variable x
int x = 5;

void myFunction() {
  // Local variable with the same name as the global variable (x)
  int x = 22;
  printf("%d\n", x); // Refers to the local variable x
}

int main() {
  myFunction();

  printf("%d\n", x); // Refers to the global variable x
  return 0;
}
```

Namun, kamu sebaiknya menghindari penggunaan nama variabel yang sama untuk variabel global dan lokal karena dapat menyebabkan *error* dan kebingungan.

Secara umum, kamu harus berhati-hati dengan variabel global, karena dapat diakses dan diubah dari fungsi mana pun:

```c
// Global variable
int x = 5;

void myFunction() {
  printf("%d\n", ++x); // Increment the value of x by 1 and print it
}

int main() {
  myFunction();

  printf("%d\n", x); // Print the global variable x
  return 0;
}

// The value of x is now 6 (no longer 5)
```

### Kesimpulan
Kesimpulannya, gunakan variabel lokal (dengan nama variabel yang baik) sebanyak mungkin. Ini akan membuat kodemu lebih mudah dirawat dan lebih mudah dipahami. Namun, kamu mungkin menemukan variabel global saat bekerja pada program C yang sudah ada atau saat berkolaborasi dengan orang lain. Oleh karena itu, penting untuk memahami cara kerja *scope* dan menggunakannya secara efektif agar kodemu tetap jelas dan berfungsi dengan baik.

### Latihan
Di mana sebuah variabel dengan *local scope* dapat diakses?

- *Inside the function it was created*
- *Anywhere in the program*
- *Only inside the main function*
- *Only in global scope*

## Attribute

- Bahasa pemrograman: C
- Topik: *Local scope*, *block scope*, *global scope*, penamaan variabel (*variable shadowing*)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

void myFunction() {
  int x = 5;
  printf("%d", x);
}

int main() {
  myFunction();
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int age = 20;

  if (age >= 18) {
    char message[] = "You can vote!";
    printf("%s", message);
  }
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int x = 5;

void myFunction() {
  printf("%d\n", x);
}

int main() {
  myFunction();
  printf("%d\n", x);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int x = 5;

void myFunction() {
  int x = 22;
  printf("%d\n", x);
}

int main() {
  myFunction();
  printf("%d\n", x);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int x = 5;

void myFunction() {
  printf("%d\n", ++x);
}

int main() {
  myFunction();
  printf("%d\n", x);
  return 0;
}
```

## Security and Privacy

Penggunaan variabel global secara berlebihan meningkatkan risiko perubahan state yang tidak disengaja antar fungsi, sehingga menyulitkan proses *audit* dan *debugging* program.

## Technical Summary

- Variabel lokal hanya dapat diakses di dalam fungsi tempatnya dideklarasikan.
- Variabel blok hanya dapat diakses di dalam kurung kurawal `{}` tempatnya berada.
- Variabel global dapat diakses dari seluruh fungsi, namun disarankan untuk membatasi penggunaannya.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung aturan *scope* standar C |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Variable Scope*. https://www.w3schools.com/c/c_scope.php
