---
date: 2026-12-24T09:00:00+07:00
title: "C Struct Padding"
group: C
sorts: 6
terms: "programing"
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang struct padding dalam bahasa C"
---

## General 
Ketika kamu membuat struct dalam C, compiler mungkin menambahkan beberapa byte ekstra berupa padding (ganjalan) di antara anggota. Ini dilakukan agar program berjalan lebih cepat di komputermu, karena sebagian besar CPU membaca data lebih efisien ketika data tersebut diselaraskan (aligned) dengan benar di memori.
Kamu jarang perlu mengkhawatirkan hal ini kecuali kamu bekerja dengan memori tingkat rendah atau format file.Singkatnya: Padding berarti compiler terkadang menambahkan ruang kosong di dalam struct untuk menjaga segala sesuatunya tetap cepat dan selaras dengan benar di memori.
Mari kita lihat sebuah struct sederhana:

## Attribute
|     Elemen     |       Fungsi      |
|----------------|-------------------|
| `offsetof`     | Posisi member dalam struct |
| `_Alignof`     | Kebutuhan alignment (C11) |
| `_Alignas`     | Mengatur alignment (C11) |
| `#pragma pack` | Mengurangi padding (ekstensi compiler) |

## Example

### code snipet 1
```
  struct Example {
  char a; // 1 byte
  int b;  // 4 byte
  char c; // 1 byte
};

int main() {
  printf("Size of struct: %zu bytes\n", sizeof(struct Example));
  return 0;
}
```

Kamu mungkin mengira ukurannya adalah 1 + 4 + 1 = 6 byte, tetapi biasanya akan mencetak 12 byte!
Mengapa? Compiler menambahkan byte padding agar anggota int (b) dimulai pada alamat memori yang merupakan kelipatan 4. Ini membantu CPU membacanya lebih cepat.
Beginilah sebenarnya memori diatur:

|   Anggota  |      Byte 	       |                Catatan                     | 
|------------|-------------------|--------------------------------------------| 
|      A     |	Disimpan pertama | Disimpan pertama
|   padding  |  	     3         | Ditambahkan agar b dimulai pada kelipatan 4
|      B     |       	 4 	       | Diselaraskan ke batas 4 byte
|      C     |         1 	       | Disimpan berikutnya
|   padding  |         3 	       | Ditambahkan agar ukuran total menjadi kelipatan 4

Total = 1 + 3 + 4 + 1 + 3 = 12 byte.

Cara Mengurangi Padding
Padding bergantung pada urutan anggota dalam struct. Jika kamu mengelompokkan tipe yang lebih besar terlebih dahulu, kamu dapat membuat struct menjadi lebih kecil

### code snipet 2
```
  struct Example {
  int b;  // 4 byte
  char a; // 1 byte
  char c; // 1 byte
};

int main() {
  printf("Size of struct: %zu bytes\n", sizeof(struct Example));  // Biasanya 8 byte
  return 0;
}
```

Sekarang struct tersebut hanya 8 byte, bukan 12, karena padding yang dibutuhkan lebih sedikit. Mengapa Ini Penting?
** Padding membantu program berjalan lebih cepat dengan menjaga data tetap selaras di memori.
** Ia dapat membuat struct lebih besar dari yang diperkirakan.
** Menyusun ulang anggota dapat mengurangi ukuran total.
Catatan: Kamu jarang perlu mengkhawatirkan hal ini kecuali kamu bekerja dengan memori tingkat rendah atau format file.

Struct vs Union
Sejauh ini, kita telah membahas padding di dalam struct. Tetapi bagaimana dengan union?
Union menyimpan semua anggota di lokasi memori yang sama, sehingga tidak ada padding di antara anggota. Namun, baik struct maupun union tetap mengikuti aturan penyelarasan (alignment): data harus dimulai pada alamat memori yang sesuai dengan ukuran tipenya.

### code snipet 3 
```
  struct S {
  char a;
  int b;
  char c;
};

union U {
  char a;
  int b;
  char c;
};

int main() {
  printf("Struct size: %zu\n", sizeof(struct S));
  printf("Union size: %zu\n", sizeof(union U));
  return 0;
}
```
Hasil yang umum:
Struct size: 12
Union size: 4

### code snipet 4
```
printf("%zu\n", _Alignof(struct A)); // umumnya 4
```

### code snipet 5
```
#pragma pack(push, 1)
struct C { char a; int b; char c; };
#pragma pack(pop)
printf("%zu\n", sizeof(struct C)); // umumnya 6
```

Penjelasan:
** Struct: anggota disimpan satu demi satu, sehingga padding ditambahkan di antara mereka.
** Union: semua anggota berbagi memori yang sama, sehingga hanya anggota terbesar yang menentukan ukuran totalnya.

|                 Struct      	         |                    Union                |
|----------------------------------------|-----------------------------------------|
| Anggota disimpan 	Satu demi satu 	     | Semua berbagi ruang memori yang sama
| (Padding antar anggota)	Ya             | Tidak
| Diselaraskan ke	Tipe setiap anggota 	 | Tipe anggota terbesar
| Ukuran total 	Jumlah anggota + padding | Ukuran anggota terbesar (ditambah padding, jika perlu)

Tips: Kamu biasanya tidak perlu mengkhawatirkan hal ini, tetapi ada baiknya mengetahui mengapa struct terkadang memakan lebih banyak memori dari yang diperkirakan, sedangkan union tidak.

Ringkasan
** Anggota struct diselaraskan berdasarkan ukuran tipe datanya.
** Compiler mungkin menambahkan byte padding untuk menyelaraskan data dengan benar.
** Ukuran total struct sering kali lebih besar daripada jumlah anggotanya.
** Menyusun ulang anggota dapat mengurangi padding dan menghemat memori.

## Security and Privacy
Byte padding bisa berisi sisa data lama di memori. Jika seluruh struct ditulis ke file atau dikirim lewat jaringan, data tersebut bisa ikut bocor. Kosongkan struct dengan `memset()` sebelum diisi untuk mengurangi risikonya.

## Technical Summary
Padding menukar sedikit memori dengan akses data yang lebih cepat.

## Spesifications

## Compability
|Teknologi|      Keterangan     |
|---------|---------------------|
|   C99   |      Didukung       |
|   C11   |      Didukung       |
|   C23   |      Didukung       |

## Reference
W3Schools. (n.d.). *C struct padding*. https://www.w3schools.com/c/c_structs_padding.php
