| title | C Special Characters |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 10 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai karakter khusus (escape characters) pada string. |

## General

### String — Karakter Khusus
Karena string harus ditulis di dalam tanda kutip, C akan salah memahami string ini dan menghasilkan *error*:

```c
char txt[] = "We are the so-called "Vikings" from the north.";
```

Solusi untuk menghindari masalah ini adalah dengan menggunakan karakter *escape* backslash.

Karakter *escape* backslash (`\`) mengubah karakter khusus menjadi karakter string:

| Karakter *escape* | Hasil | Deskripsi |
| :---: | :---: | --- |
| `\'` | `'` | Tanda kutip tunggal (*single quote*) |
| `\"` | `"` | Tanda kutip ganda (*double quote*) |
| `\\` | `\` | Backslash |

Urutan `\"` menyisipkan tanda kutip ganda di dalam sebuah string:

```c
char txt[] = "We are the so-called \"Vikings\" from the north.";
```

Urutan `\'` menyisipkan tanda kutip tunggal di dalam sebuah string:

```c
char txt[] = "It\'s alright.";
```

Urutan `\\` menyisipkan satu backslash di dalam sebuah string:

```c
char txt[] = "The character \\ is called backslash.";
```

Karakter *escape* populer lainnya di dalam C adalah:

| Karakter *Escape* | Hasil |
| :---: | --- |
| `\n` | Baris Baru (*New Line*) |
| `\t` | Tab |
| `\0` | Null |

## Attribute

- Bahasa pemrograman: C
- Topik: Escape characters pada string (`\"`, `\'`, `\\`, `\n`, `\t`, `\0`)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  char txt[] = "We are the so-called \"Vikings\" from the north.";
  printf("%s", txt);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  char txt[] = "It\'s alright.";
  printf("%s", txt);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  char txt[] = "The character \\ is called backslash.";
  printf("%s", txt);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  char txt[] = "Hello\nWorld!";
  printf("%s", txt);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  char txt[] = "Hello\tWorld!";
  printf("%s", txt);
  return 0;
}
```

## Security and Privacy

Tidak ada dampak keamanan atau privasi khusus dari penggunaan *escape characters* statis dalam string. Namun, dalam input dinamis, karakter khusus tetap perlu ditangani dengan hati-hati saat membentuk output atau perintah.

## Technical Summary

- Karakter backslash (`\`) digunakan untuk membuat urutan *escape* di dalam string literal.
- Escape sequence umum meliputi `\"`, `\'`, `\\`, `\n`, `\t`, dan `\0`.

## Spesifications

- Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Special Characters*. https://www.w3schools.com/c/c_strings_esc.php
