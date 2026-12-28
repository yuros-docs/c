| title | C Multidimensional Arrays | 
| ----- | ----- | 
| date | 2026-12-28 |
| group | Paket 27 | 
| sorts | 5 | 
| terms | programing | 
| owner | Raden Zaky Anwar-1251170157 | 
| description | Dokumentasi bahasa pemrograman C mengenai array multidimensi (2D dan 3D) berdasarkan materi W3Schools. | 

## General

### Array Multidimensi

Pada bab sebelumnya, Anda telah mempelajari tentang *arrays*, yang juga dikenal sebagai **single dimension arrays**. Array jenis ini sangat berguna dan akan sering Anda gunakan saat memrogram dalam bahasa C. Namun, jika Anda ingin menyimpan data dalam bentuk tabel, seperti tabel dengan baris dan kolom, Anda perlu mengenal **multidimensional arrays**.

Array multidimensi pada dasarnya adalah array di dalam array.

Array dapat memiliki jumlah dimensi berapa pun. Pada bab ini, kita akan memperkenalkan yang paling umum: array dua dimensi (2D).

### Array Dua Dimensi

Array 2D juga dikenal sebagai matriks (tabel yang terdiri dari baris dan kolom).

Untuk membuat array 2D yang berisi bilangan bulat, perhatikan contoh berikut:

```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };

```

Dimensi pertama mewakili jumlah baris **`[2]`**, sedangkan dimensi kedua mewakili jumlah kolom **`[3]`**. Nilai-nilainya ditempatkan berdasarkan urutan baris, dan dapat divisualisasikan seperti ini:

|  | COLUMN 0 | COLUMN 1 | COLUMN 2 | 
| ----- | ----- | ----- | ----- | 
| **ROW 0** | 1 | 4 | 2 | 
| **ROW 1** | 3 | 6 | 8 | 

### Mengakses Elemen Array 2D

Untuk mengakses elemen dari array dua dimensi, Anda harus menentukan nomor indeks baik untuk baris maupun kolom.

Pernyataan ini mengakses nilai elemen pada **baris pertama `(0)`** dan **kolom ketiga `(2)`** dari array **`matrix`**.

**Contoh**

```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };

printf("%d", matrix[0][2]);  // Outputs 2

```

> **Ingat bahwa:** Indeks array dimulai dari `0`: `[0]` adalah elemen pertama. `[1]` adalah elemen kedua, dan seterusnya.

### Visualisasi Array 2D

Pilih baris dan kolom di bawah ini untuk melihat elemen `matrix` mana yang Anda dapatkan. Nomor baris ditulis lebih dahulu:

|  | `[0]` | `[1]` | `[2]` | 
| ----- | ----- | ----- | ----- | 
| **`[0]`** | `1` | `4` | `2` | 
| **`[1]`** | `3` | `6` | `8` | 

**Penjelasan**
`matrix[0][0]` berada di baris `0` (baris pertama) dan kolom `0` (kolom pertama). Nilainya adalah `1`.

### Mengubah Elemen dalam Array 2D

Untuk mengubah nilai sebuah elemen, rujuk pada nomor indeks elemen tersebut di setiap dimensinya:

Contoh berikut akan mengubah nilai elemen pada **baris pertama `(0)`** dan **kolom pertama `(0)`**:

**Contoh**

```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };
matrix[0][0] = 9;

printf("%d", matrix[0][0]);  // Now outputs 9 instead of 1

```

### Melakukan Perulangan Melalui Array 2D

Untuk melakukan perulangan melalui array multidimensi, Anda memerlukan satu perulangan untuk setiap dimensi array tersebut.

Contoh berikut menampilkan semua elemen di dalam array **`matrix`**:

**Contoh**

```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };

int i, j;
for (i = 0; i < 2; i++) {
  for (j = 0; j < 3; j++) {
    printf("%d\n", matrix[i][j]);
  }
}

```

### Array Tiga Dimensi

Anda juga dapat mendeklarasikan array dengan lebih dari dua dimensi:

**Contoh**

```
// A 3D array with 2 blocks, each with 4 rows and 3 columns
int example[2][4][3];

```

Ini membuat sebuah array 3D dengan:

* `2` blok (indeks pertama)

* `4` baris per blok (indeks kedua)

* `3` kolom per baris (indeks ketiga)

### Kapan Menggunakan Array Multidimensi

Array multidimensi berguna ketika data Anda disusun dalam baris dan kolom, seperti tabel, grid, atau matriks.

Setiap dimensi tambahan menambahkan satu tingkat struktur lagi:

* **Array 2D** (seperti `int scores[3][4]`) cocok untuk menyimpan hal-hal seperti skor, papan permainan, atau spreadsheet

* **Array 3D** (seperti `int cube[2][3][4]`) dapat merepresentasikan struktur yang lebih kompleks seperti sekumpulan tabel atau level dalam permainan

### Latihan

Apa yang direpresentasikan oleh deklarasi berikut?

```
int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };

```

## Attribute

* Bahasa pemrograman: C

* Topik: Array multidimensi (array 2D dan 3D)

* Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1

```
#include <stdio.h>

int main() {
  int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };
  printf("%d", matrix[0][2]);
  return 0;
}

```

### code snipet 2

```
#include <stdio.h>

int main() {
  int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };
  matrix[0][0] = 9;
  printf("%d", matrix[0][0]);
  return 0;
}

```

### code snipet 3

```
#include <stdio.h>

int main() {
  int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };
  int i, j;

  for (i = 0; i < 2; i++) {
    for (j = 0; j < 3; j++) {
      printf("%d\n", matrix[i][j]);
    }
  }
  return 0;
}

```

### code snipet 4

```
#include <stdio.h>

int main() {
  int example[2][4][3];
  example[0][0][0] = 1;
  printf("%d", example[0][0][0]);
  return 0;
}

```

### code snipet 5

```
#include <stdio.h>

int main() {
  int matrix[2][3] = { {1, 4, 2}, {3, 6, 8} };
  matrix[1][2] = 10;
  printf("%d", matrix[1][2]);
  return 0;
}

```

## Security and Privacy

Pastikan indeks pada setiap dimensi tidak melebihi ukuran yang telah dideklarasikan agar tidak terjadi akses memori di luar batas (*out-of-bounds*).

## Technical Summary

* Array 2D disusun dalam bentuk `[baris][kolom]`, sedangkan array 3D dalam bentuk `[blok][baris][kolom]`.

* Perulangan bersarang (*nested loop*) diperlukan untuk mengakses semua elemen array multidimensi.

## Spesifications

* Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan | 
| ----- | ----- | ----- | 
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung | 
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal | 
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C | 

## Reference

* W3Schools. (n.d.). *C Multidimensional Arrays*. https://www.w3schools.com/c/c_arrays_multi.php
