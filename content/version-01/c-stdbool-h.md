---
title: C <stdbool.h>
group: C Reference
sorts: 4
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <stdbool.h> untuk memakai tipe data logika boolean (true dan false) di bahasa C.
---
## General

Di bahasa C versi lama (ANSI C / C89), belum ada tipe data khusus untuk menyimpan nilai logika benar atau salah (*boolean*). Dulu, programmer harus memakai tipe `int` dengan angka `1` untuk kondisi benar dan `0` untuk kondisi salah, atau bikin definisi konstanta sendiri secara manual.
Supaya kode program lebih gampang dibaca dan mirip dengan bahasa pemrograman modern lainnya, standar C99 akhirnya mengenalkan header `<stdbool.h>`. Di dalamnya sudah tersedia tipe `bool` beserta dua nilai konstanta standar yaitu `true` (bernilai `1`) dan `false` (bernilai `0`). Dengan memakai `<stdbool.h>`, penulisan logika percabangan seperti `if`, perulangan `while`, maupun status pengecekan di dalam program jadi jauh lebih jelas maksudnya.

## Attribute

Isi dari header `<stdbool.h>` sangat ringkas dan cuma terdiri dari empat makro utama:

* **`bool`**: Makro yang merujuk ke tipe data bawaan C yaitu `_Bool`, dipakai untuk membuat variabel yang khusus menyimpan nilai logika.
* **`true`**: Makro konstanta bilangan bulat yang bernilai `1` (menandakan kondisi benar).
* **`false`**: Makro konstanta bilangan bulat yang bernilai `0` (menandakan kondisi salah).
* **`__bool_true_false_are_defined`**: Makro penanda yang bernilai `1`, dipakai untuk mengecek lewat praprosesor apakah definisi *boolean* standar sudah aktif di dalam kode.

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk membuat variabel bertipe `bool` dan mencetak nilainya ke layar.

```c
#include <stdio.h>
#include <stdbool.h>

int main() {
    bool isProgrammingFun = true;
    bool isFishTasty = false;

    printf("Apakah ngoding itu seru? %d\n", isProgrammingFun);
    printf("Apakah ikan itu enak? %d\n", isFishTasty);
    return 0;
}
```
**Penjelasan:** Di bahasa C, variabel `bool` dicetak memakai format `%d` yang akan memunculkan angka `1` untuk `true` dan `0` untuk `false`.

### code snipet 2

Contoh mandiri untuk mengecek status kelulusan mahasiswa berdasarkan nilai ujian memakai variabel *boolean*.

```c
#include <stdio.h>
#include <stdbool.h>

int main() {
    int nilai_ujian = 82;
    bool status_lulus = (nilai_ujian >= 75);

    if (status_lulus) {
        printf("Selamat! Mahasiswa dinyatakan LULUS.\n");
    } else {
        printf("Maaf, mahasiswa harus ikut ujian ulang.\n");
    }

    return 0;
}
```
**Penjelasan:** Hasil perbandingan `nilai_ujian >= 75` langsung menghasilkan nilai logika `true` yang otomatis tersimpan di dalam variabel `status_lulus`.

### code snipet 3

Contoh mandiri untuk membuat fungsi pencarian data di dalam array yang mengembalikan nilai `true` kalau ketemu dan `false` kalau tidak ada.

```c
#include <stdio.h>
#include <stdbool.h>

bool cari_angka(int data[], int ukuran, int target) {
    for (int i = 0; i < ukuran; i++) {
        if (data[i] == target) {
            return true;
        }
    }
    return false;
}

int main() {
    int nomor_antrean[] = {101, 104, 108, 112, 115};
    int target = 108;

    if (cari_angka(nomor_antrean, 5, target)) {
        printf("Nomor antrean %d ditemukan di daftar.\n", target);
    } else {
        printf("Nomor antrean %d tidak terdaftar.\n", target);
    }

    return 0;
}

```
**Penjelasan:** Memakai tipe kembalian `bool` pada fungsi `cari_angka()` bikin alur program lebih enak dibaca daripada harus memakai kode angka seperti `-1` atau `1`.

### code snipet 4

Contoh mandiri memakai variabel *boolean* sebagai penanda (*flag*) untuk mengatur kapan perulangan `while` harus berhenti.

```c
#include <stdio.h>
#include <stdbool.h>

int main() {
    int percobaan = 1;
    bool koneksi_berhasil = false;

    while (!koneksi_berhasil && percobaan <= 3) {
        printf("Mencoba sambung ke server (Percobaan ke-%d)...\n", percobaan);
        if (percobaan == 2) {
            koneksi_berhasil = true;
        }
        percobaan++;
    }

    if (koneksi_berhasil) {
        printf("Koneksi ke server sukses!\n");
    }

    return 0;
}
```
**Penjelasan:** Perulangan terus berjalan selama `!koneksi_berhasil` masih bernilai benar, lalu langsung berhenti begitu status *flag* berubah jadi `true`.

### code snipet 5

Contoh mandiri untuk mengubah nilai *boolean* menjadi teks `"Aktif"` atau `"Nonaktif"` memakai operator *ternary*.

```c
#include <stdio.h>
#include <stdbool.h>

int main() {
    bool akun_terverifikasi = true;
    bool langganan_aktif = false;

    printf("Status Verifikasi : %s\n", akun_terverifikasi ? "Aktif" : "Nonaktif");
    printf("Status Langganan  : %s\n", langganan_aktif ? "Aktif" : "Nonaktif");
    return 0;
}
```

**Penjelasan:** Karena `printf` di bahasa C tidak punya format khusus untuk mencetak kata `"true"` atau `"false"`, operator *ternary* dipakai supaya teks yang tampil lebih ramah dibaca pengguna.

## Security and Privacy

* **Mengurangi Kesalahan Logika Pengecekan Akses:** Header `<stdbool.h>` memang tidak langsung mengurus data rahasia, tapi tipe `bool` sangat membantu menjaga kejelasan logika program—misalnya saat mengecek status login (`bool is_logged_in = false;`). Pada tipe `_Bool`/`bool`, angka apa pun selain nol yang masuk akan otomatis diubah menjadi `1` (`true`), sehingga mengurangi risiko *bug* akibat nilai angka tak terduga saat validasi hak akses.

## Technical Summary

Secara internal, tipe `_Bool` yang dirujuk oleh makro `bool` memakan kapasitas memori sebesar 1 byte (8 bit). Ketika angka selain nol (seperti `5` atau `-10`) dimasukkan ke variabel bertipe `bool`, compiler C otomatis mengubahnya menjadi `1`, sedangkan angka `0` tetap menjadi `0`. Ini jauh lebih rapi dibandingkan membuat `typedef int bool;` sendiri yang masih membolehkan variabel menyimpan angka selain `0` dan `1`.

## Spesifications

Header `<stdbool.h>` pertama kali dikenalkan di standar C99 (ISO/IEC 9899:1999) dan terus dipakai di C11 serta C17. Mulai standar C23, kata `bool`, `true`, dan `false` sudah resmi jadi kata kunci bawaan bahasa C tanpa perlu menyertakan `<stdbool.h>`, walau header ini tetap dipertahankan agar kode-kode lama tetap bisa jalan.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Tidak Kompatibel | Belum mengenal tipe `_Bool` maupun header `<stdbool.h>`. |
| C99 / C11 / C17 | Kompatibel | Didukung penuh sebagai bagian resmi pustaka standar C. |
| C23 | Kompatibel | `bool`, `true`, dan `false` sudah jadi kata kunci bawaan bahasa. |
| Bahasa C++ | Kompatibel | C++ sudah punya tipe `bool` bawaan, tapi tetap menerima `<stdbool.h>` / `<cstdbool>`. |

## Reference

* cppreference.com. (n.d.). *Boolean type*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C stdbool (stdbool.h) library*. https://w3schools.com
