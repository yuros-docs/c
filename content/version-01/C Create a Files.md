---
date: 2026-12-29 10:20:00+07:00
title: C Create a file
group: C
sorts: 1
terms: programing
owner: Salsabiila Khulaida
description: terjemahan membuat File dalam Bahasa C
---

## General
**Pengelolaan File dalam Bahasa C**  
Dalam pemrograman C, anda dapat membuat, membuka, membaca, dan menulis file dengan mendeklarasikan pointer bertipe `FILE`, lalu memakai fungsi `fopen()`:
```C
FILE *fptr;
fptr = fopen(filename, mode);
```
`FILE` pada dasarnya adalah sebuah tipe data, dalam membuatnya perlu membuat variabel pointer untuk bekerja dengannya (`fptr`). Untuk saat ini, detail baris ini belum penting. Anggap saja sebagai bagian yang wajib ada saat bekerja dengan file.  

| Parameter | Keterangan |
|---|---|
|`filename`| Nama file yang ingin dibuka (atau dibuat), misalnya `filename.txt` |
|`mode`| Huruf dalam tanda kutip ganda, misalnya `"w"`, yang menyatakan tujuan: `w` menulis ke file, `a` menambah data di akhir file, `r` membaca file |

**Membuat file**  
Untuk membuat file, pakai mode `w` di `fopen()`. Mode `w` dipakai untuk menulis, dan jika file belum ada, C akan membuatnya:
```C
FILE *fptr;
fptr = fopen("filename.txt", "w");  // membuat file
fclose(fptr);                       // menutup file
```
Catatan: kalau lo tidak menyebut folder, file dibuat di folder tempat program dijalankan (biasanya sama dengan folder file C lo).  
  
Tips: untuk membuat file di folder tertentu, tulis path absolut. Ingat, gunakan dua backslash untuk menghasilkan satu backslash (`\`), seperti pada karakter khusus string.
```C
fptr = fopen("C:\\directoryname\\filename.txt", "w");
```  
  
**Menutup file**  
  
`fclose()` pada contoh di atas menutup file setelah selesai dipakai. Ini praktik yang baik karena:  
- Perubahan tersimpan dengan benar.
- Program lain dapat memakai file tersebut (jika diperlukan). 
- Memori yang tidak terpakai dibersihkan.  

## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| Membuat file dalam bahasa C|
|fungsi| `FILE *fptr`, `filename`, `fopen()`, `fclose()` |  


## Example

###  code snipet 1  
**Membuat file kosong**   

```C
#include <stdio.h>

int main() {
    FILE *fptr;
    fptr = fopen("catatan.txt", "w");
    fclose(fptr);
    return 0;
}
```

**Output**

```text
`catatan.txt` dengan ukuran 0 byte karena file masih kosong
```
###  code snipet 2
**Membuat file dengan pengecekan gagal**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("catatan.txt", "w");

    if (fptr == NULL) {
        printf("Gagal membuat file.\n");
        return 1;
    }

    printf("File berhasil dibuat.\n");
    fclose(fptr);
    return 0;
}
```

**Output**

```text
File berhasil dibuat
```
###  code snipet 3
**Membuat File Catatan Harian Singkat**   

```C
#include <stdio.h>

int main() {
    FILE *fptr;
    fptr = fopen("catatan.txt", "w");

    fprintf(fptr, "Halo! Ini adalah file catatan pertamaku dari bahasa C.\n");

    fclose(fptr);
    printf("File catatan.txt berhasil dibuat dan diisi!\n");
    return 0;
}
```

**Output**

```text
Di dalam file `catatan.txt` tertulis: `Halo! Ini adalah file catatan pertamaku dari bahasa C.`
```
###  code snipet 4
**Daftar belanja dengan loop**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("belanja.txt", "w");
    if (fptr == NULL) {
        return 1;
    }

    for (int i = 1; i <= 3; i++) {
        fprintf(fptr, "%d. Barang\n", i);
    }

    fclose(fptr);
    return 0;
}
```

**Output**

```text
1. Barang
2. Barang
3. Barang
```
###  code snipet 5
**Membuat File Biodata Siswa**   

```C
#include <stdio.h>

int main() {
    FILE *fptr;
    fptr = fopen("biodata.txt", "w");

    fprintf(fptr, "=== BIODATA SISWA ===\n");
    fprintf(fptr, "Nama  : Budi\n");
    fprintf(fptr, "Kelas : 7 SMP\n");
    fprintf(fptr, "Hobi  : Belajar Komputer\n");

    fclose(fptr);
    printf("File biodata.txt selesai dibuat!\n");
    return 0;
}
```

**Output**

```text
=== BIODATA SISWA ===
Nama  : Budi
Kelas : 7 SMP
Hobi  : Belajar Komputer
```
## Security and Privacy
`Izin akses file tidak bisa diatur lewat fopen()` : `fopen()` tidak menyediakan cara menentukan izin akses file yang dibuat. Jika file baru dibuat, izinnya ditentukan oleh implementasi sistem. Di sistem POSIX (Linux, macOS), izin dipengaruhi nilai umask().   


## Technical Summary
- Header: `<stdio.h>` dibutuhkan untuk output menggunakan fungsi `printf`
- Fungsi: `FILE *fptr`, `filename`, `fopen()`, `fclose()`, `w` (tulis, timpa), `a` (tambah), `r` (baca)


## Spesifications
- Bahasa : C
- Lokasi file: Folder tempat program dijalankan, kecuali path disebut.
- Nilai gagal: `fopen()` mengembalikan NULL.

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |
| Penulisan Path | di Windows, backslash ditulis dua kali ("C:\\folder\\file.txt"), sedangkan Linux dan macOS memakai garis miring biasa. |

## Reference

- W3Schools. (n.d.). *C Files*. Retrieved December 29, 2026, from https://www.w3schools.com/c/c_files.php

