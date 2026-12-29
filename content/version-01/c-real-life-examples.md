---
date: 2026-12-28
title: "C Real-Life Examples"
group: "3D"
sorts: 7
terms: "programing"
owner: Shafina Dwi Aniska
description: " Terjemahan materi C Real-Life Examples"
---

## General
Materi ini membahas penggunaan C untuk kasus sehari-hari, misalnya menyimpan data mahasiswa, menghitung total harga, atau mengecek umur untuk memilih.

Di dalamnya dipakai variabel, percabangan `if...else` dan `switch`, perulangan `while` dan `for`, array, string, fungsi, `struct`, pengelolaan memori, dan angka acak. Jadi dasar-dasar C yang sudah dipelajari bisa dilihat langsung penerapannya.

## Attribute
Atribut / Sintaks | Fungsi |
|---|---|
| `int, float, char` | Tipe data dasar |
| `if...else` | Percabangan |
| `for / while` | Perulangan |
| `struct` | Mengelompokkan data |
| `rand()` | Membuat angka acak |

## Example

Conain of example of code

###  code snipet 1 : Data anggota perpustakaan
```c
#include <stdio.h>

int main() {
  int nomor = 7;
  int umur = 20;
  float denda = 2500;
  char kelas = 'D';

  printf("Nomor: %d\n", nomor);
  printf("Umur : %d\n", umur);
  printf("Denda: %.0f\n", denda);
  printf("Kelas: %c\n", kelas);
}
```

Menyimpan data dengan tipe yang berbeda.

###  code snipet 2 : Perpustakaan buka atau tutup
```c
#include <stdio.h>

int main() {
  int jam = 14;

  if (jam < 16) {
    printf("Masih buka\n");
  } else {
    printf("Sudah tutup\n");
  }
}
```

if...else memilih pesan sesuai jam.

###  code snipet 3 : Hitung mundur istirahat
```c
#include <stdio.h>

int main() {
  int detik = 3;

  while (detik > 0) {
    printf("%d\n", detik);
    detik--;
  }
  printf("Istirahat!\n");
}
```

while mengulang selama detik lebih dari 0.

###  code snipet 4 : Rata - rata nilai
```c
#include <stdio.h>

int main() {
  int nilai[3] = {80, 90, 70};
  int total = 0;

  for (int i = 0; i < 3; i++) total += nilai[i];
  printf("Rata-rata: %d\n", total / 3);
}
```

Nilai dijumlahkan lalu dibagi banyaknya data.

###  code snipet 5 : Data buku
```c
#include <stdio.h>

struct Buku {
  char judul[30];
  int tahun;
};

int main() {
  struct Buku b = {"Bumi", 2014};

  printf("%s %d\n", b.judul, b.tahun);
}
```

struct menyimpan judul dan tahun buku.

## Security and Privacy
- Input dari pengguna perlu dibatasi panjangnya, misalnya dengan `fgets`.
- Memori dari `malloc` perlu dibebaskan dengan `free`.

## Technical Summary
- Angka acak memakai `rand()` yang diawali `srand(time(NULL))`.

## Spesifications
Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |
| Compiler C (misalnya GCC) | Untuk menjalankan kode |

## Reference
- W3Schools. (n.d.). *C Real-Life Examples*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_real_life_examples.php
