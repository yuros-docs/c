---
date: 2026-12-28T23:00:+07:00
title: "C Quiz"
group: "3D"
sorts: 9
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi C Quiz"
---

## General
Materi ini berisi kuis untuk melihat seberapa jauh pemahaman kita tentang C. Kuisnya tidak resmi, jadi bisa dipakai untuk berlatih.

Jumlahnya 25 soal tanpa batas waktu. Setiap jawaban benar bernilai 1 poin, sehingga skor maksimalnya 25. Total skor muncul setelah kuis selesai.

Soal Kuis

1. Siapa nama fungsi utama dalam program C?

A. start()
B. main()
C. run()

2. Fungsi untuk mencetak teks ke layar adalah?

A. printf()
B. echo()
C. print()

3. Tanda untuk mengakhiri pernyataan di C adalah?

A. titik
B. titik koma
C. koma

4. Komentar satu baris di C diawali dengan?

A. #
B. <!--
C. //

5. Tipe data untuk bilangan bulat adalah?

A. int
B. float
C. char

6. Tipe data untuk satu karakter adalah?

A. string
B. char
C. text

7. Format specifier untuk int adalah?

A. %f
B. %c
C. %d

8. Cara membuat variabel x bernilai 5 yang benar adalah?

A. int x = 5;
B. x int = 5;
C. num x = 5;

9. Kata kunci untuk membuat konstanta adalah?

A. static
B. const
C. fixed

10. Operator sisa bagi adalah?

A. /
B. #
C. %

11. Operator untuk membandingkan kesamaan adalah?

A. ==
B. =
C. !=

12. Operator logika DAN di C adalah?

A. dan
B. &&
C. ||

13. Pernyataan untuk percabangan adalah?

A. for
B. while
C. if

14. Dalam switch, perintah untuk keluar dari case adalah?

A. break
B. stop
C. exit case

15. Perulangan yang dijalankan minimal satu kali adalah?

A. for
B. do while
C. while

16. Perintah untuk lanjut ke putaran berikutnya adalah?

A. break
B. skip
C. continue

17. Indeks pertama sebuah array adalah?

A. 0
B. 1
C. -1

18. Fungsi untuk menghitung panjang string adalah?

A. length()
B. strlen()
C. size()

19. File header untuk printf() adalah?

A. <string.h>
B. <math.h>
C. <stdio.h>

20. Fungsi untuk membaca input dari pengguna adalah?

A. scanf()
B. input()
C. read()

21. Operator untuk mengambil alamat memori variabel adalah?

A. *
B. &
C. @

22. Kata kunci untuk fungsi tanpa nilai kembalian adalah?

A. null
B. empty
C. void

23. Kata kunci untuk membuat struktur adalah?

A. struct
B. object
C. class

24. Fungsi untuk membuka file adalah?

A. open()
B. fopen()
C. file()

25. Fungsi untuk membebaskan memori dinamis adalah?

A. delete()
B. remove()
C. free()

## Attribute
| Atribut / Sintaks | Fungsi |
|---|---|
| `Jumlah soal` | 25 |
| `Batas waktu` | Tidak ada |
| `Skor maksimum` | 25 poin |

## Example

Conain of example of code

###  code snipet 1 : Mencetak teks
#include <stdio.h>

int main() {
  printf("Halo");
}

###  code snipet 2 : Variabel
#include <stdio.h>

int main() {
  int x = 5;

  printf("%d", x);
}

###  code snipet 3 : Percabangan
#include <stdio.h>

int main() {
  int nilai = 80;

  if (nilai >= 75) printf("Lulus");
}

###  code snipet 4 : Perulangan
#include <stdio.h>

int main() {
  for (int i = 1; i <= 3; i++) {
    printf("%d ", i);
  }
}

###  code snipet 5 : Array
#include <stdio.h>

int main() {
  int angka[3] = {10, 20, 30};

  printf("%d", angka[0]);
}

## Security and Privacy
- Tidak ada dampak khusus ke keamanan dan privasi.

## Technical Summary
- Kalau belum paham C, disarankan membaca tutorialnya dari awal.

## Spesifications
Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |

## Reference
- W3Schools. (n.d.). *C Quiz*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_quiz.php
