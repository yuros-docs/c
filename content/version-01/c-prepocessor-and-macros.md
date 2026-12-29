---
date: 2026-12-29T09:39:00+07:00
title: "Makro dan Preprocessor dalam Bahasa C (C Macros)"
group: "c"
sorts: 66
terms: "programing"
owner: Fachri Azmi Muharam
description: "Dokumentasi mengenai penggunaan makro (#define) dan direktif preprocessor dalam bahasa pemrograman C untuk membuat konstanta simbolik, fungsi ringkas, dan kompilasi kondisional."
---

## General
Dalam bahasa pemrograman C, *macro* (makro) adalah potongan kode atau nilai konstanta yang diberi nama khusus menggunakan direktif *preprocessor* `#define`. Sebelum kode sumber benar-benar dikompilasi menjadi instruksi mesin, *preprocessor* akan memindai program dan mengganti setiap kemunculan nama makro dengan isi atau nilai yang telah didefinisikan secara otomatis.

Penggunaan makro sangat membantu untuk membuat kode lebih mudah dibaca dan dipelihara—misalnya dengan mendefinisikan nilai tetap seperti `PI` atau ukuran maksimum array di satu tempat. Selain makro berbentuk nilai (*object-like macro*), bahasa C juga mendukung makro menyerupai fungsi (*function-like macro*) yang dapat menerima parameter, serta makro bawaan standar seperti `__DATE__`, `__TIME__`, dan `__LINE__`.

## Attribute
Berikut adalah direktif dan atribut *preprocessor* utama yang berkaitan dengan makro dalam bahasa C:
- **`#define`**: Direktif untuk mendefinisikan makro baru (baik berupa konstanta maupun ekspresi berparameter).
- **`#undef`**: Direktif untuk menghapus atau membatalkan definisi makro yang sudah dibuat sebelumnya.
- **Object-like Macro**: Makro sederhana yang mengganti sebuah nama pengenal dengan nilai tetap (contoh: `#define MAX 100`).
- **Function-like Macro**: Makro yang menerima argumen layaknya fungsi untuk melakukan penggantian teks ekspresi (contoh: `#define KUADRAT(x) ((x) * (x))`).
- **Kompilasi Kondisional (`#ifdef`, `#ifndef`, `#endif`)**: Direktif untuk menyertakan atau mengabaikan blok kode tertentu saat proses kompilasi berdasarkan ada atau tidaknya sebuah makro.
- **Makro Bawaan (*Predefined Macros*)**: Makro yang sudah disediakan otomatis oleh kompiler, seperti `__FILE__` (nama file), `__LINE__` (nomor baris), `__DATE__` (tanggal kompilasi), dan `__TIME__` (waktu kompilasi).

## Example

Berikut adalah lima contoh implementasi kode sederhana yang berbeda untuk penggunaan makro dalam bahasa C:

### code snipet 1
Mendefinisikan konstanta simbolik (*object-like macro*) untuk nilai `PI` dan batas maksimum array.

```c
#include <stdio.h>

#define PI 3.14
#define MAX_SISWA 30

int main() {
    float jariJari = 7.0;
    float luas = PI * jariJari * jariJari;

    printf("Luas lingkaran: %.2f\n", luas);
    printf("Kapasitas kelas: %d siswa\n", MAX_SISWA);
    return 0;
}
```

### code snipet 2
Membuat makro menyerupai fungsi (*function-like macro*) untuk menghitung kuadrat sebuah bilangan.

```c
#include <stdio.h>

#define KUADRAT(x) ((x) * (x))

int main() {
    int angka = 6;
    printf("Kuadrat dari %d adalah %d\n", angka, KUADRAT(angka));
    printf("Kuadrat dari (2 + 3) adalah %d\n", KUADRAT(2 + 3));
    return 0;
}
```

### code snipet 3
Menggunakan makro bawaan standar C (`__DATE__`, `__TIME__`, dan `__LINE__`) untuk menampilkan informasi kompilasi dan lokasi baris kode.

```c
#include <stdio.h>

int main() {
    printf("Tanggal kompilasi: %s\n", __DATE__);
    printf("Waktu kompilasi  : %s\n", __TIME__);
    printf("Dieksekusi pada baris ke-%d\n", __LINE__);
    return 0;
}
```

### code snipet 4
Menggunakan kompilasi kondisional (`#ifdef` dan `#endif`) untuk menampilkan pesan *debug* hanya saat makro `DEBUG` didefinisikan.

```c
#include <stdio.h>

#define DEBUG

int main() {
    int nilai = 85;

#ifdef DEBUG
    printf("[DEBUG] Nilai saat ini: %d\n", nilai);
#endif

    printf("Program selesai dijalankan.\n");
    return 0;
}
```

### code snipet 5
Membuat makro sederhana untuk mencari nilai maksimum di antara dua angka menggunakan operator *ternary*.

```c
#include <stdio.h>

#define MAX(a, b) ((a) > (b) ? (a) : (b))

int main() {
    int x = 15, y = 27;
    printf("Nilai terbesar antara %d dan %d adalah %d\n", x, y, MAX(x, y));
    return 0;
}
```

## Security and Privacy
Penggunaan makro dalam bahasa C memiliki beberapa potensi risiko logika dan keamanan yang perlu dihindari:
- **Efek Samping Evaluasi Ganda (*Double Evaluation*):** Pada *function-like macro*, argumen diganti secara harfiah sebagai teks. Jika Anda memanggil `KUADRAT(i++)`, maka `i++` akan dieksekusi dua kali (`(i++) * (i++)`), yang memicu *undefined behavior*.
- **Kesalahan Prioritas Operator:** Tanpa tanda kurung yang lengkap di sekeliling parameter dan seluruh ekspresi makro, hasil perhitungan bisa meleset (contoh: `#define KALI(a, b) a * b` akan gagal saat dipanggil dengan `KALI(1 + 2, 3)`).
- **Tidak Ada Pemeriksaan Tipe Data (*Type Safety*):** Karena makro hanya melakukan penggantian teks sebelum kompilasi, kompiler tidak memeriksa kecocokan tipe data seperti pada fungsi biasa. Untuk logika yang kompleks, `const` atau `inline function` lebih disarankan.

## Technical Summary
Secara teknis, makro diproses sepenuhnya pada tahap awal kompilasi (*preprocessing phase*):
- **Substitusi Teks Murni:** *Preprocessor* bekerja sebelum kompiler memeriksa sintaks C. Tidak ada titik koma (`;`) yang diperlukan di akhir baris `#define`, karena titik koma tersebut akan ikut tersalin saat makro digunakan.
- **Tanpa *Overhead* Pemanggilan Fungsi:** Karena kode langsung disalin ke lokasi pemanggilan, *function-like macro* tidak memerlukan alokasi *stack frame* seperti fungsi biasa.
- **Konvensi Penamaan:** Secara umum, nama makro ditulis dengan huruf kapital semua (*UPPER_CASE*) agar mudah dibedakan dari variabel atau fungsi biasa.

## Spesifications
- **Bahasa Pemrograman:** C (Standar ANSI C / C89, C99, C11, C17, C23)
- **Komponen:** C Preprocessor (`cpp`).
- **Direktif Utama:** `#define`, `#undef`, `#ifdef`, `#ifndef`, `#if`, `#else`, `#elif`, `#endif`.
- **Makro Standar:** `__FILE__`, `__LINE__`, `__DATE__`, `__TIME__`, `__STDC__`.

## Compability
Tabel berikut menunjukkan kompatibilitas makro dan direktif *preprocessor* bahasa C ini terhadap berbagai teknologi, kompiler, dan sistem operasi:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **GCC (GNU Compiler Collection)** | Kompatibel Penuh | Mendukung seluruh makro standar dan fitur *preprocessor* GNU C. |
| **Clang / LLVM** | Kompatibel Penuh | Berjalan konsisten sesuai standar ANSI/ISO C. |
| **MSVC (Microsoft Visual C++)** | Kompatibel Penuh | Mendukung penuh `#define` dan makro kondisional di Windows. |
| **Linux / macOS / UNIX** | Kompatibel Penuh | Seluruh contoh kode bersifat portabel lintas sistem operasi. |
| **Windows (CMD / PowerShell)** | Kompatibel Penuh | Dapat dikompilasi dan dijalankan secara normal. |
| **C++** | Kompatibel | Didukung penuh, namun `constexpr` dan `inline` lebih disarankan di C++ modern. |

## Reference
- W3Schools. (n.d.). *C Macros*. https://www.w3schools.com/c/c_macros.php
