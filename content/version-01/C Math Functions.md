---
date: 2026-12-29 T02:54:00 +0700
title: C Math Functions
group: C
sorts: 3
terms: programing
owner: Salsabiila Khulaida
description: terjemahan fungsi matematika dalam bahasa C
---

## General
**Fungsi matematika dalam bahasa C**  
Bahasa C menyediakan sekumpulan fungsi matematika yang dapat dilakukan untuk operasi pada angka. fungsi-fungsi tersebut tersedia melalui pustaka standar matematika yang didefinisikan dalam header `math.h`.  
agar fungsi matematika dapat digunakan, tambahkan deklarasi berikut pada bagian awal program:
    `#include <math.h>`

**Akar kuadrat**  
fungsi `sqrt()` digunakan untuk menghitung akar kuadrat. seperti:    
```C     
        printf("%f", sqrt(16));    
output: 4.000000
```
Catatan: `sqrt(16)` menghitung `akar kuadrat 16`. hasil perhitungannya `4`. namun dalam hal ini, fungsi matematika mengembalikan tipe `duoble`, sehingga format yang dipakai adalah `%f`. itu sebabnya `sqrt(16)` tercetak `4.000000` bukan `4`.

**Pembulatan Bilangan**  
Bahasa C menyediakan dua fungsi unutk melakukan pembulatan, yaitu fungsi `ceil()` membulatkan nilai keatas ke bilangan bulat terdekat, sedangkan fungsi `floor()` membulatkan nilai kebawah ke bilangan bulat terdekat.      
```C     
        printf("%f\n", ceil(1.6));    
        printf("%f\n", floor(1.6));    
output:    
2.000000    
1.000000
```

**Pangkat**  
fungsi `pow()`digunakan untuk menghitung nilai suatu bilangan yang dipangkatkan dengan bilangan lainnya. seperti `pow(X, Y)` menghitung X pangkat Y.
```C     
        printf("%f", pow(4, 3));       
output:    
64.000000     
```
catatan: fungsi `pow()` mengembalikan nilai bertipe `duoble`, sehingga `%f` digunakan ketika hasilnya ditampilkan melalui `printf()`.

## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| fungsi matematika C|
|fungsi| `<math.h>`, `sqrt()` untuk akar kuadrat, `ceil()` & `floor()` untuk Pembulatan bilangan, `pow()` untuk Pangkat, `%f` atau `%f\n` untuk output. |
## Example

###  code snipet 1  
**Menghitung diagonal panjang jalan pintas**   
menghitung panjang jalan pintas diagonal pada Sebuah lapangan berbentuk persegi panjang, dengan pangan sisi 3x4 meter dengan rumus phytagoras.

```C
#include <stdio.h>
#include <math.h>

int main() {
    double a = 3, b = 4;
    double diagonal = sqrt(a * a + b * b);
    printf("Diagonal: %.2f m\n", diagonal);
    return 0;
}
```

**Output**

```text
Diagonal: 5.00 m
```
###  code snipet 2
**Jumlah mobil untuk rombongan**   
 menghitung jumlah mobil berkapasitas 10 orang yang dibutuhkan oleh rombongan siswa berjumlah 27. dalam kasus ini maka pembulatan dilakukan keatas menggunakan fungsi `ceil()`.

```C
#include <stdio.h>
#include <math.h>

int main() {
    int siswa = 25, kapasitas = 10;
    double mobil = ceil((double)siswa / kapasitas);
    printf("Mobil dibutuhkan: %.0f\n", mobil);
    return 0;
}
```

**Output**

```text
Mobil dibutuhkan: 3
```
Catatan: `duoble(siswa)` digunakan agar `25 / 10` menjadi 2 sebelum fungsi `ceil` dijalankan dan hasilnya salah. %.0f mencetak tanpa angka dibelakang koma.

###  code snipet 3
**Menghitung bungkus beras**   
 pada 17 Kg beras dan akan dibagi menjadi 3 Kg perbungkus. berapa bungkus penuh yang dihasilkan? dalam kasus ini maka pembulatan dilakukan ke bawah menggunakan fungsi `floor()`.

```C
#include <stdio.h>
#include <math.h>

int main() {
    int beras = 17, isi = 3;
    int bungkus = (int)floor((double)beras / isi);
    int sisa = beras - bungkus * isi;
    printf("Bungkus penuh: %d\n", bungkus);
    printf("Sisa beras: %d kg\n", sisa);
    return 0;
}
```

**Output**

```text
Bungkus penuh: 5
Sisa beras: 2 kg
```
Catatan: `(int)` mengubah hasil `duoble` menjadi bilangan bulat supaya bisa dicetak dengan `%d`.

###  code snipet 4
**Menghitung volume kolam renang**   
Untuk menghitung volume kolam renang bentuk kubus (sisi^3), dalam kasus ini maka menggunakan fungsi `pow()`.

```C
#include <stdio.h>
#include <math.h>

int main() {
    double sisi = 4;
    double volume = pow(sisi, 3);

    printf("Sisi kolam renang: %.0f meter\n", sisi);
    printf("Volume kolam renang: %.0f meter kubik\n", volume);
    return 0;
}
```

**Output**

```text
Sisi kolam renang: 4 meter    
Volume kolam renang: 64 meter kubik
```
###  code snipet 5
**tabungan berbunga**   
menghitung jumlah tabungan nasabah yang telah menabung sebesar Rp1.000.000 dengan bunga 5%, per tahun tanpa diambil selama tiga tahun. dalam kasus ini maka menggunakan fungsi `pow()`

```C
#include <stdio.h>
#include <math.h>

int main() {
    double modal = 1000000;
    int tahun = 3;
    double total = modal * pow(1.05, tahun);
    printf("Uang setelah %d tahun: Rp%.0f\n", tahun, total);
    return 0;
}
```

**Output**

```text
Uang setelah 3 tahun: Rp1157625
```
## Security and Privacy
- `sqrt()` dengan bilangan negatif akan dominan error, karena tidak punya arti dalam aritmetika bilangan real. Dalam penerapannya fungsi mengembalikan NaN (Not a Number), dan sistem mencatat `errno=EDOM`.
- hasil diluar jangkauan pada `pow()`, karena `pow()` mudah menghasilkan angka sangat besar. Standar menyebut range error terjadi jika hasil meluap (overflow) atau terlalu kecil `underflow()`.
- mengubah hasil `duoble` ke `int`. Fungsi matematika mengembalikan double. Jika nilainya melebihi batas int, hasilnya salah. selain itu, `duoble` menyimpan angka desimal dengan pembulatan terbatas. Hasil seperti `0.1 + 0.2` bisa sedikit berbeda dari yang dikira.

## Spesifications

- Header: `<math.h>` untuk fungsi matematika, sedangkan `<stdio.h>` dibutuhkan untuk output menggunakan fungsi `printf`.
- fungsi utama: `sqrt()` untuk akar kuadrat, `ceil()` untuk pembulatan nilai ke atas, `floor()` pembulatan nilai kebawah, `pow()` pangkat.
- tipe nilai kembalian: `duoble`, dicetak dengan %f.

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah seperti `gcc program.c -o program`. Di Linux dan Termux, kompilasi dengan `-lm`, misalnya `gcc program.c -o program -lm`. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |
| Portabilitas | kode yang sama berjalan di semua sistem di atas tanpa perubahan. Perbedaannya hanya pada cara kompilasi dan penulisan path file (Windows memakai `\\`) . |
## Reference

- W3Schools. (n.d.). *C Math Functions*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_math.php
