---
date: 2026-12-28 23:00:00 +07:00
title: "C Examples"
group: "3D"
sorts: 6
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi C Examples"
---

## General
Materi ini berisi kumpulan contoh program C dari yang paling dasar. Contohnya mulai dari mencetak teks dengan `printf`, membuat variabel, sampai memakai operator.

Selain itu ada contoh percabangan, perulangan, array, string, pointer, fungsi, file, struct, enum, dan pengelolaan memori. Contoh-contoh ini disusun per topik sehingga mudah dicari sesuai yang sedang dipelajari.

## Attribute
Atribut / Sintaks | Fungsi |
|---|---|
| `printf` | Mencetak output |
| `if / switch` | Percabangan |
| `for / while` | Perulangan |
| `struct / enum` | Tipe data buatan sendiri |

## Example

Conain of example of code

###  code snipet 1
#include <stdio.h>

int main() {
  printf("Catatan materi C siap di-review!\n");
  return 0;
}

###  code snipet 2
#include <stdio.h>

int main() {
  int jumlahBuku = 3;
  float hargaSatuan = 45.5;
  char kodeRak = 'A';

  printf("Rak %c: %d buku, harga %.2f\n", kodeRak, jumlahBuku, hargaSatuan);
  return 0;
}

###  code snipet 3
#include <stdio.h>

int main() {
  int nilai = 80;

  if (nilai >= 75) {
    printf("Status: Lulus\n");
  } else {
    printf("Status: Belum lulus\n");
  }
  return 0;
}

###  code snipet 4
#include <stdio.h>

int main() {
  int sisaAntrean = 3;

  while (sisaAntrean > 0) {
    printf("Memanggil antrean ke-%d\n", 4 - sisaAntrean);
    sisaAntrean--;
  }
  return 0;
}

###  code snipet 5
#include <stdio.h>

int hitungTotal(int harga, int jumlah) {
  return harga * jumlah;
}

int main() {
  printf("Total bayar: %d\n", hitungTotal(15000, 2));
  return 0;
}

## Security and Privacy
- Contoh yang memakai input, file, atau memori perlu ditambah pengecekan error kalau dipakai di program sungguhan.

## Technical Summary
- Setiap topik punya contoh tersendiri sehingga bisa dipelajari bertahap.


## Spesifications
Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |

## Reference
- W3Schools. (n.d.). *C Examples*. Retrieved December 28, 2026, from https://www.w3schools.com/c/
