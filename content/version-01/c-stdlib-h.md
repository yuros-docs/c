---
date : 2026-12-28T21:59:00+07:00
title: C <stdlib.h>
group: C Reference
sorts: 8
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <stdlib.h> untuk urusan alokasi memori dinamis, konversi teks ke angka, angka acak, pengurutan, hingga kontrol program di bahasa C.
---
## General

Header `<stdlib.h>` (*Standard Library*) adalah salah satu pustaka paling serbaguna di bahasa C yang mengurus berbagai kebutuhan inti di balik layar. Kalau `<stdio.h>` fokus ke urusan cetak layar dan baca file, `<stdlib.h>` menangani hal-hal seperti alokasi memori dinamis (*heap memory*), mengubah teks (*string*) jadi angka, membuat angka acak, sampai menghentikan program saat terjadi error.

Selain itu, di dalamnya juga sudah tersedia algoritma bawaan yang siap pakai dan cepat, seperti `qsort()` untuk mengurutkan isi array dan `bsearch()` untuk mencari data secara biner. Dengan memakai `<stdlib.h>`, kita bisa menyusun struktur data yang ukurannya fleksibel—seperti *linked list*, *tree*, atau array dinamis yang kapasitasnya bisa ditambah atau dikurangi saat program sedang berjalan.

## Attribute

Berikut adalah kelompok fungsi dan makro utama yang paling sering dipakai di dalam header `<stdlib.h>`:

* **Manajemen Memori Dinamis:**
  * `malloc(size)`: Memesan blok memori sejumlah `size` byte di *heap* tanpa membersihkan isi awalnya.
  * `calloc(num, size)`: Memesan memori untuk array sebanyak `num` elemen dan otomatis mengisi semua nilainya jadi nol (`0`).
  * `realloc(ptr, new_size)`: Mengubah ukuran blok memori yang sebelumnya sudah dipesan lewat `malloc` atau `calloc`.
  * `free(ptr)`: Melepas kembali memori yang sudah selesai dipakai ke sistem supaya tidak bikin RAM penuh (*memory leak*).
* **Konversi Teks ke Angka:**
  * `atoi(str)`, `atol(str)`, `atof(str)`: Mengubah teks menjadi tipe `int`, `long`, atau `double` secara langsung.
  * `strtol(str, endptr, base)`, `strtod(str, endptr)`: Mengubah teks menjadi `long` atau `double` dengan pengecekan error yang jauh lebih aman.
* **Pembangkit Angka Acak:**
  * `rand()`: Menghasilkan bilangan bulat acak semu (*pseudo-random*) dari `0` sampai `RAND_MAX`.
  * `srand(seed)`: Mengatur angka bibit (*seed*) awal supaya urutan angka acak dari `rand()` tidak selalu sama.
* **Pengurutan & Pencarian:**
  * `qsort()`: Mengurutkan elemen array memakai algoritma *Quick Sort*.
  * `bsearch()`: Mencari data tertentu di dalam array yang sudah terurut memakai *Binary Search*.
* **Kontrol Program & Lainnya:**
  * `exit(status)`: Menghentikan program seketika dan mengirim kode status (`EXIT_SUCCESS` atau `EXIT_FAILURE`) ke sistem operasi.
  * `system(command)`: Menjalankan perintah terminal/CMD langsung dari dalam kode C.
  * `abs(n)`: Mengubah bilangan bulat negatif jadi positif (nilai mutlak).

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk mengambil nilai absolut bilangan bulat memakai `abs()`.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int angka = -25;
    printf("Nilai absolut dari %d adalah %d\n", angka, abs(angka));
    return 0;
}
```
**Penjelasan:** Fungsi `abs()` mengubah angka negatif `-25` menjadi nilai positif `25`.

### code snipet 2

Contoh mandiri memakai `malloc()` dan `free()` untuk memesan array dinamis saat program berjalan lalu melepaskannya setelah selesai.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int n = 4;
    // Pesan ruang memori untuk 4 integer
    int *ptr = (int *)malloc(n * sizeof(int));

    if (ptr == NULL) {
        printf("Gagal memesan memori!\n");
        return 1;
    }

    for (int i = 0; i < n; i++) {
        ptr[i] = (i + 1) * 10;
        printf("Elemen ke-%d: %d\n", i, ptr[i]);
    }

    // Wajib dibebaskan setelah selesai dipakai
    free(ptr);
    ptr = NULL;
    return 0;
}
```
**Penjelasan:** `malloc()` menyiapkan ruang di memori *heap* sesuai jumlah yang diminta, dan `free()` mengembalikannya ke sistem supaya tidak terjadi *memory leak*.

### code snipet 3

Contoh mandiri memakai `calloc()` dan `realloc()` untuk memperbesar kapasitas array nilai mahasiswa saat datanya bertambah.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // Awalnya cuma muat 2 nilai (otomatis terisi 0)
    int *nilai = (int *)calloc(2, sizeof(int));
    if (nilai == NULL) return 1;

    nilai[0] = 80;
    nilai[1] = 85;

    // Perbesar kapasitas jadi 4 nilai
    int *nilai_baru = (int *)realloc(nilai, 4 * sizeof(int));
    if (nilai_baru == NULL) {
        free(nilai);
        return 1;
    }

    nilai = nilai_baru;
    nilai[2] = 90;
    nilai[3] = 95;

    for (int i = 0; i < 4; i++) {
        printf("Nilai[%d] = %d\n", i, nilai[i]);
    }

    free(nilai);
    return 0;
}
```
**Penjelasan:** Fungsi `realloc()` memperluas ukuran memori tanpa menghapus data lama yang sudah tersimpan di indeks `0` dan `1`.

### code snipet 4

Contoh mandiri memakai `qsort()` untuk mengurutkan daftar harga barang dari yang paling murah ke paling mahal.

```c
#include <stdio.h>
#include <stdlib.h>

int bandingkan_harga(const void *a, const void *b) {
    return (*(int *)a - *(int *)b);
}

int main() {
    int harga[] = {75000, 15000, 42000, 9000, 120000};
    int jumlah = sizeof(harga) / sizeof(harga[0]);

    qsort(harga, jumlah, sizeof(int), bandingkan_harga);

    printf("Harga setelah diurutkan: ");
    for (int i = 0; i < jumlah; i++) {
        printf("%d ", harga[i]);
    }
    printf("\n");

    return 0;
}
```
**Penjelasan:** `qsort()` butuh fungsi pembanding (`bandingkan_harga`) supaya tahu aturan urutan antara dua elemen yang sedang dicek.

### code snipet 5

Contoh mandiri memakai `srand()`, `rand()`, dan `strtod()` untuk simulasi lemparan dadu serta memisahkan angka desimal dari teks satuan.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    // Simulasi lempar dadu acak sesuai waktu sekarang
    srand((unsigned int)time(NULL));
    int dadu = (rand() % 6) + 1;
    printf("Hasil lemparan dadu: %d\n", dadu);

    // Konversi teks ke desimal sekaligus memisahkan satuannya
    const char *teks_berat = "64.75 kg";
    char *sisa_teks;
    double berat = strtod(teks_berat, &sisa_teks);

    printf("Berat badan  : %.2f\n", berat);
    printf("Sisa satuan  : '%s'\n", sisa_teks);
    return 0;
}
```
**Penjelasan:** `srand(time(NULL))` bikin angka dadu selalu beda tiap program dijalankan, sedangkan `strtod()` memisahkan angka dari sisa teks satuannya lewat *pointer* `sisa_teks`.

## Security and Privacy

* **Disiplin Memori (*Memory Leak*, *Double Free*, & *Use-After-Free*):** Memori yang dipesan pakai `malloc()`, `calloc()`, atau `realloc()` harus dilepas tepat satu kali memakai `free()`. Melepas memori yang sama dua kali (*double free*) atau mengaksesnya lagi setelah di-`free` (*use-after-free*) bisa bikin program *crash* atau dieksploitasi. Biasakan langsung menulis `ptr = NULL;` setelah `free(ptr);`.
* **Jangan Pakai `rand()` untuk Keamanan:** Angka dari `rand()` sifatnya acak semu (*pseudo-random*) dan polanya gampang ditebak. Jangan pernah dipakai untuk bikin *password*, token login, atau kunci enkripsi.
* **Bahaya *Command Injection* di `system()`:** Jangan pernah memasukkan ketikan pengguna langsung ke fungsi `system()`, karena orang lain bisa menyisipkan tanda `;` atau `&&` untuk menjalankan perintah berbahaya di komputer.

## Technical Summary

Secara internal, fungsi alokasi memori di `<stdlib.h>` mengatur area memori *heap* dengan berinteraksi langsung ke sistem operasi (lewat *system call* seperti `brk` atau `mmap`). Sementara itu, fungsi seperti `qsort()` memakai *pointer* umum (`void *`) dan *function pointer* sehingga satu fungsi yang sama bisa dipakai untuk mengurutkan array tipe data apa saja.

## Spesifications

Header `<stdlib.h>` sudah ada sejak standar awal ANSI C (C89/C90) dan terus ditambah fiturnya di C99 (seperti `atoll()`, `strtoll()`, `llabs()`), C11 (menambahkan `aligned_alloc()` dan `quick_exit()`), hingga C17 dan C23.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung fungsi dasar seperti `malloc()`, `free()`, `rand()`, `qsort()`, dan `exit()`. |
| C99 / C11 / C17 / C23 | Kompatibel | Menambahkan dukungan tipe `long long` dan `aligned_alloc()`. |
| Bahasa C++ | Kompatibel | Bisa dipakai lewat `<cstdlib>` maupun tetap memakai `<stdlib.h>`. |
| Windows, Linux, & macOS | Kompatibel | Didukung penuh oleh semua compiler C standar. |

## Reference

* cppreference.com. (n.d.). *General utilities library*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C stdlib (stdlib.h) library*. https://w3schools.com
