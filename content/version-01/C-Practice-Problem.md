---
date: 2026-12-27T19:16:00+07:00
title: "C Practice Problems"
group: "C Programming"
sorts: 1
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Halaman latihan soal pemrograman bahasa C"
---

## General

Halaman ini menyediakan latihan pemrograman C. Pengguna membaca soal, menulis kode, mengirimkannya, lalu memperoleh penilaian secara otomatis. Soal terbagi ke dalam tingkat Easy, Medium, dan Hard, serta tersedia soal mingguan. Topiknya beragam, mulai dari penentuan bilangan ganjil atau genap hingga sandi Caesar dan pengurutan data.

### Cara Kerja Latihan
Setiap soal menyediakan kode awal. Program yang ditulis harus membaca masukan dan mencetak keluaran yang tepat. Setelah dikirim, program diuji dengan beberapa kasus uji tersembunyi, sehingga solusi harus berlaku untuk berbagai masukan, bukan hanya satu contoh.

### Contoh Jenis Soal
Soal mudah mencakup menyapa pengguna berdasarkan nama, konversi suhu, dan penentuan ganjil atau genap. Soal lain melatih percabangan, perulangan, fungsi, pengolahan teks, dan pengurutan data.

### Saran Pengerjaan
Pahami format masukan dan keluaran, tulis solusi sederhana terlebih dahulu, lalu uji dengan nilai batas seperti nol, bilangan negatif, atau teks kosong.

## Attribute

- **Tingkat kesulitan:** Easy (20 XP), Medium (50 XP), dan Hard (100 XP). XP merupakan poin yang diperoleh pengguna.
- **Penilaian:** kode diuji dengan beberapa masukan tersembunyi. Jawaban yang benar sebagian memperoleh nilai sebagian.
- **Akun:** pengguna perlu masuk (login) untuk membuka seluruh soal dan menyimpan kemajuan.

## Example

###  code snipet 1

**Menentukan bilangan ganjil atau genap**

```c
#include <stdio.h>

int main(void) {
    int n;
    if (scanf("%d", &n) != 1) return 1;
    printf("%s\n", n % 2 == 0 ? "Genap" : "Ganjil");
    return 0;
}
```

Operator `%` menghasilkan sisa bagi. Bilangan yang habis dibagi 2 adalah bilangan genap.

###  code snipet 2

**Konversi Celsius ke Fahrenheit**

```c
#include <stdio.h>

int main(void) {
    double c;
    if (scanf("%lf", &c) != 1) return 1;
    printf("%.1f F\n", c * 9 / 5 + 32);
    return 0;
}
```

Suhu dikalikan 9/5, kemudian ditambah 32.

###  code snipet 3

**FizzBuzz**

```c
#include <stdio.h>

int main(void) {
    for (int i = 1; i <= 15; i++) {
        if (i % 15 == 0) puts("FizzBuzz");
        else if (i % 3 == 0) puts("Fizz");
        else if (i % 5 == 0) puts("Buzz");
        else printf("%d\n", i);
    }
    return 0;
}
```

Kelipatan 3 dicetak sebagai Fizz, kelipatan 5 sebagai Buzz, dan kelipatan keduanya sebagai FizzBuzz.

###  code snipet 4

**Mencari bilangan terbesar**

```c
#include <stdio.h>

int main(void) {
    int a[] = {4, 17, 9, 2};
    int max = a[0];
    for (int i = 1; i < 4; i++)
        if (a[i] > max) max = a[i];
    printf("%d\n", max);
    return 0;
}
```

Elemen pertama dianggap terbesar, lalu diperbarui jika ditemukan nilai yang lebih besar.

###  code snipet 5

**Memeriksa palindrom**

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char s[] = "katak";
    size_t n = strlen(s);
    int sama = 1;
    for (size_t i = 0; i < n / 2; i++)
        if (s[i] != s[n - 1 - i]) sama = 0;
    puts(sama ? "Palindrom" : "Bukan");
    return 0;
}
```

Karakter dari depan dan belakang dibandingkan hingga mencapai bagian tengah.

## Security and Privacy

Masukan pengguna perlu selalu diperiksa, misalnya dengan mengecek hasil `scanf` seperti pada contoh 1 dan 2. Untuk akun situs latihan, disarankan menggunakan kata sandi yang berbeda dari akun penting lainnya.

## Technical Summary

Alur program adalah membaca masukan, mengolahnya, lalu mencetak keluaran. Keluaran harus sesuai dengan format yang diminta soal.

## Spesifications

- Bahasa: C
- Dijalankan melalui peramban
- Penilaian otomatis menggunakan beberapa kasus uji

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| GCC / Clang | Ya | Seluruh contoh dapat dikompilasi secara lokal |
| Peramban ponsel | Ya | Penulisan kode lebih nyaman di laptop |
| Luring (offline) | Tidak | Situs latihan memerlukan internet |

## Reference

- W3Schools. (n.d.). *Practice C coding problems*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_practice.php
