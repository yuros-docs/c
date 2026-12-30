---
date: 2026-12-24T09:00:00+07:00
title: "C Unions"
group: C
sorts: 4
terms: "programing"
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang union dalam bahasa C"
---

## General 
C Unions
Union mirip dengan struct karena dapat menyimpan anggota dengan tipe data yang berbeda. Namun, ada beberapa perbedaan:
** Dalam struct, setiap anggota memiliki memorinya sendiri. 
** Dalam union, semua anggota berbagi memori yang sama, yang berarti kamu hanya dapat menggunakan salah satu nilai pada satu waktu.
struct
 myNum
 myLetter
 myString
Setiap anggota memiliki memorinya sendiri

union
└── myNum / myLetter / myString
Semua anggota berbagi memori yang sama

Sebagian besar waktu, kamu akan menggunakan struct daripada union, karena struct dapat menyimpan dan mengakses banyak nilai pada saat yang sama, yang lebih umum dalam program sehari-hari.
Namun, union berguna ketika kamu hanya perlu menyimpan salah satu dari beberapa kemungkinan tipe pada satu waktu, dan kamu ingin menghemat memori.

Mendeklarasikan Union
Untuk membuat union, gunakan kata kunci union, dan kemudian buat variabel darinya (sama seperti pada struct):

## Attribute
| Elemen | Fungsi |
|--------|--------|
| `union`| Mendeklarasikan union |
| `.`    | Mengakses member |
|`sizeof`| Mengetahui ukuran union |

## Example
```
#include <stdio.h>
#include <string.h>

union Data {
  int umur;
  float tinggi;
  char nama[20];
};

int main() {
  union Data d;

  // Isi dan pakai satu per satu
  d.umur = 20;
  printf("Umur: %d\n", d.umur);

  d.tinggi = 170.5;
  printf("Tinggi: %.1f\n", d.tinggi);

  strcpy(d.nama, "Budi");
  printf("Nama: %s\n", d.nama);

  printf("Ukuran union: %zu byte\n", sizeof(d));

  return 0;
}
```
Hasil
Umur: 20
Tinggi: 170.5
Nama: Budi
Ukuran union: 20 byte

### code snipet 1
```
  union myUnion {      // Deklarasi union
  int myNum;           // Anggota (int)
  char myLetter;       // Anggota (char)
  char myString[30];   // Anggota (array char)
}; 

int main() {
  union myUnion u1;  // Buat variabel union dengan nama "u1":
  return 0;
}
```
Mengakses Anggota Union
Dan sama seperti pada struct, untuk mengakses anggota union, gunakan sintaks titik ..
Penting: Karena semua anggota berbagi memori yang sama, mengubah salah satunya akan memengaruhi yang lain. Hanya anggota yang terakhir diberi nilai yang menyimpan nilai yang valid:

### code snipet 2
```union myUnion {
   int myNum;
   char myLetter;
   char myString[30];
};

int main() {
  union myUnion u1;

  u1.myNum = 1000;

  // Karena ini adalah nilai terakhir yang ditulis ke union, myNum tidak lagi menyimpan 1000 - nilainya sekarang tidak valid
  u1.myLetter = 'A';

  printf("myNum: %d\n", u1.myNum); // Nilai ini tidak lagi dapat diandalkan
  printf("myLetter: %c\n", u1.myLetter); // Mencetak 'A'

  return 0;
}
```
Ukuran Union
Ukuran union biasanya sama dengan ukuran anggota terbesarnya:

### code snipet 3
```union myUnion {
   int myNum;
   char myString[36];
};

int main() {
  union myUnion u1;
  printf("Size of union: %zu bytes\n", sizeof(u1));
  return 0;
}
```
Karena anggota terbesar berukuran 36 byte, seluruh union juga akan berukuran 36 byte.

Jika itu adalah struct, ukurannya akan menjadi 40 byte:
myNum (4 byte) + myString (36 byte) = total 40 byte

### code snipet 4
 ```
#include <stdio.h>

enum Jenis { ANGKA, HURUF };

struct Data {
    enum Jenis jenis;
    union { int angka; char huruf; } nilai;
};
```
### code snipet 5
``` 
int main(void) {
    struct Data d = { HURUF, { .huruf = 'A' } };

    if (d.jenis == HURUF)
        printf("%c\n", d.nilai.huruf); // A
    return 0;
}
```

Kapan Menggunakan Union? Gunakan union ketika:
** Kamu perlu menyimpan tipe yang berbeda di lokasi yang sama
** Kamu hanya menggunakan satu tipe pada satu waktu
** Menghemat memori sangat penting

## Security and Privacy
Membaca member yang bukan terakhir diisi dapat menghasilkan nilai yang salah. Data lama juga bisa masih tersisa di memori, jadi hati-hati jika union menyimpan data sensitif.

## Technical Summary
Ukuran union minimal sebesar member terbesarnya, dan bisa ditambah padding agar selaras di memori.

## Spesifications
Union merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
| Teknologi | Dukungan union |
|-----------|----------------|
| C89/C90   | Didukung |
| C99 dan setelahnya | Didukung, ditambah designated initializer |
| C++       | Didukung, tetapi aturan membaca member lain lebih ketat

## Reference
W3Schools. (n.d.). *C unions*. https://www.w3schools.com/c/c_unions.php
