---
date :  2026-12-28T21:34:00+07:00
title: C <stdio.h>
group: C Reference
sorts: 7
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <stdio.h> untuk urusan input, output ke layar, serta pengelolaan file di bahasa C.
---
## General

Bahasa C sebenarnya tidak punya kata kunci bawaan untuk mencetak tulisan ke layar monitor maupun membaca ketikan dari keyboard. Semua urusan interaksi antara program dengan pengguna, terminal, sampai pengelolaan file di penyimpanan komputer diurus oleh fungsi-fungsi yang ada di dalam header `<stdio.h>` (*Standard Input and Output*).
Hampir semua program C pasti menyertakan `#include <stdio.h>` di baris paling atas karena di sini fungsi dasar seperti `printf()` dan `scanf()` berada. Selain komunikasi lewat terminal (*standard streams* seperti `stdin`, `stdout`, dan `stderr`), header ini juga menyediakan paket lengkap untuk membuat, membaca, menulis, mengubah nama, hingga menghapus file di komputer.

## Attribute

Berikut adalah fungsi, tipe data, dan makro utama yang paling sering dipakai di dalam header `<stdio.h>`:

* **Fungsi Input & Output Terminal:**
  * `printf()` / `snprintf()`: Menampilkan teks berformat ke layar (`stdout`) atau menyusunnya ke dalam variabel teks secara aman.
  * `scanf()`: Membaca input terformat dari keyboard (`stdin`).
  * `fgets()`: Membaca satu baris teks secara aman dari keyboard atau file dengan batas panjang karakter.
  * `puts()` / `putchar()` / `getchar()`: Mencetak atau membaca satu baris teks dan satu karakter tunggal.
* **Fungsi Pengelolaan File:**
  * `fopen()` / `fclose()`: Membuka atau membuat file dengan mode tertentu (`"r"` baca, `"w"` tulis, `"a"` tambah), lalu menutupnya setelah selesai.
  * `fprintf()` / `fscanf()`: Menulis dan membaca data berformat ke/dari dalam file.
  * `fread()` / `fwrite()`: Membaca dan menulis blok data biner dari/ke file.
  * `fseek()` / `ftell()` / `rewind()`: Mengatur dan mengecek posisi kursor pembacaan di dalam file.
  * `remove()` / `rename()`: Menghapus atau mengganti nama file di penyimpanan.
* **Tipe Data & Makro Utama:**
  * `FILE`: Struktur objek yang menyimpan informasi aliran (*stream*) file yang sedang dibuka.
  * `EOF` (*End of File*): Konstanta angka negatif (umumnya `-1`) sebagai penanda pembacaan file sudah sampai ujung atau gagal.
  * `stdin`, `stdout`, `stderr`: *Pointer* aliran standar untuk input keyboard, output layar, dan pesan error.

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk menampilkan pertanyaan ke layar dengan `printf()` dan membaca input angka dari pengguna dengan `scanf()`.

```c
#include <stdio.h>

int main() {
    int umur;

    printf("Masukkan umur kamu: ");
    scanf("%d", &umur);
    printf("Umur kamu sekarang adalah %d tahun.\n", umur);
    return 0;
}
```
**Penjelasan:** Tanda `&` pada `scanf()` bertugas mengirimkan alamat memori variabel `umur` supaya angka yang diketik pengguna bisa langsung disimpan ke sana.

### code snipet 2

Contoh mandiri memakai `fgets()` untuk membaca nama lengkap yang mengandung spasi secara aman tanpa takut melebihi kapasitas array.

```c
#include <stdio.h>

int main() {
    char nama_lengkap[50];

    printf("Masukkan nama lengkap: ");
    if (fgets(nama_lengkap, sizeof(nama_lengkap), stdin) != NULL) {
        printf("Halo, selamat datang %s", nama_lengkap);
    }

    return 0;
}
```
**Penjelasan:** Berbeda dengan `scanf("%s")` yang langsung berhenti kalau ketemu spasi, `fgets()` membaca seluruh baris sampai tombol Enter ditekan sekaligus membatasi jumlah hurufnya sesuai ukuran `nama_lengkap`.

### code snipet 3

Contoh mandiri untuk mencatat data transaksi ke dalam file teks memakai `fopen()`, `fprintf()`, dan `fclose()`.

```c
#include <stdio.h>

int main() {
    FILE *fptr = fopen("catatan_transaksi.txt", "w");

    if (fptr == NULL) {
        perror("Gagal membuat file");
        return 1;
    }

    fprintf(fptr, "Tanggal: 28-12-2026\n");
    fprintf(fptr, "Item: Buku Algoritma | Harga: Rp85000\n");
    fclose(fptr);

    printf("Data transaksi berhasil disimpan ke file.\n");
    return 0;
}
```
**Penjelasan:** Mode `"w"` akan membuat file baru (atau menimpa isi lama jika file sudah ada), lalu `fclose()` memastikan semua data benar-benar tersimpan ke penyimpanan sebelum file ditutup.

### code snipet 4

Contoh mandiri untuk membaca isi file teks baris demi baris memakai mode `"r"` dan perulangan `fgets()`.

```c
#include <stdio.h>

int main() {
    FILE *fptr = fopen("catatan_transaksi.txt", "r");
    char baris[100];

    if (fptr == NULL) {
        perror("File tidak ditemukan");
        return 1;
    }

    printf("Isi file catatan:\n");
    while (fgets(baris, sizeof(baris), fptr) != NULL) {
        printf("%s", baris);
    }

    fclose(fptr);
    return 0;
}
```
**Penjelasan:** Perulangan `while` terus membaca baris demi baris dari `fptr` sampai menyentuh akhir file (`EOF`), yang membuat `fgets()` mengembalikan nilai `NULL`.

### code snipet 5

Contoh mandiri memakai `snprintf()` untuk menggabungkan beberapa variabel menjadi satu kalimat log secara aman di dalam array.

```c
#include <stdio.h>

int main() {
    char pesan_log[80];
    const char *user = "admin";
    int kode_status = 200;

    snprintf(pesan_log, sizeof(pesan_log), "[INFO] User '%s' berhasil login (Status: %d)", user, kode_status);
    printf("%s\n", pesan_log);
    return 0;
}
```
**Penjelasan:** Fungsi `snprintf()` menyusun teks ke dalam variabel `pesan_log` sambil menjaga agar panjang teks tidak melewati kapasitas maksimal array (`80` karakter).

## Security and Privacy

* **Hindari `gets()` untuk Mencegah *Buffer Overflow*:** Fungsi lama `gets()` sudah resmi dihapus sejak standar C11 karena tidak membatasi panjang ketikan pengguna, sehingga bisa menimpa memori di sebelahnya (*stack buffer overflow*). Biasakan selalu memakai `fgets()` atau `snprintf()` yang jelas batas ukurannya.
* **Waspada *Format String Vulnerability*:** Jangan pernah memasukkan variabel teks mentah dari pengguna langsung sebagai parameter pertama `printf()` (misalnya `printf(input_user);`). Kalau pengguna mengetik simbol seperti `%s` atau `%x`, program bisa membocorkan isi memori atau *crash*. Selalu tulis formatnya secara eksplisit seperti `printf("%s", input_user);`.
* **Tutup File dan Jaga Izin Akses:** Saat menulis data penting ke file lewat `fopen()`, pastikan izin akses filenya dibatasi dan selalu panggil `fclose()` begitu selesai dipakai supaya data tidak tertinggal di memori sementara.

## Technical Summary

Secara internal, `<stdio.h>` memakai sistem *buffered I/O stream*. Supaya program tidak bolak-balik memanggil sistem operasi setiap kali mencetak satu huruf (yang bikin proses jadi lambat), `<stdio.h>` menampung teks sementara di memori *buffer*, lalu mengirimkannya sekaligus saat *buffer* penuh, saat ketemu baris baru (`\n`), atau ketika `fflush()` dan `fclose()` dijalankan.

## Spesifications

Header `<stdio.h>` merupakan bagian inti pustaka standar sejak ANSI C (C89/C90). Pada revisi berikutnya ditambahkan fungsi aman seperti `snprintf()` (di C99), penghapusan fungsi `gets()`, serta mode pembuatan file eksklusif `"x"` pada `fopen()` (di C11).

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung seluruh fungsi dasar input/output dan pengelolaan file. |
| C99 / C11 / C17 / C23 | Kompatibel | Menambahkan `snprintf()`; fungsi `gets()` dihapus sejak C11. |
| Bahasa C++ | Kompatibel | Bisa dipakai lewat `<cstdio>` maupun tetap memakai `<stdio.h>`. |
| Windows, Linux, & macOS | Kompatibel | Merupakan header standar lintas platform di semua sistem operasi. |

## Reference

* cppreference.com. (n.d.). *Input/output*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C stdio (stdio.h) library*. https://w3schools.com
