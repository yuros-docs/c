---
date: 2026-12-29 01:54:00 +0700
title: C inline Functions
group: C
sorts: 3
terms: programing
owner: Salsabiila Khulaida
description: terjemahan fungsi inline
---

## General
**Fungsi Inline**  
Dalam pengembangan program C, kamu melihat kata kunci `inline` muncul pada kode orang lain dalam deklarasi fungsi.    
`Inline function` adalah fungsi kecil yang meminta compiler menyalin isi fungsi langsung ke tempat pemanggilannya, alih-alih melompat ke fungsi tersebut. Pada fungsi pendek yang sering dipanggil, ini bisa sedikit lebih cepat karena menghilangkan `overhead` pemanggilan fungsi.    
Perbandingan fungsi biasa dan inline:
```c
// Fungsi biasa
int square(int x) { return x * x; }

// Fungsi inline
static inline int square(int x) { return x * x; }
```    
Keduanya bekerja sama. Bedanya, versi inline menyarankan compiler untuk menyalin kodenya di lokasi pemakaian.    
Catatan: di C, fungsi inline biasanya ditulis static inline. Kata static membuat fungsi hanya terlihat di file saat ini. Tanpa static, bisa muncul error jika compiler memutuskan tidak meng-inline fungsi tersebut.
Contoh pemakaian:    
```C
#include <stdio.h>
static inline int add(int a, int b) { return a + b; }
int main() {
    printf("%d", add(5, 3));
    return 0;
}    
    
Output: 8 
```
Compiler mungkin mengganti add(5, 3) langsung dengan 5 + 3, sehingga waktu pemanggilan fungsi terpisah dihemat.    
    
**Kapan sebaiknya tidak memakai inline**
Inline cocok untuk fungsi kecil dan sederhana. inline tidak disarankan untuk:
- Fungsi besar, karena ukuran program membengkak.
- Fungsi rekursif.
- Fungsi yang jarang dipanggil.
Terlalu banyak inline membuat program lebih lambat dan lebih besar. Masalah ini disebut `code bloat`.
| Fungsi biasa | Fungsi Inline |
|---|---|
| Eksekusi melompat ke fungsi setiap kali dipanggil | Kode bisa disisipkan langsung di tempat pemanggilan |
| Sedikit lebih lambat (terdapat jeda kecil) | Bisa sedikit lebih cepat |
| Cocok untuk fungsi besar | Cocok untuk fungsi kecil |

Compiler modern telah memiliki kemampuan optimasi yang cukup baik. Bahkan, compiler dapat melakukan inline terhadap fungsi biasa tanpa harus menggunakan kata kunci inline.    
Oleh karena itu, penggunaan inline function bukan keharusan dalam pengembangan aplikasi. Untuk pembelajaran dasar, penggunaan fungsi biasa sudah memadai.

**Ringkasan**
- Inline function didefinisikan dengan kata kunci inline, biasanya bersama static.
- Bisa mempercepat fungsi kecil yang sering dipakai.
- Keputusan akhir meng-inline atau tidak ada di tangan compiler.
- Umumnya dipakai untuk fungsi pendek dan sederhana.

## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| fungsi inline |
|fungsi| `static inline`. |
## Example

###  code snipet 1  
**Luas dan keliling persegi**   

```C
#include <stdio.h>

static inline int luasPersegi(int sisi)     { return sisi * sisi; }
static inline int kelilingPersegi(int sisi) { return 4 * sisi; }

int main() {
    int sisi = 6;
    printf("Luas: %d m2\n", luasPersegi(sisi));
    printf("Keliling: %d m\n", kelilingPersegi(sisi));
    return 0;
}
```

**Output**

```text
Luas: 36 m2    
Keliling: 24 m
```
###  code snipet 2
**Mengubah jam ke menit**   

```C
#include <stdio.h>

static inline int jam_ke_menit(int jam) {
    return jam * 60;
}

int main() {
    printf("2 jam sama dengan %d menit\n", jam_ke_menit(2));
    return 0;
}
```

**Output**

```text
2 jam sama dengan 120 menit
```

###  code snipet 3
**Total belanjaan**   

```C
#include <stdio.h>

static inline int totalHarga(int harga, int jumlah) {
    return harga * jumlah;
}

int main() {
    printf("Total: Rp%d\n", totalHarga(2500, 12));
    return 0;
}
```

**Output**

```text
Total: Rp30000
```

###  code snipet 4
**Menggandakan angka**   

```C
#include <stdio.h>

static inline int kali_dua(int angka) {
    return angka * 2;
}

int main() {
    int jumlah_sepeda = 4;
    printf("Total roda sepeda: %d roda\n", kali_dua(jumlah_sepeda));
    return 0;
}
```

**Output**

```text
Total roda sepeda: 2 roda
```
###  code snipet 5
**mencari nilai lebih besar dari dua angka**   

```C
#include <stdio.h>

static inline int maks(int a, int b) {
    return a > b ? a : b;
}

int main() {
    printf("Terbanyak: %d kg\n", maks(14, 9));
    return 0;
}
```

**Output**

```text
Terbanyak: 14 kg
```
## Security and Privacy
- Pada aplikasi keamanan (seperti enkripsi kata sandi), compiler bisa menggabungkan kode `inline` dengan kode di sekitarnya dan mengubah urutan instruksi demi kecepatan. Jika tidak hati-hati, ini bisa mengganggu kestabilan waktu eksekusi atau bahkan membuat baris kode yang bertugas menghapus data sensitif di RAM dianggap "tidak penting" oleh compiler lalu dihilangkan.
- apabila fungsi yang besar dipaksa menjadi inline dan dipanggil di banyak tempat, ukuran file aplikasi (binary) akan mengalami code bloat.

## Technical Summary

- fungsi utama: `static inline tipe nama(parameter) {...}`. ditulis diatas `main()` atau di file header.
- digunakan hanya untuk fungsi pendek dan sederhana. tidak disarankan untuk fungsi besar, rekursif, atau jarang dipanggil.

## Spesifications

- Bahasa: C

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah seperti `gcc -std=c99 program.c -o program`. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |

## Reference

- W3Schools. (n.d.). *C Inline Function*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_functions_inline.php
