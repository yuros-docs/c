| title | C Strings | 
| ----- | ----- | 
| date | 2026-12-28 |
| group | Paket 27 | 
| sorts | 7 | 
| terms | programing | 
| owner | Raden Zaky Anwar-1251170157 | 
| description | Dokumentasi bahasa pemrograman C mengenai String berdasarkan materi W3Schools. | 

## General

### Strings

String digunakan untuk menyimpan teks/karakter.

Sebagai contoh, `"Hello World"` adalah sebuah string karakter.

Berbeda dengan banyak bahasa pemrograman lainnya, bahasa C tidak memiliki tipe `String` untuk membuat variabel string dengan mudah. Sebagai gantinya, Anda harus menggunakan tipe `char` dan membuat sebuah array karakter untuk membuat string di C:

```
char greetings[] = "Hello World!";

```

Perhatikan bahwa Anda harus menggunakan tanda kutip ganda (`""`).

Untuk menampilkan string tersebut, Anda dapat menggunakan fungsi `printf()` bersama dengan *format specifier* `%s` untuk memberi tahu C bahwa kita sedang bekerja dengan string:

```
char greetings[] = "Hello World!";
printf("%s", greetings);

```

### Mengakses String

Karena string sebenarnya adalah array di dalam C, Anda dapat mengakses sebuah string dengan merujuk pada nomor indeksnya di dalam tanda kurung siku `[]`.

Contoh ini mencetak karakter pertama `(0)` di dalam `greetings`:

```
char greetings[] = "Hello World!";
printf("%c", greetings[0]);

```

Perhatikan bahwa kita harus menggunakan *format specifier* `%c` untuk mencetak satu karakter saja.

### Mengubah String

Untuk mengubah nilai karakter tertentu dalam sebuah string, rujuk ke nomor indeksnya dan gunakan tanda kutip tunggal:

```
char greetings[] = "Hello World!";
greetings[0] = 'J';
printf("%s", greetings);
// Outputs Jello World! instead of Hello World!

```

### Contoh Kehidupan Nyata

Gunakan string untuk membuat pesan sapaan sederhana:

```
char message[] = "Good to see you,";
char fname[] = "John";

printf("%s %s!", message, fname);

```

### Latihan C

Uji Diri Anda Dengan Latihan

**Latihan:**
Lengkapi bagian yang kosong untuk membuat sebuah "string" bernama `greetings`, dan berikan nilai `"Hello"`.

`= ;`

## Attribute

* Bahasa pemrograman: C

* Topik: String (array karakter `char[]`)

* Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1

```
#include <stdio.h>

int main() {
  char greetings[] = "Hello World!";
  printf("%s", greetings);
  return 0;
}

```

### code snipet 2

```
#include <stdio.h>

int main() {
  char greetings[] = "Hello World!";
  printf("%c", greetings[0]);
  return 0;
}

```

### code snipet 3

```
#include <stdio.h>

int main() {
  char greetings[] = "Hello World!";
  greetings[0] = 'J';
  printf("%s", greetings);
  return 0;
}

```

### code snipet 4

```
#include <stdio.h>

int main() {
  char message[] = "Good to see you,";
  char fname[] = "John";

  printf("%s %s!", message, fname);
  return 0;
}

```

### code snipet 5

```
#include <stdio.h>

int main() {
  char greetings[] = "Hello";
  printf("%s", greetings);
  return 0;
}

```

## Security and Privacy

Saat memodifikasi karakter pada string menggunakan indeks, pastikan indeks berada dalam batas panjang string dan jangan menimpa karakter terminator null (`\0`) di akhir string.

## Technical Summary

* String di bahasa C direpresentasikan sebagai array bertipe `char`.

* Format specifier `%s` digunakan untuk mencetak string utuh, sedangkan `%c` untuk satu karakter.

* Perubahan satu karakter harus memakai tanda kutip tunggal (`'J'`).

## Spesifications

* Standar bahasa: C

* String literal selalu diapit tanda kutip ganda (`""`).

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan | 
| ----- | ----- | ----- | 
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung | 
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal | 
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C | 

## Reference

* W3Schools. (n.d.). *C Strings*. https://www.w3schools.com/c/c_strings.php
