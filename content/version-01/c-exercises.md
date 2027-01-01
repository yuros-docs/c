---
date: 2026-12-28T23:00:00 +07:00
title: "C Exercises"
group: "3D"
sorts: 8
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi C Exercises"
---

## General
Materi ini berisi latihan untuk menguji kemampuan C dari semua kategori, mulai dari sintaks, variabel, dan operator sampai pointer, file, `struct`, dan pengelolaan memori.

Soalnya berupa pilihan ganda dan isian, sekitar 3 sampai 9 soal per kategori. Kalau jawabannya salah, kita bisa mencoba lagi atau menekan `Show Answer`. Dengan masuk ke akun, kemajuan belajar juga tersimpan.

Contoh Soal Latihan

1. Sintaks: lengkapi fungsi utama.
   int ____() {
  return 0;
}
Jawaban: mainan

2. Output: lengkapi perintah untuk mencetak teks.
   ____("Hello World!");
Jawaban: printf

3. Komentar: tanda untuk komentar satu baris adalah?

A. #
B. //
C. <!--

Jawaban: B

4. Variabel: lengkapi tipe data bilangan bulat.
   ____ umur = 20;
   Jawaban: int

5. Operator: operator sisa bagi adalah?

A. /
B. %
C. &

Jawaban: B

6. If: lengkapi percabangan berikut.
____ (x > y) {
  printf("x lebih besar");
}
Jawaban: if

7. Perulangan: kata kunci untuk menghentikan perulangan adalah?

A. stop
B. continue
C. break

Jawaban: C

8. Array: indeks pertama array adalah?

A. 0
B. 1
C. -1

Jawaban: A

## Attribute
| Atribut / Sintaks | Fungsi |
|---|---|
| `Bentuk soal` | Pilihan ganda dan isian |
| `Jumlah soal` | 3 sampai 9 per kategori |
| `Show Answer` | Menampilkan jawaban yang benar |

## Example

Conain of example of code

###  code snipet 1 : Latihan output
#include <stdio.h>

int main() {
  printf("Hello World!");
}

###  code snipet 2 : Latihan variabel
#include <stdio.h>

int main() {
  int umur = 20;

  printf("%d", umur);
}

###  code snipet 3 : Latihan operator
#include <stdio.h>

int main() {
  printf("%d", 10 % 3);
}

###  code snipet 4 : Latihan percabangan 
#include <stdio.h>

int main() {
  int x = 10, y = 5;

  if (x > y) printf("x lebih besar");
}

###  code snipet 5 : Latihan perulangan
#include <stdio.h>

int main() {
  for (int i = 0; i < 5; i++) {
    if (i == 3) break;
    printf("%d ", i);
  }
}

## Security and Privacy
- Akun dipakai untuk menyimpan kemajuan, jadi jaga kata sandinya.


## Technical Summary
- Jawaban setiap latihan bisa dipelajari di bab materi yang sesuai.


## Spesifications
Tidak ada spesifikasi teknis khusus.


## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |

## Reference
- W3Schools. (n.d.). *C Exercises*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_exercises.php
