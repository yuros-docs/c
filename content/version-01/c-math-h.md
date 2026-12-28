---
title: C <math.h>
group: C Reference
sorts: 3
terms: programming
owner: Al Zahra Refiani
description: Catatan referensi tentang header <math.h> untuk menjalankan berbagai operasi matematika seperti akar, pangkat, pembulatan, dan trigonometri di bahasa C.
---

## General

Secara bawaan, bahasa C cuma punya operator hitung dasar seperti tambah (`+`), kurang (`-`), kali (`*`), bagi (`/`), dan sisa bagi (`%`). Kalau kita butuh perhitungan yang lebih rumit—misalnya mencari akar kuadrat, pangkat, pembulatan angka desimal, logaritma, sampai trigonometri—kita harus memanggil pustaka tambahan dari header `<math.h>`.
Hampir semua fungsi di dalam `<math.h>` bekerja memakai tipe data desimal presisi ganda (`double`), walaupun ada juga versi khusus untuk `float` (ditambah akhiran huruf `f`, seperti `sqrtf()`) dan `long double` (ditambah akhiran huruf `l`, seperti `sqrtl()`). Dengan menyertakan `#include <math.h>`, rumus-rumus hitungan teknik maupun koordinat bisa langsung dipakai tanpa perlu bikin logika perhitungannya dari nol.

## Attribute

Berikut adalah kelompok fungsi matematika yang paling sering dipakai di dalam header `<math.h>`:

* **Fungsi Pangkat & Akar:**
  * `sqrt(x)`: Menghitung akar kuadrat dari `x`.
  * `cbrt(x)`: Menghitung akar pangkat tiga dari `x`.
  * `pow(x, y)`: Menghitung hasil `x` dipangkatkan `y`.
  * `hypot(x, y)`: Menghitung panjang sisi miring segitiga siku-siku ($\sqrt{x^2 + y^2}$).
* **Fungsi Pembulatan & Nilai Mutlak:**
  * `ceil(x)`: Membulatkan angka desimal `x` ke atas ke bilangan bulat terdekat.
  * `floor(x)`: Membulatkan angka desimal `x` ke bawah ke bilangan bulat terdekat.
  * `round(x)`: Membulatkan `x` ke bilangan bulat terdekat sesuai aturan pembulatan biasa.
  * `fabs(x)`: Mengubah angka desimal `x` menjadi nilai positif (nilai mutlak).
* **Fungsi Eksponensial & Logaritma:**
  * `exp(x)`: Menghitung nilai eksponensial natural ($e^x$).
  * `log(x)`: Menghitung logaritma natural (basis $e$) dari `x`.
  * `log10(x)`: Menghitung logaritma basis 10 dari `x`.
* **Fungsi Trigonometri (dalam satuan radian):**
  * `sin(x)`, `cos(x)`, `tan(x)`: Menghitung nilai sinus, kosinus, dan tangen dari sudut `x`.

## Example

### code snipet 1

Contoh dasar dari W3Schools untuk mencoba fungsi akar kuadrat (`sqrt`), pembulatan ke atas (`ceil`), pembulatan ke bawah (`floor`), dan perpangkatan (`pow`).

```c
#include <stdio.h>
#include <math.h>

int main() {
    printf("Akar kuadrat dari 16: %.2f\n", sqrt(16));
    printf("Pembulatan ke atas 1.4: %.2f\n", ceil(1.4));
    printf("Pembulatan ke bawah 1.4: %.2f\n", floor(1.4));
    printf("Hasil 4 pangkat 3: %.2f\n", pow(4, 3));
    return 0;
}
```
**Penjelasan:** Program menjalankan empat fungsi dasar dari `<math.h>` dan menampilkan hasilnya dengan format dua angka di belakang koma.

### code snipet 2

Contoh mandiri untuk menghitung jarak lurus antara dua titik koordinat `(x1, y1)` dan `(x2, y2)` pada bidang 2D.

```c
#include <stdio.h>
#include <math.h>

int main() {
    double x1 = 2.0, y1 = 3.0;
    double x2 = 8.0, y2 = 11.0;

    double jarak = hypot(x2 - x1, y2 - y1);
    printf("Jarak antara titik (%.1f, %.1f) dan (%.1f, %.1f) adalah %.2f satuan.\n", x1, y1, x2, y2, jarak);
    return 0;
}
```
**Penjelasan:** Fungsi `hypot()` menghitung panjang sisi miring dari selisih koordinat secara aman tanpa takut angka sementara meluap (*overflow*) saat dikuadratkan.

### code snipet 3

Contoh mandiri untuk menghitung kebutuhan dus keramik lantai memakai fungsi `ceil()` supaya jumlahnya tidak kurang saat dibeli.

```c
#include <stdio.h>
#include <math.h>

int main() {
    double luas_ruangan = 27.5; // meter persegi
    double luas_per_dus = 2.0;  // 1 dus cukup untuk 2 m2

    int jumlah_dus = (int)ceil(luas_ruangan / luas_per_dus);
    printf("Untuk ruangan %.1f m2, butuh minimal %d dus keramik.\n", luas_ruangan, jumlah_dus);
    return 0;
}
```
**Penjelasan:** Hasil pembagian `27.5 / 2.0` adalah `13.75`. Fungsi `ceil()` memastikan angka tanggung tersebut dibulatkan ke atas menjadi `14` dus.

### code snipet 4

Contoh mandiri untuk mencari selisih suhu antara dua ruangan memakai `fabs()` supaya hasilnya selalu positif.

```c
#include <stdio.h>
#include <math.h>

int main() {
    double suhu_server = 18.5;
    double suhu_luar = 31.2;

    double selisih = fabs(suhu_server - suhu_luar);
    printf("Selisih suhu ruang server dan luar ruangan: %.1f derajat Celcius.\n", selisih);
    return 0;
}
```
**Penjelasan:** Walaupun hasil pengurangan `18.5 - 31.2` aslinya minus (`-12.7`), `fabs()` otomatis mengubahnya jadi angka positif mutlak (`12.7`).

### code snipet 5

Contoh mandiri untuk memperkirakan tinggi tiang dari panjang bayangan dan sudut matahari memakai fungsi `tan()`.

```c
#include <stdio.h>
#include <math.h>

int main() {
    double panjang_bayangan = 10.0; // meter
    double sudut_derajat = 45.0;
    const double PI = 3.141592653589793;

    // Ubah derajat ke radian dulu sebelum masuk ke tan()
    double sudut_radian = sudut_derajat * (PI / 180.0);
    double tinggi_tiang = panjang_bayangan * tan(sudut_radian);

    printf("Perkiraan tinggi tiang: %.2f meter.\n", tinggi_tiang);
    return 0;
}
```
**Penjelasan:** Karena semua fungsi trigonometri di `<math.h>` memakai satuan radian, sudut dalam derajat harus dikalikan `PI / 180` terlebih dahulu.

## Security and Privacy

* **Validasi Input Sebelum Dihitung:** Header `<math.h>` memang tidak langsung mengurus data pribadi atau jaringan, tetapi salah memberi input bisa bikin perhitungan jadi kacau. Misalnya, memasukkan angka negatif ke `sqrt()` atau `log()` akan menghasilkan nilai khusus `NaN` (*Not a Number*) atau `INFINITY`. Kalau nilai `NaN` ini sampai lolos ke pengecekan kondisi (`if-else`) atau hitungan keuangan, alur program bisa meleset. Jadi, input dari pengguna wajib dicek dulu sebelum dimasukkan ke fungsi matematika.

## Technical Summary

Secara teknis, fungsi-fungsi di `<math.h>` memanfaatkan komponen *Floating-Point Unit* (FPU) di prosesor supaya perhitungan angka pecahan berjalan cepat sesuai standar IEEE 754. Khusus di sistem operasi Linux atau Unix yang memakai compiler GCC, pustaka matematika ini biasanya terpisah di file `libm.so`. Akibatnya, saat kompilasi lewat terminal, kita sering kali perlu menambahkan opsi `-lm` di akhir perintah (contoh: `gcc program.c -o program -lm`).

## Spesifications

Header `<math.h>` sudah ada sejak standar awal ANSI C (C89/C90), lalu mendapat banyak tambahan fitur pada standar C99 seperti variasi tipe `float` (`-f`) dan `long double` (`-l`), makro pengecek angka pecahan (`isnan`, `isinf`), serta fungsi baru seperti `round()`, `cbrt()`, dan `hypot()`.

## Compability

| Teknologi / Standar | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| ANSI C (C89 / C90) | Kompatibel | Mendukung fungsi matematika dasar bertipe `double`. |
| C99 / C11 / C17 / C23 | Kompatibel | Mendukung variasi `float` (`-f`), `long double` (`-l`), serta makro `NaN`/`INFINITY`. |
| Bahasa C++ | Kompatibel | Bisa dipakai di C++ lewat `<cmath>` atau tetap memakai `<math.h>`. |
| Compiler GCC (Linux) | Kompatibel | Memerlukan tambahan flag `-lm` saat kompilasi manual lewat terminal. |

## Reference

* cppreference.com. (n.d.). *Mathematics*. https://cppreference.com
* International Organization for Standardization. (2018). *Information technology — Programming languages — C* (ISO/IEC 9899:2018).
* W3Schools. (n.d.). *C math (math.h) library*. https://w3schools.com
