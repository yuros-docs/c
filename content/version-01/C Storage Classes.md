---
date: 2026-12-26T05:04:00+07:00
title: "C Storage Classes"
group: "C"
sorts: 1
terms: "programming"
owner: Nasywaa Sabina Bashayeva
description: "Kelas penyimpanan auto, static, register, dan extern dalam bahasa C."
---
 
## General
 
### Pengertian Storage Classes
Storage Classes atau kelas penyimpanan dalam bahasa C adalah aturan yang berkaitan dengan bagaimana variabel digunakan dan berapa lama variabel tersebut tetap ada selama program berjalan.
 
Kelas penyimpanan membantu kita memahami beberapa hal, yaitu:
 
- **Lifetime (masa hidup):** berapa lama variabel tetap tersimpan selama program berjalan.
- **Scope (ruang lingkup):** bagian program mana yang bisa menggunakan variabel tersebut.
- **Linkage:** apakah nama variabel atau fungsi dapat dihubungkan dan digunakan dari file sumber lain.
 
Dalam bahasa C, kata kunci yang biasa dibahas pada materi Storage Classes adalah `auto`, `static`, `register`, dan `extern`.
 
### Jenis-Jenis Storage Classes
 
#### 2.1 `auto`
 
`auto` digunakan untuk variabel lokal yang dibuat di dalam fungsi atau blok program. Variabel tersebut hanya dapat digunakan di dalam blok tempat variabel dideklarasikan.
 
Variabel lokal pada C secara default sudah memiliki sifat `auto`, sehingga kata kunci ini biasanya tidak perlu ditulis secara langsung.
 
**Contoh:**
 
```c
#include <stdio.h>
int main() {
   auto int angka = 25;
   printf("Nilai angka: %d\n", angka);
   return 0;
}
```
 
**Output:**
```text
Nilai angka: 25
```
 
Variabel `angka` hanya berlaku di dalam blok `main`. Ketika blok tersebut selesai, masa hidup variabel lokalnya juga berakhir.
 
#### 2.2 `static`
 
Kata kunci `static` pada variabel lokal membuat variabel tetap ada selama program berjalan dan mempertahankan nilainya di antara pemanggilan fungsi. Walaupun begitu, variabel tersebut tetap hanya bisa diakses dari blok tempat ia dideklarasikan.
 
**Contoh:**
 
```c
#include <stdio.h>
void hitung() {
   static int jumlah = 0;
   jumlah++;
   printf("Jumlah: %d\n", jumlah);
}
int main() {
   hitung();
   hitung();
   hitung();
   return 0;
}
```
 
**Output:**
```text
Jumlah: 1
Jumlah: 2
Jumlah: 3
```
 
Variabel `jumlah` tidak kembali ke 0 setiap kali fungsi `hitung()` dipanggil. Nilainya terus bertambah karena menggunakan `static`.
 
Pada variabel global, `static` juga dapat membatasi nama variabel atau fungsi agar hanya dapat digunakan dari file sumber tempat variabel atau fungsi itu didefinisikan.
 
#### 2.3 `register`
 
`register` digunakan untuk memberi saran kepada compiler agar variabel disimpan di register CPU supaya bisa diakses dengan cepat. Namun, penggunaan `register` tidak menjamin variabel benar-benar ditempatkan di register. Compiler modern biasanya sudah mengatur optimasi ini secara otomatis.
 
Variabel `register` juga tidak boleh diambil alamatnya menggunakan operator `&`.
 
**Contoh:**
 
```c
#include <stdio.h>
int main() {
   register int penghitung = 10;
   printf("Nilai penghitung: %d\n", penghitung);
   return 0;
}
```
 
**Output:**
```text
Nilai penghitung: 10
```
 
Pada contoh ini, `penghitung` dideklarasikan dengan `register`. Program tetap berjalan seperti biasa, tetapi compiler bebas menentukan cara penyimpanan variabelnya.
 
#### 2.4 `extern`
 
`extern` digunakan untuk menyatakan bahwa variabel atau fungsi didefinisikan di tempat lain. Ini berguna ketika program terdiri dari beberapa file sumber yang saling terhubung.
 
**Contoh dua file:**
 
File `data.c`:
```c
int nilai = 75;
```
 
File `main.c`:
```c
#include <stdio.h>
extern int nilai;
int main() {
   printf("Nilai: %d\n", nilai);
   return 0;
}
```
 
Kompilasi kedua file:
```bash
gcc main.c data.c -o program
```
 
**Output:**
```text
Nilai: 75
```
 
Deklarasi `extern int nilai;` memberi tahu program bahwa variabel `nilai` sudah didefinisikan di file lain. Definisi dan deklarasi harus cocok, dan kedua file perlu dikompilasi atau dihubungkan bersama.
 
### Kesimpulan
 
Kelas Penyimpanan dalam bahasa C membantu kita memahami cara variabel yang digunakan , seberapa lama variabel tetap ada, dan bagian program mana yang dapat mengaksesnya. ` auto ` digunakan untuk variabel lokal biasa, ` static ` mengatur nilai atau membatasi akses dalam satu file , ` register ` memberi saran agar variabel dioptimalkan, dan ` extern ` digunakan untuk mereferensikan variabel atau fungsi yang ditentukan di tempat lain. Dengan mengenali kelas penyimpanan, seorang programmer dapat membuat program yang lebih cepat dan menentukan bagaimana variabel digunakan sesuai dengan kebutuhan yang ada.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `auto` | variabel lokal biasa |
| `static` | bertahan selama program berjalan |
| `register` | saran optimasi ke compiler |
| `extern` | merujuk definisi di tempat lain |
 
## Example
 
Berikut lima contoh aplikasi sederhana yang menggunakan konsep Storage Classes.
 
###  code snipet 1
 
**Menghitung Total Belanja**
 
**Tujuan:** Menghitung total belanja menggunakan variabel lokal `auto`.
 
```c
#include <stdio.h>
int main() {
   auto int harga = 15000;
   auto int jumlah = 3;
   auto int total = harga * jumlah;
   printf("Harga barang: Rp%d\n", harga);
   printf("Jumlah barang: %d\n", jumlah);
   printf("Total belanja: Rp%d\n", total);
   return 0;
}
```
 
**Output:**
```text
Harga barang: Rp15000
Jumlah barang: 3
Total belanja: Rp45000
```
 
**Penjelasan:** Variabel `harga`, `jumlah`, dan `total` adalah variabel lokal yang hanya digunakan dalam fungsi `main()`. Kata kunci `auto` ditulis secara eksplisit, meskipun sebenarnya bisa dihilangkan karena merupakan sifat bawaan variabel lokal.
 
###  code snipet 2
 
**Menghitung Jumlah Pemanggilan Fungsi**
 
**Tujuan:** Menampilkan berapa kali fungsi dipanggil dengan mempertahankan nilai penghitung.
 
```c
#include <stdio.h>
void panggilan() {
   static int jumlah = 0;
   jumlah++;
   printf("Fungsi dipanggil %d kali\n", jumlah);
}
int main() {
   panggilan();
   panggilan();
   panggilan();
   panggilan();
   panggilan();
   return 0;
}
```
 
**Output:**
```text
Fungsi dipanggil 1 kali
Fungsi dipanggil 2 kali
Fungsi dipanggil 3 kali
Fungsi dipanggil 4 kali
Fungsi dipanggil 5 kali
```
 
**Penjelasan:** `jumlah` menggunakan `static`, jadi nilainya tidak di-reset saat fungsi selesai. Setiap fungsi dipanggil, nilainya bertambah satu dan disimpan untuk pemanggilan berikutnya.
 
###  code snipet 3
 
**Menghitung Pengunjung Perpustakaan**
 
**Tujuan:** Menghitung pengunjung yang masuk satu per satu dengan variabel `static`.
 
```c
#include <stdio.h>
void pengunjungMasuk() {
   static int total = 0;
   total++;
   printf("Pengunjung ke-%d masuk\n", total);
}
int main() {
   pengunjungMasuk();
   pengunjungMasuk();
   pengunjungMasuk();
   return 0;
}
```
 
**Output:**
```text
Pengunjung ke-1 masuk
Pengunjung ke-2 masuk
Pengunjung ke-3 masuk
```
 
**Penjelasan:** Variabel `total` tetap menyimpan hitungan meskipun fungsi `pengunjungMasuk()` sudah selesai dijalankan. Ini menunjukkan bahwa `static` cocok untuk penghitung yang perlu mengingat nilai sebelumnya selama program berjalan.
 
###  code snipet 4
 
**Mengakses Data dari Variabel Global**
 
**Tujuan:** Menampilkan dan mengubah variabel global menggunakan deklarasi `extern`.
 
```c
#include <stdio.h>
int nilai = 100;
void tampilkan() {
   extern int nilai;
   printf("Nilai saat ini: %d\n", nilai);
}
void ubah() {
   extern int nilai;
   nilai = 250;
   printf("Nilai diubah menjadi: %d\n", nilai);
}
int main() {
   tampilkan();
   ubah();
   tampilkan();
   return 0;
}
```
 
**Output:**
```text
Nilai saat ini: 100
Nilai diubah menjadi: 250
Nilai saat ini: 250
```
 
**Penjelasan:** Variabel `nilai` didefinisikan di luar fungsi sebagai variabel global. Deklarasi `extern` di dalam fungsi menyatakan bahwa fungsi tersebut menggunakan variabel yang sudah didefinisikan. Saat nilainya diubah, perubahan terlihat ketika fungsi `tampilkan()` dipanggil lagi.
 
###  code snipet 5
 
**Menjumlahkan Nilai Mata Pelajaran**
 
**Tujuan:** Menghitung total nilai menggunakan variabel penghitung dengan kata kunci `register`.
 
```c
#include <stdio.h>
int main() {
   register int i;
   int nilai[] = {80, 85, 90, 95, 100};
   int total = 0;
   for (i = 0; i < 5; i++) {
       total += nilai[i];
   }
   printf("Total nilai: %d\n", total);
   printf("Rata-rata: %.2f\n", total / 5.0);
   return 0;
}
```
 
**Output:**
```text
Total nilai: 450
Rata-rata: 90.00
```
 
**Penjelasan:** Variabel `i` digunakan sebagai penghitung perulangan dan dideklarasikan dengan `register`. Kata kunci ini memberi saran kepada compiler untuk mengoptimalkan akses variabel, tetapi tidak menjamin variabel benar-benar disimpan di register CPU.
 
## Security and Privacy
 
- Batasi penggunaan variabel global karena bisa diubah dari banyak tempat.
- Variabel `static` lokal yang dipakai banyak thread perlu sinkronisasi.
- Gunakan `static` di tingkat file untuk menyembunyikan nama yang tidak perlu dibagikan.
 
## Technical Summary
 
Storage class menentukan masa hidup dan linkage. Variabel `static` dibuat sekali dan nilainya bertahan, sedangkan variabel `auto` berakhir saat bloknya selesai.
 
## Spesifications
 
-
 
## Compability
 
Storage class auto, static, register, dan extern dapat digunakan pada compiler C seperti GCC. Pada C23, kata kunci auto juga dapat dipakai agar compiler menentukan tipe data secara otomatis.
 
## Reference
 
- W3Schools. (2026). *C storage classes*. https://www.w3schools.com/c/c_storage_classes.php