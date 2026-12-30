---
date: 2026-12-24T09:00:00+07:00
title: "Menambahkan terjemahan C Enums"
group: C
sorts: 7
terms: "programing"
owner: Raden Roro Azka Raihanah (1251170160) 
description: Menambahkan penjelasan C Enums 
---

## General
Enum adalah tipe khusus yang mewakili sekelompok konstanta (nilai yang tidak dapat diubah). Untuk membuat enum, gunakan kata kunci enum, diikuti dengan nama enum, dan pisahkan item-item enum dengan koma:

## Attribute
| Elemen | Fungsi |
|--------|--------|
|`enum`  | Mendeklarasikan enum |
|   `,`  |  Memisahkan item     |
|   `=`  | Memberi nilai pada item |
|`switch`| Memilih aksi berdasarkan nilai enum |

## Example

###  code snipet 1
```
  enum Level {
  LOW,
  MEDIUM,
  HIGH
}; 
```
Perhatikan bahwa item terakhir tidak memerlukan koma. Tidak diwajibkan menggunakan huruf kapital, tetapi sering dianggap sebagai praktik yang baik.
Enum adalah singkatan dari "enumerations", yang berarti "didaftar secara spesifik". Untuk mengakses enum, kamu harus membuat variabel darinya.

Di dalam method main(), tuliskan kata kunci enum, diikuti dengan nama enum (Level) dan kemudian nama variabel enum (myVar dalam contoh ini):

enum Level myVar;

Sekarang setelah kamu membuat variabel enum (myVar), kamu dapat memberikan nilai kepadanya. Nilai yang diberikan harus salah satu item di dalam enum (LOW, MEDIUM, atau HIGH):

enum Level myVar = MEDIUM;

Secara bawaan (default), item pertama (LOW) memiliki nilai 0, item kedua (MEDIUM) memiliki nilai 1, dan seterusnya. Jika sekarang kamu mencoba mencetak myVar, ia akan menghasilkan 1, yang mewakili MEDIUM:

###  code snipet 2
``` int main() {
  // Buat variabel enum dan berikan nilai kepadanya
  enum Level myVar = MEDIUM;

  // Cetak variabel enum
  printf("%d", myVar);

  return 0;
}
```
Mengubah Nilai
Seperti yang kamu ketahui, item pertama dari enum memiliki nilai 0. Item kedua memiliki nilai 1, dan seterusnya. Agar nilainya lebih bermakna, kamu dapat dengan mudah mengubahnya:

###  code snipet 3
```
  enum Level {
  LOW = 25,
  MEDIUM = 50,
  HIGH = 75
};
printf("%d", myVar); // Sekarang menghasilkan 50

Perhatikan bahwa jika kamu memberikan nilai ke satu item tertentu, item-item berikutnya akan memperbarui angkanya secara otomatis:
enum Level {
  LOW = 5,
  MEDIUM, // Sekarang 6
  HIGH // Sekarang 7
};
```
Enum dalam Pernyataan Switch
Enum sering digunakan dalam pernyataan switch untuk memeriksa nilai yang sesuai : 

### code snipet 4
```
  enum Level {
  LOW = 1,
  MEDIUM,
  HIGH
};

int main() {
  enum Level myVar = MEDIUM;

  switch (myVar) {
    case 1:
      printf("Low Level");
      break;
    case 2:
      printf("Medium level");
      break;
    case 3:
      printf("High level");
      break;
  }
  return 0;
} 
```
### code snipet 5 
typedef dengan enum
Kamu juga dapat menggunakan typedef dengan enum. Ini memudahkan pendeklarasian variabel bertipe enum, tanpa harus menulis enum setiap saat:
Contoh

// Tanpa typedef
enum Day {MON, TUE, WED, THU, FRI, SAT, SUN};
enum Day today = WED;

// Dengan typedef
typedef enum {MON, TUE, WED, THU, FRI, SAT, SUN} Day;
Day today = WED;

Kedua versi bekerja sama saja, tetapi versi typedef lebih pendek dan lebih mudah dibaca:
Contoh

```
#include <stdio.h>

typedef enum {MON, TUE, WED, THU, FRI, SAT, SUN} Day;

int main() {
  Day today = WED;
  if (today == WED) {
    printf("It is Wednesday!\n");
  }
  return 0;
}
```
Mengapa dan Kapan Menggunakan Enum? Enum digunakan untuk memberi nama pada konstanta, yang membuat kode lebih mudah dibaca dan dipelihara.
Gunakan enum ketika kamu memiliki nilai yang kamu tahu tidak akan berubah, seperti hari dalam bulan, hari, warna, setumpuk kartu, dll.

## Security and Privacy
Variabel enum dapat menerima angka di luar daftar item. Periksa nilai yang berasal dari input pengguna sebelum dipakai.

## Technical Summary
Konstanta enum bertipe integer dan nilainya ditentukan saat kompilasi.

## Spesifications
Enum merupakan bagian dari standar bahasa C (ISO/IEC 9899)

## Compability
|  Teknologi |	Keterangan  |
|------------|--------------|
|   C89/C90  |	Didukung
|C99 dan setelahnya |	Didukung
|     C++ 	 |  Didukung, aturan tipe lebih ketat dan tersedia enum class sejak C++11

## Reference
W3Schools. (n.d.). C enums. https://www.w3schools.com/c/c_enums.php
