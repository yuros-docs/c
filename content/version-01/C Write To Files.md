---
date: 2026-12-29 10:54:00 +0700
title: C Write to file
group: C
sorts: 1
terms: programing
owner: Salsabiila Khulaida
description: terjemahan menulis File didalam Bahasa C
---

## General
**Menulis File didalam Bahasa C**  
Mode `w` berarti file dibuka untuk menulis. Untuk mengisi file, pakai `fprintf()` dengan pointer file (`fptr`) dan teks yang ingin ditulis:
```C
FILE *fptr;
fptr = fopen("filename.txt", "w");   // buka dalam mode tulis
fprintf(fptr, "Some text");          // tulis teks ke file
fclose(fptr);                        // tutup file
```
Setelah file berhasil dibuat, program dapat menuliskan informasi ke dalam file menggunakan fungsi `fprintf()`.  
  
Fungsi ini bekerja dengan prinsip yang mirip seperti  `printf()`, tetapi output-nya diarahkan ke file melalui pointer file.
```C
fprintf(fptr, "Hello World!");
```
Hasilnya, saat file dibuka di komputer, isinya `"Hello World!"`, bukan `"Some text"`.  

**Menambah isi file (append)**     
  
Jika ingin menambahkan informasi tanpa menghapus isi file sebelumnya, gunakan mode "a".  

```C
FILE *fptr;
fptr = fopen("filename.txt", "a");   // buka dalam mode append
fprintf(fptr, "\nHi everybody!");    // tambah teks di akhir
fclose(fptr);
```
Catatan: Sama seperti w, mode a juga membuat file baru jika file belum ada.
   
## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| Membuat menulis File didalam Bahasa C |
|fungsi| `FILE *fptr`, `filename`, `fopen()`, `fprintf()` |
## Example

###  code snipet 1  
**Menulis Pesan Pertama ke File `W`**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("pesan.txt", "w");

    fprintf(fptr, "Halo! Ini tulisan pertamaku di dalam file.\n");

    fclose(fptr);
    printf("Berhasil menulis ke pesan.txt!\n");
    return 0;
}
```

**Output**

```text
pesan.txt: Halo! Ini tulisan pertamaku di dalam file.
```
###  code snipet 2
**Buku harian dengan append**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("harian.txt", "a");
    if (fptr == NULL) {
        return 1;
    }
    fprintf(fptr, "Senin: panen jagung\n");
    fprintf(fptr, "Selasa: jual jagung\n");
    fclose(fptr);
    return 0;
}
```

**Output**

```text
Senin: panen jagung
Selasa: jual jagung
```
###  code snipet 3
**Menyimpan Hasil Perhitungan Belanja ke File Struk**   

```C
#include <stdio.h>

int main() {
    int harga_buku = 5000;
    int jumlah = 3;
    int total = harga_buku * jumlah;

    FILE *fptr = fopen("struk.txt", "w");

    fprintf(fptr, "=== STRUK BELANJA ===\n");
    fprintf(fptr, "Buku Tulis : %d x Rp%d\n", jumlah, harga_buku);
    fprintf(fptr, "Total Bayar: Rp%d\n", total);

    fclose(fptr);
    printf("Struk berhasil disimpan ke struk.txt!\n");
    return 0;
}
```

**Output**

```text
=== STRUK BELANJA ===
Buku Tulis : 3 x Rp5000
Total Bayar: Rp15000
```
###  code snipet 4
**Menyimpan Nama & Umur dari Input Keyboard `scanf`**   

```C
#include <stdio.h>

int main() {
    char nama[50];
    int umur;

    printf("Masukkan nama (1 kata): ");
    scanf("%49s", nama);
    printf("Masukkan umur: ");
    scanf("%d", &umur);

    FILE *fptr = fopen("profil.txt", "w");
    fprintf(fptr, "Nama: %s\nUmur: %d tahun\n", nama, umur);
    fclose(fptr);

    printf("Data berhasil disimpan ke profil.txt!\n");
    return 0;
}
```

**Output**

```text
Masukkan nama (1 kata): Salsabiila
Masukkan umur: 19
Data berhasil disimpan ke profil.txt!
```
###  code snipet 5
**Nota belanja warung**   

```C
#include <stdio.h>

int main() {
    const char *barang[3] = { "Beras", "Gula", "Telur" };
    int harga[3] = { 12000, 14000, 2500 };
    int total = 0;

    FILE *fptr = fopen("nota.txt", "w");
    if (fptr == NULL) {
        return 1;
    }

    for (int i = 0; i < 3; i++) {
        fprintf(fptr, "%s Rp%d\n", barang[i], harga[i]);
        total += harga[i];
    }
    fprintf(fptr, "Total Rp%d\n", total);

    fclose(fptr);
    return 0;
}
```

**Output**

```text
Beras Rp12000
Gula Rp14000
Telur Rp2500
Total Rp28500
```
## Security and Privacy
biodata yang bersifat rahasia yang ditulis `fprintf` tersimpan sebagai file teks biasa, tanpa enkripsi. Siapa pun yang bisa membuka folder itu bisa membacanya. Standar CWE memasukkan penyimpanan informasi sensitif sebagai teks biasa dalam daftar kelemahan (CWE-312).    

File baru dibuat dengan izin yang ditentukan implementasi sistem dan, di POSIX, dipengaruhi umask . File berisi data pribadi sebaiknya tidak terbaca pengguna lain.
## Technical Summary
- Header: `<stdio.h>` dibutuhkan untuk output menggunakan fungsi `printf`
- Fungsi: `FILE *fptr`, `filename`, `fopen()`, `fclose()`, `fprintf(f, "%s", input)`, `fclose()/fflush()`  


## Spesifications
- Bahasa : C
- Format penulisan: Sama dengan printf: %d, %f, %s, \n
- Input/Output: Teks tetap di kode, atau data dari scanf/fgets. lalu outputnya File teks di penyimpanan

## Compability

| Kategori | Keterangan |
|---|---|
| Sinkronisasi ke disk | untuk data penting, fflush lalu fsync (POSIX) menjamin data benar-benar sampai ke penyimpanan. Contoh pemakaiannya ada di panduan file I/O, dan fsync bukan bagian standar C. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |
| Penulisan Path | Windows memakai dua backslash ("C:\\folder\\file.txt"), Linux dan macOS memakai garis miring. |

## Reference

- W3Schools. (n.d.). *C Write To Files*. Retrieved December 29, 2026, from https://www.w3schools.com/c/c_files_write.php
