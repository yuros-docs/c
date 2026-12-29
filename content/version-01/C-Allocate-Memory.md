---
date : 2026-12-29T21:35:00+07:00
title: "C Allocate Memory"
group: C
sorts: 9
terms: "programing"
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang alokasi memori dalam bahasa C"
---

## General 
C Alokasi Memori (C Allocate Memory)
Coba Mode Petualangan
Proses memesan memori disebut alokasi. Cara mengalokasikan memori bergantung pada jenis memorinya. C memiliki dua jenis memori: memori statis dan memori dinamis.

Memori Statis
Memori statis adalah memori yang ukurannya ditentukan sebelum program berjalan. Alokasi memori statis juga dikenal sebagai alokasi memori saat kompilasi (compile time).
C secara otomatis memesan memori untuk variabel yang kamu buat. Ukurannya ditentukan saat program dikompilasi, dan tidak dapat berubah selama program berjalan.
Contohnya, jika kamu membuat array integer berisi 20 siswa, C akan memesan ruang untuk 20 elemen, yang biasanya sebesar 80 byte memori (20 * 4):

## Attribute
| Elemen | Fungsi |
|--------|--------|
| `malloc(size)`  | Mengalokasikan memori sebesar `size` byte |
| `calloc(amount, size)` | Mengalokasikan sejumlah item berisi nol |
| `sizeof`     | Mengetahui ukuran tipe data |
| `<stdlib.h>` | Header untuk fungsi alokasi |

## Example

### code snipet 1
```
int students[20];
printf("%zu", sizeof(students)); // 80 byte
```

Tetapi ketika kursus dimulai, ternyata hanya 12 siswa yang hadir. Maka kamu telah menyia-nyiakan ruang untuk 8 elemen yang tidak terpakai.
Karena kamu tidak dapat mengubah ukuran array, kamu pun memiliki memori terpesan yang tidak diperlukan.
Perhatikan bahwa program tetap akan berjalan, dan tidak rusak sama sekali. Tetapi jika programmu berisi banyak kode semacam ini, ia mungkin berjalan lebih lambat dari yang seharusnya bisa dicapai.
Jika kamu ingin kendali yang lebih baik atas memori yang dialokasikan, lihat Memori Dinamis di bawah ini.

Memori Dinamis
Memori dinamis adalah memori yang dialokasikan setelah program mulai berjalan. Alokasi memori dinamis juga dapat disebut sebagai alokasi memori saat program berjalan (runtime).
Berbeda dengan memori statis, kamu memiliki kendali penuh atas seberapa banyak memori yang digunakan kapan pun. Kamu dapat menulis kode untuk menentukan seberapa banyak memori yang kamu butuhkan dan mengalokasikannya.
Memori dinamis bukan milik sebuah variabel, ia hanya dapat diakses dengan pointer.
Untuk mengalokasikan memori dinamis, kamu dapat menggunakan fungsi malloc() atau calloc(). Header <stdlib.h> perlu disertakan untuk menggunakannya. Fungsi malloc() dan calloc() mengalokasikan sejumlah memori dan mengembalikan pointer ke alamatnya.

### code snipet 2
```
int *ptr1 = malloc(size);
int *ptr2 = calloc(amount, size);
```

Fungsi malloc() memiliki satu parameter, size, yang menentukan seberapa banyak memori yang akan dialokasikan, diukur dalam byte.
Fungsi calloc() memiliki dua parameter:

** amount: menentukan jumlah item yang akan dialokasikan
** size: menentukan ukuran setiap item, diukur dalam byte
Catatan: Data di dalam memori yang dialokasikan oleh malloc() tidak dapat diprediksi. Untuk menghindari nilai yang tidak diharapkan, pastikan untuk menulis sesuatu ke dalam memori sebelum membacanya.

Tidak seperti malloc(), fungsi calloc() menuliskan angka nol ke seluruh memori yang dialokasikan. Namun, hal ini membuat calloc() sedikit kurang efisien.
Cara terbaik untuk mengalokasikan jumlah memori yang tepat untuk suatu tipe data adalah dengan menggunakan operator sizeof:

### code snipet 3 
```
int *ptr1, *ptr2;
ptr1 = malloc(sizeof(*ptr1));
ptr2 = calloc(1, sizeof(*ptr2));
```
Hati-hati: sizeof(*ptr1) memberi tahu C untuk mengukur ukuran data pada alamat tersebut. Jika kamu lupa tanda * dan menulis sizeof(ptr1), ia akan mengukur ukuran pointer itu sendiri, yaitu (biasanya) 8 byte yang diperlukan untuk menyimpan alamat memori.
Catatan: Operator sizeof tidak dapat mengukur seberapa banyak memori dinamis yang dialokasikan. Saat mengukur memori dinamis, ia hanya memberi tahu ukuran tipe data dari memori tersebut. Contohnya, jika kamu memesan ruang untuk 5 nilai float, operator sizeof akan mengembalikan 4, yaitu jumlah byte yang dibutuhkan untuk satu nilai float.

Mari gunakan memori dinamis untuk memperbaiki contoh siswa di atas.
Seperti yang disebutkan sebelumnya, kita tidak dapat menggunakan sizeof untuk mengukur seberapa banyak memori yang dialokasikan, kita harus menghitungnya dengan mengalikan jumlah item dengan ukuran tipe datanya:

### code snipet 4
```
int *students;
int numStudents = 12;
students = calloc(numStudents, sizeof(*students));
```

### code snipet 5
```
printf("%zu", numStudents *sizeof(*students)); // 48 byte
```

Berikut perbedaan antara kedua contoh siswa tersebut:

int students[20];
20 tempat dipesan sebelum program berjalan. Hanya 12 yang digunakan, sehingga 8 terbuang.

students = calloc(numStudents, sizeof(*students));
students →
Tepat 12 tempat dipesan saat program berjalan. Pointer menyimpan alamat dari tempat yang pertama.

Catatan
Saat bekerja dengan alokasi memori dinamis, kamu juga harus memeriksa error dan membebaskan memori di akhir program. Kamu akan mempelajari lebih lanjut tentang ini di bab-bab berikutnya.

Memori Stack
Sebagai pelengkap, perlu disebutkan juga tentang memori stack. Memori stack dipesan untuk variabel yang dideklarasikan di dalam fungsi (seperti array students di main()). Sama seperti memori statis, ukurannya ditentukan sebelum program berjalan, dan C menanganinya secara otomatis: kamu tidak perlu mengalokasikan atau membebaskannya sendiri.
Ketika sebuah fungsi dipanggil, memori stack dialokasikan untuk variabel di dalam fungsi tersebut. Ketika fungsi selesai (return), memori stack dibebaskan.
Ada baiknya mengetahui tentang memori stack agar dapat menangani penggunaan memori pada pemanggilan fungsi bersarang dan rekursi. Rekursi yang mengulang dirinya terlalu banyak dapat memakan terlalu banyak memori stack. Ketika itu terjadi, hal tersebut disebut stack overflow.

## Security and Privacy
Selalu periksa apakah hasil alokasi `NULL`. Membaca memori `malloc()` sebelum diisi atau lupa memanggil `free()` dapat menimbulkan kesalahan dan memory leak.

## Technical Summary
Memori statis dan stack diatur otomatis, sedangkan memori dinamis diatur oleh programmer.

## Spesifications
`malloc()` dan `calloc()` merupakan bagian dari standar bahasa C (ISO/IEC 9899).

## Compability
| Teknologi | Keterangan |
|-----------|------------|
| C89/C90   | Didukung |
| C99 dan setelahnya | Didukung |
| C++       | Didukung, perlu casting dan lebih sering memakai `new` |

## Reference
W3Schools. (n.d.). *C allocate memory*. https://www.w3schools.com/c/c_memory_allocate.php
