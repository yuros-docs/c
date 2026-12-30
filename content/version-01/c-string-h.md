---
date : 2026-12-28T22:17:00+07:00
title: C <string.h>
group: C Reference
sorts: 9
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <string.h> untuk urusan memanipulasi teks (string) seperti menyalin, menggabungkan, membandingkan, hingga mengolah blok memori di bahasa C.
---

## General

Berbeda dengan bahasa pemrograman modern yang sudah punya tipe data `String` bawaan dan bisa digabung pakai tanda `+` atau dicek sama tidaknya pakai `==`, bahasa C menyimpan teks sebagai deretan array karakter (`char`) yang wajib ditutup dengan karakter kosong (`'\0'`). Gara-gara aturan ini, kita tidak bisa menyalin atau membandingkan dua buah teks langsung pakai operator `=` atau `==`.
Untuk mempermudah urusan olah teks, bahasa C menyediakan header `<string.h>`. Di dalamnya ada paket lengkap fungsi untuk menghitung panjang huruf, menyalin teks ke array lain, menyambung kalimat, membandingkan urutan abjad, sampai mencari kata tertentu di dalam paragraf. Selain urusan teks, `<string.h>` juga punya fungsi untuk menyalin dan membersihkan blok memori mentah secara cepat (seperti `memcpy()` dan `memset()`).

## Attribute

Berikut adalah kelompok fungsi utama yang paling sering dipakai di dalam header `<string.h>`:

* **Menghitung Panjang String:**
  * `strlen(str)`: Menghitung jumlah huruf di dalam teks `str` (tidak termasuk karakter penutup `'\0'`).
* **Menyalin String:**
  * `strcpy(dest, src)`: Menyalin seluruh isi teks dari `src` ke array tujuan `dest`.
  * `strncpy(dest, src, n)`: Menyalin maksimal `n` huruf pertama dari `src` ke `dest`.
* **Menggabungkan String:**
  * `strcat(dest, src)`: Menyambungkan teks `src` ke bagian belakang teks `dest`.
  * `strncat(dest, src, n)`: Menyambungkan maksimal `n` huruf dari `src` ke belakang `dest`.
* **Membandingkan String:**
  * `strcmp(str1, str2)`: Membandingkan dua teks; hasilnya `0` kalau sama persis, negatif kalau `str1` lebih kecil urutan abjadnya, dan positif kalau lebih besar.
  * `strncmp(str1, str2, n)`: Membandingkan maksimal `n` huruf pertama dari dua teks.
* **Mencari & Memecah String:**
  * `strchr(str, c)`: Mencari posisi kemunculan pertama huruf `c` di dalam `str`.
  * `strstr(haystack, needle)`: Mencari kata atau potongan teks (`needle`) di dalam kalimat (`haystack`).
  * `strtok(str, delim)`: Memecah kalimat menjadi beberapa potongan berdasarkan tanda pemisah (`delim`).
* **Mengolah Blok Memori:**
  * `memcpy(dest, src, n)` / `memmove(dest, src, n)`: Menyalin `n` byte data memori dari `src` ke `dest` (`memmove` dipakai kalau area memorinya saling tumpang tindih).
  * `memset(ptr, value, n)`: Mengisi `n` byte blok memori dengan nilai tertentu (sering dipakai untuk mengosongkan array jadi `0`).

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk menghitung panjang teks memakai `strlen()` dan menggabungkan dua teks memakai `strcat()`.

```c
#include <stdio.h>
#include <string.h>

int main() {
    char sapaan[30] = "Halo ";
    char nama[] = "Dunia!";

    printf("Panjang awal sapaan: %zu karakter\n", strlen(sapaan));
    strcat(sapaan, nama);
    printf("Hasil penggabungan : %s\n", sapaan);
    printf("Panjang akhir      : %zu karakter\n", strlen(sapaan));
    return 0;
}
```
**Penjelasan:** Kapasitas array `sapaan` disiapkan sebesar `30` supaya muat menampung gabungan kata `"Halo "` dan `"Dunia!"` beserta karakter penutup `'\0'`.

### code snipet 2

Contoh mandiri memakai `strcmp()` untuk mengecek kecocokan username saat simulasi login sederhana.

```c
#include <stdio.h>
#include <string.h>

int main() {
    const char *username_terdaftar = "mahasiswa_c";
    const char *input_user = "mahasiswa_c";

    if (strcmp(username_terdaftar, input_user) == 0) {
        printf("Login berhasil! Username cocok.\n");
    } else {
        printf("Login gagal! Username tidak ditemukan.\n");
    }

    return 0;
}
```
**Penjelasan:** Fungsi `strcmp()` menghasilkan nilai `0` kalau urutan huruf di kedua teks benar-benar identik.

### code snipet 3

Contoh mandiri memakai `strstr()` untuk mendeteksi keberadaan kata kunci tertentu di dalam sebuah kalimat pengumuman.

```c
#include <stdio.h>
#include <string.h>

int main() {
    const char *pesan = "Pengumuman: Kuliah Algoritma pindah ke ruang Lab 2.";
    const char *kata_kunci = "Algoritma";
    char *hasil = strstr(pesan, kata_kunci);

    if (hasil != NULL) {
        printf("Kata kunci '%s' ditemukan pada bagian: \"%s\"\n", kata_kunci, hasil);
    } else {
        printf("Kata kunci tidak ditemukan.\n");
    }

    return 0;
}
```
**Penjelasan:** Kalau potongan kata ditemukan, `strstr()` mengembalikan *pointer* yang langsung menunjuk ke awal posisi kata tersebut di dalam kalimat asli.

### code snipet 4

Contoh mandiri memakai `strtok()` untuk memecah data format CSV (yang dipisahkan koma) menjadi beberapa kolom terpisah.

```c
#include <stdio.h>
#include <string.h>

int main() {
    char data_csv[] = "2026001,Budi Santoso,Teknik Informatika,3.85";
    char *token = strtok(data_csv, ",");
    int kolom = 1;

    while (token != NULL) {
        printf("Kolom %d: %s\n", kolom, token);
        token = strtok(NULL, ",");
        kolom++;
    }

    return 0;
}
```
**Penjelasan:** Pemanggilan pertama `strtok()` menerima teks sumbernya, sedangkan pemanggilan selanjutnya memakai `NULL` supaya fungsi melanjutkan pemotongan dari posisi koma terakhir.

### code snipet 5

Contoh mandiri memakai `memset()` dan `memcpy()` untuk membersihkan isi array lalu menyalin data integer secara cepat.

```c
#include <stdio.h>
#include <string.h>

int main() {
    int sumber[4] = {10, 20, 30, 40};
    int tujuan[4];

    // Bersihkan seluruh isi array tujuan jadi 0
    memset(tujuan, 0, sizeof(tujuan));
    // Salin seluruh blok byte dari sumber ke tujuan
    memcpy(tujuan, sumber, sizeof(sumber));

    printf("Isi array tujuan: %d, %d, %d, %d\n", tujuan[0], tujuan[1], tujuan[2], tujuan[3]);
    return 0;
}
```
**Penjelasan:** `memcpy()` menyalin blok memori langsung per byte, jadi prosesnya jauh lebih ngebut dibanding menyalin isi array satu per satu lewat perulangan.

## Security and Privacy

* **Waspada *Buffer Overflow* di `strcpy()` dan `strcat()`:** Kedua fungsi ini tidak mengecek seberapa besar kapasitas array tujuannya (`dest`). Kalau teks yang disalin kepanjangan, sisanya bakal meluber menimpa memori di sebelahnya (*buffer overflow*) dan bisa bikin program *crash* atau dieksploitasi. Gunakan fungsi berbatas seperti `strncpy()` atau `snprintf()`, dan pastikan ujung array selalu ditutup `'\0'`.
* **Hati-hati *Timing Attack* saat Cek Password:** Untuk mengecek data rahasia seperti token API atau *hash* password, `strcmp()` langsung berhenti begitu ketemu satu huruf yang beda. Selisih waktu respons ini kadang bisa dimanfaatkan penyerang (*timing attack*); untuk sistem keamanan tinggi, gunakan fungsi pembanding waktu konstan.
* **Hapus Data Rahasia di RAM:** Setelah selesai memproses *password* atau kunci rahasia di dalam array, bersihkan memorinya memakai `memset()` supaya jejak datanya tidak tertinggal di RAM.

## Technical Summary

Semua fungsi string di `<string.h>` bergantung penuh pada karakter penutup `'\0'` (*null terminator*) untuk tahu di mana ujung sebuah teks. Kalau sebuah array karakter lupa dikasih `'\0'`, fungsi seperti `strlen()` bakal terus membaca memori ke samping sampai ketemu angka nol secara kebetulan atau memicu *segmentation fault*. Selain itu, `memcpy()` tidak boleh dipakai kalau memori sumber dan tujuannya saling tumpang tindih (*overlapping*); gunakan `memmove()` untuk kondisi tersebut.

## Spesifications

Header `<string.h>` merupakan bagian inti pustaka standar ANSI C (C89/C90) dan terus dipertahankan di C99, C11 (menambahkan opsi fungsi berbatas aman berakhiran `_s` seperti `strcpy_s()`), C17, hingga C23 (meresmikan `strdup()` dan `strndup()` ke standar ISO C).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung seluruh fungsi dasar teks dan memori (`strcpy`, `strlen`, `memcpy`, dll). |
| C99 / C11 / C17 / C23 | Kompatibel | Mendukung penuh seluruh fungsi standar; C11 menambah opsi aman `*_s`. |
| Bahasa C++ | Kompatibel | Bisa dipakai lewat `<cstring>` maupun tetap memakai `<string.h>`. |
| Semua OS (Linux, Windows, macOS) | Kompatibel | Sudah dioptimasi di level instruksi prosesor oleh compiler modern. |

## Reference

* cppreference.com. (n.d.). *Null-terminated byte strings*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C string (string.h) library*. https://w3schools.com
