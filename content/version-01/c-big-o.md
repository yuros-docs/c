---
date: 2026-12-28T23:00:00+07:00
title: "c big o"
group: "3D"
sorts: 3
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi c big o"
---

## General
Materi ini membahas cara mengukur seberapa cepat sebuah program. Yang dihitung bukan detiknya, tapi jumlah langkahnya, dan cara menuliskannya disebut `Big O`.

Banyaknya data disebut `n`. Kalau langkahnya selalu sama, ditulis `O(1)`. Satu perulangan biasanya `O(n)`, perulangan di dalam perulangan biasanya `O(n²)`, dan data yang terus dibagi dua ditulis `O(log n)`. Dengan begitu kita bisa membandingkan algoritma mana yang lebih efisien.

## Attribute
| Atribut / Sintaks | Fungsi |
|---|---|
| `n` | Jumlah data |
| `O(1)` | Waktu konstan |
| `O(n)` | Waktu linear |
| `O(n²)` | Waktu kuadratik |
| `O(log n)` | Waktu logaritmik |

## Example

Conain of example of code

###  code snipet 1 : Antrian pertama, O(1)
```c
#include <stdio.h>

int main() {
  int antrean[4] = {7, 8, 9, 10};

  printf("Nomor pertama: %d\n", antrean[0]);
}
```

Mengambil data pertama cukup satu langkah.


###  code snipet 2 : Absen satu per satu, O(n)
```c
#include <stdio.h>

int main() {
  char nama[4][10] = {"Ani", "Budi", "Cici", "Dodi"};

  for (int i = 0; i < 4; i++) {
    printf("%s hadir\n", nama[i]);
  }
}
```

Jumlah langkah sama dengan jumlah nama.


###  code snipet 3 : Pasangan baju, O(n²)
```c
#include <stdio.h>

int main() {
  for (int baju = 1; baju <= 2; baju++) {
    for (int celana = 1; celana <= 2; celana++) {
      printf("Baju %d, celana %d\n", baju, celana);
    }
  }
}
```

Setiap baju dipasangkan dengan setiap celana.

###  code snipet 4 : Buka tengah buku O(log n)
```c
#include <stdio.h>

int main() {
  int halaman = 100;
  int langkah = 0;

  while (halaman > 0) {
    halaman = halaman / 2;
    langkah++;
  }
  printf("Cuma %d langkah\n", langkah);
}
```

Jumlah halaman dibagi dua di setiap langkah.

###  code snipet 5 : Perbandingan Langkah
```c
#include <stdio.h>

int main() {
  int data = 1000;
  int biner = 0;

  for (int sisa = data; sisa > 0; sisa = sisa / 2) {
    biner++;
  }
  printf("Satu-satu: %d langkah\n", data);
  printf("Bagi dua : %d langkah\n", biner);
}
```

Membandingkan pencarian satu per satu dengan bagi dua.

## Security and Privacy
- Tidak ada dampak langsung ke keamanan dan privasi.

## Technical Summary
- Urutan dari cepat ke lambat: `O(1)`, `O(log n)`, `O(n)`, `O(n log n)`, `O(n²)`.
- Cara cepat menebak Big O adalah dengan melihat perulangannya.

## Spesifications
Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |
| Compiler C (misalnya GCC) | Untuk menjalankan kode |

## Reference
- W3Schools. (n.d.). *C Big O*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_dsa_bigo.phps
