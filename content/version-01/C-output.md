---
date: 2026-12-29T12:37:12+07:00
title: "C Output pada W3Schools"
group: "C Programming"
sorts: 8
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Cara menampilkan teks di C pakai printf menurut W3Schools, aturan tanda kutip ganda, dan perilaku banyak printf yang hasilnya nyambung di baris yang sama."
---

## General
C Output ngebahas cara nampilin nilai atau teks di C, yaitu pakai fungsi `printf()`. Contoh paling dasarnya program Hello World yang nampilin teks Hello World ke layar. Fungsi ini datang dari header `stdio.h`, jadi baris include-nya jangan sampai ketinggalan.

Aturan pentingnya, teks yang mau ditampilkan harus dibungkus tanda kutip ganda. Kalau tanda kutipnya lupa, program bakal error. Di halaman ini dicontohin `printf("This sentence will work!");` yang bener, dibandingin sama versi tanpa tanda kutip yang bakal ngasilin error. Tipsnya, kalau muncul pesan error yang aneh, cek dulu teksnya sudah dibuka dan ditutup tanda kutip ganda apa belum.

`printf()` boleh dipakai sebanyak yang kita mau dalam satu program. Tapi perlu dicatat, `printf()` nggak otomatis nambah baris baru di akhir output. Jadi kalau ada tiga `printf()` berurutan yang nampilin Hello World, I am learning C, dan And it is awesome, hasilnya semua teks muncul nyambung di baris yang sama. Di bab berikutnya baru dibahas cara nambah baris baru biar output lebih gampang dibaca, yaitu pakai karakter newline di dalam teksnya.

Intinya bab ini fondasi output di C: satu fungsi `printf()`, teks selalu pakai tanda kutip ganda, dan urusan baris baru harus diatur sendiri karena nggak ada yang otomatis.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Output Teks C (C Output)
- **Kategori:** printf, Tanda Kutip Ganda, dan Baris Baru
- **Sumber Latihan:** W3Schools C Tutorial (https://www.w3schools.com/c/c_output.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 12:37:12 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) C sederhana. Contoh pertama dan ketiga dari halaman C Output, sisanya kubuat sendiri buat latihan output:

### code snipet 1
Contoh dasar dari halaman C Output, menampilkan teks pakai printf.

```c
#include <stdio.h>

int main() {
  printf("Hello World!");
  return 0;
}
```

### code snipet 2
Teks selalu dibungkus tanda kutip ganda, kalau lupa program error.

```c
#include <stdio.h>

int main() {
  printf("This sentence will work!");
  return 0;
}
```

### code snipet 3
Tiga printf berurutan dari halaman C Output, hasilnya nyambung di baris yang sama.

```c
#include <stdio.h>

int main() {
  printf("Hello World!");
  printf("I am learning C.");
  printf("And it is awesome!");
  return 0;
}
```

### code snipet 4
Menambah baris baru sendiri pakai karakter newline di dalam teks.

```c
#include <stdio.h>

int main() {
  printf("Hello World!\n");
  printf("I am learning C.\n");
  printf("And it is awesome!\n");
  return 0;
}
```

### code snipet 5
Menampilkan beberapa baris keterangan dalam satu program.

```c
#include <stdio.h>

int main() {
  printf("Nama: Ahmad Aby Prasetyo\n");
  printf("Mata kuliah: Algoritma dan Struktur Data\n");
  printf("Topik: C Output\n");
  return 0;
}
```

## Security and Privacy
- **Teks dari pengguna jangan jadi format printf:** Kalau nanti nampilin teks dari input orang, jangan taruh langsung sebagai format printf karena tanda persen di dalamnya bisa dibaca sebagai perintah format. Pakai format %s buat nampilin teks apa adanya.
- **Output bisa membocorkan data:** Yang ditampilkan program bisa saja data sensitif kayak isi file atau hasil hitungan pribadi. Pikirkan dulu apa yang memang perlu muncul di layar.
- **Tanda kutip dan titik koma dicek pas error:** Pesan error aneh sering cuma gara-gara tanda kutip ganda atau titik koma yang ketinggalan, sesuai tips di halaman ini.

## Technical Summary
Secara teknis, output teks di C dilakukan fungsi `printf()` dari header `stdio.h`. Argumen pertamanya string format yang dibungkus tanda kutip ganda, dan teks di dalamnya ditampilkan apa adanya kecuali urutan khusus kayak newline yang bikin pindah baris. `printf()` nggak menambahkan baris baru otomatis, jadi beberapa panggilan berurutan hasilnya nyambung di baris yang sama sampai ada karakter newline. Karena string format ditafsirkan compiler dan runtime, teks yang ditampilkan harus ditulis sebagai literal bertanda kutip atau disalurkan lewat penanda format yang benar.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi C Output (Print Text):
- **Fungsi Output:** printf() dari header stdio.h.
- **Aturan Teks:** Teks dibungkus tanda kutip ganda, lupa tanda kutip bikin error.
- **Banyak printf:** Boleh dipakai sebanyak yang dibutuhkan dalam satu program.
- **Baris Baru:** printf nggak otomatis pindah baris, hasilnya nyambung di baris yang sama.
- **Lanjutan Materi:** Cara nambah baris baru dibahas di bab berikutnya.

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
- W3Schools. (n.d.). *C Output (Print Text)*. https://www.w3schools.com/c/c_output.php
- Kernighan, B. W., & Ritchie, D. M. (1988). *The C programming language* (2nd ed.). Prentice Hall.
