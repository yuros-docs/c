| title | C Character Functions |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 12 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai fungsi karakter pada header ctype.h berdasarkan W3Schools. |

## General

### Fungsi Karakter
Saat Anda membuat kata sandi di sebuah situs web, situs tersebut sering memeriksa karakter yang Anda ketik: Apakah ada angka? Apakah ada huruf besar?

Di dalam bahasa C, Anda dapat memeriksa dan mengubah karakter tunggal dengan **character functions** di dalam file header `<ctype.h>`. Untuk menggunakannya, sertakan header tersebut di dalam program Anda:

```c
#include <ctype.h>
```

Sebagai contoh, `isdigit()` memeriksa apakah sebuah karakter merupakan angka (`0` sampai `9`):

**Contoh**

```c
char c = '7';

if (isdigit(c)) {
  printf("%c is a digit\n", c);
}
```

Fungsi-fungsi yang memeriksa karakter mengembalikan nilai selain nol (*true*) jika jawabannya ya, dan `0` (*false*) jika tidak. Itulah sebabnya Anda dapat menggunakannya secara langsung di dalam pernyataan `if`.

### Memeriksa Karakter
Berikut adalah fungsi-fungsi yang paling umum untuk memeriksa sebuah karakter:

| Fungsi | Mengembalikan *true* jika karakter adalah | Contoh |
| :--- | :--- | :--- |
| `isalpha()` | sebuah huruf | `'a'`, `'Z'` |
| `isdigit()` | sebuah angka | `'0'`, `'7'` |
| `isalnum()` | sebuah huruf atau angka | `'a'`, `'7'` |
| `isupper()` | huruf kapital | `'A'`, `'Z'` |
| `islower()` | huruf kecil | `'a'`, `'z'` |
| `isspace()` | spasi kosong (*white space*), seperti spasi, tab, atau baris baru | `' '`, `'\n'` |

Contoh ini menghitung huruf dan angka di dalam sebuah string. Program ini melakukan perulangan melalui string (lihat *Strings and Loops*) dan memeriksa setiap karakter:

**Contoh**

```c
char text[] = "Room 42";
int letters = 0;
int digits = 0;
int i;

for (i = 0; i < strlen(text); i++) {
  if (isalpha(text[i])) {
    letters++;
  } else if (isdigit(text[i])) {
    digits++;
  }
}

printf("Letters: %d\n", letters);
printf("Digits: %d\n", digits);
```

Spasi pada `"Room 42"` bukan huruf maupun angka, sehingga tidak dihitung.

### Mengubah Karakter
Gunakan `toupper()` untuk mengubah huruf menjadi huruf kapital, dan `tolower()` untuk mengubahnya menjadi huruf kecil:

**Contoh**

```c
printf("%c\n", toupper('a'));  // A
printf("%c\n", tolower('B'));  // b
printf("%c\n", toupper('7'));  // 7
```

Karakter yang bukan huruf, seperti `'7'`, tidak diubah.

Untuk mengubah seluruh string, ubah satu karakter pada satu waktu di dalam sebuah perulangan:

**Contoh**

```c
char text[] = "Hello World";
int i;

for (i = 0; i < strlen(text); i++) {
  text[i] = toupper(text[i]);
}

printf("%s\n", text);
```

### Contoh Kehidupan Nyata
Periksa apakah sebuah kata sandi memiliki setidaknya satu huruf kapital dan satu angka:

**Contoh**

```c
char password[] = "Secret42";
int hasUpper = 0;
int hasDigit = 0;
int i;

for (i = 0; i < strlen(password); i++) {
  if (isupper(password[i])) {
    hasUpper = 1;
  }
  if (isdigit(password[i])) {
    hasDigit = 1;
  }
}

if (hasUpper && hasDigit) {
  printf("The password is OK\n");
} else {
  printf("The password needs an uppercase letter and a digit\n");
}
```

Klik "Try it Yourself", ubah kata sandi menjadi `"secret"`, dan lihat apa yang terjadi.

### Referensi Karakter Lengkap
Untuk referensi lengkap mengenai fungsi karakter, kunjungi halaman *C `<ctype.h>` Library Reference*.

## Attribute

- Bahasa pemrograman: C
- Topik: Fungsi pemeriksaan dan pengubahan karakter tunggal
- Header yang dibutuhkan: `<stdio.h>`, `<ctype.h>`, dan `<string.h>` (untuk `strlen()`)

## Example

### code snipet 1
```c
#include <stdio.h>
#include <ctype.h>

int main() {
  char c = '7';

  if (isdigit(c)) {
    printf("%c is a digit\n", c);
  }
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main() {
  char text[] = "Room 42";
  int letters = 0;
  int digits = 0;
  int i;

  for (i = 0; i < strlen(text); i++) {
    if (isalpha(text[i])) {
      letters++;
    } else if (isdigit(text[i])) {
      digits++;
    }
  }

  printf("Letters: %d\n", letters);
  printf("Digits: %d\n", digits);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>
#include <ctype.h>

int main() {
  printf("%c\n", toupper('a'));  // A
  printf("%c\n", tolower('B'));  // b
  printf("%c\n", toupper('7'));  // 7
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main() {
  char text[] = "Hello World";
  int i;

  for (i = 0; i < strlen(text); i++) {
    text[i] = toupper(text[i]);
  }

  printf("%s\n", text);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main() {
  char password[] = "Secret42";
  int hasUpper = 0;
  int hasDigit = 0;
  int i;

  for (i = 0; i < strlen(password); i++) {
    if (isupper(password[i])) {
      hasUpper = 1;
    }
    if (isdigit(password[i])) {
      hasDigit = 1;
    }
  }

  if (hasUpper && hasDigit) {
    printf("The password is OK\n");
  } else {
    printf("The password needs an uppercase letter and a digit\n");
  }
  return 0;
}
```

## Security and Privacy

Fungsi pemeriksaan karakter seperti `isupper()` dan `isdigit()` sangat berguna dalam validasi kekuatan kata sandi untuk membantu memastikan kata sandi memenuhi kebijakan keamanan dasar.

## Technical Summary

- Fungsi karakter berada di header `<ctype.h>`.
- Fungsi pemeriksa (`isalpha`, `isdigit`, `isalnum`, `isupper`, `islower`, `isspace`) mengembalikan nilai non-nol (*true*) bila sesuai dan `0` (*false*) bila tidak.
- Fungsi pengubah (`toupper`, `tolower`) hanya mengubah huruf dan membiarkan karakter selain huruf tetap sama.

## Spesifications

- Standar bahasa: C
- Memerlukan header `<ctype.h>` (serta `<string.h>` bila menggunakan `strlen()`).

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Character Functions*. https://www.w3schools.com/c/c_strings_ctype.php
