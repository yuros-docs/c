--
date: 28-12-2026
title: "C Unions"
sorts: 5
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang union dalam bahasa C"
--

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

## kode snipet 1
union myUnion {        // Deklarasi union
  int myNum;           // Anggota (int)
  char myLetter;       // Anggota (char)
  char myString[30];   // Anggota (array char)
}; 

int main() {
  union myUnion u1;  // Buat variabel union dengan nama "u1":
  return 0;
}

Mengakses Anggota Union
Dan sama seperti pada struct, untuk mengakses anggota union, gunakan sintaks titik ..
Penting: Karena semua anggota berbagi memori yang sama, mengubah salah satunya akan memengaruhi yang lain. Hanya anggota yang terakhir diberi nilai yang menyimpan nilai yang valid:

## kode snipet 2
union myUnion {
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

Ukuran Union
Ukuran union biasanya sama dengan ukuran anggota terbesarnya:

## kode snipet 3
union myUnion {
  int myNum;
  char myString[36];
};

int main() {
  union myUnion u1;
  printf("Size of union: %zu bytes\n", sizeof(u1));
  return 0;
}

Karena anggota terbesar berukuran 36 byte, seluruh union juga akan berukuran 36 byte.

Jika itu adalah struct, ukurannya akan menjadi 40 byte:
myNum (4 byte) + myString (36 byte) = total 40 byte

Kapan Menggunakan Union? Gunakan union ketika:
** Kamu perlu menyimpan tipe yang berbeda di lokasi yang sama
** Kamu hanya menggunakan satu tipe pada satu waktu
** Menghemat memori sangat penting

## Security and Privacy
Membaca member yang bukan terakhir diisi dapat menghasilkan nilai yang salah. Data lama juga bisa masih tersisa di memori, jadi hati-hati jika union menyimpan data sensitif.

## Technical Summary
Ukuran union minimal sebesar member terbesarnya, dan bisa ditambah padding agar selaras di memori.

## Reference
- W3Schools. (n.d.). *C unions*. https://www.w3schools.com/c/c_unions.php
