---
date: 2026-12-27T19:16:00+07:00
title: "C Interview Q&A"
group: "C Programming"
sorts: 5
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Topik penting dalam wawancara pemrograman C"
---

## General

Halaman ini berisi tanya jawab wawancara dari tingkat dasar hingga pointer dan memori, disertai kuis. Berikut rangkuman topik pentingnya.

| Pertanyaan | Jawaban |
|---|---|
| Apa perbedaan `=` dan `==`? | `=` memberikan nilai, sedangkan `==` membandingkan nilai |
| Apa perbedaan `while` dan `do while`? | `while` memeriksa kondisi sebelum berjalan, sedangkan `do while` berjalan minimal satu kali |
| Apa perbedaan `malloc` dan `calloc`? | `calloc` mengisi memori dengan nol, sedangkan `malloc` tidak |
| Apa itu memory leak? | Memori yang dialokasikan tetapi tidak dibebaskan |
| Apa perbedaan `struct` dan `union`? | Anggota `struct` memiliki ruang masing-masing, sedangkan anggota `union` berbagi ruang |
| Apa itu rekursi? | Fungsi yang memanggil dirinya sendiri dan harus memiliki kondisi berhenti |

### Cakupan Materi
- **Dasar:** `#include` menyisipkan isi header, dan `main` mengembalikan bilangan bulat sebagai status program kepada sistem operasi.
- **Tipe data dan operator:** setiap tipe memiliki ukuran dan format tampilan masing-masing.
- **Kondisi dan perulangan:** menentukan alur jalannya program.
- **Array dan string:** data berurutan, dengan string diakhiri `\0`.
- **Pointer:** menyimpan alamat memori dan memungkinkan fungsi mengubah data asli.
- **Fungsi:** memecah program menjadi bagian yang dapat digunakan ulang.
- **Manajemen memori:** memori yang dialokasikan wajib dibebaskan.
- **Struktur data:** `struct` mengelompokkan data yang berkaitan.

### Persiapan Wawancara
Jawablah dengan singkat, berikan contoh, dan jelaskan risiko yang mungkin terjadi.

## Attribute

- **Topik:** dasar, tipe data, perulangan, array, string, pointer, fungsi, memori, dan struct.
- **Bentuk:** jawaban singkat, contoh kode, dan kuis.

## Example

###  code snipet 1

**Menukar nilai**

```c
#include <stdio.h>

void tukar(int *a, int *b) {
    int t = *a;
    *a = *b;
    *b = t;
}

int main(void) {
    int x = 1, y = 9;
    tukar(&x, &y);
    printf("%d %d\n", x, y);
    return 0;
}
```

Alamat variabel dikirim ke fungsi agar nilai aslinya dapat diubah.

###  code snipet 2

**Faktorial dengan rekursi**

```c
#include <stdio.h>

unsigned long faktorial(unsigned n) {
    return n <= 1 ? 1 : n * faktorial(n - 1);
}

int main(void) {
    printf("%lu\n", faktorial(5));
    return 0;
}
```

Kondisi `n <= 1` menjadi titik henti rekursi.

###  code snipet 3

**malloc dan free**

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *a = malloc(3 * sizeof *a);
    if (a == NULL) return 1;
    a[0] = 7;
    printf("%d\n", a[0]);
    free(a);
    a = NULL;
    return 0;
}
```

Memori dialokasikan, diperiksa, digunakan, lalu dibebaskan.

###  code snipet 4

**Membandingkan string**

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char a[] = "rak", b[] = "rak";
    if (strcmp(a, b) == 0) puts("Sama");
    return 0;
}
```

Gunakan `strcmp`, karena `==` hanya membandingkan alamat.

###  code snipet 5

**Variabel static**

```c
#include <stdio.h>

void hitung(void) {
    static int n = 0;
    printf("%d\n", ++n);
}

int main(void) {
    hitung();
    hitung();
    return 0;
}
```

Variabel `static` mempertahankan nilainya antar pemanggilan fungsi.

## Security and Privacy

Topik yang sering ditanyakan meliputi buffer overflow, pointer NULL, dan dangling pointer (pointer yang menunjuk ke memori yang sudah dibebaskan).

## Technical Summary

Undefined behavior berarti standar C tidak menjamin hasil program. Program dapat terlihat normal atau berhenti mendadak.

## Spesifications

- Tingkat: pemula
- Kegunaan: persiapan magang atau kerja

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| C11 / C17 | Ya | Contoh sesuai standar C11 |
| C++ | Sebagian | Misalnya, hasil `malloc` harus di-cast |

## Reference

- W3Schools. (n.d.). *C interview questions*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_interview_questions.php
