---
date: 2026-12-28
title: "C Hash Tables "
group: "3D"
sorts: 2
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi c hash tables"
---

## General
Materi ini membahas cara menyimpan data supaya cepat ditemukan, mirip loker yang punya nomor sendiri. Di C, `hash table` dibuat memakai array, dan tiap tempatnya disebut `bucket`.

Fungsi `hash` menghitung nomor bucket dari datanya, misalnya dari huruf pada nama. Kalau dua data mendapat bucket yang sama, itu disebut `collision`. Salah satu solusinya `linear probing`, yaitu pindah ke bucket kosong berikutnya. Saat mencari, program cukup menghitung bucketnya lagi tanpa memeriksa semua data.

## Attribute
| Atribut / Sintaks | Fungsi |
|---|---|
| `hash` | Mengubah nilai menjadi nomor bucket |
| `bucket` | Tempat penyimpanan dalam array |
| `%` | Mengambil sisa bagi |
| `linear probing` | Pindah ke bucket berikutnya saat tabrakan |

## Example

Conain of example of code

###  code snipet 1 : Nomor loker
```c
#include <stdio.h>

int main() {
  int nomor = 27;

  printf("Masuk loker %d\n", nomor % 10);
}
```

Sisa bagi 10 menentukan nomor loker.

### Code Snippet 2: Nama ke bucket

```c
#include <stdio.h>

int main() {
  char nama[] = "Ani";
  int jumlah = 0;

  for (int i = 0; nama[i] != '\0'; i++) {
    jumlah += nama[i];
  }
  printf("%s masuk bucket %d\n", nama, jumlah % 10);
}
```

Angka huruf dijumlahkan untuk menentukan bucket.

###  code snipet 3 : Rak buku 
```c
#include <stdio.h>

int main() {
  char rak[5][20] = {"", "", "", "", ""};
  int nomor = 12;

  sprintf(rak[nomor % 5], "Novel");
  printf("Rak %d isinya %s\n", nomor % 5, rak[nomor % 5]);
}
```

Nomor buku menentukan rak penyimpanan.

### Code Snippet 4: Tabrakan parkiran

```c
#include <stdio.h>

int main() {
  int parkir[10] = {0};
  int motor[2] = {13, 23};

  for (int i = 0; i < 2; i++) {
    int tempat = motor[i] % 10;
    while (parkir[tempat] != 0) {
      tempat = (tempat + 1) % 10;
    }
    parkir[tempat] = motor[i];
    printf("Motor %d parkir di %d\n", motor[i], tempat);
  }
}
```

Kalau tempat terisi, motor pindah ke sebelahnya.

###  code snipet 5 : Kontak telepon
```c
#include <stdio.h>

int main() {
  char nama[10][20] = {""};
  char hp[10][20] = {""};

  int tempat = 'R' % 10;
  sprintf(nama[tempat], "Rina");
  sprintf(hp[tempat], "08123456");

  printf("Nomor %s: %s\n", nama[tempat], hp[tempat]);
}
```

Nama menjadi kunci dan nomor HP menjadi nilai.

## Security and Privacy
- Data pribadi seperti nomor HP perlu dijaga supaya tidak tersebar.
- Batasi panjang teks yang disalin ke array agar tidak melebihi ukurannya.

## Technical Summary
- Pencarian biasanya cukup satu langkah.
- Tabel tidak boleh penuh, karena pencarian bisa berputar terus.

## Spesifications
Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |
| Compiler C (misalnya GCC) | Untuk menjalankan kode |

## Reference
- W3Schools. (n.d.). *C Hash Tables*. Retrieved December 28, 2026, from https://www.w3schools.com/c/