---
date: 2026-12-28T09:00:00+07:00
title: "C Error Handling"
group: "c"
sorts: 10
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Dokumentasi penanganan kesalahan dalam bahasa C menggunakan return values, error codes, perror(), strerror(), errno, dan exit()."
---

# C Error Handling

## General

Error Handling adalah proses mendeteksi dan menangani kesalahan yang terjadi dalam sebuah program. Contohnya, ketika file tidak dapat dibuka atau memori gagal dialokasikan.

Penanganan kesalahan bertujuan agar program tidak mengalami crash atau menjalankan proses yang tidak sesuai dengan yang diharapkan.

Berbeda dengan beberapa bahasa pemrograman lainnya, bahasa C tidak memiliki sistem penanganan exception bawaan seperti `try/catch`. Sebagai gantinya, bahasa C menggunakan beberapa metode, seperti:

- Return Values
- Error Codes
- Variabel global `errno`
- Fungsi bantuan seperti `perror()` dan `strerror()`

## Attribute

Error Handling dalam bahasa C memiliki beberapa komponen utama:

- `return`: Mengembalikan nilai dari sebuah fungsi untuk menunjukkan keberhasilan atau kegagalan.
- `NULL`: Menunjukkan bahwa pointer tidak menunjuk ke alamat memori yang valid.
- `errno`: Variabel global yang menyimpan kode kesalahan dari operasi yang gagal.
- `perror()`: Menampilkan pesan kesalahan beserta penjelasan dari sistem.
- `strerror()`: Mengubah kode kesalahan menjadi pesan yang dapat dibaca.
- `exit()`: Menghentikan program dan mengembalikan status keluar ke sistem operasi.

## Example

### Code Snippet 1 – Menggunakan Return Values

Fungsi seperti `fopen()` akan mengembalikan nilai `NULL` jika terjadi kesalahan ketika membuka file.

Kita dapat menggunakan pernyataan `if` untuk memeriksa nilai tersebut sebelum program melanjutkan proses.

```c
#include <stdio.h>

int main() {
    FILE *fptr = fopen("nothing.txt", "r");

    if (fptr == NULL) {
        printf("Error opening file.\n");
        return 1;
    }

    fclose(fptr);
    return 0;
}
```

**Result:**

```text
Error opening file.
```

Pada contoh tersebut, jika `fopen()` gagal membuka file, program akan menampilkan pesan kesalahan dan menghentikan fungsi `main()` menggunakan `return 1`.

Kita tidak memerlukan pernyataan `else` karena `return 1` akan menghentikan fungsi sebelum mencapai `fclose()`.

### Code Snippet 2 – Mengembalikan Error Code dari Fungsi Sendiri

Kita juga dapat menerapkan metode yang sama pada fungsi yang dibuat sendiri.

Salah satu cara yang umum digunakan adalah mengembalikan nilai `0` jika proses berhasil dan nilai lain, seperti `-1`, jika terjadi kesalahan.

Contoh berikut merupakan fungsi pembagian dua angka. Jika angka pembagi bernilai `0`, fungsi akan mengembalikan `-1`. Jika tidak, hasil pembagian akan disimpan melalui pointer dan fungsi mengembalikan `0`.

```c
#include <stdio.h>

// Mengembalikan 0 jika berhasil dan -1 jika b bernilai 0
int divide(int a, int b, int *result) {
    if (b == 0) {
        return -1;
    }

    *result = a / b;
    return 0;
}

int main() {
    int result;

    if (divide(10, 0, &result) != 0) {
        printf("Error: Division by zero!\n");
        return 1;
    }

    printf("Result: %d\n", result);
    return 0;
}
```

**Result:**

```text
Error: Division by zero!
```

Pada contoh tersebut, program memeriksa nilai yang dikembalikan oleh fungsi `divide()`. Variabel `result` hanya digunakan apabila fungsi berhasil mengembalikan nilai `0`.

### Code Snippet 3 – Menggunakan perror()

Jika ingin mendapatkan informasi yang lebih jelas mengenai kesalahan yang terjadi, kita dapat menggunakan fungsi `perror()`.

Fungsi ini menampilkan pesan kesalahan khusus yang diikuti dengan penjelasan kesalahan dari sistem.

```c
#include <stdio.h>

int main() {
    FILE *f = fopen("nothing.txt", "r");

    if (f == NULL) {
        perror("Error opening file");
        return 1;
    }

    fclose(f);
    return 0;
}
```

**Result:**

```text
Error opening file: No such file or directory
```

### Code Snippet 4 – Menggunakan strerror() dan errno

`errno` merupakan variabel global yang menyimpan kode kesalahan dari operasi yang gagal.

Untuk mengaksesnya, kita dapat menggunakan header `errno.h`. Sementara itu, fungsi `strerror(errno)` digunakan untuk mengubah kode kesalahan menjadi pesan yang dapat dibaca.

```c
#include <stdio.h>
#include <errno.h>
#include <string.h>

int main() {
    FILE *f = fopen("nothing.txt", "r");

    if (f == NULL) {
        printf("Error: %s\n", strerror(errno));
        return 1;
    }

    fclose(f);
    return 0;
}
```

**Result:**

```text
Error: No such file or directory
```

**Catatan:** `errno` hanya perlu diperiksa setelah suatu fungsi menunjukkan bahwa operasi mengalami kegagalan. Nilainya dapat tetap tersimpan sampai terjadi kesalahan berikutnya. Oleh karena itu, periksa `errno` segera setelah fungsi gagal.

### Code Snippet 5 – Menggunakan Common Error Codes

Kode kesalahan dalam bahasa C didefinisikan melalui header `errno.h`.

Kita dapat membandingkan nilai `errno` dengan konstanta tertentu untuk mengetahui jenis kesalahan yang terjadi.

| Error Code | Keterangan |
| ---------- | ---------- |
| `ENOENT` | File atau direktori tidak ditemukan. |
| `EACCES` | Akses ditolak karena masalah izin. |
| `ENOMEM` | Memori tidak mencukupi. |
| `EINVAL` | Argumen yang diberikan tidak valid. |

Contoh berikut menunjukkan cara menampilkan pesan khusus ketika file tidak ditemukan menggunakan `ENOENT`.

```c
#include <stdio.h>
#include <errno.h>

int main() {
    FILE *f = fopen("nothing.txt", "r");

    if (f == NULL) {
        if (errno == ENOENT) {
            printf("The file was not found.\n");
        } else {
            printf("Some other file error occurred.\n");
        }

        return 1;
    }

    fclose(f);
    return 0;
}
```

**Result:**

```text
The file was not found.
```

### Code Snippet 6 – Menggunakan exit() untuk Menghentikan Program

Jika ingin menghentikan program ketika terjadi kesalahan, kita dapat menggunakan fungsi `exit()`.

Fungsi ini digunakan untuk menghentikan program dan mengirimkan status keluar kepada sistem operasi.

Beberapa kode status yang umum digunakan:

- `0`: Menunjukkan program berhasil dijalankan.
- Nilai selain `0`, seperti `1`: Menunjukkan bahwa terjadi kesalahan.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    FILE *f = fopen("nothing.txt", "r");

    if (f == NULL) {
        printf("Failed to open file.\n");
        exit(1);
    }

    fclose(f);
    return 0;
}
```

**Result:**

```text
Failed to open file.
```

Pada fungsi `main()`, penggunaan `exit(1)` memiliki hasil penghentian program yang sama dengan `return 1`.

Perbedaannya adalah `exit()` dapat menghentikan seluruh program dari fungsi mana pun, sedangkan `return` hanya mengakhiri fungsi tempat perintah tersebut digunakan.

### Code Snippet 7 – Menggunakan EXIT_FAILURE dan EXIT_SUCCESS

Selain menggunakan angka secara langsung, kita dapat menggunakan konstanta `EXIT_SUCCESS` dan `EXIT_FAILURE` yang tersedia dalam header `stdlib.h`.

Keduanya digunakan untuk menunjukkan status akhir program agar kode lebih mudah dibaca.

| Exit Code | Keterangan |
| --------- | ---------- |
| `0` | Program berhasil diselesaikan. |
| `1` | Menunjukkan adanya kesalahan. |
| `EXIT_SUCCESS` | Konstanta yang menunjukkan keberhasilan program. |
| `EXIT_FAILURE` | Konstanta yang menunjukkan kegagalan program. |

Contoh penggunaan:

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    FILE *f = fopen("nothing.txt", "r");

    if (f == NULL) {
        perror("Could not open nothing.txt");
        exit(EXIT_FAILURE);
    }

    fclose(f);
    return EXIT_SUCCESS;
}
```

**Result:**

```text
Could not open nothing.txt: No such file or directory
```

Penggunaan `EXIT_SUCCESS` dan `EXIT_FAILURE` membuat kode lebih mudah dipahami dibandingkan menggunakan angka secara langsung.

## Security and Privacy

- Selalu periksa nilai kembalian fungsi setelah melakukan operasi file atau alokasi memori.
- Gunakan pemeriksaan `NULL` untuk mengetahui apakah suatu operasi mengalami kegagalan.
- Periksa nilai `errno` segera setelah fungsi menunjukkan adanya kesalahan.
- Gunakan `perror()` atau `strerror()` untuk mendapatkan informasi mengenai kesalahan yang terjadi.
- Hindari melanjutkan proses apabila operasi penting mengalami kegagalan.
- Gunakan `exit()` atau `return` dengan status yang sesuai untuk menghentikan program ketika terjadi kesalahan.

## Technical Summary

Error Handling digunakan untuk mendeteksi, mengidentifikasi, dan menangani kesalahan yang terjadi selama program dijalankan.

Beberapa hal teknis yang perlu diperhatikan:

- Bahasa C tidak memiliki sistem exception handling bawaan seperti `try/catch`.
- Fungsi dapat mengembalikan nilai tertentu untuk menunjukkan keberhasilan atau kegagalan.
- `NULL` digunakan untuk memeriksa kegagalan pada fungsi yang mengembalikan pointer.
- `errno` menyimpan kode kesalahan dari operasi yang gagal.
- `perror()` digunakan untuk menampilkan pesan kesalahan dari sistem.
- `strerror(errno)` digunakan untuk mengubah kode kesalahan menjadi teks.
- `exit()` digunakan untuk menghentikan seluruh program.
- `EXIT_SUCCESS` dan `EXIT_FAILURE` digunakan untuk menunjukkan status akhir program.

## Specifications

| Komponen | Keterangan |
| ------------------------ | ---------------- |
| Bahasa pemrograman | C |
| Konsep utama | Error Handling |
| Pemeriksaan kesalahan | Return Values |
| Variabel kode kesalahan | `errno` |
| Fungsi pesan kesalahan | `perror()` |
| Fungsi konversi pesan | `strerror()` |
| Fungsi penghentian program | `exit()` |
| Status keberhasilan | `EXIT_SUCCESS` |
| Status kegagalan | `EXIT_FAILURE` |
| Header utama | `stdio.h`, `stdlib.h`, `errno.h`, `string.h` |

## Compatibility

Error Handling merupakan konsep yang didukung dalam bahasa C dan dapat diterapkan menggunakan berbagai compiler.

| Teknologi | Kompatibilitas |
| ------------------ | -------------- |
| C | Didukung |
| GCC | Didukung |
| Clang | Didukung |
| Microsoft Visual C | Didukung |

Beberapa header yang digunakan dalam penerapan Error Handling:

```c
#include <stdio.h>
#include <stdlib.h>
#include <errno.h>
#include <string.h>
```

Keterangan:

- `stdio.h`: Menyediakan fungsi seperti `printf()`, `fopen()`, `fclose()`, dan `perror()`.
- `stdlib.h`: Menyediakan fungsi `exit()` serta konstanta `EXIT_SUCCESS` dan `EXIT_FAILURE`.
- `errno.h`: Menyediakan variabel `errno` dan konstanta kode kesalahan.
- `string.h`: Menyediakan fungsi `strerror()`.

## Reference

- W3Schools. (n.d.). *C Error Handling*. [https://www.w3schools.com/c/c_errors.php](https://www.w3schools.com/c/c_errors.php)
