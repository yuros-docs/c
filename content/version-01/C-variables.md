| Keterangan | Isi |
| :--- | :--- |
| **date** | 2026-12-29T12:37:12+07:00 |
| **title** | C Variables pada W3Schools |
| **group** | C Programming |
| **sorts** | 10 |
| **terms** | programing |
| **owner** | Ahmad Aby Prasetyo |
| **description** | Variabel di C menurut W3Schools, tipe int float dan char, cara deklarasi dan mengisi nilai, serta kenapa menampilkan variabel butuh format specifier. |

## General
C Variables ngebahas variabel sebagai wadah buat nyimpan nilai data, kayak angka dan karakter. Variabel bisa dibayangkan sebagai kotak bernama tempat kita nyimpan nilai yang bisa dipakai lagi nanti. Di C variabel harus punya tipe tertentu, dan tipe itu yang ngasih tau program data jenis apa yang bisa disimpan variabel tersebut.

Tipe dasar yang dikenalkan di halaman ini ada tiga. `int` buat nyimpan bilangan bulat kayak 123 atau -123. `float` buat nyimpan angka desimal kayak 19.99 atau -19.99. `char` buat nyimpan satu karakter kayak 'a' atau 'B', dan nilai karakter dibungkus tanda kutip tunggal.

Buat bikin variabel, kita harus nyebutin tipenya dan ngasih nama ke variabelnya, dan nilai bisa langsung diisi sekalian. Polanya tipe, nama variabel, tanda sama dengan, lalu nilainya, diakhiri titik koma. Tipe-nya salah satu tipe data C kayak `int`, nama variabelnya bebas kita pilih misalnya x atau myNum, dan tanda sama dengan dipakai buat ngisi nilai ke variabel. Contohnya bikin variabel bernama myNum bertipe `int` dan diisi nilai 15. Variabel juga bisa dideklarasikan dulu baru diisi nilainya belakangan, dan tipsnya nama variabel sebaiknya bermakna biar kode gampang dipahami.

Bagian terakhir soal menampilkan variabel. Dari bab output kita sudah belajar nampilin teks pakai `printf()`. Di banyak bahasa lain kayak Python, Java, dan C++ nilai variabel biasanya langsung ditampilkan pakai fungsi print, tapi di C cara itu nggak bisa. Buat nampilin variabel di C harus pakai yang namanya format specifier, dan itu dijelasin jelas di bab berikutnya.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Variabel C (C Variables)
- **Kategori:** Tipe Variabel, Deklarasi, dan Pengisian Nilai
- **Sumber Latihan:** W3Schools C Tutorial (https://www.w3schools.com/c/c_variables.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 12:37:12 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) C sederhana. Contoh pertama dan kedua dari halaman C Variables, sisanya kubuat sendiri buat tipe dan pemakaian variabel lain yang disebut di halaman itu:

### code snipet 1
Contoh dari halaman C Variables, variabel int bernama myNum diisi 15 lalu ditampilkan pakai format specifier.

```c
#include <stdio.h>

int main() {
  int myNum = 15;
  printf("%d\n", myNum);
  return 0;
}
```

### code snipet 2
Deklarasi dulu, nilai diisi belakangan, contoh dari halaman C Variables.

```c
#include <stdio.h>

int main() {
  // Declare a variable
  int myNum;

  // Assign a value later
  myNum = 15;

  printf("%d\n", myNum);
  return 0;
}
```

### code snipet 3
Variabel float buat angka desimal.

```c
#include <stdio.h>

int main() {
  float harga = 19.99;
  printf("%.2f\n", harga);
  return 0;
}
```

### code snipet 4
Variabel char buat satu karakter, nilainya pakai tanda kutip tunggal.

```c
#include <stdio.h>

int main() {
  char golongan = 'B';
  printf("%c\n", golongan);
  return 0;
}
```

### code snipet 5
Nilai variabel bisa diganti dan dipakai buat hitungan.

```c
#include <stdio.h>

int main() {
  int skor = 70;
  printf("Skor awal: %d\n", skor);
  skor = skor + 15;
  printf("Skor akhir: %d\n", skor);
  return 0;
}
```

## Security and Privacy
- **Variabel belum diisi jangan langsung dipakai:** Variabel yang baru dideklarasikan tapi belum diisi nilainya isinya nggak tentu. Biasakan isi nilai dulu sebelum dibaca biar program nggak ngeluarin angka acak.
- **Tipe harus cocok sama datanya:** Nyimpan desimal ke int bakal motong bagian desimalnya, dan angka kegedean bisa meluber. Pilih tipe yang sesuai sama data yang disimpan.
- **Nama variabel jangan asal:** Nama yang bermakna, sesuai tips di halaman ini, bikin kode gampang dicek orang lain dan mengurangi salah pakai variabel.

## Technical Summary
Secara teknis, variabel di C adalah lokasi penyimpanan bernama yang tipenya ditentukan sejak deklarasi, misalnya `int` buat bilangan bulat, `float` buat desimal, dan `char` buat satu karakter bertanda kutip tunggal. Deklarasi bisa sekaligus mengisi nilai pakai tanda sama dengan, atau dideklarasikan dulu lalu diisi belakangan. Karena tipenya tetap, compiler tahu berapa memori yang dipakai dan operasi apa yang sah. Menampilkan nilai variabel pakai `printf()` butuh format specifier yang cocok sama tipenya, beda dengan bahasa lain yang fungsi print-nya langsung menerima variabel.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi C Variables:
- **Pengertian:** Wadah bernama buat nyimpan nilai data yang bisa dipakai lagi.
- **Tipe Dasar:** int bilangan bulat, float desimal, char satu karakter bertanda kutip tunggal.
- **Deklarasi:** Sebut tipe dan nama, nilai bisa diisi sekalian atau belakangan.
- **Pengisian Nilai:** Tanda sama dengan buat mengisi nilai ke variabel.
- **Menampilkan Variabel:** Butuh format specifier di printf, dibahas di bab berikutnya.

## Compability
Berikut adalah tabel kompatibilitas bahasa C dan materi pada halaman ini di berbagai sistem operasi dan lingkungan:

| Sistem Operasi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Linux (Ubuntu, Debian, Fedora, dll.)** | Penuh | Compiler GCC umumnya tersedia atau gampang dipasang, program dikompilasi lalu dijalankan dari terminal. |
| **macOS** | Penuh | Pakai Xcode Command Line Tools, compiler-nya bisa dipanggil lewat terminal. |
| **Windows (via Code::Blocks/MinGW)** | Penuh | Code::Blocks versi `mingw-setup.exe` sudah bawa editor sekaligus compiler. |
| **Windows (via WSL)** | Penuh | Berjalan seperti di Linux, pakai GCC di dalam lingkungan WSL. |
| **Browser (editor online W3Schools)** | Didukung | Nggak perlu install apa-apa, cocok buat latihan, tapi fiturnya lebih terbatas dari IDE di komputer sendiri. |

## Reference
- W3Schools. (n.d.). *C Variables*. https://www.w3schools.com/c/c_variables.php
