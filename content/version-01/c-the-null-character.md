| title | C The Null Character |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 8 |
| terms | programing |
| owner | Raden Zaky Anwar |
| description | Dokumentasi bahasa pemrograman C mengenai karakter null (\0) dan cara lain membuat string berdasarkan W3Schools. |

## General

### Karakter Null \0
Setiap string dalam bahasa C diakhiri dengan sebuah karakter khusus: `\0`, yang dikenal sebagai **null character** (karakter null).

Karakter ini memberi tahu bahasa C di mana akhir dari string tersebut.

Anda tidak melihatnya, dan Anda tidak harus menuliskannya saat membuat string dengan tanda kutip ganda, karena C menambahkannya secara otomatis untuk Anda.

Inilah alasan mengapa string `"Hello"` menggunakan 6 karakter memori, bukan 5:

| H | e | l | l | o | `\0` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `[0]` | `[1]` | `[2]` | `[3]` | `[4]` | `[5]` |

**Contoh**

```c
char greetings[] = "Hello";
printf("%c", greetings[5]);
```

**Penjelasan**
`greetings[5]` adalah karakter null `\0`. C menambahkannya di akhir setiap string untuk menandai di mana string tersebut berakhir.

### Cara Lain Membuat String
Pada contoh-contoh di atas, kita menggunakan **string literal** (teks di dalam tanda kutip ganda) untuk membuat variabel string. Ini adalah cara termudah untuk membuat string di C:

```c
char greetings[] = "Hello World!"; // "Hello World!" is a string literal
```

Anda juga perlu memperhatikan bahwa Anda dapat membuat string dengan sekumpulan karakter. Contoh ini akan menghasilkan string yang sama dengan string literal di atas:

**Contoh**

```c
char greetings[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\0'};
printf("%s", greetings);
```

> **Mengapa kita menyertakan karakter `\0` di bagian akhir?** Saat Anda membuat string dari karakter-karakter tunggal, Anda harus menambahkan karakter null sendiri. C hanya menambahkannya untuk Anda saat Anda menggunakan tanda kutip ganda (lihat *The Null Character* di atas). Tanpanya, C tidak tahu di mana string berakhir.

### Perbedaan
Perbedaan antara kedua cara membuat string tersebut adalah metode pertama lebih mudah ditulis, dan Anda tidak harus menyertakan karakter `\0`, karena C akan melakukannya untuk Anda.

Anda harus memperhatikan bahwa ukuran kedua array tersebut sama: keduanya memiliki **13 karakter** (spasi juga dihitung sebagai karakter), termasuk karakter `\0`:

**Contoh**

```c
char greetings[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\0'};
char greetings2[] = "Hello World!";

printf("%zu\n", sizeof(greetings));   // Outputs 13
printf("%zu\n", sizeof(greetings2));  // Outputs 13
```

## Attribute

- Bahasa pemrograman: C
- Topik: Karakter null (`\0`) pada string
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  char greetings[] = "Hello";
  printf("%c", greetings[5]);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  char greetings[] = "Hello World!";
  printf("%s", greetings);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  char greetings[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\0'};
  printf("%s", greetings);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  char greetings[] = {'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\0'};
  char greetings2[] = "Hello World!";

  printf("%zu\n", sizeof(greetings));
  printf("%zu\n", sizeof(greetings2));
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  char word[] = "Hello";
  printf("%zu", sizeof(word));
  return 0;
}
```

## Security and Privacy

Menghilangkan karakter null (`\0`) saat membuat string dari karakter-karakter tunggal dapat membuat fungsi string membaca memori di luar batas string karena C tidak mengetahui di mana string berakhir.

## Technical Summary

- Setiap string di C diakhiri dengan `\0`.
- String literal (`"..."`) menambahkan `\0` secara otomatis, sehingga `"Hello"` memakai 6 byte dan `"Hello World!"` memakai 13 byte.

## Spesifications

- Standar bahasa: C
- Format specifier untuk hasil `sizeof` pada contoh terbaru W3Schools adalah `%zu`.

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung `%zu` (standar C99 ke atas) |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C The Null Character*. https://www.w3schools.com/c/c_strings_null.php
