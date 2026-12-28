| title | C String Functions |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 11 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai fungsi-fungsi string bawaan dari header `<string.h>` (`strlen`, `strcat`, `strcpy`, dan `strcmp`). |

## General

### Fungsi String (*String Functions*)
C juga memiliki banyak fungsi string yang berguna, yang dapat digunakan untuk melakukan operasi tertentu pada string.

Untuk menggunakannya, kamu harus menyertakan file *header* `<string.h>` di dalam programmu:

```c
#include <string.h>
```

### Panjang String (*String Length*)
Sebagai contoh, untuk mendapatkan panjang sebuah string, kamu dapat menggunakan fungsi `strlen()`:

```c
char alphabet[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
printf("%d", strlen(alphabet));
```

Pada bab Strings sebelumnya, kita menggunakan `sizeof` untuk mendapatkan ukuran sebuah string/array. Perlu diperhatikan bahwa `sizeof` dan `strlen` bekerja secara berbeda, karena `sizeof` juga ikut menghitung karakter `\0`:

```c
char alphabet[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
printf("%d", strlen(alphabet));   // 26
printf("%d", sizeof(alphabet));   // 27
```

Penting juga untuk diketahui bahwa `sizeof` akan selalu mengembalikan ukuran memori (dalam byte), bukan panjang string yang sebenarnya:

```c
char alphabet[50] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
printf("%d", strlen(alphabet));   // 26
printf("%d", sizeof(alphabet));   // 50
```

### Menggabungkan String (*Concatenate Strings*)
Untuk menggabungkan dua buah string, kamu dapat menggunakan fungsi `strcat()`:

```c
char str1[20] = "Hello ";
char str2[] = "World!";

// Concatenate str2 to str1 (a result is stored in str1)
strcat(str1, str2);

// Print str1
printf("%s", str1);
```

Perhatikan bahwa ukuran `str1` harus cukup besar untuk menampung hasil gabungan kedua string (20 pada contoh kita).

### Menyalin String (*Copy Strings*)
Untuk menyalin nilai dari satu string ke string lain, kamu dapat menggunakan fungsi `strcpy()`:

```c
char str1[20] = "Hello World!";
char str2[20];

// Copy str1 to str2
strcpy(str2, str1);

// Print str2
printf("%s", str2);
```

Perhatikan bahwa ukuran `str2` harus cukup besar untuk menampung string yang disalin (20 pada contoh kita).

### Membandingkan String (*Compare Strings*)
Untuk membandingkan dua buah string, kamu dapat menggunakan fungsi `strcmp()`.

Fungsi ini mengembalikan `0` jika kedua string sama, atau nilai selain `0` jika berbeda:

```c
char str1[] = "Hello";
char str2[] = "Hello";
char str3[] = "Hi";

// Compare str1 and str2, and print the result
printf("%d\n", strcmp(str1, str2));  // Returns 0 (the strings are equal)

// Compare str1 and str3, and print the result
printf("%d\n", strcmp(str1, str3));  // Returns -4 (the strings are not equal)
```

## Attribute

- Bahasa pemrograman: C
- Topik: Fungsi string (`strlen()`, `strcat()`, `strcpy()`, `strcmp()`)
- Header yang dibutuhkan: `<stdio.h>`, `<string.h>`

## Example

### code snipet 1
```c
#include <stdio.h>
#include <string.h>

int main() {
  char alphabet[] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
  printf("%zu", strlen(alphabet));
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>
#include <string.h>

int main() {
  char alphabet[50] = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
  printf("%zu\n", strlen(alphabet));   // 26
  printf("%zu\n", sizeof(alphabet));   // 50
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>
#include <string.h>

int main() {
  char str1[20] = "Hello ";
  char str2[] = "World!";

  strcat(str1, str2);
  printf("%s", str1);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>
#include <string.h>

int main() {
  char str1[20] = "Hello World!";
  char str2[20];

  strcpy(str2, str1);
  printf("%s", str2);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>
#include <string.h>

int main() {
  char str1[] = "Hello";
  char str2[] = "Hello";
  char str3[] = "Hi";

  printf("%d\n", strcmp(str1, str2));  // Returns 0 (the strings are equal)
  printf("%d\n", strcmp(str1, str3));  // Returns -4 (the strings are not equal)
  return 0;
}
```

## Security and Privacy

Fungsi `strcat()` dan `strcpy()` tidak melakukan pengecekan batas ukuran buffer secara otomatis. Jika ukuran buffer tujuan lebih kecil daripada panjang string sumber atau hasil gabungan, hal tersebut dapat memicu *buffer overflow*.

## Technical Summary

- Gunakan `#include <string.h>` untuk mengakses fungsi-fungsi string standar di C.
- `strlen()` mengembalikan panjang string tanpa menghitung `\0`, sedangkan `sizeof` mengembalikan ukuran alokasi memori dalam byte.
- `strcat()`, `strcpy()`, dan `strcmp()` masing-masing digunakan untuk menggabungkan, menyalin, dan membandingkan string.

## Spesifications

- Standar bahasa: C
- Library standar: `<string.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh fungsi standar `<string.h>` |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C String Functions*. https://www.w3schools.com/c/c_strings_functions.php
