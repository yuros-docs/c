---
date: 2026-12-29 T02:00:00+07:00
title: C Write to file
group: C
sorts: 1
terms: programing
owner: Salsabiila Khulaida
description: terjemahan membaca File didalam Bahasa C
---

## General
**Membaca data pada File didalam Bahasa C**  
Pada bab sebelumnya kita menulis ke file dengan mode w dan a. Untuk membaca, pakai mode r:
```C
FILE *fptr;
fptr = fopen("filename.txt", "r");   // buka dalam mode baca
```
Membaca file di C butuh beberapa langkah. Pertama, buat string yang cukup besar untuk menampung satu baris teks dari file, misalnya hingga 100 karakter:
```C
char myString[100];
```
Lalu pakai fgets() untuk membaca isi file. Fungsi ini menerima tiga parameter:
```C
char myString[100];
```
1. Parameter pertama: tempat menyimpan isi yang dibaca, yaitu array myString.
2. Parameter kedua: jumlah data maksimum yang dibaca, yang harus sama dengan ukuran myString (100).
3. Parameter ketiga: pointer file yang dipakai untuk membaca (fptr).

Setelah itu, cetak string tersebut untuk menampilkan isi file:
```C
FILE *fptr;
fptr = fopen("filename.txt", "r");
char myString[100];
fgets(myString, 100, fptr);
printf("%s", myString);
fclose(fptr);
```

Catatan: fgets() hanya membaca baris pertama. Pada contoh ini filename.txt berisi dua baris teks. Untuk membaca semua baris, pakai loop while:
```C
FILE *fptr;
fptr = fopen("filename.txt", "r");
char myString[100];
while (fgets(myString, 100, fptr)) {
    printf("%s", myString);
}
fclose(fptr);
```

Loop membaca satu baris setiap putaran. Saat tidak ada baris lagi, fgets() mengembalikan NULL (tidak ada nilai), dan loop berhenti.

**Praktik yang baik**     
  
Jika lo membuka file untuk dibaca padahal file itu tidak ada, fopen() mengembalikan NULL.

Tips: periksa NULL dengan if, dan tampilkan pesan jika file tidak ada:

```C
FILE *fptr;
fptr = fopen("loremipsum.txt", "r");

if (fptr == NULL) {
    printf("Not able to open the file.");
} else {
    fclose(fptr);   // hanya tutup jika file berhasil dibuka
}
```

Dengan prinsip ini, contoh "membaca file" di atas bisa dibuat lebih andal. Jika file ada, baca dan cetak isinya. Jika tidak ada, tampilkan pesan:
```C
FILE *fptr;
fptr = fopen("filename.txt", "r");
char myString[100];

if (fptr != NULL) {
    while (fgets(myString, 100, fptr)) {
        printf("%s", myString);
    }
    fclose(fptr);
} else {
    printf("Not able to open the file.");
}
```  
Catatan: tutup file dengan fclose() hanya jika file berhasil dibuka. Ketika fopen() mengembalikan NULL, tidak ada file yang perlu ditutup, dan fclose(NULL) dapat membuat program crash.

## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| Membaca data pada File didalam Bahasa C |
|fungsi| `FILE *fptr`, `filename`, `fopen()`, `fprintf()`, `fgets()`,  |
## Example

###  code snipet 1  
**Membaca baris pertama**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("harian.txt", "r");
    char baris[100];

    if (fptr == NULL) {
        return 1;
    }

    fgets(baris, 100, fptr);
    printf("%s", baris);

    fclose(fptr);
    return 0;
}
```

**Output**

```text
Senin: Panen jagung
```
###  code snipet 2
**Membaca seluruh isi file**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("harian.txt", "r");
    char baris[100];

    if (fptr == NULL) {
        return 1;
    }

    while (fgets(baris, 100, fptr)) {
        printf("%s", baris);
    }

    fclose(fptr);
    return 0;
}
```

**Output**

```text
Senin: panen jagung
Selasa: jual jagung
Rabu: perbaiki pagar
```
###  code snipet 3
**Pengecekan file ada atau tidak**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("tidakada.txt", "r");
    char baris[100];

    if (fptr != NULL) {
        while (fgets(baris, 100, fptr)) {
            printf("%s", baris);
        }
        fclose(fptr);
    } else {
        printf("Not able to open the file.\n");
    }
    return 0;
}
```

**Output**

```text
Not able to open the file.
```
###  code snipet 4
**Menghitung jumlah baris**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("harian.txt", "r");
    char baris[100];
    int jumlah = 0;

    if (fptr == NULL) {
        printf("File tidak ditemukan.\n");
        return 1;
    }

    while (fgets(baris, 100, fptr)) {
        jumlah++;
    }
    fclose(fptr);

    printf("Jumlah baris: %d\n", jumlah);
    return 0;
}
```

**Output**

```text
Jumlah baris: 3
```
###  code snipet 5
**Menghitung rata-rata nilai dari file**   

```C
#include <stdio.h>

int main() {
    FILE *fptr = fopen("nilai.txt", "r");
    int x, total = 0, banyak = 0;

    if (fptr == NULL) {
        printf("File tidak ditemukan.\n");
        return 1;
    }

    while (fscanf(fptr, "%d", &x) == 1) {
        total += x;
        banyak++;
    }
    fclose(fptr);

    if (banyak > 0) {
        printf("Total: %d\n", total);
        printf("Rata-rata: %.1f\n", (double)total / banyak);
    }
    return 0;
}
```

**Output**

```text
Total: 305 dan Rata-rata: 76.2.
```
## Security and Privacy
Program yang membaca file hanya menampilkan isinya di layar. Ia tidak mengirim apa pun keluar, jadi tidak ada kebocoran bawaan. Privasi baru menjadi perhatian dalam dua keadaan:
- File yang dibaca berisi data pribadi, misalnya biodata.txt dari latihan sebelumnya. Program lo akan menampilkannya apa adanya ke layar. Di komputer bersama, orang di sekitar bisa melihatnya.
- Program yang dikembangkan lebih jauh, misalnya menyalin atau mengirim isi file, harus memperhatikan siapa yang berhak melihatnya.
## Technical Summary
- Header: `<stdio.h>` dibutuhkan untuk output menggunakan fungsi `printf`
- Fungsi: `FILE *fptr`, `filename`, `fopen()`, `fclose()`, `fprintf(f, "%s", input)`, `fclose()/fflush()`, `sizeof(array)`, `fgets`, `fscanf`  


## Spesifications
- Bahasa : C
- Format penulisan: Sama dengan printf: %d, %f, %s, \n
- Input/Output: Teks tetap di kode, atau data dari scanf/fgets. lalu outputnya File teks di penyimpanan

## Compability

| Kategori | Keterangan |
|---|---|
| Sinkronisasi ke disk | untuk data penting, fflush lalu fsync (POSIX) menjamin data benar-benar sampai ke penyimpanan. Contoh pemakaiannya ada di panduan file I/O, dan fsync bukan bagian standar C. |
| Pembatas baris | file dari Windows memakai \r\n, sedangkan Linux dan macOS memakai \n. File yang dibuat di satu sistem dan dibaca di sistem lain bisa menampilkan karakter tambahan di akhir baris, terutama pada program yang mengecek karakter terakhir. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |
| Penulisan Path | Windows memakai dua backslash ("C:\\folder\\file.txt"), Linux dan macOS memakai garis miring. |

## Reference

- W3Schools. (n.d.). *C Read Files*. Retrieved December 29, 2026, from https://www.w3schools.com/c/c_files_read.php
