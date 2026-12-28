---
date: 2026-12-27T19:16:00+07:00
title: "C Compiler"
group: "C Programming"
sorts: 2
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Penulisan dan eksekusi kode C melalui peramban"
---

## General

Compiler adalah program yang menerjemahkan kode bahasa C menjadi bahasa mesin yang dipahami komputer. Melalui halaman ini, kode dapat dicoba tanpa instalasi: pilih **Try it Yourself**, tulis kode, lalu tekan **Run**.

### Cara Menggunakan
1. Tekan **Try it Yourself** untuk membuka editor.
2. Tulis atau ubah kode C.
3. Tekan **Run** untuk melihat keluaran.

### Manfaat
Compiler daring cocok untuk pemula dan untuk mencoba potongan kode secara cepat. Bagi yang belum mengenal C, disarankan mempelajari tutorial dari awal terlebih dahulu.

### Membaca Kesalahan
Jika kompilasi gagal, baca pesan kesalahan yang pertama, periksa nomor barisnya, lalu pastikan tanda titik koma, kurung, dan nama variabel sudah benar.

## Attribute

- **Editor:** area untuk menulis kode.
- **Tombol Run:** menjalankan kode.
- **Output:** area yang menampilkan hasil program.

## Example

###  code snipet 1

**Menampilkan salam**

```c
#include <stdio.h>

int main(void) {
    printf("Halo, Chavia Alayda Putri!\n");
    return 0;
}
```

Fungsi `main` merupakan titik awal program, sedangkan `printf` digunakan untuk menampilkan teks.

###  code snipet 2

**Variabel**

```c
#include <stdio.h>

int main(void) {
    int buku = 3;
    printf("Jumlah buku: %d\n", buku);
    return 0;
}
```

Variabel adalah tempat penyimpanan data yang diberi nama. `%d` digunakan untuk menampilkan bilangan bulat.

###  code snipet 3

**Masukan bilangan**

```c
#include <stdio.h>

int main(void) {
    int umur;
    if (scanf("%d", &umur) != 1) return 1;
    printf("Umur: %d\n", umur);
    return 0;
}
```

`scanf` membaca masukan pengguna, dan `&` menyatakan alamat variabel.

###  code snipet 4

**Masukan teks**

```c
#include <stdio.h>

int main(void) {
    char nama[30];
    if (!fgets(nama, sizeof nama, stdin)) return 1;
    printf("Halo %s", nama);
    return 0;
}
```

`fgets` relatif aman karena membatasi panjang teks yang dibaca.

###  code snipet 5

**Perulangan**

```c
#include <stdio.h>

int main(void) {
    for (int i = 1; i <= 3; i++)
        printf("Baris %d\n", i);
    return 0;
}
```

Perulangan digunakan untuk menjalankan perintah secara berulang.

## Security and Privacy

Jangan memasukkan kata sandi, data pribadi, atau kode rahasia ke dalam compiler daring. Hindari `gets()` dan gunakan `fgets()`.

## Technical Summary

Tahapan kompilasi adalah preprocessing, compile, assembly, dan linking, kemudian program dijalankan. Di komputer lokal: `gcc halo.c -o halo && ./halo`.

## Spesifications

- Bahasa: C
- Kebutuhan: peramban dan internet
- Ekstensi berkas: `.c`

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| Linux | Ya | `gcc` atau `clang` |
| Windows | Ya | MinGW atau WSL |
| macOS | Ya | Clang dari Command Line Tools |

## Reference

- W3Schools. (n.d.). *C online compiler*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_compiler.php
