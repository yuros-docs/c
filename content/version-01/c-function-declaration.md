---
date: 2026-12-28
title: "C Function Declaration"
group: "Paket 27"
sorts: 26
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai perbedaan deklarasi dan definisi fungsi, penempatan deklarasi di atas `main()`, serta fungsi yang memanggil fungsi lain."
---

## General

### Deklarasi dan Definisi Fungsi
Kamu telah belajar dari bab-bab sebelumnya bahwa kamu dapat membuat dan memanggil fungsi dengan cara berikut:

```c
// Create a function
void myFunction() {
  printf("I just got executed!");
}

int main() {
  myFunction(); // call the function
  return 0;
}
```

Sebuah fungsi terdiri dari dua bagian:
- **Declaration (Deklarasi):** nama fungsi, tipe kembalian (*return type*), dan parameter (jika ada)
- **Definition (Definisi):** isi/badan fungsi (*body of the function*, kode yang akan dieksekusi)

```c
void myFunction() { // declaration
  // the body of the function (definition)
}
```

Di C, sebuah fungsi harus **dideklarasikan sebelum** dipanggil. Itulah sebabnya fungsi dibuat di atas `main()` pada contoh-contoh sejauh ini.

Kamu akan sering melihat program C yang memiliki deklarasi fungsi di atas `main()`, dan definisi fungsi di bawah `main()`. Ini membuat kode lebih terorganisasi dan lebih mudah dibaca:

```c
// Function declaration
void myFunction();

// The main method
int main() {
  myFunction();  // call the function
  return 0;
}

// Function definition
void myFunction() {
  printf("I just got executed!");
}
```

### Bagaimana dengan Parameter
Jika kita menggunakan contoh dari bab *function parameters* mengenai parameter dan nilai kembalian:

```c
int myFunction(int x, int y) {
  return x + y;
}

int main() {
  int result = myFunction(5, 3);
  printf("Result is = %d", result);
  return 0;
}
// Outputs 8 (5 + 3)
```

Merupakan praktik yang baik (*good practice*) untuk menuliskannya seperti ini:

```c
// Function declaration
int myFunction(int x, int y);

// The main method
int main() {
  int result = myFunction(5, 3); // call the function
  printf("Result is = %d", result);
  return 0;
}

// Function definition
int myFunction(int x, int y) {
  return x + y;
}
```

### Fungsi yang Memanggil Fungsi Lain
Selama kamu mendeklarasikan fungsi terlebih dahulu, kamu juga dapat menggunakan satu fungsi untuk memanggil fungsi lainnya:

```c
// Declare two functions, myFunction and myOtherFunction
void myFunction();
void myOtherFunction();

int main() {
  myFunction(); // call myFunction (from main)
  return 0;
}

// Define myFunction
void myFunction() {
  printf("Some text in myFunction\n");
  myOtherFunction(); // call myOtherFunction (from myFunction)
}

// Define myOtherFunction
void myOtherFunction() {
  printf("Hey! Some text in myOtherFunction\n");
}
```

### Latihan
Apa yang dimaksud dengan deklarasi fungsi (*function declaration*) di C?

- *The body of the function*

## Attribute

- Bahasa pemrograman: C
- Topik: Deklarasi fungsi (*function prototype*), definisi fungsi, dan pemanggilan antar fungsi
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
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

### code snipet 2
```c
#include <stdio.h>

void myFunction();

int main() {
  myFunction();
  return 0;
}

void myFunction() {
  printf("I just got executed!");
}
```

### code snipet 3
```c
#include <stdio.h>

int myFunction(int x, int y);

int main() {
  int result = myFunction(5, 3);
  printf("Result is = %d", result);
  return 0;
}

int myFunction(int x, int y) {
  return x + y;
}
```

### code snipet 4
```c
#include <stdio.h>

void myFunction();
void myOtherFunction();

int main() {
  myFunction();
  return 0;
}

void myFunction() {
  printf("Some text in myFunction\n");
  myOtherFunction();
}

void myOtherFunction() {
  printf("Hey! Some text in myOtherFunction\n");
}
```

### code snipet 5
```c
#include <stdio.h>

void sayHello();
void sayGoodbye();

int main() {
  sayHello();
  sayGoodbye();
  return 0;
}

void sayHello() {
  printf("Hello!\n");
}

void sayGoodbye() {
  printf("Goodbye!\n");
}
```

## Security and Privacy

Mendeklarasikan prototipe fungsi secara lengkap termasuk tipe parameternya membantu *compiler* mendeteksi ketidaksesuaian tipe atau jumlah argumen sebelum program dijalankan.

## Technical Summary

- Deklarasi fungsi memberi tahu *compiler* nama, tipe kembalian, dan parameter fungsi sebelum dipanggil.
- Definisi fungsi berisi badan kode yang akan dijalankan.
- Menaruh deklarasi di atas `main()` dan definisi di bawah `main()` membuat struktur kode lebih rapi dan memudahkan fungsi saling memanggil.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung prototipe fungsi standar C |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Function Declaration and Definition*. https://www.w3schools.com/c/c_functions_decl.php
