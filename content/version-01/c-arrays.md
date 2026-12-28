| title | C Arrays |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 1 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi bahasa pemrograman C mengenai Array berdasarkan materi W3Schools. |

## General

### Arrays
Array digunakan untuk menyimpan beberapa nilai dalam satu variabel, alih-alih mendeklarasikan variabel terpisah untuk setiap nilai.

Untuk membuat sebuah array, tentukan tipe datanya (seperti `int`) dan sebutkan nama array diikuti dengan tanda kurung siku `[]`.

Untuk memasukkan nilai ke dalamnya, gunakan daftar yang dipisahkan koma di dalam kurung kurawal, dan pastikan semua nilainya bertipe data yang sama:

```c
int myNumbers[] = {25, 50, 75, 100};
```

Sekarang kita telah membuat sebuah variabel yang menampung array berisi empat bilangan bulat (integer).

### Mengakses Elemen Array
Untuk mengakses elemen array, rujuk ke nomor indeksnya.

Indeks array dimulai dari `0`: `[0]` adalah elemen pertama. `[1]` adalah elemen kedua, dan seterusnya.

Pernyataan ini mengakses nilai **elemen pertama `[0]`** pada `myNumbers`:

**Contoh**

```c
int myNumbers[] = {25, 50, 75, 100};
printf("%d", myNumbers[0]);

// Outputs 25
```

### Memvisualisasikan Indeks Array
Pilih indeks di bawah ini untuk melihat elemen `myNumbers` mana yang diberikan:

| Nilai | `25` | `50` | `75` | `100` |
| :--- | :---: | :---: | :---: | :---: |
| **Indeks** | `[0]` | `[1]` | `[2]` | `[3]` |

**Penjelasan**
`myNumbers[0]` adalah elemen **pertama**, karena indeks array dimulai dari `0`. Nilainya adalah `25`.

### Mengubah Elemen Array
Untuk mengubah nilai dari elemen tertentu, rujuk ke nomor indeksnya:

**Contoh**

```c
myNumbers[0] = 33;
```

**Contoh**

```c
int myNumbers[] = {25, 50, 75, 100};
myNumbers[0] = 33;

printf("%d", myNumbers[0]);

// Now outputs 33 instead of 25
```

### Menetapkan Ukuran Array
Cara umum lainnya untuk membuat array adalah dengan menentukan ukuran array terlebih dahulu, lalu menambahkan elemen-elemennya nanti:

**Contoh**

```c
// Declare an array of four integers:
int myNumbers[4];

// Add elements
myNumbers[0] = 25;
myNumbers[1] = 50;
myNumbers[2] = 75;
myNumbers[3] = 100;
```

Dengan menggunakan metode ini, **Anda harus mengetahui jumlah elemen array terlebih dahulu**, agar program dapat menyimpan memori yang cukup.

Anda tidak dapat mengubah ukuran array setelah dibuat.

### Hindari Mencampur Tipe Data
Penting untuk dicatat bahwa semua elemen dalam sebuah array **harus bertipe data yang sama**.

Artinya Anda tidak dapat mencampur tipe nilai yang berbeda, seperti bilangan bulat (*integers*) dan bilangan desimal (*floating point numbers*), di dalam array yang sama:

**Contoh**

```c
int myArray[] = {25, 50, 75, 3.15, 5.99};
```

Pada contoh di atas, nilai `3.15` dan `5.99` akan dipotong menjadi `3` dan `5`. Dalam beberapa kasus hal ini juga dapat menghasilkan error, sehingga penting untuk selalu memastikan bahwa elemen-elemen di dalam array bertipe sama.

### Latihan
Dari pilihan berikut, manakah sintaks yang benar untuk mendeklarasikan array bilangan bulat bernama `myNumbers` dengan nilai `25, 50, 75, dan 100`?

## Attribute

- Bahasa pemrograman: C
- Topik: Array satu dimensi (`[]`)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  printf("%d", myNumbers[0]);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  myNumbers[0] = 33;
  printf("%d", myNumbers[0]);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNumbers[4];
  myNumbers[0] = 25;
  myNumbers[1] = 50;
  myNumbers[2] = 75;
  myNumbers[3] = 100;

  printf("%d", myNumbers[0]);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  printf("%d", myNumbers[2]);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {25, 50, 75, 100};
  myNumbers[1] = 99;
  printf("%d", myNumbers[1]);
  return 0;
}
```

## Security and Privacy

Penggunaan array di bahasa C perlu memperhatikan batas indeks (*index out of bounds*). Mengakses atau menulis data di luar ukuran array yang sudah ditentukan dapat menyebabkan pembacaan atau penimpaan memori yang tidak diinginkan.

## Technical Summary

- Indeks array dimulai dari `0`.
- Semua elemen dalam satu array harus bertipe data yang sama.
- Ukuran array bersifat tetap setelah dibuat.

## Spesifications

- Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Arrays*.
https://www.w3schools.com/c/c_arrays.php
