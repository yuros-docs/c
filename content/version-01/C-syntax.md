---
date: 2026-12-29T12:37:12+07:00
title: "C Syntax pada W3Schools"
group: "C Programming"
sorts: 7
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Bedah sintaks program C pertama di W3Schools baris per baris, dari header stdio.h, fungsi main, printf, titik koma, sampai return 0 dan kurung kurawal penutup."
---

## General
C Syntax ngebahas program Hello World yang sudah muncul di bab-bab awal, lalu dibedah baris per baris biar paham tiap bagian ngapain. Programnya pendek: `#include <stdio.h>`, baris kosong, `int main() {`, `printf("Hello World!");`, `return 0;`, dan kurung kurawal tutup.

Baris pertama, `#include <stdio.h>`, nyuruh C memasukkan header file. Header ini yang bikin kita bisa pakai fungsi input output kayak `printf()`. Nggak perlu pusing dulu cara kerjanya, anggap aja baris ini hampir selalu muncul di program C. Baris kedua cuma baris kosong, C mengabaikan spasi dan baris kosong berlebih, tapi kita pakai biar kode gampang dibaca.

Baris ketiga, `main()`, adalah fungsi khusus tempat program mulai jalan. Semua kode di dalam kurung kurawal `{}` bakal dieksekusi. Kata `int` sebelum `main()` artinya fungsi ini mengembalikan bilangan bulat pas selesai, dan angka itu adalah `0` di `return 0`. Baris keempat, `printf()`, fungsi buat nampilin teks ke layar, di contoh ini nampilin Hello World. Catatan pentingnya, setiap statement C diakhiri titik koma `;`.

Compiler juga mengabaikan spasi dan baris baru berlebih, jadi badan `int main()` sebenarnya bisa ditulis sebaris rapat kayak `int main(){printf("Hello World!");return 0;}`, tapi nulis beberapa baris bikin kode jauh lebih gampang dibaca. Baris kelima, `return 0`, mengakhiri fungsi `main()` dan mengirim nilai balik ke sistem operasi, nilai 0 biasanya artinya semua berjalan baik. Baris keenam kurung kurawal tutup buat mengakhiri `main()`, jangan sampai lupa.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Sintaks Dasar C (C Syntax)
- **Kategori:** Struktur Program, main, printf, dan Titik Koma
- **Sumber Latihan:** W3Schools C Tutorial (https://www.w3schools.com/c/c_syntax.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 12:37:12 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) C sederhana. Contoh pertama dari halaman C Syntax, sisanya kubuat sendiri buat nunjukin aturan sintaks yang dibahas di halaman itu:

### code snipet 1
Program yang dibedah baris per baris di halaman C Syntax.

```c
#include <stdio.h>

int main() {
  printf("Hello World!");
  return 0;
}
```

### code snipet 2
Spasi dan baris kosong berlebih diabaikan compiler, tapi kode tetap enak dibaca.

```c
#include <stdio.h>

int main() {

  printf("Baris kosong itu nggak masalah\n");

  printf("Yang penting statement diakhiri titik koma;\n");

  return 0;
}
```

### code snipet 3
Badan main ditulis sebaris rapat, tetap sah tapi susah dibaca.

```c
#include <stdio.h>

int main(){printf("Hello World!");return 0;}
```

### code snipet 4
Beberapa statement berurutan, masing-masing diakhiri titik koma.

```c
#include <stdio.h>

int main() {
  printf("Statement pertama\n");
  printf("Statement kedua\n");
  printf("Statement ketiga\n");
  return 0;
}
```

### code snipet 5
return 0 menandakan program selesai normal ke sistem operasi.

```c
#include <stdio.h>

int main() {
  printf("Program selesai tanpa error\n");
  return 0;
}
```

## Security and Privacy
- **Titik koma dan kurung kurawal itu wajib:** Lupa titik koma atau kurung tutup bikin program gagal compile. Itu memang bukan celah keamanan, tapi error-nya sering bikin bingung karena pesan compiler nunjuk baris setelahnya.
- **Header menentukan fungsi yang boleh dipakai:** printf butuh stdio.h. Memasukkan header yang benar bikin compiler bisa ngecek pemakaian fungsi, jadi jangan asal hapus baris include.
- **Kode rapat susah diaudit:** Program sebaris memang jalan, tapi susah dibaca dan susah dicek orang lain. Buat tugas dan kerja bareng, format rapi itu bagian dari keamanan juga.

## Technical Summary
Secara teknis, struktur program C paling dasar terdiri dari directive `#include <stdio.h>` yang memasukkan header input output, fungsi `int main()` sebagai titik mulai eksekusi, statement di dalam kurung kurawal yang masing-masing diakhiri titik koma, dan `return 0;` yang mengembalikan kode selesai ke sistem operasi. Compiler mengabaikan spasi dan baris kosong berlebih sehingga format bebas, tapi keterbacaan tetap dijaga dengan indentasi dan baris terpisah. `printf()` adalah fungsi dari header stdio buat menampilkan teks, dan `int` di depan `main()` menandakan nilai baliknya bilangan bulat.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi C Syntax:
- **Header:** #include <stdio.h> buat fungsi input output seperti printf.
- **Titik Mulai:** int main(), semua kode di dalam kurung kurawalnya dieksekusi.
- **Statement:** Setiap statement diakhiri titik koma.
- **Nilai Balik:** return 0 artinya program selesai normal.
- **Format Bebas:** Spasi dan baris kosong berlebih diabaikan compiler, tapi beberapa baris lebih gampang dibaca.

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
- W3Schools. (n.d.). *C Syntax*. https://www.w3schools.com/c/c_syntax.php
- Kernighan, B. W., & Ritchie, D. M. (1988). *The C programming language* (2nd ed.). Prentice Hall.
