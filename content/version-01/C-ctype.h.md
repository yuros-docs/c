---
date: 2026-12-27T19:16:00+07:00
title: "C <ctype.h>"
group: "C Programming"
sorts: 10
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Fungsi untuk memeriksa dan mengubah karakter"
---

## General

Library `ctype.h` menyediakan fungsi untuk memeriksa jenis karakter, seperti huruf, angka, spasi, atau tanda baca, serta mengubah besar kecilnya huruf.

| Fungsi | Fungsi |
|---|---|
| `isalnum` | Huruf atau angka |
| `isalpha` | Huruf |
| `isblank` | Spasi atau tab |
| `iscntrl` | Karakter kontrol |
| `isdigit` | Angka 0 sampai 9 |
| `isgraph` | Karakter yang terlihat (bukan spasi) |
| `islower` / `isupper` | Huruf kecil / besar |
| `isprint` | Bisa dicetak, termasuk spasi |
| `ispunct` | Tanda baca |
| `isspace` | Spasi, enter, tab |
| `isxdigit` | Digit heksadesimal |
| `tolower` / `toupper` | Mengubah menjadi huruf kecil / besar |

### Cara Penggunaan
Sertakan `#include <ctype.h>`, lalu berikan satu karakter kepada fungsi. Untuk teks, periksa karakter satu per satu dengan perulangan. Fungsi `tolower` dan `toupper` tidak mengubah variabel asli, sehingga hasilnya perlu disimpan kembali.

## Attribute

- **Masukan:** satu karakter.
- **Hasil fungsi `is...`:** selain nol berarti benar, nol berarti salah.

## Example

###  code snipet 1

**Mengubah menjadi huruf kapital**

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[] = "chavia";
    for (int i = 0; s[i]; i++)
        s[i] = (char)toupper((unsigned char)s[i]);
    puts(s);
    return 0;
}
```

Setiap karakter diubah satu per satu.

###  code snipet 2

**Menghitung angka**

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[] = "ISBN 978-602";
    int n = 0;
    for (int i = 0; s[i]; i++)
        if (isdigit((unsigned char)s[i])) n++;
    printf("%d\n", n);
    return 0;
}
```

Dapat digunakan untuk memeriksa nomor katalog.

###  code snipet 3

**Menghapus spasi**

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[] = "a b c";
    for (int i = 0; s[i]; i++)
        if (!isspace((unsigned char)s[i])) putchar(s[i]);
    putchar('\n');
    return 0;
}
```

Karakter spasi dilewati saat pencetakan.

###  code snipet 4

**Validasi kode**

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[] = "AB12";
    int valid = 1;
    for (int i = 0; s[i]; i++)
        if (!isalnum((unsigned char)s[i])) valid = 0;
    puts(valid ? "Valid" : "Tidak valid");
    return 0;
}
```

Hanya huruf dan angka yang dianggap valid.

###  code snipet 5

**Menghitung tanda baca**

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[] = "Halo, Chavia! Apa kabar?";
    int n = 0;
    for (int i = 0; s[i]; i++)
        if (ispunct((unsigned char)s[i])) n++;
    printf("%d\n", n);
    return 0;
}
```

Koma dan tanda tanya turut dihitung.

## Security and Privacy

Lakukan cast ke `unsigned char` seperti pada contoh, karena nilai `char` negatif dapat menimbulkan undefined behavior.

## Technical Summary

Perilaku fungsi dapat dipengaruhi oleh *locale*. Locale bawaan adalah `C`.

## Spesifications

- Header: `<ctype.h>`

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| C standar | Ya | Tersedia sejak C89 |
| UTF-8 | Sebagian | Tidak cocok untuk karakter multibyte |
| C++ | Ya | Melalui `<cctype>` |

## Reference

- W3Schools. (n.d.). *C ctype (ctype.h) library*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_ref_ctype.php
