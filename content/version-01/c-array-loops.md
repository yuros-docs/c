| title | C Array Loop |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 3 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai perulangan pada array menggunakan loop for dan rumus sizeof. |

## General

### Loop Through an Array
Anda dapat menggunakan perulangan `for` untuk menelusuri elemen-elemen array dengan menuliskan ukuran array di dalam kondisi perulangan (pada contoh ini array memiliki 4 elemen, jadi kita menggunakan `i < 4`). Namun, hal ini tidak ideal karena hanya akan bekerja untuk array dengan ukuran tertentu:

**Contoh**

```c
int myNumbers[] = {25, 50, 75, 100};
int i;

for (i = 0; i < 4; i++) {
  printf("%d\n", myNumbers[i]);
}
```

### Making Better Loops
Pada bab sebelumnya, Anda telah belajar cara menghitung jumlah elemen dalam sebuah array menggunakan rumus `sizeof`. Sekarang kita dapat menggunakannya untuk menulis perulangan yang bekerja untuk array dengan ukuran apa pun. Ini lebih fleksibel dan berkelanjutan:

**Contoh**

```c
int myNumbers[] = {25, 50, 75, 100};

int length = sizeof(myNumbers) / sizeof(myNumbers[0]);
int i;

for (i = 0; i < length; i++) {
  printf("%d\n", myNumbers[i]);
}
```

Perulangan ini akan bekerja secara otomatis berapa pun jumlah elemen yang dimiliki array tersebut!

> **Ringkasan:** Selalu gunakan rumus `sizeof` saat melakukan perulangan melalui array. Ini membuat perulangan Anda beradaptasi dengan ukuran array secara otomatis.

## Attribute

- Bahasa pemrograman: C
- Topik: Perulangan (`for`) pada array
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  int i;

  for (i = 0; i < 4; i++) {
    printf("%d\n", myNumbers[i]);
  }
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  int length = sizeof(myNumbers) / sizeof(myNumbers[0]);
  int i;

  for (i = 0; i < length; i++) {
    printf("%d\n", myNumbers[i]);
  }
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {10, 25, 50, 75, 100};
  int length = sizeof(myNumbers) / sizeof(myNumbers[0]);

  for (int i = 0; i < length; i++) {
    printf("%d\n", myNumbers[i]);
  }
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int myNumbers[4];
  myNumbers[0] = 25;
  myNumbers[1] = 50;
  myNumbers[2] = 75;
  myNumbers[3] = 100;

  for (int i = 0; i < 4; i++) {
    printf("%d\n", myNumbers[i]);
  }
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  myNumbers[0] = 33;
  int length = sizeof(myNumbers) / sizeof(myNumbers[0]);

  for (int i = 0; i < length; i++) {
    printf("%d\n", myNumbers[i]);
  }
  return 0;
}
```

## Security and Privacy

Menggunakan `length` dari rumus `sizeof` pada kondisi berhenti perulangan (`i < length`) membantu mencegah akses memori di luar batas array (*out-of-bounds*).

## Technical Summary

- Selalu gunakan rumus `sizeof(array) / sizeof(array[0])` agar loop otomatis menyesuaikan ukuran array.

## Spesifications

- Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Array Loop*. https://www.w3schools.com/c/c_arrays_loop.php
