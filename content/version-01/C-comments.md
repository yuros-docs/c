---
date: 2026-12-29T12:37:12+07:00
title: "C Comments pada W3Schools"
group: "C Programming"
sorts: 9
terms: "programing"
owner: Ahmad Aby Prasetyo
description: "Komentar di C menurut W3Schools, beda komentar satu baris dan banyak baris, gunanya buat penjelasan dan menonaktifkan kode pas pengujian."
---

## General
C Comments ngebahas komentar di bahasa C. Komentar dipakai buat ngejelasin kode C dan bikin kode lebih gampang dibaca. Komentar juga bisa dipakai buat mencegah kode dieksekusi pas lagi nyoba kode alternatif. Komentar diabaikan compiler, jadi nggak ngaruh sama sekali ke output program.

Komentar satu baris dimulai dengan dua garis miring `//`. Semua teks antara `//` dan akhir baris diabaikan compiler. Di halaman ini dicontohin komentar satu baris yang ditaruh sebelum baris kode, komentar di akhir baris kode, dan pemakaian `//` buat menonaktifkan satu baris kode biar nggak jalan pas pengujian.

Komentar banyak baris dimulai dengan `/*` dan diakhiri `*/`. Semua teks di antara keduanya diabaikan compiler, contohnya penjelasan beberapa baris sebelum `printf("Hello World!");` yang nerangin kode di bawahnya bakal nampilin Hello World ke layar. Soal pilih yang mana, bebas aja, biasanya `//` buat komentar pendek dan `/* */` buat komentar yang lebih panjang. Catatan sejarahnya, sebelum C99 yang rilis tahun 1999, di C cuma bisa pakai komentar banyak baris.

Terakhir ditegaskan lagi, komentar itu buat manusia yang baca kode, bukan buat komputer. Komentar ngebantu ngejelasin program ngapain, tapi nggak ngubah cara program jalan karena pas compile komentar diabaikan.

## Attribute
Berikut adalah atribut utama yang mendefinisikan dokumentasi ini:
- **Topik:** Komentar C (C Comments)
- **Kategori:** Komentar Satu Baris dan Banyak Baris
- **Sumber Latihan:** W3Schools C Tutorial (https://www.w3schools.com/c/c_comments.php)
- **Mata Kuliah:** Algoritma dan Struktur Data
- **Nama:** Ahmad Aby Prasetyo
- **NIM:** 1251170102
- **Pemilik Dokumen:** Ahmad Aby Prasetyo
- **Waktu Pembuatan Dokumen:** Selasa, 29 Desember 2026, pukul 12:37:12 WIB

## Example

Berikut adalah lima contoh potongan kode (*code snippet*) C sederhana yang ngikutin jenis-jenis komentar di halaman C Comments:

### code snipet 1
Komentar satu baris sebelum baris kode.

```c
#include <stdio.h>

int main() {
  // Baris di bawah ini menampilkan sapaan
  printf("Hello World!\n");
  return 0;
}
```

### code snipet 2
Komentar satu baris di akhir baris kode.

```c
#include <stdio.h>

int main() {
  printf("Hello World!\n"); // Menampilkan teks ke layar
  return 0;
}
```

### code snipet 3
Menonaktifkan satu baris kode pakai komentar pas pengujian.

```c
#include <stdio.h>

int main() {
  // printf("Baris ini lagi dimatikan\n");
  printf("Baris ini yang jalan\n");
  return 0;
}
```

### code snipet 4
Komentar banyak baris, contoh dari halaman C Comments.

```c
#include <stdio.h>

int main() {
  /* The code below will print the words Hello World!
     to the screen, and it is
     amazing */
  printf("Hello World!");
  return 0;
}
```

### code snipet 5
Komentar panjang buat nerangin maksud program di bagian atas.

```c
#include <stdio.h>

/*
  Program latihan komentar
  Isinya cuma menampilkan dua baris teks
  Komentar ini tidak ikut dijalankan
*/
int main() {
  printf("Belajar komentar di C\n"); // komentar pendek
  printf("Selesai\n");
  return 0;
}
```

## Security and Privacy
- **Komentar jangan isi rahasia:** Komentar memang nggak jalan, tapi tetap kebaca siapa pun yang pegang file sumbernya. Jangan taruh password, token, atau data pribadi di komentar.
- **Kode yang dimatikan jangan dibiarkan selamanya:** Menonaktifkan kode pakai komentar enak buat pengujian, tapi kalau dibiarkan numpuk bikin kode susah dibaca dan rawan salah paham. Hapus kalau sudah nggak dipakai.
- **Komentar harus jujur sama kodenya:** Komentar yang nggak sesuai isi kode lebih bahaya daripada nggak ada komentar, karena orang yang baca bakal percaya penjelasan yang salah.

## Technical Summary
Secara teknis, komentar di C ada dua bentuk: komentar satu baris diawali `//` sampai akhir baris, dan komentar banyak baris diapit `/*` dan `*/`. Keduanya dibuang compiler sebelum program dibuat, jadi nggak ngaruh ke output maupun ukuran program hasil compile. Komentar satu baris baru resmi tersedia sejak standar C99 tahun 1999, sebelumnya cuma komentar banyak baris yang bisa dipakai. Fungsinya buat dokumentasi di dalam kode dan menonaktifkan potongan kode sementara pas pengujian alternatif.

## Spesifications
Berikut adalah spesifikasi dan cakupan materi C Comments:
- **Komentar Satu Baris:** Dimulai //, berlaku sampai akhir baris.
- **Komentar Banyak Baris:** Diapit /* dan */, buat penjelasan yang lebih panjang.
- **Pengaruh ke Program:** Diabaikan compiler, output nggak berubah.
- **Kegunaan:** Menjelaskan kode, bikin gampang dibaca, dan menonaktifkan kode pas pengujian.
- **Sejarah:** Sebelum C99 tahun 1999 cuma komentar banyak baris yang tersedia.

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
- W3Schools. (n.d.). *C Comments*. https://www.w3schools.com/c/c_comments.php
- Kernighan, B. W., & Ritchie, D. M. (1988). *The C programming language* (2nd ed.). Prentice Hall.
