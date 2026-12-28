---
date: 2026-12-27T19:16:00+07:00
title: "C <assert.h>"
group: "C Programming"
sorts: 9
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Pemeriksaan asumsi program menggunakan assert"
---

## General

`assert` digunakan untuk memastikan suatu kondisi bernilai benar. Jika kondisinya salah, program dihentikan dan pesan kesalahan ditampilkan. Selain itu, `static_assert` melakukan pemeriksaan saat kompilasi, sedangkan `NDEBUG` menonaktifkan `assert`.

### Kapan Digunakan
`assert` digunakan untuk menemukan kesalahan logika milik programmer selama pengujian, misalnya indeks yang seharusnya tidak mungkin negatif. Kesalahan yang wajar terjadi saat program dipakai, seperti berkas tidak ditemukan atau masukan keliru, sebaiknya ditangani dengan `if` dan pesan yang jelas.

## Attribute

- `assert(kondisi)`: pemeriksaan saat program berjalan.
- `static_assert(kondisi, pesan)`: pemeriksaan saat kompilasi (C11).
- `NDEBUG`: didefinisikan sebelum `#include <assert.h>` untuk menonaktifkan `assert`.

## Example

###  code snipet 1

**assert dasar**

```c
#include <stdio.h>
#include <assert.h>

int main(void) {
    int stok = 5;
    assert(stok >= 0);
    printf("Stok buku Chavia: %d\n", stok);
    return 0;
}
```

Kondisi bernilai benar sehingga program berlanjut.

###  code snipet 2

**assert di dalam fungsi**

```c
#include <assert.h>
#include <stdio.h>

int bagi(int a, int b) {
    assert(b != 0);
    return a / b;
}

int main(void) {
    printf("%d\n", bagi(10, 2));
    return 0;
}
```

Mencegah pembagian dengan nol.

###  code snipet 3

**Pesan tambahan**

```c
#include <stdio.h>
#include <assert.h>

int main(void) {
    int umur = 20;
    assert(umur > 0 && "umur harus positif");
    printf("%d\n", umur);
    return 0;
}
```

Teks tersebut ikut ditampilkan jika pemeriksaan gagal.

###  code snipet 4

**static_assert**

```c
#include <stdio.h>
#include <assert.h>

int main(void) {
    static_assert(sizeof(int) >= 2, "int terlalu kecil");
    puts("Lolos");
    return 0;
}
```

Jika pemeriksaan gagal, proses kompilasi dihentikan.

###  code snipet 5

**Menonaktifkan assert**

```c
#define NDEBUG
#include <assert.h>
#include <stdio.h>

int main(void) {
    assert(0);
    puts("Tetap jalan");
    return 0;
}
```

Dengan `NDEBUG`, pemeriksaan `assert` diabaikan.

## Security and Privacy

`assert` tidak boleh digunakan untuk memvalidasi masukan pengguna karena dapat dinonaktifkan. Jangan meletakkan perintah penting di dalamnya.

## Technical Summary

Jika gagal, `assert` menulis pesan ke stderr lalu memanggil `abort()`.

## Spesifications

- Header: `<assert.h>`
- `static_assert`: tersedia sejak C11

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| C99 | Sebagian | `assert` tersedia, `static_assert` belum |
| C11 | Ya | Lengkap |
| C++ | Ya | Melalui `<cassert>` |

## Reference

- W3Schools. (n.d.). *C assert (assert.h) library*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_ref_assert.php
