---
date: 2026-12-28 23:00:00 +07:00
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

• Menjumlahkan Dua Angka: Jumlahkan dua angka dengan operator +, lalu cetak hasilnya dengan printf().
• Menukar Dua Variabel: Tukar nilai dua variabel dengan memakai variabel ketiga sebagai tempat sementara.
• Memeriksa Angka Genap atau Ganjil: Gunakan operator modulus % untuk memeriksa apakah angka genap atau ganjil.
• Angka Positif atau Negatif: Gunakan if, else if, dan else untuk memeriksa apakah angka positif, negatif, atau nol.
• Mencari Angka Terbesar dari Tiga Angka: Anggap angka pertama sebagai yang terbesar, lalu bandingkan dengan dua angka lainnya.
• Membalik Angka: Balik digit sebuah angka dengan mengambil satu digit setiap kali dari belakang.
• Menghitung Jumlah Digit dalam Angka: Bagi angka dengan 10 sampai menjadi 0, dan hitung berapa kali pembagian dilakukan.
• Menjumlahkan Digit: Jumlahkan digit sebuah angka dengan mengambil satu digit setiap kali dari belakang.
• Mencari Akar Kuadrat: Gunakan fungsi sqrt() dari pustaka <math.h> untuk mencari akar kuadrat sebuah angka.
• Menghitung Luas Persegi Panjang: Luas persegi panjang adalah panjang dikalikan lebar.
• Mengubah Celsius ke Fahrenheit: Kalikan nilai Celsius dengan 9, bagi dengan 5, lalu tambahkan 32.
• Memeriksa Bilangan Armstrong: Bilangan tiga digit disebut bilangan Armstrong jika jumlah setiap digitnya yang dipangkatkan tiga sama dengan bilangan itu sendiri. Contohnya, 1*1*1 + 5*5*5 + 3*3*3 = 153.
• Membuat Angka Acak: Gunakan fungsi rand() dari pustaka <stdlib.h> untuk mendapatkan angka acak. Gunakan % untuk mendapatkan angka dalam rentang tertentu, misalnya 0 sampai 100.

String

• Panjang String Tanpa strlen(): Setiap string di C diakhiri karakter null '\0'. Hitung karakternya sampai mencapai karakter itu.
• Menghitung Kata dalam String: Hitung satu kata baru setiap kali ada huruf setelah spasi (atau di awal string).
• Menghitung Huruf Vokal dalam String: Telusuri string, lalu hitung karakter yang merupakan huruf vokal (a, e, i, o, u).
• Menghapus Huruf Vokal dari String: Salin setiap karakter yang bukan vokal ke bagian depan string, lalu akhiri string dengan '\0'.
• Menghitung Digit dalam String: Gunakan fungsi isdigit() dari pustaka <ctype.h> untuk memeriksa setiap karakter.
• Membalik String: Cetak karakter string dari yang terakhir sampai yang pertama.
• Memeriksa Palindrom: Palindrom adalah kata yang sama dibaca dari depan maupun belakang, seperti "level". Bandingkan karakter pertama dengan terakhir, kedua dengan kedua dari belakang, dan seterusnya.
• Memeriksa Anagram: Dua kata disebut anagram jika memiliki huruf yang sama dalam urutan berbeda, seperti "listen" dan "silent". Hitung huruf kata pertama, lalu kurangi dengan huruf kata kedua.
• Memisahkan String: Gunakan fungsi strtok() dari pustaka <string.h> untuk memisahkan string pada pemisah tertentu, seperti koma.
• Menghapus Spasi Kosong dari String: Gunakan fungsi isspace() dari pustaka <ctype.h> untuk melewati spasi, tab, dan baris baru.
• Menghitung Frekuensi Karakter: Gunakan array dengan satu penghitung untuk setiap huruf dari a sampai z.

Array

• Menjumlahkan Elemen Array: Telusuri array, lalu tambahkan setiap elemen ke variabel jumlah.
• Mencari Rata-rata Elemen Array: Jumlahkan semua elemen, lalu bagi dengan banyaknya elemen.
• Mengurutkan Array: Bandingkan setiap pasangan elemen yang bersebelahan, dan tukar jika urutannya salah. Ini disebut bubble sort.
• Mencari Elemen Terkecil dalam Array: Mulai dari elemen pertama, lalu bandingkan dengan elemen lainnya.
• Mencari Elemen Terbesar dalam Array: Mulai dari elemen pertama, lalu bandingkan dengan elemen lainnya.
• Mencari Elemen Terbesar Kedua: Catat nilai terbesar dan terbesar kedua selama menelusuri array.
• Mencari Nilai Min dan Max: Cari nilai terkecil (min) dan terbesar (max) dalam perulangan yang sama.
• Menggabungkan Dua Array: Buat array yang cukup besar untuk kedua array. Salin array pertama, lalu array kedua setelahnya.
• Menghapus Duplikat dari Array: Salin setiap elemen ke array baru, hanya jika belum ada di sana.
• Mencari Elemen Duplikat: Bandingkan setiap elemen dengan semua elemen setelahnya.
• Mengacak Array: Telusuri array dari belakang, dan tukar setiap elemen dengan elemen acak sebelumnya (atau dengan dirinya sendiri).

Algoritma

• Menghitung Faktorial: Faktorial adalah hasil kali sebuah angka dengan semua bilangan bulat di bawahnya. Contohnya, faktorial 5 adalah 5 * 4 * 3 * 2 * 1 = 120.
• Deret Fibonacci: Dalam deret Fibonacci, setiap angka adalah jumlah dua angka sebelumnya. Deretnya dimulai dengan 0 dan 1.
• Mencari FPB (GCD): Faktor persekutuan terbesar (FPB/GCD) adalah bilangan terbesar yang membagi habis kedua angka. Cari dengan algoritma Euclidean.
• Memeriksa Bilangan Prima: Bilangan prima adalah bilangan bulat lebih besar dari 1 yang hanya bisa dibagi 1 dan dirinya sendiri. Coba bagi angka tersebut dengan 2, 3, 4, dan seterusnya.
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
int angka_a = 5;
int angka_b = 6;
int hasil_jumlah = angka_a + angka_b;
printf("%d", hasil_jumlah);

###  code snipet 2 : Memeriksa angka genap atau ganjil
int nilai = 7;
if (nilai % 2 == 0) {
  printf("%d adalah bilangan genap", nilai);
} else {
  printf("%d adalah bilangan ganjil", nilai);
}

###  code snipet 3 : Panjang string tanpa strlen
char teks[] = "Halo Dunia";
int panjang = 0;
while (teks[panjang] != '\0') {
  panjang++;
}
printf("Panjang: %d", panjang);

###  code snipet 4 : Menjumlahkan elemen array
int daftar_angka[] = {1, 5, 8, 9, 10, 17};
int jumlah_elemen = sizeof(daftar_angka) / sizeof(daftar_angka[0]);
int total = 0;
for (int idx = 0; idx < jumlah_elemen; idx++) {
  total += daftar_angka[idx];
}
printf("Totalnya adalah: %d", total);

###  code snipet 5 : Menghitung  Faktoral
int batas = 5;
long long faktorial = 1;
for (int langkah = 1; langkah <= batas; langkah++) {
  faktorial *= langkah;
}
printf("Faktorial dari %d adalah %lld", batas, faktorial);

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
