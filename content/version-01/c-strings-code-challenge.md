---
date: 2026-12-28
title: "C Strings Code Challenge"
group: "Paket 27"
sorts: 14
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Tantangan kode (Code Challenge) materi C Strings berdasarkan W3Schools."
---

## General

### Tantangan: Membuat Pesan Sapaan

Uji pemahaman Anda tentang **C strings** dengan menyelesaikan tantangan koding kecil berikut.

### Instruksi

Di dalam `main()`, selesaikan langkah-langkah berikut:

1. Deklarasikan sebuah variabel bernama `message` yang harus menyimpan sebuah string

2. Simpan teks `Hello` di dalam string tersebut

3. Cetak string tersebut menggunakan *format specifier* yang benar

```
#include <stdio.h>

int main() {
  // Write your code here

  return 0;
}

```

## Attribute

* Bahasa pemrograman: C

* Topik: Latihan / Code Challenge materi C Strings

* Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1

```
#include <stdio.h>

int main() {
  char message[] = "Hello";
  printf("%s", message);
  return 0;
}

```

### code snipet 2

```
#include <stdio.h>

int main() {
  char message[] = {'H', 'e', 'l', 'l', 'o', '\0'};
  printf("%s", message);
  return 0;
}

```

### code snipet 3

```
#include <stdio.h>

int main() {
  char message[] = "Hello";
  printf("%s\n", message);
  return 0;
}

```

### code snipet 4

```
#include <stdio.h>

int main() {
  char message[10] = "Hello";
  printf("%s", message);
  return 0;
}

```

### code snipet 5

```
#include <stdio.h>

int main() {
  char message[] = "Hello World!";
  printf("%s", message);
  return 0;
}

```

## Security and Privacy

Tidak ada dampak keamanan atau privasi khusus pada latihan pesan sapaan statis ini.

## Technical Summary

* String dideklarasikan dengan array karakter (`char message[] = "Hello";`).

* Format specifier yang digunakan untuk mencetak string adalah `%s`.

## Spesifications

* Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan | 
| ----- | ----- | ----- | 
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung | 
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal | 
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C | 

## Reference

* W3Schools. (n.d.). *C Strings Code Challenge*. https://www.w3schools.com/c/c_challenges_strings.php
