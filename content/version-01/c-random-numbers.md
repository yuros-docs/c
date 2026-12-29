---
date: 2026-12-29T09:35:00+07:00
title: "Angka Acak dalam Bahasa C (C Random Numbers)"
group: "c"
sorts: 65
terms: "programing"
owner: Fachri Azmi Muharam
description: "Dokumentasi mengenai cara menghasilkan angka acak (pseudo-random numbers) dalam bahasa pemrograman C menggunakan fungsi rand() dan srand()."
---

## General
Dalam bahasa pemrograman C, pembuatan angka acak sangat sering dibutuhkan—misalnya untuk membuat permainan dadu, mengacak pertanyaan kuis, atau melakukan simulasi sederhana. Untuk keperluan ini, bahasa C menyediakan fungsi bawaan `rand()` yang terdapat di dalam pustaka standar `<stdlib.h>`.

Namun, secara bawaan fungsi `rand()` hanya menghasilkan urutan angka *pseudo-random* (acak semu) yang sama setiap kali program dijalankan ulang. Agar urutan angka yang muncul selalu berbeda setiap kali program dieksekusi, kita perlu menginisialisasi nilai awal (*seed*) menggunakan fungsi `srand()` yang dikombinasikan dengan waktu sistem saat ini dari `time(NULL)` (tersedia di header `<time.h>`).

## Attribute
Berikut adalah fungsi, konstanta, dan pustaka standar C yang digunakan untuk menghasilkan angka acak:
- **`rand()` (`<stdlib.h>`):** Menghasilkan bilangan bulat acak semu mulai dari `0` hingga nilai konstanta `RAND_MAX`.
- **`srand(seed)` (`<stdlib.h>`):** Menentukan nilai awal (*seed*) bagi generator angka acak `rand()` agar urutan angka tidak selalu sama.
- **`RAND_MAX` (`<stdlib.h>`):** Konstanta yang menyatakan nilai maksimum yang dapat dikembalikan oleh `rand()` (biasanya minimal `32767`).
- **`time(NULL)` (`<time.h>`):** Mengembalikan waktu sistem saat ini dalam detik, sering digunakan sebagai *seed* unik untuk `srand()`.
- **Operator Modulus (`%`):** Digunakan untuk membatasi rentang angka acak sesuai kebutuhan (misalnya `rand() % 10` untuk angka `0` sampai `9`).

## Example

Berikut adalah lima contoh implementasi kode sederhana yang berbeda untuk menghasilkan angka acak dalam bahasa C:

### code snipet 1
Menghasilkan satu angka acak dasar antara `0` hingga `99` menggunakan `rand()` dan `srand()`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(NULL)); // Inisialisasi seed dengan waktu saat ini
    int angka = rand() % 100;

    printf("Angka acak (0-99): %d\n", angka);
    return 0;
}
```

### code snipet 2
Simulasi lemparan sebuah dadu bermata enam (menghasilkan angka acak dari `1` hingga `6`).

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(NULL));
    int dadu = (rand() % 6) + 1;

    printf("Hasil lemparan dadu: %d\n", dadu);
    return 0;
}
```

### code snipet 3
Simulasi lemparan koin untuk menghasilkan keluaran acak antara "Angka" atau "Gambar".

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(NULL));
    int hasil = rand() % 2; // Hanya menghasilkan 0 atau 1

    if (hasil == 0) {
        printf("Hasil koin: Angka\n");
    } else {
        printf("Hasil koin: Gambar\n");
    }

    return 0;
}
```

### code snipet 4
Menghasilkan angka acak dalam rentang khusus, misalnya antara `50` hingga `100`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int min = 50, max = 100;
    srand(time(NULL));

    int acak = (rand() % (max - min + 1)) + min;
    printf("Angka acak (50-100): %d\n", acak);

    return 0;
}
```

### code snipet 5
Menghasilkan 5 angka acak berturut-turut dari `1` hingga `10` menggunakan perulangan `for`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(NULL));

    printf("5 Angka acak: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", (rand() % 10) + 1);
    }
    printf("\n");

    return 0;
}
```

## Security and Privacy
Penggunaan fungsi `rand()` dalam bahasa C memiliki batasan keamanan yang penting untuk diketahui:
- **Tidak Aman untuk Kriptografi:** `rand()` adalah *Pseudo-Random Number Generator* (PRNG) sederhana yang hasilnya dapat diprediksi jika *seed*-nya diketahui. Jangan pernah menggunakan `rand()` untuk membuat kata sandi, token sesi, kunci enkripsi, atau kode OTP.
- **Keterbatasan *Seed* Waktu:** Jika program dijalankan dua kali dalam satu detik yang sama, `time(NULL)` akan memberikan nilai *seed* yang identik sehingga angka yang keluar pun sama.
- **Alternatif Aman:** Untuk aplikasi keamanan tinggi, gunakan sumber keacakan sistem operasi seperti `/dev/urandom` (Linux/macOS), `arc4random()`, atau API kriptografi bawaan platform.

## Technical Summary
Secara teknis, `rand()` bekerja menggunakan algoritma matematis deterministik (biasanya *Linear Congruential Generator*) yang menghitung angka berikutnya berdasarkan nilai sebelumnya:
- **Rumus Rentang:** Untuk mendapatkan angka acak dalam rentang `[min, max]`, pola umum yang dipakai adalah `(rand() % (max - min + 1)) + min`.
- **Posisi Pemanggilan `srand()`:** Fungsi `srand(time(NULL))` cukup dipanggil **satu kali** di awal fungsi `main()`, bukan di dalam perulangan, agar generator tidak terus-menerus di-reset pada detik yang sama.

## Spesifications
- **Bahasa Pemrograman:** C (Standar ANSI C / C89, C99, C11, C17, C23)
- **Header Wajib:** `<stdlib.h>` (untuk `rand()`, `srand()`, `RAND_MAX`), `<time.h>` (untuk `time()`), dan `<stdio.h>` (untuk `printf()`).
- **Tipe Data Kembalian:** `int` (bilangan bulat non-negatif dari `0` sampai `RAND_MAX`).

## Compability
Tabel berikut menunjukkan kompatibilitas fungsi angka acak bahasa C ini terhadap berbagai teknologi, kompiler, dan sistem operasi:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **GCC (GNU Compiler Collection)** | Kompatibel Penuh | Mendukung `rand()`, `srand()`, dan `time()` secara standar. |
| **Clang / LLVM** | Kompatibel Penuh | Berjalan normal di seluruh standar C modern. |
| **MSVC (Microsoft Visual C++)** | Kompatibel Penuh | Nilai `RAND_MAX` di MSVC adalah `32767`. |
| **Linux / macOS / UNIX** | Kompatibel Penuh | Nilai `RAND_MAX` biasanya lebih besar (misalnya `2147483647` pada glibc). |
| **Windows (CMD / PowerShell)** | Kompatibel Penuh | Berfungsi normal setelah dikompilasi. |
| **C++ (dengan `<cstdlib>` & `<ctime>`)** | Kompatibel | Tetap dapat dipakai, meski `<random>` lebih direkomendasikan di C++ modern. |

## Reference
- W3Schools. (n.d.). *C Random Numbers*. https://www.w3schools.com/c/c_random_numbers.php
