---
title: C <limits.h>
group: C Reference
sorts: 2
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <limits.h> untuk mengecek batas angka minimum dan maksimum pada tipe data bilangan bulat di bahasa C.
---

## General

Setiap tipe data bilangan bulat (*integer*) di bahasa C punya jatah kapasitas memori masing-masing. Kapasitas inilah yang menentukan seberapa kecil atau seberapa besar angka yang sanggup ditampung oleh sebuah variabel. Masalahnya, batas ukuran ini kadang bisa beda-beda tergantung jenis prosesor atau sistem operasi yang dipakai (misalnya antara perangkat 32-bit dan 64-bit).
Supaya kita tidak perlu menebak-nebak atau mengetik angka batas secara manual di dalam kode, bahasa C menyediakan header `<limits.h>`. Di dalamnya sudah tersedia kumpulan konstanta makro yang otomatis menyimpan nilai paling kecil dan paling besar untuk tiap tipe data bilangan bulat—mulai dari `char`, `short`, `int`, `long`, sampai `long long`. Dengan memakai konstanta ini, kode program jadi lebih aman dan gampang dipindahkan ke komputer lain tanpa takut salah hitung kapasitas.

## Attribute

Berikut adalah daftar konstanta makro utama yang ada di dalam header `<limits.h>`:

* **`CHAR_BIT`**: Jumlah bit di dalam satu *byte* `char` (umumnya bernilai `8`).
* **`SCHAR_MIN` & `SCHAR_MAX`**: Batas nilai terkecil (`-128`) dan terbesar (`127`) untuk tipe `signed char`.
* **`UCHAR_MAX`**: Batas nilai terbesar untuk `unsigned char` (umumnya `255`, dengan nilai terkecil `0`).
* **`CHAR_MIN` & `CHAR_MAX`**: Batas nilai terkecil dan terbesar untuk tipe `char` biasa (nilainya ikut aturan compiler, apakah dianggap *signed* atau *unsigned*).
* **`SHRT_MIN` & `SHRT_MAX`**: Batas nilai terkecil (`-32768`) dan terbesar (`32767`) untuk tipe `short int`.
* **`USHRT_MAX`**: Batas nilai terbesar untuk `unsigned short int` (`65535`).
* **`INT_MIN` & `INT_MAX`**: Batas nilai terkecil (`-2147483648`) dan terbesar (`2147483647`) untuk tipe `int`.
* **`UINT_MAX`**: Batas nilai terbesar untuk `unsigned int` (`4294967295`).
* **`LONG_MIN` & `LONG_MAX`**: Batas nilai terkecil dan terbesar untuk tipe `long int`.
* **`ULONG_MAX`**: Batas nilai terbesar untuk `unsigned long int`.
* **`LLONG_MIN` & `LLONG_MAX`**: Batas nilai terkecil dan terbesar untuk tipe `long long int`.
* **`ULLONG_MAX`**: Batas nilai terbesar untuk `unsigned long long int`.

*(Catatan: Nah untuk tipe `unsigned`, nilai terkecilnya pasti `0`. Header `<limits.h>` khusus untuk bilangan bulat saja; kalau mau mengecek batas angka desimal seperti `float` dan `double`, pakainya header `<float.h>`.)*

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk menampilkan batas nilai minimum dan maksimum tipe data `int` di komputer yang sedang dipakai.

```c
#include <stdio.h>
#include <limits.h>

int main() {
    printf("Nilai minimum int: %d\n", INT_MIN);
    printf("Nilai maksimum int: %d\n", INT_MAX);
    printf("Nilai maksimum unsigned int: %u\n", UINT_MAX);
    printf("Jumlah bit dalam char: %d\n", CHAR_BIT);
    return 0;
}
```
**Penjelasan:** Program langsung mencetak batas bawah dan batas atas dari tipe `int` serta jumlah bit pada `char` sesuai standar sistem.

### code snipet 2

Contoh mandiri untuk mencari harga paling murah di dalam array dengan memakai `INT_MAX` sebagai patokan awal.

```c
#include <stdio.h>
#include <limits.h>

int main() {
    int daftar_harga[] = {45000, 12500, 89000, 7500, 32000};
    int jumlah_item = 5;
    int harga_termurah = INT_MAX;

    for (int i = 0; i < jumlah_item; i++) {
        if (daftar_harga[i] < harga_termurah) {
            harga_termurah = daftar_harga[i];
        }
    }

    printf("Harga barang paling murah: Rp%d\n", harga_termurah);
    return 0;
}
```
**Penjelasan:** Dengan mengisi `harga_termurah = INT_MAX` di awal, kita bisa memastikan angka pertama di dalam array pasti lebih kecil dari patokan awal, tanpa harus mengarang angka pembanding yang besar.

### code snipet 3

Contoh mandiri untuk mencegah *integer overflow* sebelum menjumlahkan dua angka yang ukurannya sudah mendekati batas maksimal.

```c
#include <stdio.h>
#include <limits.h>

int main() {
    int saldo_awal = 2147483000;
    int setoran = 1000;

    if (saldo_awal > INT_MAX - setoran) {
        printf("Transaksi ditolak: Total saldo melebihi kapasitas tipe int!\n");
    } else {
        int total_saldo = saldo_awal + setoran;
        printf("Saldo baru: %d\n", total_saldo);
    }

    return 0;
}
```
**Penjelasan:** Pengecekan dilakukan sebelum proses penjumlahan dijalankan. Tujuannya supaya hasil perhitungan tidak bablas melewati `INT_MAX` dan berbalik jadi angka minus.

### code snipet 4

Contoh mandiri untuk memvalidasi input kode status supaya muat disimpan di tipe data `unsigned char` (rentang `0` sampai `UCHAR_MAX`).

```c
#include <stdio.h>
#include <limits.h>

int main() {
    int input_kode = 300;

    if (input_kode < 0 || input_kode > UCHAR_MAX) {
        printf("Error: Kode harus di antara 0 sampai %d.\n", UCHAR_MAX);
    } else {
        unsigned char kode_valid = (unsigned char)input_kode;
        printf("Kode tersimpan: %u\n", kode_valid);
    }

    return 0;
}
```
**Penjelasan:** `UCHAR_MAX` dipakai untuk memastikan angka dari variabel `int` tidak terpotong nilainya saat dipindahkan ke tipe data 1-byte (`unsigned char`).

### code snipet 5

Contoh mandiri untuk mengecek apakah angka besar seperti jumlah populasi dunia sanggup ditampung tipe `int` atau harus pakai `long long`.

```c
#include <stdio.h>
#include <limits.h>

int main() {
    long long populasi_dunia = 8100000000LL;

    if (populasi_dunia > INT_MAX && populasi_dunia <= LLONG_MAX) {
        printf("Data (%lld) tidak muat di int (maks %d), aman pakai long long.\n", populasi_dunia, INT_MAX);
    }

    return 0;
}
```

**Penjelasan:** Karena angka 8,1 miliar sudah lewat dari batas 2 miliar milik `int` 32-bit, konstanta batas membantu kita memastikan data aman disimpan di `long long`.

## Security and Privacy

* **Mencegah Celah *Integer Overflow*:** Di bahasa C, kalau nilai variabel bilangan bulat melewati `INT_MAX` atau `UINT_MAX`, program tidak memunculkan pesan error otomatis—angkanya malah berputar balik ke nilai paling kecil (*wrap-around*). Kalau angka yang meleset ini dipakai untuk mengatur ukuran alokasi memori (seperti `malloc()`), jatah memori yang disiapkan bisa jauh lebih kecil dari seharusnya dan memicu celah *buffer overflow*. Mengecek batas lewat `<limits.h>` adalah langkah dasar untuk menjaga program tetap aman.

## Technical Summary

Header `<limits.h>` isinya murni definisi makro praprosesor (*preprocessor macros*), jadi tidak ada fungsi yang perlu dikompilasi terpisah. Semua nilai konstanta di dalamnya sudah langsung diterjemahkan saat proses kompilasi (*compile-time*) menyesuaikan arsitektur perangkat dan model data compiler (seperti model LP64 pada Linux 64-bit atau LLP64 pada Windows 64-bit).

## Spesifications

Header `<limits.h>` sudah menjadi bagian wajib pustaka standar C sejak standar awal ANSI C (C89/C90). Kemudian pada standar C99, ditambahkan konstanta batas untuk tipe data 64-bit yaitu `LLONG_MIN`, `LLONG_MAX`, dan `ULLONG_MAX`.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung konstanta batas untuk `char`, `short`, `int`, dan `long`. |
| C99 / C11 / C17 / C23 | Kompatibel | Menambahkan dukungan penuh untuk tipe `long long` (`LLONG_MAX`, dll). |
| Bahasa C++ | Kompatibel | Bisa dipakai di C++ lewat `<climits>` atau tetap memakai `<limits.h>`. |
| Arsitektur 32-bit & 64-bit | Kompatibel | Nilai konstanta otomatis menyesuaikan perangkat keras dan compiler. |

## Reference

* cppreference.com. (n.d.). *Limits of integer types*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C limits (limits.h) library*. https://w3schools.com
