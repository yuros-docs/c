---
date: 2026-12-30T09:00:00+07:00
title: Struktur (Struct) di C
group: C
sorts: 1
terms: "programing"
owner: Salsabiila Khulaida
description: menerjemahkan Struktur dalam bahasa C
---

## General
**Struktur (Struct) di C**  

Struktur (struct) adalah cara mengelompokkan beberapa variabel yang saling berkaitan ke dalam satu wadah. Setiap variabel di dalam struktur disebut member.  
Berbeda dari array, sebuah struct bisa berisi banyak tipe data berbeda (`int`, `float`, `char`, dan lainnya).  

**Membuat Struct**  
Gunakan kata kunci struct dan deklarasikan tiap member di dalam kurung kurawal:  
```C
struct myStructure {   // deklarasi struct
    int myNum;         // member (variabel int)
    char myLetter;     // member (variabel char)
};                     // akhiri dengan titik koma
```
Untuk memakai struct, buat variabelnya di dalam main(): tulis struct, nama struct, lalu nama variabelnya.  
```C
struct myStructure {
    int myNum;
    char myLetter;
};

int main() {
    struct myStructure s1;   // variabel bernama s1
    return 0;
}
```  

**Mengakses member**  
  
  Gunakan operator titik (.):  
```C
#include <stdio.h>

struct myStructure {
    int myNum;
    char myLetter;
};

int main() {
    struct myStructure s1;

    s1.myNum = 13;
    s1.myLetter = 'B';

    printf("My number: %d\n", s1.myNum);
    printf("My letter: %c\n", s1.myLetter);
    return 0;
}
```
Dengan satu struct, anda bisa membuat banyak variabel dengan nilai berbeda:  
```C
struct myStructure s1;
struct myStructure s2;

s1.myNum = 13;
s1.myLetter = 'B';

s2.myNum = 20;
s2.myLetter = 'C';
```
**Bagaimana dengan string di dalam struct?**  

String di C sebenarnya array of char, dan array tidak bisa diisi dengan operator = seperti ini:
```C
struct myStructure {
    int myNum;
    char myLetter;
    char myString[30];   // string
};

int main() {
    struct myStructure s1;
    s1.myString = "Some text";   // ERROR
    printf("My string: %s", s1.myString);
    return 0;
}
```  
Kode di atas menghasilkan error. Solusinya, pakai `strcpy()` (dari `<string.h>`):  
```C
#include <stdio.h>
#include <string.h>

struct myStructure {
    int myNum;
    char myLetter;
    char myString[30];
};

int main() {
    struct myStructure s1;
    strcpy(s1.myString, "Some text");
    printf("My string: %s", s1.myString);
    return 0;
}
```
**Sintaks yang lebih singkat**  

anda bisa mengisi member saat deklarasi, dalam satu baris, dengan daftar nilai dipisah koma di dalam {}. Dengan cara ini, strcpy() tidak diperlukan untuk string:
```C
struct myStructure s1 = {13, 'B', "Some text"};
printf("%d %c %s", s1.myNum, s1.myLetter, s1.myString);
```  
Catatan: urutan nilai harus sama dengan urutan tipe yang dideklarasikan di struct (13 untuk `int`, `B` untuk `char`, dan seterusnya).  

**Menyalin struct**  

Satu struct bisa langsung ditugaskan ke struct lain. Pada contoh ini, nilai `s1` disalin ke `s2`:  
```C
struct myStructure s1 = {13, 'B', "Some text"};
struct myStructure s2;

s2 = s1;
```
**Mengubah nilai**  
Untuk mengubah nilai, gunakan operator titik lagi. Untuk mengubah `string`, `strcpy()` kembali berguna:  
```C
struct myStructure s1 = {13, 'B', "Some text"};

s1.myNum = 30;
s1.myLetter = 'C';
strcpy(s1.myString, "Something else");

printf("%d %c %s", s1.myNum, s1.myLetter, s1.myString);
```
Mengubah nilai sangat berguna setelah menyalin struct:
```C
struct myStructure s1 = {13, 'B', "Some text"};
struct myStructure s2;

s2 = s1;   // salin nilai s1 ke s2

s2.myNum = 30;
s2.myLetter = 'C';
strcpy(s2.myString, "Something else");

printf("%d %c %s\n", s1.myNum, s1.myLetter, s1.myString);
printf("%d %c %s\n", s2.myNum, s2.myLetter, s2.myString);
```

Setelah `s2` diubah, `s1` tetap berisi nilai aslinya, karena yang disalin adalah isinya, bukan alamatnya.  
  

Lalu, apa gunanya struct? Bayangkan lo menulis program untuk menyimpan data mobil: merek, model, dan tahun. Dengan struct, lo cukup membuat satu "template Mobil" lalu memakainya untuk setiap mobil.

**Contoh dunia nyata**  

```C
#include <stdio.h>

struct Car {
    char brand[30];
    char model[30];
    int year;
};

int main() {
    struct Car car1 = {"BMW", "X5", 1999};
    struct Car car2 = {"Ford", "Mustang", 1969};
    struct Car car3 = {"Toyota", "Corolla", 2011};

    printf("%s %s %d\n", car1.brand, car1.model, car1.year);
    printf("%s %s %d\n", car2.brand, car2.model, car2.year);
    printf("%s %s %d\n", car3.brand, car3.model, car3.year);
    return 0;
}
```

## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| Struktur (Struct) di C |
|fungsi| `<string.h>`, `<stdio.h>`, `sizeof`, `strcpy()`, `offsetof()`, `stddef.h`, `memset()`. |

## Example


###  code snipet 1
**kartu data siswa**

```C
#include <stdio.h>
#include <string.h>

struct Siswa {
    char nama[30];
    int umur;
    float nilai;
};

int main() {
    struct Siswa s1;

    strcpy(s1.nama, "Budi");
    s1.umur = 13;
    s1.nilai = 85.5;

    printf("Nama: %s\n", s1.nama);
    printf("Umur: %d\n", s1.umur);
    printf("Nilai: %.1f\n", s1.nilai);
    return 0;
}
```
**Output**
```
Nama: Budi
Umur: 13
Nilai: 85.5
```
###  code snipet 2
**Menyalin dan mengubah data**  
```C
#include <stdio.h>
#include <string.h>

struct Siswa {
    char nama[30];
    int umur;
    float nilai;
};

int main() {
    struct Siswa s1 = {"Budi", 13, 85.5};
    struct Siswa s2;

    s2 = s1;                      // salin semua isi
    strcpy(s2.nama, "Sari");
    s2.nilai = 90;

    printf("%s: %.1f\n", s1.nama, s1.nilai);
    printf("%s: %.1f\n", s2.nama, s2.nilai);
    return 0;
}
```

**Output**
```C
#include <stdio.h>
#include <string.h>

struct Siswa {
    char nama[30];
    int umur;
    float nilai;
};

int main() {
    struct Siswa s1 = {"Budi", 13, 85.5};
    struct Siswa s2;

    s2 = s1;                      // salin semua isi
    strcpy(s2.nama, "Sari");
    s2.nilai = 90;

    printf("%s: %.1f\n", s1.nama, s1.nilai);
    printf("%s: %.1f\n", s2.nama, s2.nilai);
    return 0;
}
```

**Output**
```
`Budi: 85.5` dan `Sari: 90.0`.
```

###  code snipet 3
**Daftar belanja dengan harga**
```C
#include <stdio.h>

struct Barang {
    char nama[30];
    int harga;
    int jumlah;
};

int main() {
    struct Barang b[3] = {
        {"Beras", 12000, 2},
        {"Gula", 14000, 1},
        {"Telur", 2500, 10}
    };
    int total = 0;

    for (int i = 0; i < 3; i++) {
        int sub = b[i].harga * b[i].jumlah;
        printf("%s: Rp%d\n", b[i].nama, sub);
        total += sub;
    }
    printf("Total: Rp%d\n", total);
    return 0;
}
```
**Output**
```
Beras: Rp24000
Gula: Rp14000
Telur: Rp25000
Total: Rp63000
```
###  code snipet 4
**Mencari nilai tertinggi di kelas**
```C
#include <stdio.h>

struct Siswa {
    char nama[30];
    int umur;
    float nilai;
};

int main() {
    struct Siswa kelas[3] = {
        {"Ani", 12, 80},
        {"Budi", 13, 92},
        {"Citra", 12, 75}
    };
    int terbaik = 0;

    for (int i = 1; i < 3; i++) {
        if (kelas[i].nilai > kelas[terbaik].nilai) {
            terbaik = i;
        }
    }

    printf("Nilai tertinggi: %s (%.0f)\n",
           kelas[terbaik].nama, kelas[terbaik].nilai);
    return 0;
}
```

**Output**
```
Nilai tertinggi: Budi (92).
```

###  code snipet 5
**Luas dan keliling petak lahan**
```C
#include <stdio.h>

struct Petak {
    char nama[20];
    int panjang;
    int lebar;
};

int main() {
    struct Petak lahan[2] = {
        {"Sawah", 20, 15},
        {"Kebun", 8, 5}
    };

    for (int i = 0; i < 2; i++) {
        int luas = lahan[i].panjang * lahan[i].lebar;
        int keliling = 2 * (lahan[i].panjang + lahan[i].lebar);
        printf("%s: luas %d m2, keliling %d m\n",
               lahan[i].nama, luas, keliling);
    }
    return 0;
}
```

**Output**
```
Sawah: luas 300 m2, keliling 70 m
Kebun: luas 40 m2, keliling 26 m
```
## Security and Privacy

Privasi hanya relevan bila member menyimpan data pribadi. Keamanan relevan di dua titik: strcpy ke member char[] tanpa batas panjang bisa over, dan padding yang tidak terinisialisasi bisa membocorkan sisa data bila struct dikirim keluar secara raw

## Technical Summary
- definisi: Kumpulan variabel (member) dalam satu wadah; berbeda dengan array, tipe member boleh beragam.
- deklarasi: `struct myStructure { int myNum; char myLetter; }`
- fungsi yang digunakan:  `<string.h>`, `<stdio.h>`, `sizeof`, `strcpy()`, `offsetof()`, `stddef.h`, `memset()`


## Spesifications

- Padding dan alignment: setiap member harus berada di alamat kelipatan syarat penjajarannya, jadi compiler menyisipkan byte kosong.
- Mengukur ukuran dan posisi: pakai sizeof untuk ukuran dan offsetof untuk posisi member. Jangan menghitung manual.
- Pembanding: struct tidak bisa dibandingkan dengan ==; bandingkan member satu per satu.

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah seperti `gcc program.c -o program`. Di Linux dan Termux, kompilasi dengan `-lm`, misalnya `gcc program.c -o program -lm`. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |
| Portabilitas | kode yang sama berjalan di semua sistem di atas tanpa perubahan. Perbedaannya hanya pada cara kompilasi dan penulisan path file (Windows memakai `\\`) . |

## Reference

- W3Schools. (n.d.). *C Structures (structs)*. Retrieved December 30, 2026, from https://www.w3schools.com/c/c_structs.php



