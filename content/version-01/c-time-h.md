---
date : 2026-12-28 22:37:00 +0700
title: C <time.h>
group: C Reference
sorts: 10
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <time.h> untuk mengambil waktu sistem, memformat tanggal dan jam, serta menghitung durasi eksekusi program di bahasa C.
---
## General

Banyak program komputer butuh informasi waktu—mulai dari sekadar menampilkan tanggal hari ini, mencatat waktu transaksi (*timestamp*), sampai mengukur seberapa cepat sebuah algoritma selesai dijalankan. Di bahasa C, semua fungsi yang mengurus pengambilan, pengolahan, dan pemformatan tanggal maupun jam dikumpulkan di dalam header `<time.h>`.
Header `<time.h>` membagi waktu menjadi dua jenis utama: pertama adalah **waktu kalender** (tahun, bulan, tanggal, jam, menit, detik), dan kedua adalah **waktu prosesor** (*CPU clock ticks*) yang sangat berguna untuk mengecek performa atau kecepatan eksekusi kode program.

## Attribute

Berikut adalah tipe data, struktur, dan fungsi utama yang paling sering dipakai di dalam header `<time.h>`:

* **Tipe Data & Struktur Utama:**
  * `time_t`: Tipe data angka yang menyimpan jumlah detik yang sudah berlalu sejak *Unix Epoch* (1 Januari 1970 pukul 00:00:00 UTC).
  * `clock_t`: Tipe data yang menyimpan jumlah detak (*ticks*) waktu prosesor selama program berjalan.
  * `struct tm`: Struktur data yang memecah waktu menjadi bagian kalender terpisah, yaitu `tm_sec` (detik 0–60), `tm_min` (menit 0–59), `tm_hour` (jam 0–23), `tm_mday` (tanggal 1–31), `tm_mon` (bulan 0–11), `tm_year` (tahun sejak 1900), `tm_wday` (hari dalam seminggu 0–6), dan `tm_yday` (hari ke-n dalam setahun 0–365).
* **Makro Konstanta:**
  * `CLOCKS_PER_SEC`: Konstanta jumlah detak *clock* per detik untuk mengubah nilai `clock_t` menjadi satuan detik biasa.
* **Fungsi Pengambil & Penghitung Waktu:**
  * `time(timer)`: Mengambil waktu kalender sistem saat ini dalam tipe `time_t`.
  * `clock()`: Mengambil jumlah detak prosesor sejak program mulai dijalankan.
  * `difftime(time2, time1)`: Menghitung selisih waktu dalam satuan detik (`double`) antara dua nilai `time_t`.
* **Fungsi Konversi & Pemformatan Waktu:**
  * `localtime(timer)` / `gmtime(timer)`: Mengubah nilai `time_t` menjadi struktur `struct tm` sesuai zona waktu lokal komputer atau zona waktu standar UTC/GMT.
  * `mktime(tm_ptr)`: Mengubah struktur `struct tm` kembali menjadi angka `time_t`.
  * `ctime(timer)`: Mengubah `time_t` langsung menjadi teks tanggal dan jam bawaan yang mudah dibaca.
  * `strftime(str, maxsize, format, tm_ptr)`: Menyusun `struct tm` menjadi teks tanggal dan jam sesuai format kustom yang kita mau (misalnya `"%d-%m-%Y %H:%M:%S"`).

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk mengambil waktu komputer saat ini dan mencetaknya ke layar memakai `time()` dan `ctime()`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t waktu_sekarang;
    time(&waktu_sekarang);

    printf("Waktu sistem saat ini: %s", ctime(&waktu_sekarang));
    return 0;
}
```
**Penjelasan:** Fungsi `time()` membaca waktu saat ini dari sistem operasi, lalu `ctime()` mengubah angka detik tersebut menjadi teks hari, bulan, tanggal, jam, dan tahun.

### code snipet 2

Contoh mandiri memakai `localtime()` dan `strftime()` untuk menampilkan tanggal dan jam dalam format kustom `DD-MM-YYYY HH:MM:SS`.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t sekarang = time(NULL);
    struct tm *info_waktu = localtime(&sekarang);
    char buffer_waktu[64];

    strftime(buffer_waktu, sizeof(buffer_waktu), "%d-%m-%Y %H:%M:%S", info_waktu);
    printf("Timestamp terformat: %s\n", buffer_waktu);
    return 0;
}
```
**Penjelasan:** Fungsi `strftime()` memudahkan kita mengatur urutan tanggal dan jam sesuai kebutuhan sekaligus menjaga panjang teks agar tidak melewati batas array `buffer_waktu`.

### code snipet 3

Contoh mandiri memakai `clock()` dan `CLOCKS_PER_SEC` untuk mengukur berapa detik waktu yang dihabiskan CPU saat menjalankan perulangan berat.

```c
#include <stdio.h>
#include <time.h>

int main() {
    clock_t mulai = clock();

    // Simulasi perhitungan berat
    long long total = 0;
    for (long long i = 1; i <= 100000000LL; i++) {
        total += i;
    }

    clock_t selesai = clock();
    double durasi_detik = (double)(selesai - mulai) / CLOCKS_PER_SEC;

    printf("Hasil penjumlahan : %lld\n", total);
    printf("Waktu eksekusi CPU: %.4f detik\n", durasi_detik);
    return 0;
}
```
**Penjelasan:** Selisih nilai `clock()` sebelum dan sesudah proses dibagi dengan `CLOCKS_PER_SEC` akan menghasilkan lama waktu kerja prosesor dalam satuan detik.

### code snipet 4

Contoh mandiri membaca isi `struct tm` secara langsung untuk menampilkan tanggal hari ini dan mengecek apakah sedang akhir pekan (*weekend*).

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t sekarang = time(NULL);
    struct tm *lokal = localtime(&sekarang);

    // tm_year dihitung sejak 1900, sedangkan tm_mon dimulai dari 0 (Januari)
    int tahun = lokal->tm_year + 1900;
    int bulan = lokal->tm_mon + 1;
    int tanggal = lokal->tm_mday;

    printf("Tanggal hari ini: %02d/%02d/%d\n", tanggal, bulan, tahun);
    if (lokal->tm_wday == 0 || lokal->tm_wday == 6) {
        printf("Status: Hari ini akhir pekan (Weekend).\n");
    } else {
        printf("Status: Hari ini hari kerja (Weekday).\n");
    }

    return 0;
}
```

**Penjelasan:** Saat mengambil data dari `struct tm`, nilai `tm_year` wajib ditambah `1900` dan `tm_mon` ditambah `1` karena hitungan bulannya dimulai dari indeks `0`.

### code snipet 5

Contoh mandiri memakai `mktime()` dan `difftime()` untuk menghitung sisa hari menuju akhir tahun.

```c
#include <stdio.h>
#include <time.h>

int main() {
    time_t sekarang = time(NULL);
    struct tm target = *localtime(&sekarang);

    // Atur target ke 31 Desember pukul 23:59:59 di tahun berjalan
    target.tm_mon = 11; // Desember (indeks ke-11)
    target.tm_mday = 31;
    target.tm_hour = 23;
    target.tm_min = 59;
    target.tm_sec = 59;

    time_t waktu_target = mktime(&target);
    double selisih_detik = difftime(waktu_target, sekarang);
    double selisih_hari = selisih_detik / (60 * 60 * 24);

    printf("Sisa waktu menuju akhir tahun: %.1f hari lagi.\n", selisih_hari);
    return 0;
}
```
**Penjelasan:** Fungsi `mktime()` mengubah data tanggal target kembali menjadi nilai `time_t`, sehingga bisa langsung dihitung selisihnya dengan waktu sekarang lewat `difftime()`.

## Security and Privacy

* **Masalah Tahun 2038 (*Year 2038 Problem*):** Di perangkat 32-bit lama yang menyimpan `time_t` sebagai bilangan bulat 32-bit, hitungan detik sejak tahun 1970 akan mentok pada 19 Januari 2038 pukul 03:14:07 UTC dan berbalik jadi tahun 1901. Sistem 64-bit modern sudah memakai `time_t` 64-bit sehingga aman dari masalah ini.
* **Keamanan *Thread* pada `localtime()` dan `ctime()`:** Kedua fungsi ini memakai ruang memori statis internal yang bisa tertimpa kalau dipanggil bersamaan oleh banyak *thread*. Untuk aplikasi *multithreading*, gunakan versi amannya seperti `localtime_r()` (di Linux/POSIX) atau `localtime_s()` (standar C11).
* **Privasi Zona Waktu & Manipulasi Jam Sistem:** Mengirim waktu lokal beserta zona waktu pengguna ke server luar bisa membocorkan perkiraan lokasi pengguna; untuk catatan log server, sebaiknya gunakan waktu standar UTC lewat `gmtime()`. Selain itu, jangan jadikan `time()` sebagai patokan keamanan tunggal karena jam komputer bisa diubah manual oleh pengguna.

## Technical Summary

Header `<time.h>` menghubungkan program C dengan jam perangkat keras (*Real-Time Clock*) dan penghitung waktu sistem operasi. Penting untuk membedakan fungsi `time()` yang membaca waktu jam dinding nyata (yang bisa berubah kalau jam komputer diganti) dengan `clock()` yang khusus menghitung durasi kerja prosesor untuk program tersebut. Mulai standar C11, tersedia juga `timespec_get()` untuk mengukur waktu hingga ketelitian nanodetik.

## Spesifications

Header `<time.h>` sudah ada sejak standar awal ANSI C (C89/C90) dan terus diperbarui di C99 (menambah format baru pada `strftime`), C11 (menambah `timespec_get()` serta fungsi aman `localtime_s()`, `gmtime_s()`, dan `ctime_s()`), sampai C17 dan C23.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung seluruh fungsi tanggal dasar, `clock()`, dan `strftime()`. |
| C99 / C11 / C17 / C23 | Kompatibel | Menambahkan `timespec_get()` dan varian aman `*_s` mulai C11. |
| Bahasa C++ | Kompatibel | Bisa dipakai lewat `<ctime>` maupun tetap memakai `<time.h>`. |
| Sistem 32-bit vs 64-bit | Kompatibel | Sistem 64-bit memakai `time_t` 64-bit sehingga bebas dari *Year 2038 Problem*. |

## Reference

* cppreference.com. (n.d.). *Date and time utilities*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C time (time.h) library*. https://w3schools.com
