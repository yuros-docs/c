---
date: 2026-12-28
title: "C Pointer Arithmetic"
group: "3D"
sorts: 19
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai aritmetika *pointer* (*increment*, *decrement*, pengurangan/jarak, ketergantungan pada tipe data, serta perulangan)."
---

## General

### Aritmetika Pointer
**Aritmetika *pointer* (*pointer arithmetic*)** berarti mengubah nilai sebuah *pointer* agar menunjuk ke elemen lain di dalam memori.

Seperti yang kita lihat di halaman sebelumnya, elemen-elemen array disimpan berdampingan di dalam memori. Jadi, jika sebuah *pointer* menunjuk ke satu elemen, menambahkan `1` akan memindahkannya ke elemen berikutnya:

```c
int myNumbers[4] = {25, 50, 75, 100};
int *p = myNumbers;  // points to myNumbers[0]

printf("%d\n", *p);       // 25
printf("%d\n", *(p + 1)); // 50
printf("%d\n", *(p + 2)); // 75
printf("%d\n", *(p + 3)); // 100
```

### Penambahan dan Pengurangan
Kamu dapat memindahkan *pointer* menggunakan `++` dan `--` (serta `+=` / `-=`):

```c
int myNumbers[3] = {10, 20, 30};
int *p = myNumbers; // myNumbers[0]

printf("%d\n", *p); // 10
p++;                // move to myNumbers[1]
printf("%d\n", *p); // 20
p--;                // back to myNumbers[0]
printf("%d\n", *p); // 10

p += 2;             // jump to myNumbers[2]
printf("%d\n", *p); // 30
```

Ini menunjukkan bahwa kamu dapat menggerakkan *pointer* seperti sebuah *counter*: setiap kali menggunakan `p++` atau `p--`, *pointer* akan berpindah ke elemen berikutnya atau sebelumnya di dalam array.

### Pengurangan Pointer (Jarak)
Kamu dapat mengurangkan dua *pointer* yang menunjuk ke elemen di dalam **array yang sama** untuk mengetahui berapa banyak elemen di antara keduanya:

```c
int myNumbers[5] = {10, 20, 30, 40, 50};
int *start = &myNumbers[1]; // points to 20
int *end = &myNumbers[4];   // points to 50

int distance = end - start;
printf("%d\n", distance);   // 3 elements apart
```

Penjelasan:
- `start` menunjuk ke elemen kedua (`20`).
- `end` menunjuk ke elemen kelima (`50`).
- `end - start` memberikan jumlah elemen di antara keduanya: `3`.

> **Catatan:** Pengurangan *pointer* hanya berfungsi jika kedua *pointer* menunjuk ke dalam array yang sama. Hasilnya diukur dalam **jumlah elemen**, bukan byte.

### Aritmetika Pointer Bergantung pada Tipe Data
Tidak semua *pointer* bergerak dengan cara yang sama.

Saat kamu menambahkan `1` ke sebuah *pointer*, *pointer* tersebut bergerak maju sebesar ukuran tipe data yang ditunjuknya — bukan hanya 1 byte.

Sebagai contoh:
- *Pointer* `int*` bergerak sebesar ukuran sebuah integer (biasanya 4 byte).
- *Pointer* `char*` bergerak sebesar ukuran sebuah karakter (1 byte).

Jadi jika kedua *pointer* mulai di alamat memori `1000`:
- `int*` → `p + 1` akan berpindah ke alamat `1004`
- `char*` → `p + 1` akan berpindah ke alamat `1001`

Ini menunjukkan bahwa pergerakan *pointer* bergantung pada tipe data yang ditunjuknya — bukan hanya pada angka yang ditambahkan:

```c
int myNumbers[2] = {1, 2};
char letters[] = "Hi"; // 'H', 'i', '\0'

int *pi = myNumbers; // int pointer
char *pc = letters;  // char pointer

printf("%p\n", pi);
printf("%p\n", pi + 1); // moves by sizeof(int) (4 bytes)
printf("%p\n", pi + 2); // moves by sizeof(int) (4 bytes)

printf("%p\n", pc);
printf("%p\n", pc + 1); // moves by 1 byte
```

### Perulangan dengan Pointer
Pada bab sebelumnya, kamu belajar cara melakukan perulangan melalui array menggunakan `*(ptr + i)`.

Sekarang mari kita lihat cara lain — **dengan menggerakkan *pointer* itu sendiri** di dalam *loop*. Setiap kali *pointer* dinaikkan (`p++`), *pointer* akan berpindah ke elemen berikutnya di memori:

```c
int myNumbers[4] = {25, 50, 75, 100};
int *p = myNumbers;  // start of array

for (int i = 0; i < 4; i++) {
  printf("%d\n", *p);
  p++; // move to next element
}
```

Inilah yang terjadi di setiap perulangan:
- `*p` memberikan nilai elemen saat ini.
- `p++` memindahkan *pointer* ke elemen berikutnya dalam array.
- Tidak diperlukan indeks array (`i`) — *pointer* sendiri yang melacak posisinya.

> **Tip:** Cara perulangan ini umum digunakan saat bekerja langsung dengan memori, karena *pointer* itu sendiri yang bergerak melewati array alih-alih menggunakan angka indeks.

### Kesalahan Umum yang Harus Dihindari
- **Menggunakan tipe yang salah (*Using the wrong type*):** Ingat bahwa pergerakan *pointer* bergantung pada tipenya. `int*` bergerak dalam langkah 4-byte, sedangkan `char*` bergerak 1 byte sekaligus. Mencampurkannya akan menunjuk ke lokasi memori yang salah.
- ***Pointer* yang belum diinisialisasi (*Uninitialized pointers*):** Selalu pastikan *pointer* menunjuk ke sesuatu yang nyata sebelum digunakan. Menggunakan *pointer* yang tidak menunjuk ke mana pun dapat membuat program *crash*.
- **Keluar dari batas (*Going out of bounds*):** Jangan pernah menggunakan *pointer* untuk membaca atau mengubah nilai melewati akhir array, atau sebelum awal array.

Dan berhati-hatilah: *pointer* harus ditangani dengan hati-hati, karena berpotensi merusak data yang tersimpan di alamat memori lain.

## Attribute

- Bahasa pemrograman: C
- Topik: Aritmetika *pointer* (`+`, `-`, `++`, `--`, `+=`, selisih pointer, perulangan)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};
  int *p = myNumbers;

  printf("%d\n", *p);
  printf("%d\n", *(p + 1));
  printf("%d\n", *(p + 2));
  printf("%d\n", *(p + 3));
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int myNumbers[3] = {10, 20, 30};
  int *p = myNumbers;

  printf("%d\n", *p);
  p++;
  printf("%d\n", *p);
  p--;
  printf("%d\n", *p);
  p += 2;
  printf("%d\n", *p);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNumbers[5] = {10, 20, 30, 40, 50};
  int *start = &myNumbers[1];
  int *end = &myNumbers[4];

  int distance = end - start;
  printf("%d\n", distance);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int myNumbers[2] = {1, 2};
  char letters[] = "Hi";

  int *pi = myNumbers;
  char *pc = letters;

  printf("%p\n", pi);
  printf("%p\n", pi + 1);
  printf("%p\n", pc);
  printf("%p\n", pc + 1);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int myNumbers[4] = {25, 50, 75, 100};
  int *p = myNumbers;

  for (int i = 0; i < 4; i++) {
    printf("%d\n", *p);
    p++;
  }
  return 0;
}
```

## Security and Privacy

Kesalahan aritmetika *pointer* seperti *out-of-bounds access* atau menggunakan *pointer* yang belum diinisialisasi dapat menyebabkan *undefined behavior*, *crash*, dan celah keamanan memori.

## Technical Summary

- Penambahan `1` pada *pointer* menggeser alamat sebesar ukuran tipe data yang ditunjuk (`sizeof(type)`).
- Pengurangan dua *pointer* dalam array yang sama menghasilkan jarak dalam jumlah elemen.
- Hindari pencampuran tipe *pointer*, *uninitialized pointer*, dan akses di luar batas array.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh aritmetika *pointer* standar C |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Ukuran langkah tipe data bergantung pada arsitektur |

## Reference

- W3Schools. (n.d.). *C Pointer Arithmetic*. https://www.w3schools.com/c/c_pointers_arithmetic.php
