---
date: 2026-12-29T12:37:12+07:00
title: "C Intro pada W3Schools"
group: "C Programming"
sorts: 5
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Pengenalan bahasa C di W3Schools, mulai dari sejarahnya dibuat Dennis Ritchie tahun 1972, kegunaannya, alasan belajar C, sampai bedanya sama C++."
---

## General
C Intro adalah bab pengenalan bahasa C. C adalah bahasa pemrograman serbaguna yang dibuat Dennis Ritchie di Bell Labs tahun 1972. Bahasa ini populer karena cepat, didukung luas, dan ngebantu kita paham cara program bekerja di balik layar. Alasan utamanya awet adalah posisinya sebagai bahasa fundamental di ilmu komputer, dan C juga dekat banget sama UNIX karena sebagian besar UNIX ditulis pakai C.

Kegunaan C kebanyakan buat program yang harus jalan cepat dan kerja dekat sama komputer. Contohnya sistem operasi seperti sebagian Windows, Linux, dan macOS, program di dalam perangkat kayak mobil, TV, dan elektronik rumah, software yang butuh cepat termasuk database dan system tools, game engine dan program grafis, sampai library inti yang dipakai bahasa pemrograman lain. Di halaman ini juga disebut C punya beberapa standar bahasa seperti C90, C99, C11, C17, dan versi yang lebih baru, dan tutorialnya fokus ke C modern yang didukung luas.

Alasan belajar C juga dijelasin. C termasuk bahasa yang paling luas dipakai, kalau sudah bisa C bakal lebih gampang belajar bahasa populer lain kayak Java, Python, C++, dan C# karena sintaksnya mirip. C juga ngajarin soal memori, performa, dan cara komputer ngolah data, dan sifatnya serbaguna buat aplikasi maupun teknologi.

Terakhir dibahas bedanya C sama C++. C++ dikembangkan sebagai pengembangan dari C dan sintaksnya sering mirip. C utamanya bahasa prosedural, program dibangun pakai fungsi. C++ mendukung class dan object yang sering dipakai di pemrograman berorientasi objek. Tapi C tetap bisa ngatur data pakai struct dan bikin program besar, C++ cuma nambah fitur di atasnya. Contoh di halaman ini program sederhana yang nyapa nama orang pakai variabel teks dan `printf`.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Pengenalan Bahasa C (C Intro)
- **Kategori:** Sejarah, Kegunaan, dan Perbedaan C dengan C++
- **Sumber Latihan:** W3Schools C Tutorial (https://www.w3schools.com/c/c_intro.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 12:37:12 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) C sederhana. Contoh pertama dari halaman C Intro, sisanya kubuat sendiri buat menggambarkan kegunaan dan sifat C yang dibahas di halaman itu:

### code snipet 1
Contoh dari halaman C Intro, menyapa nama yang disimpan di variabel teks.

```c
#include <stdio.h>

int main() {
  char name[] = "John";
  printf("Hello %s", name);
  return 0;
}
```

### code snipet 2
Menampilkan fakta dasar C, tahun dibuat dan pembuatnya.

```c
#include <stdio.h>

int main() {
  int tahun = 1972;
  printf("C dibuat tahun %d\n", tahun);
  printf("Pembuatnya Dennis Ritchie di Bell Labs\n");
  return 0;
}
```

### code snipet 3
Menghitung umur bahasa C dari tahun dibuatnya.

```c
#include <stdio.h>

int main() {
  int tahunDibuat = 1972;
  int tahunSekarang = 2026;
  printf("Umur C sekarang: %d tahun\n", tahunSekarang - tahunDibuat);
  return 0;
}
```

### code snipet 4
Program prosedural pakai fungsi, cara khas C membangun program.

```c
#include <stdio.h>

void sapa(char nama[]) {
  printf("Halo, %s!\n", nama);
}

int main() {
  sapa("Aby");
  sapa("Zio");
  return 0;
}
```

### code snipet 5
Mengatur data pakai struct, cara C mengelompokkan data tanpa class.

```c
#include <stdio.h>

struct Mahasiswa {
  char nama[30];
  int umur;
};

int main() {
  struct Mahasiswa m = {"Aby", 20};
  printf("Nama: %s\n", m.nama);
  printf("Umur: %d\n", m.umur);
  return 0;
}
```

## Security and Privacy
- **C dekat sama mesin, jadi salahnya juga kerasa:** Karena C ngasih akses langsung ke memori, kesalahan kecil bisa bikin program crash atau membuka celah keamanan. Makanya dari awal biasakan nulis kode yang rapi dan ngecek batas data.
- **Program sistem butuh izin:** C sering dipakai buat system tools dan program di perangkat. Kalau lagi latihan, jangan asal jalanin program hasil compile dengan hak administrator kalau nggak perlu.
- **Kode contoh tetap dibaca dulu:** Contoh pengenalan memang sederhana, tapi kebiasaan membaca kode sebelum menjalankannya itu yang bakal nyelametin pas ketemu kode orang lain yang lebih panjang.

## Technical Summary
Secara teknis, C adalah bahasa prosedural serbaguna yang dibuat Dennis Ritchie di Bell Labs tahun 1972 dan erat kaitannya dengan UNIX. C dikompilasi langsung jadi kode mesin sehingga cepat dan cocok buat sistem operasi, program perangkat, database, system tools, game engine, dan library inti. Standar bahasanya berkembang dari C90, C99, C11, C17, sampai versi lebih baru, dan tutorial W3Schools fokus ke C modern yang didukung luas. Berbeda dengan C++ yang menambahkan class dan object, C membangun program dari fungsi dan mengatur data antara lain pakai struct. Karena dekat dengan memori dan perangkat keras, belajar C ngebantu paham performa dan cara komputer mengolah data, sekaligus jadi fondasi buat bahasa lain yang sintaksnya mirip.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi Introduction to C:
- **Pembuat dan Tahun:** Dennis Ritchie di Bell Labs, tahun 1972.
- **Sifat Bahasa:** Serbaguna, cepat, didukung luas, dan prosedural.
- **Kegunaan:** Sistem operasi, program di perangkat, database, system tools, game engine, dan library inti.
- **Standar Bahasa:** C90, C99, C11, C17, dan versi lebih baru, tutorial fokus ke C modern.
- **Beda dengan C++:** C++ pengembangan dari C dengan class dan object, C membangun program pakai fungsi dan struct.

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
- W3Schools. (n.d.). *Introduction to C*. https://www.w3schools.com/c/c_intro.php
- Kernighan, B. W., & Ritchie, D. M. (1988). *The C programming language* (2nd ed.). Prentice Hall.
