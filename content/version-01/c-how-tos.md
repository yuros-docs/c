---
date: 2026-12-28:23:00+07:00
title: " C How tos"
group: "3D"
sorts: 5
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi C How Tos"
---

## General
Materi ini berisi contoh pendek untuk menyelesaikan tugas yang umum di C. Setiap contoh punya tombol `Try it Yourself` supaya kodenya bisa dijalankan dan diubah.

Contohnya dibagi menjadi empat kelompok, yaitu angka, string, array, dan algoritma. Isinya antara lain menjumlahkan dua angka, membalik teks, mengurutkan array, menghitung faktorial, dan memeriksa bilangan prima.

Angka

• Add Two Numbers: menjumlahkan dua angka dan mencetak hasilnya.
• Swap Two Variables: menukar nilai dua variabel.
• Even or Odd Number: memeriksa apakah angka genap atau ganjil.
• Positive or Negative: memeriksa apakah angka positif, negatif, atau nol.
• Largest of Three: menemukan yang terbesar dari tiga angka.
• Reverse a Number: membalik digit suatu angka.
• Count Digits in a Number: menghitung banyaknya digit suatu angka.
• Sum of Digits: menjumlahkan digit suatu angka.
• Square Root: menemukan akar kuadrat suatu angka.
• Area of Rectangle: menghitung luas persegi panjang.
• Celsius to Fahrenheit: mengubah suhu dari Celsius ke Fahrenheit.
• Armstrong Number: memeriksa apakah angka merupakan bilangan Armstrong.
• Random Number: membuat angka acak.

String

• String Length Without strlen(): menghitung karakter dalam string dengan perulangan.
• Count Words: menghitung banyaknya kata dalam kalimat.
• Count Vowels in a String: menghitung banyaknya huruf vokal dalam string.
• Remove Vowels: menghapus huruf vokal dari string.
• Count Digits in a String: menghitung digit dalam string.
• Reverse a String: membalik karakter dalam string.
• Palindrome Check: memeriksa apakah string sama dibaca maju dan mundur.
• Check Anagram: memeriksa apakah dua string memiliki karakter yang sama dalam urutan berbeda.
• Split a String: memisahkan string pada pemisah, seperti koma atau spasi.
• Remove Whitespace: menghapus spasi, tab, dan baris baru dari string.
• Count Character Frequency: menghitung berapa kali setiap huruf muncul dalam string.

Array

• Sum of Array Elements: menjumlahkan semua elemen array.
• Find Array Average: menghitung nilai rata-rata elemen array.
• Sort an Array: mengurutkan elemen array.
• Find Smallest Element: menemukan nilai terendah dalam array.
• Find Largest Element: menemukan nilai terbesar dalam array.
• Second Largest Element: menemukan nilai terbesar kedua dalam array.
• Min and Max in Array: menemukan nilai minimum dan maksimum dalam array.
• Merge Two Arrays: menggabungkan dua array menjadi satu.
• Remove Duplicates: menghapus nilai duplikat dari array.
• Find Duplicates: menemukan elemen yang muncul lebih dari sekali.
• Shuffle an Array: menyusun elemen array dalam urutan acak.

Algoritma

• Factorial of a Number: menghitung faktorial suatu angka.
• Fibonacci Sequence: mencetak angka-angka pertama deret Fibonacci.
• Find GCD: menemukan faktor persekutuan terbesar dua angka.
• Check Prime Number: memeriksa apakah angka merupakan bilangan prima.

## Attribute
Atribut / Sintaks | Fungsi |
|---|---|
| `Numbers` | Contoh tentang angka |
| `Strings` | Contoh tentang teks |
| `Arrays` | Contoh tentang array |
| `Algorithms` | Contoh tentang algoritma |

## Example

Conain of example of code

###  code snipet 1 : Menjumlahkan dua angka
#include <stdio.h>

int main() {
  int a = 12, b = 8;

  printf("%d\n", a + b);
}

Dua angka ditambahkan lalu hasilnya dicetak.

###  code snipet 2 : Genap atau ganjil
#include <stdio.h>

int main() {
  int angka = 7;

  if (angka % 2 == 0) printf("Genap\n");
  else printf("Ganjil\n");
}
Kalau sisa bagi 2 adalah 0, angkanya genap.

###  code snipet 3 : Menghitung huruf lokal
#include <stdio.h>

int main() {
  char kata[] = "perpustakaan";
  int vokal = 0;

  for (int i = 0; kata[i] != '\0'; i++) {
    char h = kata[i];
    if (h == 'a' || h == 'i' || h == 'u' || h == 'e' || h == 'o') vokal++;
  }
  printf("%d\n", vokal);
}
Setiap huruf dicek apakah termasuk a, i, u, e, atau o.

###  code snipet 4 : Elemen terbesar
#include <stdio.h>

int main() {
  int nilai[4] = {70, 95, 80, 60};
  int besar = nilai[0];

  for (int i = 1; i < 4; i++) {
    if (nilai[i] > besar) besar = nilai[i];
  }
  printf("%d\n", besar);
}
Isi array dibandingkan satu per satu.

###  code snipet 5 : Faktoral
#include <stdio.h>

int main() {
  int hasil = 1;

  for (int i = 1; i <= 5; i++) {
    hasil = hasil * i;
  }
  printf("%d\n", hasil);
}
Angka dikalikan berurutan dari 1 sampai angka itu.

## Security and Privacy
- Tidak ada dampak khusus ke keamanan dan privasi.

## Technical Summary
Cocok dipakai sebagai rujukan cepat saat mengerjakan tugas pemrograman.

## Spesifications

Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Browser (W3Schools) | Halaman sumber bisa dibuka |

## Reference
- W3Schools. (n.d.). *C How Tos*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_howtos.php
