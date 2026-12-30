---
date: 2026-12-24T09:00:00+07:00
title: "C Arrays of Structs"
terms: "programing"
sorts: 2
owner: Raden Roro Azka Raihanah (1251170160)
description: "Penjelasan tentang array of structs dalam bahasa C"
---

## General
Array Struct (Arrays of Structs)
Sebuah struct mengelompokkan nilai-nilai yang saling berkaitan, seperti nama dan umur dari seorang siswa. Ketika kamu ingin menyimpan banyak siswa, kamu dapat membuat array dari struct. Setiap elemen di dalam array adalah satu struct utuh:

## Attribute
| Elemen | Fungsi |
|---|---|
| `[ ]` | Memilih elemen berdasarkan indeks, mulai dari 0 |
| `.`   | Mengakses member |
| `for` | Mengulang semua elemen |
| `strcpy()` | Mengubah member string (dari `<string.h>`) |

## Example
```
#include <stdio.h>
#include <string.h>

struct Siswa {
  char nama[30];
  int nilai;
};

int main() {
  struct Siswa siswa[4] = {
    {"Andi", 78},
    {"Sari", 92},
    {"Dewi", 85},
    {"Rizki", 70}
  };

  // Mengubah data
  siswa[3].nilai = 75;
  strcpy(siswa[0].nama, "Andika");  // string pakai strcpy

  // Menampilkan data & mencari nilai tertinggi
  int terbaik = 0;
  for (int i = 0; i < 4; i++) {
    printf("%s: %d\n", siswa[i].nama, siswa[i].nilai);
    if (siswa[i].nilai > siswa[terbaik].nilai) {
      terbaik = i;
    }
  }

  printf("Nilai tertinggi: %s (%d)\n",
         siswa[terbaik].nama, siswa[terbaik].nilai);

  return 0;
}
```
Hasil 
Andika : 78
Sari : 92
Dewi : 85
Rizki : 75
Nilai tertinggi : Sari 92

### kode snipet 1
```struct Student {
   char name[20];
   int age;
};

int main() {
  struct Student students[3] = {
    {"Liam", 20},
    {"Anja", 22},
    {"Jenny", 21}
  };

  printf("%s is %d years old\n", students[0].name, students[0].age);

  return 0;
}
```
Gunakan indeks untuk memilih siswa, dan titik (.) untuk memilih anggota. Contohnya, students[0].name adalah nama dari siswa pertama:

```students[0]
   name  "Liam"
   age   20

students[1]
 name  "Anja"
 age   22

students[2]
 name  "Jenny"
 age   21
```
Melakukan Perulangan pada Array Struct. Gunakan perulangan for untuk mencetak semua siswa:

### kode snipet 2
```struct Student students[3] = {
  {"Liam", 20},
  {"Anja", 22},
  {"Jenny", 21}
};
int i;

for (i = 0; i < 3; i++) {
  printf("%s is %d years old\n", students[i].name, students[i].age);
}
```
Mengubah Nilai
Untuk mengubah sebuah anggota, gunakan indeks untuk memilih siswa, dan titik untuk memilih anggotanya.Dalam contoh ini, kita membuat dua perubahan: kita mengubah umur siswa kedua (Anja) menjadi 23, dan nama siswa pertama (Liam) menjadi "Lucas":

### kode snipet 3
```students[1].age = 23;
strcpy(students[0].name, "Lucas");

printf("%s is %d years old\n", students[0].name, students[0].age);
printf("%s is %d years old\n", students[1].name, students[1].age);
```
Catatan: Kita menggunakan = untuk mengubah umur, karena itu adalah angka. Untuk nama, kita menggunakan strcpy(), karena kamu tidak bisa menggunakan = untuk string (lihat Array String).
Contoh Kehidupan Nyata. Cari siswa dengan nilai tertinggi:

### kode snipet 4
```struct Student {
   char name[20];
   int grade;
};

int main() {
  struct Student students[4] = {
    {"Liam", 78},
    {"Anja", 92},
    {"Jenny", 85},
    {"Olivia", 88}
  };
  int best = 0;
  int i;

  for (i = 1; i < 4; i++) {
    if (students[i].grade > students[best].grade) {
      best = i;
    }
  }

  printf("Top student: %s (%d)\n", students[best].name, students[best].grade);

  return 0; 
} 
``` 
Variabel best menyimpan indeks dari siswa terbaik sejauh ini. Perulangan tersebut membandingkan setiap siswa dengan yang terbaik, dan memperbarui best ketika menemukan nilai yang lebih tinggi.
| Elemen | Fungsi |
|--------|--------|
| `[ ]`      | Memilih elemen berdasarkan indeks, mulai dari 0 |
| `.`        | Mengakses member |
| `for`      | Mengulang semua elemen |
| `strcpy()` | Mengubah member string (dari `<string.h>`) |

## Security and Privacy
C tidak memeriksa batas indeks, jadi mengakses `students[3]` pada array berisi 3 elemen berbahaya. `strcpy()` juga dapat menyebabkan buffer overflow jika teks terlalu panjang. Data siswa termasuk data pribadi, jadi gunakan seperlunya.

## Spesifications
Array dan struct merupakan bagian dari standar bahasa C (ISO/IEC 9899)

## Compability
| Teknologi | Dukungan array of structs |
|-----------|---------------------------|
| C89/C90   | Didukung |
| C99 dan setelahnya | Didukung, variabel bisa dideklarasikan di dalam `for` |
| C++       | Didukung |

## Technical Summary
Elemen array disimpan berurutan di memori. Ukuran totalnya adalah jumlah elemen dikali `sizeof` satu struct.

## Reference
W3Schools. (n.d.). *C arrays of structs*. https://www.w3schools.com/c/c_structs_arrays.php
