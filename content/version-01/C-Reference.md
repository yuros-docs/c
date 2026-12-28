---
date: 2026-12-27T19:16:00+07:00
title: "C Reference"
group: "C Programming"
sorts: 6
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Daftar referensi keyword dan library bahasa C"
---

## General

Halaman ini merupakan daftar rujukan yang menghubungkan ke keyword, preprocessor, dan library standar. Library adalah kumpulan fungsi siap pakai.

| Header | Fungsi |
|---|---|
| `assert.h` | Memeriksa asumsi |
| `ctype.h` | Memeriksa jenis karakter |
| `errno.h` | Kode error |
| `limits.h` | Batas nilai bilangan bulat |
| `math.h` | Matematika |
| `stdbool.h` | true dan false |
| `stddef.h` | Tipe dasar seperti `size_t` |
| `stdint.h` | Integer berukuran pasti |
| `stdio.h` | Input, output, file |
| `stdlib.h` | Memori, konversi, acak |
| `string.h` | Pengolahan teks |
| `time.h` | Tanggal dan waktu |

### Cara Membaca Referensi
Bagian **Keywords** menjelaskan kata kunci bahasa, bagian **Preprocessor** menjelaskan perintah berawalan `#`, dan bagian library mengelompokkan fungsi berdasarkan header. Pilih header sesuai kebutuhan, pelajari nama fungsi, parameter, dan nilai kembaliannya, kemudian coba dalam program kecil.

## Attribute

- **Penggunaan:** tuliskan `#include <nama.h>` di bagian atas program.

## Example

###  code snipet 1

**math.h**

```c
#include <stdio.h>
#include <math.h>

int main(void) {
    printf("%.0f\n", sqrt(49.0));
    return 0;
}
```

Digunakan untuk menghitung akar kuadrat. Di Linux, tambahkan `-lm` saat kompilasi.

###  code snipet 2

**limits.h**

```c
#include <stdio.h>
#include <limits.h>

int main(void) {
    printf("%d\n", INT_MAX);
    return 0;
}
```

Menampilkan nilai maksimum tipe `int`.

###  code snipet 3

**stdint.h**

```c
#include <stdio.h>
#include <inttypes.h>

int main(void) {
    int32_t x = 100;
    printf("%" PRId32 "\n", x);
    return 0;
}
```

Menyediakan bilangan bulat berukuran pasti 32 bit (`inttypes.h` sudah memuat `stdint.h`).

###  code snipet 4

**stdlib.h**

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    printf("%d\n", abs(-8));
    return 0;
}
```

Menghitung nilai mutlak.

###  code snipet 5

**time.h**

```c
#include <stdio.h>
#include <time.h>

int main(void) {
    time_t t = time(NULL);
    printf("%s", ctime(&t));
    return 0;
}
```

Menampilkan waktu saat ini.

## Security and Privacy

Utamakan fungsi yang membatasi ukuran data, misalnya `snprintf` dibandingkan `sprintf`.

## Technical Summary

Header berisi deklarasi, sedangkan implementasinya dihubungkan pada tahap linking.

## Spesifications

- Standar: library C
- Jumlah header dalam daftar ini: 12

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| GCC + glibc | Ya | Umum di Linux |
| Mikrokontroler | Sebagian | Tidak semua library tersedia |

## Reference

- W3Schools. (n.d.). *C reference*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_ref_reference.php
