---
date: 2026-12-28T09:00:00+07:00
title: "C Errors"
group: "c"
sorts: 6
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Mengenal kesalahan umum dalam pemrograman C, jenis error, serta cara menghindari dan memperbaikinya."
---

## General

Bahkan pengembang C yang berpengalaman masih bisa melakukan kesalahan. Hal terpenting adalah mempelajari cara menemukan dan memperbaikinya.

Dokumentasi ini membahas kesalahan umum (*common errors*) dan tips debugging untuk membantu memahami penyebab kesalahan serta cara mengatasinya.

Secara umum, kesalahan dalam bahasa C dibagi menjadi dua jenis:

1. **Compile-Time Errors**: Kesalahan yang menyebabkan program tidak dapat dikompilasi.
2. **Runtime Errors**: Kesalahan yang terjadi ketika program berhasil dikompilasi, tetapi mengalami crash atau berperilaku tidak sesuai harapan.

## Attribute

Beberapa jenis kesalahan yang umum ditemukan dalam pemrograman C:

- **Compile-Time Error**: Kesalahan yang terdeteksi saat proses kompilasi.
- **Runtime Error**: Kesalahan yang terjadi ketika program sedang dijalankan.
- **Missing Semicolon**: Tidak adanya tanda titik koma (`;`) pada akhir pernyataan.
- **Undeclared Variable**: Penggunaan variabel yang belum dideklarasikan.
- **Mismatched Types**: Ketidaksesuaian tipe data, misalnya memasukkan teks ke dalam variabel bertipe `int`.
- **Division by Zero**: Operasi pembagian dengan angka nol.
- **Out-of-Bounds Access**: Mengakses elemen array di luar batas indeks yang tersedia.
- **Undefined Behavior**: Perilaku program yang tidak dapat dipastikan oleh bahasa C.
- **Debugging**: Proses mencari, menganalisis, dan memperbaiki kesalahan pada program.

## Example

Contoh kesalahan umum dalam bahasa C beserta hasil dan cara memperbaikinya.

### Code Snippet 1 - Missing Semicolon

Kesalahan terjadi karena tidak adanya tanda titik koma (`;`) setelah deklarasi variabel.

**Contoh kode yang salah:**

```c
#include <stdio.h>

int main() {
  int x = 5
  printf("%d", x);
  return 0;
}
```

**Hasil error:**

```text
prog.c: In function 'main':
prog.c:5:3: error: expected ',' or ';' before 'printf'
```

**Penjelasan:**

Compiler menunjukkan lokasi kesalahan pada baris 5, kolom 3. Simbol `^` pada pesan error menandai lokasi tempat compiler menemukan masalah.

Walaupun kesalahan sebenarnya berada pada baris 4, pesan error muncul pada baris 5 karena compiler baru menyadari adanya kesalahan ketika membaca perintah berikutnya.

**Perbaikan:**

```c
#include <stdio.h>

int main() {
  int x = 5;
  printf("%d", x);
  return 0;
}
```

### Code Snippet 2 - Using Undeclared Variables

Kesalahan terjadi ketika program menggunakan variabel yang belum dideklarasikan.

**Contoh kode yang salah:**

```c
#include <stdio.h>

int main() {
  printf("%d", myVar);
  return 0;
}
```

**Hasil error:**

```text
error: 'myVar' undeclared
```

**Penjelasan:**

Variabel `myVar` belum dibuat atau dideklarasikan sebelum digunakan.

**Perbaikan:**

```c
#include <stdio.h>

int main() {
  int myVar = 10;
  printf("%d", myVar);
  return 0;
}
```

### Code Snippet 3 - Mismatched Types

Kesalahan terjadi ketika tipe data yang diberikan tidak sesuai dengan tipe data variabel.

**Contoh kode yang salah:**

```c
#include <stdio.h>

int main() {
  int x = "Hello";
  return 0;
}
```

**Hasil error:**

```text
error: initialization makes integer from pointer without a cast
```

**Penjelasan:**

Variabel `x` menggunakan tipe data `int`, tetapi nilai yang diberikan berupa teks atau string `"Hello"`.

**Perbaikan:**

```c
#include <stdio.h>

int main() {
  char x[] = "Hello";
  printf("%s", x);
  return 0;
}
```

### Code Snippet 4 - Common Runtime Errors

Runtime error terjadi ketika program berhasil dikompilasi, tetapi mengalami crash atau menghasilkan perilaku yang tidak diharapkan.

**1. Dividing by Zero**

Pembagian bilangan bulat dengan nol dapat menyebabkan program mengalami kesalahan saat dijalankan.

```c
#include <stdio.h>

int main() {
  int x = 10;
  int y = 0;
  int result = x / y;
  printf("%d\n", result);
  return 0;
}
```

**Penjelasan:**

Operasi `x / y` tidak dapat dilakukan karena nilai `y` adalah nol.

**2. Accessing Out-of-Bounds Array Elements**

Bahasa C tidak secara otomatis memeriksa apakah indeks array masih berada dalam batas yang tersedia.

```c
#include <stdio.h>

int main() {
  int numbers[3] = {1, 2, 3};
  printf("%d\n", numbers[8]);
  return 0;
}
```

**Penjelasan:**

Array `numbers` hanya memiliki tiga elemen dengan indeks 0 sampai 2. Mengakses indeks 8 dapat menghasilkan angka acak atau menyebabkan program mengalami crash.

**3. Using Freed Memory**

Kesalahan terjadi ketika program mencoba mengakses memori yang sudah dibebaskan menggunakan `free()`.

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
  int* ptr = malloc(sizeof(int));
  *ptr = 10;
  free(ptr);
  printf("%d\n", *ptr);
  return 0;
}
```

**Penjelasan:**

Setelah `free(ptr)` dijalankan, memori yang digunakan oleh pointer telah dibebaskan. Mengaksesnya kembali dapat menghasilkan nilai yang tidak dapat dipastikan atau menyebabkan program mengalami crash.

Kondisi ini disebut **Undefined Behavior**, yaitu perilaku yang hasilnya tidak ditentukan oleh bahasa C.

### Code Snippet 5 - Good Habits to Avoid Errors

Beberapa kebiasaan yang dapat membantu menghindari kesalahan dalam pemrograman C:

1. Selalu inisialisasi variabel sebelum digunakan.
2. Gunakan nama variabel yang mudah dipahami.
3. Jaga kode tetap rapi dan gunakan indentasi agar terorganisasi.
4. Buat fungsi yang singkat dan memiliki tujuan yang jelas.
5. Periksa apakah perulangan dan kondisi berjalan sesuai harapan.
6. Baca pesan error dengan teliti karena biasanya pesan tersebut memberikan petunjuk lokasi masalah.

**Contoh kode yang benar:**

```c
#include <stdio.h>

int main() {
  int myNum = 5;
  printf("%d", myNum);

  return 0;
}
```

**Output:**

```text
5
```

## Security and Privacy

Kesalahan dalam pemrograman C dapat memengaruhi keamanan program, terutama ketika program mengakses memori secara tidak benar.

Beberapa hal yang perlu diperhatikan:

- Hindari mengakses indeks array di luar batas.
- Pastikan variabel sudah diinisialisasi sebelum digunakan.
- Hindari penggunaan pointer yang mengarah ke memori yang sudah dibebaskan.
- Periksa kondisi pembagian agar tidak terjadi pembagian dengan nol.
- Periksa pesan error dan lakukan debugging sebelum program digunakan.

Kesalahan pengelolaan memori dan akses data dapat menyebabkan program tidak stabil serta berpotensi menimbulkan celah keamanan.

## Technical Summary

Kesalahan dalam bahasa C dapat terjadi pada tahap kompilasi maupun saat program dijalankan.

Compile-time errors biasanya disebabkan oleh kesalahan penulisan sintaks, variabel yang belum dideklarasikan, dan ketidaksesuaian tipe data.

Sementara itu, runtime errors dapat disebabkan oleh pembagian dengan nol, akses array di luar batas, serta penggunaan memori yang sudah dibebaskan.

Untuk mengurangi kesalahan, programmer perlu membiasakan diri menulis kode yang rapi, menginisialisasi variabel, menggunakan tipe data yang sesuai, dan membaca pesan error dengan teliti.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa Pemrograman | C |
| Jenis Error | Compile-Time Error dan Runtime Error |
| Compiler | GCC, Clang, dan compiler C lainnya |
| Header Library | `stdio.h`, `stdlib.h` |
| Tipe Data | `int`, `char` |
| Konsep yang Digunakan | Variabel, array, pointer, fungsi, dan operasi aritmatika |
| Debugging | Pemeriksaan pesan error dan perbaikan kode |

## Compatibility

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| C Compiler | Didukung | Digunakan untuk mengompilasi program C. |
| GCC | Didukung | Dapat mendeteksi berbagai kesalahan kompilasi. |
| Clang | Didukung | Dapat digunakan untuk kompilasi dan pemeriksaan kode C. |
| Visual Studio Code | Didukung | Dapat digunakan sebagai editor kode dengan konfigurasi compiler C. |
| Linux | Didukung | Mendukung berbagai compiler C. |
| Windows | Didukung | Dapat menjalankan program C melalui compiler yang tersedia. |
| macOS | Didukung | Mendukung pengembangan C menggunakan compiler seperti Clang. |

## Reference

W3Schools. (n.d.). *C errors*. W3Schools. https://www.w3schools.com/c/c_errors.php

