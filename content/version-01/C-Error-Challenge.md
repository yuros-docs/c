---
date: 2026-12-28T09:00:00+07:00
title: "C Error Challenge"
group: "c"
sorts: 7
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Latihan menemukan dan memperbaiki kesalahan pada kode program C melalui tantangan sederhana."
---

## General

C Error Code Challenge merupakan latihan untuk menguji pemahaman dalam menemukan dan memperbaiki kesalahan pada program bahasa C.

Pada tantangan ini, terdapat beberapa kesalahan dalam kode yang menyebabkan program tidak dapat berjalan dengan benar.

Peserta diminta untuk mengidentifikasi kesalahan dan memperbaikinya agar program dapat dikompilasi serta menghasilkan output yang sesuai.

## Attribute

Beberapa konsep yang digunakan dalam tantangan ini:

- **Semicolon (`;`)**: Tanda titik koma yang digunakan untuk mengakhiri pernyataan dalam bahasa C.
- **Variable**: Tempat untuk menyimpan nilai atau data.
- **`printf()`**: Fungsi untuk menampilkan output ke layar.
- **`main()`**: Fungsi utama yang menjadi titik awal eksekusi program C.
- **`return 0;`**: Pernyataan untuk mengakhiri fungsi `main()` dengan menunjukkan bahwa program selesai tanpa kesalahan.
- **Closing Brace (`}`)**: Kurung kurawal penutup untuk mengakhiri blok kode.

## Example

### Code Snippet 1 - Challenge Code

Berikut kode program yang memiliki beberapa kesalahan dan perlu diperbaiki.

```c
#include <stdio.h>

int main() {
  int myNum = 5
  printf("%d", x);

  return 0;
```

**Kesalahan yang ditemukan:**

1. Tidak terdapat tanda titik koma (`;`) setelah deklarasi variabel `myNum`.
2. Fungsi `printf()` menggunakan variabel `x`, padahal variabel yang dideklarasikan adalah `myNum`.
3. Fungsi `main()` harus diakhiri dengan `return 0;`.
4. Program belum memiliki kurung kurawal penutup `}`.

### Code Snippet 2 - Step-by-Step Solution

Perbaikan dilakukan melalui beberapa langkah:

**1. Menambahkan titik koma**

```c
int myNum = 5;
```

Titik koma ditambahkan untuk mengakhiri pernyataan deklarasi variabel.

**2. Memperbaiki fungsi `printf()`**

```c
printf("%d", myNum);
```

Variabel `x` diganti menjadi `myNum` agar sesuai dengan variabel yang telah dideklarasikan.

**3. Menambahkan `return 0;`**

```c
return 0;
```

Pernyataan ini digunakan untuk mengakhiri fungsi `main()` dengan status keberhasilan.

**4. Menambahkan kurung kurawal penutup**

```c
}
```

Kurung kurawal penutup digunakan untuk mengakhiri blok fungsi `main()`.

### Code Snippet 3 - Final Solution

Berikut kode program setelah seluruh kesalahan diperbaiki.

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

Tantangan ini berfokus pada kesalahan dasar dalam penulisan kode C. Walaupun sederhana, kesalahan sintaks dan penggunaan variabel dapat menyebabkan program gagal dikompilasi atau menghasilkan output yang tidak sesuai.

Untuk menghindari kesalahan:

- Pastikan setiap pernyataan diakhiri dengan titik koma.
- Gunakan variabel yang sudah dideklarasikan.
- Pastikan setiap blok kode memiliki kurung kurawal pembuka dan penutup.
- Periksa kembali kode sebelum melakukan kompilasi.

## Technical Summary

C Error Code Challenge menguji kemampuan dasar dalam menemukan dan memperbaiki kesalahan program.

Kesalahan yang diperbaiki meliputi tanda titik koma yang hilang, penggunaan variabel yang salah, pengembalian nilai pada fungsi `main()`, dan kurung kurawal penutup yang belum tersedia.

Setelah seluruh kesalahan diperbaiki, program dapat dikompilasi dan menghasilkan output berupa angka `5`.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Bahasa Pemrograman | C |
| Header Library | `stdio.h` |
| Fungsi Utama | `main()` |
| Fungsi Output | `printf()` |
| Variabel | `myNum` |
| Tipe Data | `int` |
| Nilai Variabel | `5` |
| Format Output | `%d` |
| Return Value | `0` |
| Jenis Latihan | Debugging dan perbaikan kode |

## Compatibility

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| GCC | Didukung | Dapat digunakan untuk mengompilasi program C. |
| Clang | Didukung | Mendukung kompilasi kode C. |
| Visual Studio | Didukung | Dapat digunakan untuk menulis dan menjalankan program C. |
| Code::Blocks | Didukung | Mendukung pengembangan program C. |
| Visual Studio Code | Didukung | Dapat digunakan dengan compiler C yang sesuai. |
| Linux | Didukung | Dapat menjalankan program menggunakan compiler C. |
| Windows | Didukung | Dapat menjalankan program melalui compiler C. |
| macOS | Didukung | Mendukung pengembangan program C. |

## Reference

W3Schools. (n.d.). *C error code challenge*. W3Schools.
