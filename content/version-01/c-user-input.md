---
date: 2026-12-28
title: "C User Input"
group: "Paket 27"
sorts: 15
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai cara menerima input dari pengguna menggunakan fungsi `scanf()` dan `fgets()`."
---

## General

### Input Pengguna
Kamu sudah belajar bahwa `printf()` digunakan untuk **menampilkan nilai (*output values*)** di C.

Untuk mendapatkan **input dari pengguna (*user input*)**, kamu dapat menggunakan fungsi `scanf()`:

Contoh — menampilkan angka yang dimasukkan oleh pengguna:

```c
// Create an integer variable that will store the number we get from the user
int myNum;

// Ask the user to type a number
printf("Type a number: \n");

// Get and save the number the user types
scanf("%d", &myNum);

// Output the number the user typed
printf("Your number is: %d", myNum);
```

Fungsi `scanf()` menerima dua argumen: *format specifier* dari variabel (`%d` pada contoh di atas) dan alamat memori dari variabel tersebut (`&myNum`).

Simbol `&` disebut ***reference operator***. Operator ini memberikan alamat memori dari `myNum`, sehingga `scanf()` mengetahui di mana harus menyimpan angka tersebut.

> **Tip:** Kamu akan mempelajari lebih lanjut mengenai **alamat memori (*memory addresses*)** pada bab berikutnya, dan mengenai **fungsi (*functions*)** di bagian selanjutnya dari tutorial ini.

### Banyak Input
Fungsi `scanf()` juga memungkinkan beberapa input sekaligus (sebuah bilangan bulat dan sebuah karakter pada contoh berikut):

```c
// Create an int and a char variable
int myNum;
char myChar;

// Ask the user to type a number AND a character
printf("Type a number AND a character and press enter: \n");

// Get and save the number AND character the user types
scanf("%d %c", &myNum, &myChar);

// Print the number
printf("Your number is: %d\n", myNum);

// Print the character
printf("Your character is: %c\n", myChar);
```

### Mengambil Input String
Kamu juga dapat mengambil string yang dimasukkan oleh pengguna:

Contoh — menampilkan nama pengguna:

```c
// Create a string
char firstName[30];

// Ask the user to input some text
printf("Enter your first name: \n");

// Get and save the text
scanf("%s", firstName);

// Output the text
printf("Hello %s", firstName);
```

> **Catatan:** Saat menggunakan `scanf()` dengan string, ukuran array harus cukup besar untuk menampung teks (kita menggunakan `30`, yang cukup untuk sebagian besar nama depan).
>
> Kamu juga tidak perlu menggunakan *reference operator* (`&`) pada string, karena nama array sudah memberikan alamat memorinya.

Namun, fungsi `scanf()` memiliki keterbatasan: fungsi ini berhenti membaca pada *whitespace* pertama (spasi, tab, atau baris baru), yang berarti hanya dapat membaca satu kata (meskipun kamu mengetik banyak kata). Sebagai contoh:

```c
char fullName[30];

printf("Type your full name: \n");
scanf("%s", fullName);

printf("Hello %s", fullName);

// Type your full name: John Doe
// Hello John
```

Dari contoh di atas, kamu mungkin mengira program akan mencetak `"John Doe"`, tetapi program hanya mencetak `"John"`.

Itulah sebabnya, saat bekerja dengan string, kita sering menggunakan fungsi `fgets()` untuk **membaca satu baris teks**. Perhatikan bahwa kamu harus menyertakan argumen berikut: nama variabel string, `sizeof(string_name)`, dan `stdin` (*standard input*, yang biasanya adalah keyboard):

```c
char fullName[30];

printf("Type your full name: \n");
fgets(fullName, sizeof(fullName), stdin);

printf("Hello %s", fullName);

// Type your full name: John Doe
// Hello John Doe
```

Gunakan fungsi `scanf()` untuk mendapatkan satu kata sebagai input, dan gunakan `fgets()` untuk beberapa kata.

## Attribute

- Bahasa pemrograman: C
- Topik: Input pengguna (`scanf()`, `fgets()`, *reference operator* `&`, `stdin`)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNum;

  printf("Type a number: \n");
  scanf("%d", &myNum);
  printf("Your number is: %d", myNum);

  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNum;
  char myChar;

  printf("Type a number AND a character and press enter: \n");
  scanf("%d %c", &myNum, &myChar);
  printf("Your number is: %d\n", myNum);
  printf("Your character is: %c\n", myChar);

  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  char firstName[30];

  printf("Enter your first name: \n");
  scanf("%s", firstName);
  printf("Hello %s", firstName);

  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  char fullName[30];

  printf("Type your full name: \n");
  scanf("%s", fullName);
  printf("Hello %s", fullName);

  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  char fullName[30];

  printf("Type your full name: \n");
  fgets(fullName, sizeof(fullName), stdin);
  printf("Hello %s", fullName);

  return 0;
}
```

## Security and Privacy

Penggunaan `scanf("%s", buffer)` tanpa batas lebar input berisiko menimbulkan *buffer overflow* jika pengguna memasukkan teks lebih panjang dari kapasitas array. Untuk input teks dari pengguna, `fgets()` lebih aman karena membatasi jumlah karakter yang dibaca sesuai ukuran buffer.

## Technical Summary

- `scanf()` membaca input terformat dan memerlukan operator `&` untuk variabel non-string agar mengetahui alamat memori tujuan penyimpanan.
- `scanf("%s", ...)` berhenti pada *whitespace* pertama sehingga hanya cocok untuk satu kata.
- `fgets(var, sizeof(var), stdin)` digunakan untuk membaca satu baris teks lengkap termasuk spasi.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh fungsi standar `scanf()` dan `fgets()` |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan terminal lokal untuk input |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C User Input*. https://www.w3schools.com/c/c_user_input.php
