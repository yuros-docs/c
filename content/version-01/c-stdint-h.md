---
date : 2026-12-28T21:11:00+07:00
title: C <stdint.h>
group: C Reference
sorts: 6
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <stdint.h> untuk memakai tipe data bilangan bulat dengan ukuran bit yang pasti dan seragam di bahasa C.
---
## General

Salah satu hal yang sering bikin bingung di bahasa C adalah ukuran memori tipe bilangan bulat bawaan (seperti `int` atau `long`) yang tidak selalu sama di setiap komputer. Misalnya, tipe `long` ukurannya 4 byte di Windows 64-bit, tapi di Linux 64-bit ukurannya 8 byte. Perbedaan ini bisa bikin repot kalau program kita harus membaca file biner, mengirim data lewat jaringan, atau berkomunikasi dengan *hardware* yang butuh ukuran data pasti.
Untuk membereskan masalah ini, standar C99 mengenalkan header `<stdint.h>`. Header ini menyediakan kumpulan tipe data bilangan bulat dengan lebar bit yang sudah dikunci pasti—seperti `int8_t` (pasti 8 bit), `uint16_t` (pasti 16 bit positif), `int32_t` (pasti 32 bit), dan `uint64_t` (pasti 64 bit). Dengan memakai `<stdint.h>`, ukuran variabel dijamin selalu sama persis di komputer maupun mikrokontroler mana pun kodenya dijalankan.

## Attribute

Berikut adalah kelompok tipe data dan konstanta utama yang ada di dalam header `<stdint.h>`:

* **Tipe Integer Lebar Pasti (*Exact-width*):**
  * `int8_t` / `uint8_t`: Bilangan bulat bertanda / positif saja dengan ukuran tepat 8 bit (1 byte).
  * `int16_t` / `uint16_t`: Bilangan bulat bertanda / positif saja dengan ukuran tepat 16 bit (2 byte).
  * `int32_t` / `uint32_t`: Bilangan bulat bertanda / positif saja dengan ukuran tepat 32 bit (4 byte).
  * `int64_t` / `uint64_t`: Bilangan bulat bertanda / positif saja dengan ukuran tepat 64 bit (8 byte).
* **Tipe Integer Lebar Minimum (*Minimum-width*):**
  * `int_least8_t`, `int_least16_t`, `int_least32_t`, `int_least64_t` (serta versi `uint_leastN_t`): Tipe data terkecil yang punya kapasitas minimal sejumlah bit yang diminta.
* **Tipe Integer Tercepat (*Fastest minimum-width*):**
  * `int_fast8_t`, `int_fast16_t`, `int_fast32_t`, `int_fast64_t` (serta versi `uint_fastN_t`): Tipe data yang paling cepat diproses oleh CPU dengan ukuran minimal sejumlah bit tersebut.
* **Tipe Penampung Alamat Pointer:**
  * `intptr_t` / `uintptr_t`: Tipe bilangan bulat yang dijamin muat menampung alamat memori dari sebuah *pointer* (`void *`).
* **Tipe Kapasitas Terbesar:**
  * `intmax_t` / `uintmax_t`: Tipe bilangan bulat dengan jangkauan bit paling besar yang didukung oleh compiler.
* **Konstanta Batas Nilai:**
  * Makro batas seperti `INT8_MAX`, `UINT16_MAX`, `INT32_MIN`, `UINT64_MAX`, dan `SIZE_MAX`.

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk membuat variabel bilangan bulat dengan ukuran bit pasti dan mengecek ukuran memorinya memakai `sizeof()`.

```c
#include <stdio.h>
#include <stdint.h>

int main() {
    int8_t angka_kecil = -100;
    uint16_t port_jaringan = 8080;
    int32_t populasi_kota = 1500000;
    uint64_t id_transaksi = 987654321012345ULL;

    printf("int8_t   : %d (ukuran: %zu byte)\n", angka_kecil, sizeof(angka_kecil));
    printf("uint16_t : %u (ukuran: %zu byte)\n", port_jaringan, sizeof(port_jaringan));
    printf("int32_t  : %d (ukuran: %zu byte)\n", populasi_kota, sizeof(populasi_kota));
    printf("uint64_t : %llu (ukuran: %zu byte)\n", id_transaksi, sizeof(id_transaksi));
    return 0;
}
```
**Penjelasan:** Ukuran memori masing-masing variabel dipastikan selalu tetap yaitu 1, 2, 4, dan 8 byte di sistem operasi mana pun.

### code snipet 2

Contoh mandiri untuk menyimpan komponen warna RGB (rentang `0`–`255`) memakai `uint8_t` lalu menggabungkannya jadi kode warna 32-bit.

```c
#include <stdio.h>
#include <stdint.h>

int main() {
    uint8_t merah = 255;
    uint8_t hijau = 128;
    uint8_t biru = 64;

    // Gabungkan 3 komponen 8-bit menjadi satu warna hex 32-bit
    uint32_t warna_hex = ((uint32_t)merah << 16) | ((uint32_t)hijau << 8) | biru;

    printf("Komponen RGB : (%u, %u, %u)\n", merah, hijau, biru);
    printf("Kode Warna   : #%06X\n", warna_hex);
    return 0;
}
```
**Penjelasan:** Operasi geser bit (*bitwise shift*) pada `uint8_t` dan `uint32_t` berjalan akurat karena lebar bitnya tidak pernah berubah antar perangkat.

### code snipet 3

Contoh mandiri memakai makro batas `UINT16_MAX` untuk mengecek nomor port jaringan TCP/UDP supaya tidak melewati batas `65535`.

```c
#include <stdio.h>
#include <stdint.h>

int main() {
    uint32_t input_port = 70000;

    if (input_port > UINT16_MAX) {
        printf("Port %u tidak valid! Maksimal nomor port adalah %u.\n", input_port, UINT16_MAX);
    } else {
        uint16_t port_aktif = (uint16_t)input_port;
        printf("Server berjalan di port %u.\n", port_aktif);
    }

    return 0;
}
```
**Penjelasan:** Protokol jaringan TCP/UDP memakai ukuran port 16-bit, jadi kombinasi `uint16_t` dan `UINT16_MAX` sangat pas dipakai untuk memvalidasi nomor port.

### code snipet 4

Contoh mandiri memakai `uintptr_t` untuk menyimpan dan menampilkan alamat memori *pointer* dalam bentuk angka heksadesimal.

```c
#include <stdio.h>
#include <stdint.h>

int main() {
    int data_sensor = 42;
    int *ptr = &data_sensor;

    // Ubah pointer ke tipe integer yang aman menampung alamat memori
    uintptr_t alamat_numerik = (uintptr_t)ptr;

    printf("Alamat pointer asli  : %p\n", (void *)ptr);
    printf("Alamat dalam integer : 0x%zx\n", (size_t)alamat_numerik);
    return 0;
}
```
**Penjelasan:** Menyimpan alamat *pointer* ke dalam `int` biasa bisa bikin sebagian angka alamat terpotong di sistem 64-bit, sedangkan `uintptr_t` dijamin muat menampung seluruh alamat memori.

### code snipet 5

Contoh mandiri untuk menyusun paket data sensor dalam format biner yang ukuran tiap bagiannya harus presisi.

```c
#include <stdio.h>
#include <stdint.h>

struct PaketSensor {
    uint8_t id_perangkat;
    uint16_t tegangan_mv;
    int32_t suhu_celcius_x100;
};

int main() {
    struct PaketSensor paket = {1, 3300, 2875};

    printf("ID Perangkat : %u\n", paket.id_perangkat);
    printf("Tegangan     : %u mV\n", paket.tegangan_mv);
    printf("Suhu         : %.2f C\n", paket.suhu_celcius_x100 / 100.0);
    return 0;
}
```
**Penjelasan:** Memakai tipe dari `<stdint.h>` memastikan struktur paket data biner punya ukuran yang konsisten saat dikirim antar alat IoT maupun server.

## Security and Privacy

* **Mencegah *Integer Truncation* dan *Buffer Overflow*:** Saat membaca format file, kriptografi, atau paket jaringan, perbedaan ukuran tipe `long` atau `int` antara sistem 32-bit dan 64-bit sering bikin bagian atas bit terpotong (*integer truncation*). Dengan mengunci ukuran data lewat `uint32_t` atau `uint64_t`, batas kapasitas data jadi jauh lebih aman dan terprediksi di semua sistem.

## Technical Summary

Header `<stdint.h>` isinya berupa definisi `typedef` yang memetakan tipe lebar pasti (seperti `int32_t`) ke tipe bawaan yang sesuai di komputer target, lengkap dengan konstanta batasnya. Supaya pencetakan tipe data dari `<stdint.h>` lewat `printf()` tetap portabel di semua compiler, bahasa C juga menyediakan header pendamping bernama `<inttypes.h>` yang berisi makro format seperti `PRId32` dan `PRIu64`.

## Spesifications

Header `<stdint.h>` pertama kali dikenalkan di standar C99 (ISO/IEC 9899:1999) dan terus dipertahankan di C11, C17, sampai C23. Standar ini mewajibkan compiler punya tipe `least` dan `fast`, sedangkan tipe lebar pasti (`intN_t`) otomatis tersedia di hampir semua perangkat modern.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Tidak Kompatibel | Belum tersedia secara bawaan sebelum standar C99. |
| C99 / C11 / C17 / C23 | Kompatibel | Didukung penuh sebagai bagian resmi pustaka standar C. |
| Bahasa C++ (C++11 ke atas) | Kompatibel | Bisa dipakai lewat `<cstdint>` maupun tetap memakai `<stdint.h>`. |
| Mikrokontroler / Embedded | Kompatibel | Sangat sering dipakai pada pemrograman Arduino, STM32, dan ESP32. |

## Reference

* cppreference.com. (n.d.). *Fixed-width integer types*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C stdint (stdint.h) library*. https://w3schools.com
