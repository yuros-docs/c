---
date: 2026-12-29T09:30:00+07:00
title: "Tanggal dan Waktu dalam Bahasa C (C Date & Time)"
group: "c"
sorts: 64
terms: "programing"
owner: Fachri Azmi Muharam
description: "Dokumentasi mengenai cara mengambil, mengolah, dan memformat informasi tanggal serta waktu menggunakan pustaka standar time.h dalam bahasa pemrograman C."
---

## General
Dalam bahasa pemrograman C, pengolahan tanggal dan waktu dilakukan dengan memanfaatkan pustaka standar `<time.h>`. Pustaka ini menyediakan berbagai tipe data dan fungsi bawaan untuk membaca waktu sistem saat ini, mengonversinya menjadi format tanggal lokal yang mudah dibaca manusia, hingga memformat tampilannya sesuai kebutuhan aplikasi (seperti `DD/MM/YYYY` atau `HH:MM:SS`).

Waktu di dalam sistem komputer umumnya direpresentasikan sebagai jumlah detik yang telah berlalu sejak *Unix Epoch* (1 Januari 1970, pukul 00:00:00 UTC). Dengan bantuan fungsi-fungsi di `<time.h>`, nilai detik mentah tersebut dapat dipecah menjadi komponen terpisah seperti tahun, bulan, hari, jam, menit, dan detik.

## Attribute
Berikut adalah tipe data dan fungsi utama dari header `<time.h>` yang digunakan untuk bekerja dengan tanggal dan waktu di bahasa C:
- **`time_t`**: Tipe data (biasanya bilangan bulat) yang digunakan untuk menyimpan waktu sistem sebagai jumlah detik sejak 1 Januari 1970.
- **`struct tm`**: Struktur data yang memecah waktu menjadi beberapa komponen terpisah, seperti `tm_year` (tahun sejak 1900), `tm_mon` (bulan 0–11), `tm_mday` (tanggal 1–31), `tm_hour` (jam 0–23), `tm_min` (menit 0–59), dan `tm_sec` (detik 0–59).
- **`time()`**: Mengambil waktu sistem saat ini dan menyimpannya ke dalam variabel bertipe `time_t`.
- **`ctime()`**: Mengonversi nilai `time_t` secara langsung menjadi string waktu yang dapat dibaca manusia.
- **`localtime()`**: Mengonversi nilai `time_t` menjadi struktur `struct tm` berdasarkan zona waktu lokal perangkat.
- **`strftime()`**: Memformat komponen tanggal dan waktu dari `struct tm` menjadi string sesuai pola khusus (misalnya `%Y-%m-%d %H:%M:%S`).

## Example

Berikut adalah lima contoh implementasi kode sederhana yang berbeda untuk mengolah tanggal dan waktu dalam bahasa C:

### code snipet 1
Menampilkan tanggal dan waktu saat ini secara cepat menggunakan `time()` dan `ctime()`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t sekarang;
    time(&sekarang);

    printf("Waktu saat ini: %s", ctime(&sekarang));
    return 0;
}
```

### code snipet 2
Menampilkan komponen tanggal (hari, bulan, tahun) secara terpisah menggunakan `struct tm` dan `localtime()`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t t = time(NULL);
    struct tm *waktu = localtime(&t);

    printf("Tanggal hari ini: %02d-%02d-%d\n",
           waktu->tm_mday,
           waktu->tm_mon + 1,      // tm_mon dimulai dari 0 (Januari)
           waktu->tm_year + 1900); // tm_year dihitung sejak 1900

    return 0;
}
```

### code snipet 3
Memformat tampilan waktu menjadi format jam:menit:detik menggunakan `strftime()`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t t = time(NULL);
    struct tm *info = localtime(&t);
    char buffer[80];

    strftime(buffer, sizeof(buffer), "%H:%M:%S", info);
    printf("Jam sekarang: %s\n", buffer);

    return 0;
}
```

### code snipet 4
Mengukur perkiraan selisih waktu eksekusi sederhana dalam satuan detik menggunakan `difftime()`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t mulai, selesai;
    time(&mulai);

    // Simulasi proses sederhana
    for (volatile long i = 0; i < 100000000; i++);

    time(&selesai);
    printf("Durasi proses: %.0f detik\n", difftime(selesai, mulai));
    return 0;
}
```

### code snipet 5
Menampilkan nama hari dan nama bulan lengkap menggunakan penentu format `%A` dan `%B` pada `strftime()`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t t = time(NULL);
    struct tm *info = localtime(&t);
    char teks[100];

    strftime(teks, sizeof(teks), "%A, %d %B %Y", info);
    printf("Hari ini: %s\n", teks);

    return 0;
}
```

## Security and Privacy
Penggunaan fungsi tanggal dan waktu dalam bahasa C memerlukan beberapa perhatian khusus terkait keamanan:
- **Keamanan *Thread* (`localtime` vs `localtime_r`):** Fungsi `localtime()` dan `ctime()` mengembalikan pointer ke memori statis bersama yang tidak aman untuk program *multithreading*. Pada aplikasi modern yang kompleks, gunakan `localtime_r()` (POSIX) atau `localtime_s()` (Windows).
- **Mencegah *Buffer Overflow*:** Saat memakai `strftime()`, selalu sertakan ukuran buffer menggunakan `sizeof(buffer)` agar teks hasil format tidak menulis melewati batas array.
- **Risiko *Year 2038 Problem*:** Pada sistem 32-bit lama yang menyimpan `time_t` sebagai integer 32-bit bertanda, waktu akan meluap (*overflow*) pada 19 Januari 2038. Sistem 64-bit modern sudah mengatasi masalah ini.

## Technical Summary
Secara teknis, `<time.h>` menjembatani program C dengan jam sistem operasi (*system clock*):
- **Penyesuaian Nilai `struct tm`:** Di dalam `struct tm`, bulan (`tm_mon`) dihitung dari `0` (Januari) hingga `11` (Desember), sehingga perlu ditambah `1` saat ditampilkan. Tahun (`tm_year`) menyimpan selisih sejak tahun `1900`, sehingga perlu ditambah `1900`.
- **Format String `strftime()`:** Memungkinkan kustomisasi fleksibel memakai kode seperti `%Y` (tahun 4 digit), `%m` (bulan 2 digit), `%d` (tanggal 2 digit), `%H` (jam 24-jam), `%M` (menit), dan `%S` (detik).

## Spesifications
- **Bahasa Pemrograman:** C (Standar ANSI C / C89, C99, C11, C17, C23)
- **Header Wajib:** `<time.h>` (dan `<stdio.h>` untuk keluaran ke layar).
- **Tipe Data Utama:** `time_t`, `struct tm`.
- **Fungsi Standar:** `time()`, `ctime()`, `localtime()`, `gmtime()`, `strftime()`, `difftime()`.

## Compability
Tabel berikut menunjukkan kompatibilitas pustaka dan teknik tanggal serta waktu bahasa C ini terhadap berbagai teknologi, kompiler, dan sistem operasi:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **GCC (GNU Compiler Collection)** | Kompatibel Penuh | Mendukung seluruh fungsi standar `<time.h>`. |
| **Clang / LLVM** | Kompatibel Penuh | Berjalan normal di semua platform yang didukung. |
| **MSVC (Microsoft Visual C++)** | Kompatibel | Mendukung `<time.h>`, namun sering menyarankan `ctime_s` / `localtime_s`. |
| **Linux / macOS / UNIX** | Kompatibel Penuh | Zona waktu dan *Unix Epoch* didukung secara native oleh sistem. |
| **Windows (CMD / PowerShell)** | Kompatibel Penuh | Berfungsi normal setelah dikompilasi menjadi berkas eksekusi. |
| **C++ (dengan `<ctime>`)** | Kompatibel Penuh | Seluruh fungsi dan struktur `<time.h>` tetap dapat dipakai di C++. |

## Reference
- W3Schools. (n.d.). *C Date and Time*. https://www.w3schools.com/c/c_date_time.php
