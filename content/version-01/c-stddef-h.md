---
title: C <stddef.h>
group: C Reference
sorts: 5
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <stddef.h> yang menyediakan tipe data dan makro standar untuk ukuran memori serta pointer di bahasa C.
---
## General

Di bahasa C, urusan mengecek ukuran memori, menghitung jumlah elemen array, sampai mengukur jarak antar alamat *pointer* adalah hal yang sering kita temui. Masalahnya, ukuran tipe data bawaan seperti `int` atau `long` kadang berbeda tergantung sistem operasi dan prosesor yang dipakai (misalnya antara perangkat 32-bit dan 64-bit).
Header `<stddef.h>` (*Standard Definitions*) hadir untuk menjembatani perbedaan ini dengan menyediakan tipe data dan makro standar yang otomatis menyesuaikan arsitektur komputer. Dengan memakai tipe seperti `size_t` untuk ukuran objek atau konstanta `NULL` untuk menandai *pointer* kosong dari `<stddef.h>`, kode program kita jadi lebih konsisten, aman, dan tidak gampang error saat dijalankan di perangkat lain.

## Attribute

Berikut adalah tipe data dan makro utama yang tersedia di dalam header `<stddef.h>`:

* **`size_t`**: Tipe data bilangan bulat positif (*unsigned integer*) yang dipakai untuk menyimpan ukuran suatu objek dalam satuan byte. Tipe ini adalah hasil kembalian standar dari operator `sizeof()`.
* **`ptrdiff_t`**: Tipe data bilangan bulat bertanda (*signed integer*) untuk menyimpan hasil pengurangan antara dua *pointer* yang berada di dalam array yang sama.
* **`wchar_t`**: Tipe data bilangan bulat yang kapasitasnya cukup besar untuk menampung karakter lebar (*wide character*), seperti simbol khusus atau karakter non-Latin.
* **`max_align_t`**: Tipe data (mulai standar C11) yang punya aturan perataan memori (*alignment*) paling ketat di antara semua tipe dasar lainnya.
* **`NULL`**: Makro konstanta yang menandakan *null pointer* (pointer kosong yang belum menunjuk ke alamat memori mana pun).
* **`offsetof(type, member)`**: Makro fungsi untuk mengecek jarak (*offset*) dalam satuan byte dari awal sebuah `struct` sampai ke posisi anggota (*member*) tertentu di dalamnya.

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk menghitung jumlah elemen array memakai `size_t` dan mengecek pointer kosong dengan `NULL`.

```c
#include <stdio.h>
#include <stddef.h>

int main() {
    int angka[] = {10, 20, 30, 40, 50};
    size_t jumlah_elemen = sizeof(angka) / sizeof(angka[0]);
    int *ptr = NULL;

    printf("Jumlah elemen array: %zu\n", jumlah_elemen);
    if (ptr == NULL) {
        printf("Pointer masih kosong (NULL) dan aman sebelum dipakai.\n");
    }

    return 0;
}

```
**Penjelasan:** Tipe `size_t` dicetak memakai format `%zu`, sedangkan `NULL` memastikan pointer punya nilai awal yang jelas sebelum diarahkan ke data tertentu.

### code snipet 2

Contoh mandiri memakai `ptrdiff_t` untuk menghitung selisih indeks atau jarak posisi antara dua *pointer* di dalam array.

```c
#include <stdio.h>
#include <stddef.h>

int main() {
    int nilai[] = {70, 75, 80, 85, 90, 95};
    int *ptr_awal = &nilai[1];  // menunjuk ke angka 75
    int *ptr_akhir = &nilai[5]; // menunjuk ke angka 95

    ptrdiff_t jarak_elemen = ptr_akhir - ptr_awal;
    printf("Jarak antara kedua elemen adalah %td posisi.\n", jarak_elemen);
    return 0;
}

```
**Penjelasan:** Pengurangan dua *pointer* menghasilkan nilai bertipe `ptrdiff_t` (dicetak dengan `%td`) yang menunjukkan selisih jumlah elemen di antara keduanya, bukan selisih byte.

### code snipet 3

Contoh mandiri memakai makro `offsetof()` untuk melihat tata letak memori dan jarak byte tiap variabel di dalam sebuah `struct`.

```c
#include <stdio.h>
#include <stddef.h>

struct Mahasiswa {
    char kode_kelas;
    int nim;
    double ipk;
};

int main() {
    printf("Offset kode_kelas  : %zu byte\n", offsetof(struct Mahasiswa, kode_kelas));
    printf("Offset nim         : %zu byte\n", offsetof(struct Mahasiswa, nim));
    printf("Offset ipk         : %zu byte\n", offsetof(struct Mahasiswa, ipk));
    printf("Total ukuran struct: %zu byte\n", sizeof(struct Mahasiswa));
    return 0;
}
```
**Penjelasan:** Makro `offsetof()` membantu kita melihat posisi asli tiap variabel di dalam memori, termasuk adanya celah perataan (*padding*) yang ditambahkan compiler.

### code snipet 4

Contoh mandiri memakai `size_t` sebagai penghitung perulangan saat membaca isi array agar tidak muncul peringatan perbandingan tipe *signed* dan *unsigned*.

```c
#include <stdio.h>
#include <stddef.h>

void cetak_daftar(const int data[], size_t panjang) {
    for (size_t i = 0; i < panjang; i++) {
        printf("Indeks [%zu] = %d\n", i, data[i]);
    }
}

int main() {
    int stok_gudang[] = {12, 45, 8, 30};
    size_t total = sizeof(stok_gudang) / sizeof(stok_gudang[0]);

    cetak_daftar(stok_gudang, total);
    return 0;
}

```
**Penjelasan:** Memakai `size_t` untuk indeks perulangan adalah kebiasaan baik di bahasa C karena ukurannya selalu sanggup menampung kapasitas indeks memori maksimal.

### code snipet 5

Contoh mandiri memakai `wchar_t` untuk menyimpan karakter simbol khusus (*wide character*) beserta pengecekan ukuran memorinya.

```c
#include <stdio.h>
#include <stddef.h>

int main() {
    wchar_t simbol_mata_uang = L'€';
    printf("Ukuran tipe wchar_t di sistem ini: %zu byte\n", sizeof(wchar_t));
    printf("Kode integer karakter: %d\n", (int)simbol_mata_uang);
    return 0;
}
```
**Penjelasan:** Tipe `wchar_t` sanggup menampung karakter yang kode angkanya lebih besar daripada kapasitas 1 byte milik `char` biasa.

## Security and Privacy

* **Mencegah *Null Pointer Dereference*:** Mengisi nilai awal pointer dengan `NULL` dan selalu mengecek `if (ptr != NULL)` sebelum membaca isinya bisa mencegah *segmentation fault* atau program *crash* mendadak.
* **Ukuran Memori yang Lebih Aman:** Memakai `size_t` (yang nilainya tidak pernah minus) untuk mengatur panjang array atau alokasi memori membantu mencegah kesalahan perhitungan ukuran maupun pemotongan nilai (*truncation*) saat program berjalan di sistem 64-bit.

## Technical Summary

Header `<stddef.h>` tidak menyimpan fungsi pustaka yang perlu dikompilasi terpisah, melainkan murni berisi definisi `typedef` dan makro praprosesor. Header standar lain seperti `<stdio.h>`, `<stdlib.h>`, dan `<string.h>` sebenarnya juga ikut memanggil definisi `size_t` dan `NULL` dari header ini. Selain itu, `<stddef.h>` wajib tersedia bahkan di lingkungan *freestanding* (seperti pembuatan sistem operasi atau *embedded system*).

## Spesifications

Header `<stddef.h>` sudah ada sejak standar awal ANSI C (C89/C90) dengan isi `size_t`, `ptrdiff_t`, `wchar_t`, `NULL`, dan `offsetof`. Pada standar C11, ditambahkan tipe `max_align_t` untuk mengatur perataan memori (*memory alignment*) di perangkat modern.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung `size_t`, `ptrdiff_t`, `wchar_t`, `NULL`, dan `offsetof`. |
| C99 / C11 / C17 / C23 | Kompatibel | Mendukung penuh seluruh definisi termasuk `max_align_t` (mulai C11). |
| Bahasa C++ | Kompatibel | Bisa dipakai di C++ lewat `<cstddef>` maupun `<stddef.h>`. |
| Embedded / Freestanding C | Kompatibel | Wajib tersedia di semua compiler C meskipun tanpa pustaka OS lengkap. |

## Reference

* cppreference.com. (n.d.). *Common definitions*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C stddef (stddef.h) library*. https://w3schools.com
