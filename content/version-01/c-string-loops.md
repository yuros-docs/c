| title | C Strings and Loops |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 9 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai perulangan melalui karakter-karakter string menggunakan for dan strlen(). |

## General

### Melakukan Perulangan Melalui String
Anda juga dapat melakukan perulangan melalui karakter-karakter dari sebuah string menggunakan perulangan `for`:

**Contoh**

```c
char carName[] = "Volvo";
int i;

for (i = 0; i < 5; ++i) {
  printf("%c\n", carName[i]);
}
```

Alih-alih menulis panjang string di dalam kondisi perulangan (`i < 5`), Anda dapat menggunakan fungsi `strlen()`.

Fungsi ini mengembalikan jumlah karakter di dalam sebuah string, dan merupakan bagian dari file header `<string.h>` (Anda akan mempelajari lebih lanjut tentang ini di bab *String Functions*):

**Contoh**

```c
char carName[] = "Volvo";
int length = strlen(carName);
int i;

for (i = 0; i < length; ++i) {
  printf("%c\n", carName[i]);
}
```

> **Catatan:** Rumus `sizeof` dari bab *Array Loops* tidak bekerja sebaik itu untuk string. `sizeof` juga menghitung karakter `\0` di akhir string (lihat *The Null Character*), sehingga menghasilkan `6` untuk `"Volvo"` alih-alih `5`.

## Attribute

- Bahasa pemrograman: C
- Topik: Perulangan (`for`) pada string dan penggunaan `strlen()`
- Header yang dibutuhkan: `<stdio.h>` dan `<string.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  char carName[] = "Volvo";
  int i;

  for (i = 0; i < 5; ++i) {
    printf("%c\n", carName[i]);
  }
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>
#include <string.h>

int main() {
  char carName[] = "Volvo";
  int length = strlen(carName);
  int i;

  for (i = 0; i < length; ++i) {
    printf("%c\n", carName[i]);
  }
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>
#include <string.h>

int main() {
  char word[] = "Hello";
  int length = strlen(word);

  for (int i = 0; i < length; ++i) {
    printf("%c\n", word[i]);
  }
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>
#include <string.h>

int main() {
  char carName[] = "Volvo";
  printf("%zu", strlen(carName));
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  char carName[] = "Volvo";
  printf("%zu", sizeof(carName)); // 6 (includes \0)
  return 0;
}
```

## Security and Privacy

Menggunakan `strlen()` daripada menuliskan angka panjang string secara manual membantu mencegah pembacaan karakter di luar batas string saat isi string berubah.

## Technical Summary

- `strlen()` mengembalikan jumlah karakter sebenarnya tanpa menghitung `\0`.
- `sizeof` menghitung seluruh ukuran array termasuk `\0`, sehingga untuk `"Volvo"` hasilnya `6`, bukan `5`.

## Spesifications

- Standar bahasa: C
- Memerlukan header `<string.h>` untuk menggunakan `strlen()`.

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Strings and Loops*. https://www.w3schools.com/c/c_strings_loop.php
