---
date: 2026-12-29T12:37:12+07:00
title: "C Get Started pada W3Schools"
group: "C Programming"
sorts: 6
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Cara mulai belajar C di W3Schools, dari editor online tanpa install, pilihan compiler dan IDE per sistem operasi, sampai bikin dan menjalankan program C pertama."
---

## General
C Get Started ngebahas cara mulai ngoding C. Di W3Schools belajar C bisa dimulai tanpa install apa-apa karena ada editor online yang jalan langsung di browser dan nampilin kode sekaligus hasilnya. Contohnya program Hello World, dan kita disuruh nyoba sendiri ganti teks Hello World jadi nama sendiri lalu klik Run. Editor ini dipakai di seluruh tutorial buat nunjukin berbagai sisi bahasa C.

Kalau mau jalanin program C di komputer sendiri, butuh dua hal: text editor buat nulis kode dan compiler buat mengubah kode C jadi program yang bisa dijalankan komputer. Compiler membaca kode lalu menerjemahkannya jadi kode mesin. Biar gampang, kebanyakan orang pakai IDE yang sudah menggabungkan editor dan compiler sekaligus. Pilihan setup-nya tergantung perangkat: perangkat apa pun termasuk tablet dan HP bisa pakai editor W3Schools tanpa install, Windows disarankan Code::Blocks, Mac pakai Xcode Command Line Tools dengan perintah `xcode-select --install` di Terminal, dan Linux pakai GCC yang sering sudah terpasang dan bisa dicek pakai `gcc --version`.

IDE sendiri adalah program yang ngebantu nulis, compile, dan menjalankan kode. Contoh populernya Code::Blocks, Visual Studio, dan VS Code, semuanya gratis dan bisa ngebantu nemuin error. IDE berbasis web juga bisa, tapi fiturnya sering terbatas. Tutorial ini pakai Code::Blocks karena bagus dan sederhana buat pemula, diunduh dari codeblocks.org dan dipilih file `mingw-setup.exe` yang sudah berisi editor sekaligus compiler.

Bagian quickstart-nya ngajarin bikin file C pertama. Di Code::Blocks buka File, New, Empty File, tulis kodenya, simpan sebagai `myfirstprogram.c`, karena file sumber C selalu berakhiran `.c`. Habis itu Build lalu Build and Run buat menjalankan programnya, hasilnya tulisan Hello World dan keterangan proses selesai dengan kode 0. Di Mac atau Linux file yang sama disimpan lalu di terminal dijalankan dua perintah: `gcc myfirstprogram.c -o myfirstprogram` buat compile, lalu `./myfirstprogram` buat menjalankan. Alur dasarnya selalu begitu: nulis kode C, compiler mengubahnya jadi program, komputer menjalankannya.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Memulai Belajar C (C Get Started)
- **Kategori:** Editor Online, Compiler, IDE, dan Program Pertama
- **Sumber Latihan:** W3Schools C Tutorial (https://www.w3schools.com/c/c_getstarted.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 12:37:12 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) C sederhana. Dua contoh pertama ngikutin halaman C Get Started, sisanya kubuat sendiri buat latihan program pertama:

### code snipet 1
Program pertama dari halaman C Get Started, disimpan sebagai myfirstprogram.c lalu di-build dan dijalankan.

```c
#include <stdio.h>

int main() {
  printf("Hello World!");
  return 0;
}
```

### code snipet 2
Latihan dari halaman itu juga, ganti Hello World jadi nama sendiri.

```c
#include <stdio.h>

int main() {
  printf("Halo, nama saya Aby!");
  return 0;
}
```

### code snipet 3
Dua baris output buat memastikan program jalan sampai selesai.

```c
#include <stdio.h>

int main() {
  printf("Program pertamaku jalan!\n");
  printf("Compiler dan editor beres.\n");
  return 0;
}
```

### code snipet 4
Menampilkan langkah compile dan run di terminal Mac atau Linux.

```c
#include <stdio.h>

int main() {
  printf("1. gcc myfirstprogram.c -o myfirstprogram\n");
  printf("2. ./myfirstprogram\n");
  return 0;
}
```

### code snipet 5
Program kecil dengan hitungan sederhana, bukti compiler beneran ngolah kode.

```c
#include <stdio.h>

int main() {
  int a = 10;
  int b = 32;
  printf("%d + %d = %d\n", a, b, a + b);
  return 0;
}
```

## Security and Privacy
- **Unduh IDE dari sumber resmi:** Code::Blocks diunduh dari codeblocks.org dan dipilih file mingw-setup.exe. Jangan ambil installer dari situs acak karena file .exe gampang disusupi program jahat.
- **Perintah terminal dibaca sebelum dijalankan:** Perintah compile kayak gcc itu aman selama kita paham file apa yang dikompilasi. Biasakan baca perintah dari tutorial sebelum paste ke terminal.
- **Editor online jangan buat data sensitif:** Latihan di browser memang praktis, tapi jangan taruh password, data pribadi, atau kode tugas yang sifatnya rahasia di editor online.

## Technical Summary
Secara teknis, menjalankan program C butuh editor buat menulis kode sumber berekstensi `.c` dan compiler buat menerjemahkannya jadi kode mesin yang bisa dijalankan sistem operasi. IDE menggabungkan editor, compiler, dan alat bantu error dalam satu program, contohnya Code::Blocks di Windows dengan paket MinGW, Xcode Command Line Tools di Mac, dan GCC di Linux. Alur kerjanya selalu sama: tulis kode, compile, lalu run, dan kode keluar 0 menandakan program selesai normal. Editor online W3Schools memotong tahap install buat latihan cepat di browser, tapi buat program beneran setup lokal tetap yang utama.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi Get Started with C:
- **Tanpa Install:** Editor online W3Schools jalan di browser buat semua perangkat termasuk HP dan tablet.
- **Kebutuhan Lokal:** Text editor dan compiler, atau IDE yang menggabungkan keduanya.
- **Pilihan per Sistem:** Windows Code::Blocks mingw-setup.exe, Mac Xcode Command Line Tools, Linux GCC.
- **File Pertama:** myfirstprogram.c, file sumber C selalu berakhiran .c.
- **Perintah Terminal:** gcc myfirstprogram.c -o myfirstprogram lalu ./myfirstprogram.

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
- W3Schools. (n.d.). *Get Started with C*. https://www.w3schools.com/c/c_getstarted.php
- Kernighan, B. W., & Ritchie, D. M. (1988). *The C programming language* (2nd ed.). Prentice Hall.
