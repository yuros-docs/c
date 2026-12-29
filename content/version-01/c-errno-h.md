---
date: 2026-12-24T09:00:00+07:00
title: "C <errno.h>"
group: C Reference
sorts: "1"
terms: "programing"
owner: "Al Zahra Refiani"
description: "Catatan dan dokumentasi tentang cara memakai header <errno.h> untuk melacak pesan error saat menjalankan program bahasa C"
---

## General

Saat kita membuat program dengan bahasa C, pasti ada kalanya program mengalami error ketika sedang dijalankan (*runtime error*). Contohnya saat program disuruh membuka file yang ternyata tidak ada di folder, atau saat disuruh menghitung akar kuadrat dari angka negatif. Berbeda dengan bahasa pemrograman lain yang sudah punya fitur `try-catch` untuk menangkap error, bahasa C mengandalkan kode angka kesalahan yang diatur lewat file header `<errno.h>`.

Cara kerjanya cukup sederhana. Header `<errno.h>` menyediakan variabel khusus bernama `errno` (singkatan dari *error number*) beserta beberapa konstanta makro. Awalnya, nilai `errno` selalu `0` yang artinya program berjalan aman. Begitu ada fungsi standar C yang gagal dijalankan, nilai `errno` akan otomatis berubah menjadi angka kode tertentu sesuai jenis masalahnya. Dari angka inilah kita bisa tahu penyebab pasti kenapa program gagal dan menampilkan pesan peringatan yang jelas ke pengguna, bukannya membiarkan program *crash* atau berhenti mendadak.

## Attribute

Di dalam header `<errno.h>`, ada beberapa komponen utama (variabel dan konstanta makro) yang sering dipakai untuk mengecek jenis kesalahan:

* **`errno`**: Variabel makro global bertipe `int` yang menyimpan angka kode error terakhir. Sebelum memanggil fungsi yang mau dicek, sebaiknya nilai variabel ini kita kembalikan ke `0` secara manual karena fungsi yang berhasil tidak otomatis me-reset nilainya.
* **`EDOM`** (*Domain Error*): Konstanta yang menandakan input angka berada di luar batas wajar fungsi matematika. Misalnya saat kita mencoba menghitung `sqrt(-5)` atau `log(-1)`.
* **`ERANGE`** (*Range Error*): Konstanta yang muncul kalau hasil perhitungan terlalu besar (*overflow*) atau terlalu kecil (*underflow*), sehingga variabel tidak sanggup menampung angkanya.
* **`EILSEQ`** (*Illegal Sequence*): Konstanta yang menandakan adanya urutan karakter atau *byte* yang tidak sah saat program memproses teks atau pengodean karakter (*multibyte character*).

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk melihat kode dan pesan error saat program gagal membuka file yang memang tidak ada di folder.

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>

int main() {
    FILE *file;
    // Mencoba membuka file yang tidak ada
    file = fopen("file_tidak_ada.txt", "r");

    if (file == NULL) {
        printf("Kode error: %d\n", errno);
        printf("Pesan error: %s\n", strerror(errno));
    } else {
        fclose(file);
    }

    return 0;
}
```

**Penjelasan:** Karena `file_tidak_ada.txt` tidak ditemukan, `fopen()` mengembalikan nilai `NULL` dan mengubah `errno`. Fungsi `strerror(errno)` lalu mengubah kode angka tersebut menjadi teks penjelasan dari sistem.

### code snipet 2

Contoh mandiri untuk mengecek error matematika (`EDOM`) saat pengguna tidak sengaja memasukkan angka minus ke perhitungan akar kuadrat.

```c
#include <stdio.h>
#include <math.h>
#include <errno.h>

int main() {
    double angka = -16.0;
    double hasil;

    // Reset errno ke 0 sebelum mulai menghitung
    errno = 0;
    hasil = sqrt(angka);

    if (errno == EDOM) {
        printf("Error EDOM: Angka %.2f tidak bisa dihitung akar kuadratnya.\n", angka);
    } else {
        printf("Hasil akar kuadrat: %.2f\n", hasil);
    }

    return 0;
}
```

**Penjelasan:** Sebelum `sqrt()` dipanggil, `errno` diatur ke `0` terlebih dahulu. Karena inputnya negatif (`-16.0`), `errno` berubah menjadi `EDOM` sehingga program langsung memunculkan peringatan.

### code snipet 3

Contoh mandiri untuk menangkap error jangkauan (`ERANGE`) saat menghitung perpangkatan yang hasilnya terlalu raksasa.

```c
#include <stdio.h>
#include <math.h>
#include <errno.h>

int main() {
    double basis = 1000.0;
    double pangkat = 500.0;
    double hasil;

    errno = 0;
    hasil = pow(basis, pangkat);

    if (errno == ERANGE) {
        printf("Error ERANGE: Hasil pangkat terlalu besar untuk tipe data double!\n");
    } else {
        printf("Hasil: %f\n", hasil);
    }

    return 0;
}
```

**Penjelasan:** Hasil dari 1000 pangkat 500 melewati batas maksimal yang sanggup ditampung tipe data `double`, sehingga `errno` menangkap kondisi *overflow* ini sebagai `ERANGE`.

### code snipet 4

Contoh mandiri menggunakan fungsi `perror()` untuk memberi keterangan tambahan saat program gagal menghapus sebuah file.

```c
#include <stdio.h>
#include <errno.h>

int main() {
    const char *nama_file = "catatan_lama.txt";
    errno = 0;

    if (remove(nama_file) != 0) {
        // perror otomatis mencetak teks kita diikuti pesan error sistem
        perror("Gagal menghapus file");
        printf("Nomor kode error: %d\n", errno);
    } else {
        printf("File berhasil dihapus.\n");
    }

    return 0;
}
```

**Penjelasan:** Jika file `catatan_lama.txt` tidak ada atau sedang terkunci, `remove()` akan gagal. Fungsi `perror()` otomatis menggabungkan kalimat buatan kita dengan alasan error dari sistem operasi.

### code snipet 5

Contoh mandiri untuk memvalidasi input teks menjadi angka menggunakan `strtol()`, supaya program aman kalau pengguna memasukkan deretan angka yang terlalu panjang.

```c
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>

int main() {
    const char *input_user = "999999999999999999999999999999";
    char *sisa_teks;
    long angka;

    errno = 0;
    angka = strtol(input_user, &sisa_teks, 10);

    if (errno == ERANGE) {
        printf("Input ditolak: Angka kepanjangan, melebihi batas tipe long!\n");
    } else {
        printf("Angka berhasil dibaca: %ld\n", angka);
    }

    return 0;
}
```

**Penjelasan:** Saat mengubah teks menjadi tipe data `long`, `errno` akan berubah menjadi `ERANGE` jika angka yang diketik pengguna terlalu besar. Cara ini mencegah perhitungan di dalam program jadi kacau.

## Security and Privacy

* **Mencegah Kebocoran Info Sistem:** Pesan dari `strerror(errno)` atau `perror()` kadang ikut menampilkan lokasi folder atau struktur internal komputer/server. Kalau program ini dipakai oleh banyak orang (misalnya aplikasi jaringan), sebaiknya detail `errno` disimpan di file log internal saja, sementara pengguna cukup diberi pesan error yang umum.
* **Keamanan Validasi Input:** Mengecek nilai `ERANGE` saat mengubah input teks menjadi angka membantu mencegah celah *integer overflow* yang bisa membuat program berjalan tidak semestinya.

## Technical Summary

Secara teknis, pada bahasa C versi modern, `errno` sebenarnya bukan variabel global biasa yang statis, melainkan makro yang mengarah ke memori lokal di tiap *thread* (*thread-local storage*). Jadi, kalau program menjalankan banyak proses sekaligus (*multithreading*), kode error di satu proses tidak akan menimpa kode error di proses lainnya. Selain itu, fungsi pustaka C tidak pernah mengembalikan `errno` ke `0` saat sukses, sehingga programmer wajib me-reset `errno = 0` sebelum melakukan pengecekan baru.

## Spesifications

Header `<errno.h>` merupakan bagian bawaan dari pustaka standar C (*C Standard Library*) yang sudah ada sejak standar ANSI C (C89/C90) dan terus dipertahankan hingga versi terbaru (C99, C11, C17, C23). Standar C resmi hanya mewajibkan tiga makro (`EDOM`, `ERANGE`, dan `EILSEQ`), sementara sistem operasi berbasis POSIX (seperti Linux dan macOS) biasanya menambahkan puluhan kode ekstra seperti `ENOENT` (file tidak ditemukan) atau `EACCES` (akses ditolak).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung `errno` serta makro dasar `EDOM` dan `ERANGE`. |
| C95 / C99 / C11 / C17 | Kompatibel | Mendukung penuh seluruh makro standar termasuk `EILSEQ`. |
| Bahasa C++ | Kompatibel | Bisa dipakai di C++ lewat `<cerrno>` atau tetap memakai `<errno.h>`. |
| Compiler GCC & Clang | Kompatibel | Sudah tersedia secara bawaan di Linux, Windows, maupun macOS. |

## Reference

* cppreference.com. (n.d.). *Error numbers*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C errno (errno.h) library*. https://w3schools.com
