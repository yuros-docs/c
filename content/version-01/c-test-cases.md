---
date: 2026-12-29T09:17:00+07:00
title: "Pengujian dalam Pemecahan Masalah Bahasa C (C Problem Solving Tests)"
group: "c"
sorts: 62
terms: "programing"
owner: Fachri Azmi Muharam
description: "Dokumentasi mengenai teknik pengujian (testing) program bahasa C untuk memastikan kode berjalan akurat pada skenario normal maupun kondisi ekstrem (edge cases)."
---

## General
Pengujian (*testing*) adalah tahap penting dalam pemecahan masalah untuk memastikan bahwa kode yang kita tulis benar-benar bekerja sesuai harapan. Program yang berhasil dikompilasi dan berjalan tanpa pesan kesalahan (*error*) belum tentu menghasilkan jawaban yang tepat. Oleh karena itu, kita perlu mengujinya dengan berbagai variasi data masukan.

Dalam bahasa C, pengujian yang baik tidak hanya menggunakan input yang normal (ideal), tetapi juga melibatkan **nilai batas (*boundary values*)** dan **kasus ekstrem (*edge cases*)** seperti angka nol, bilangan negatif, atau jumlah data yang kosong. Dengan membiasakan diri membuat fungsi pengujian sederhana, kita dapat menemukan kesalahan logika lebih awal sebelum program digunakan secara luas.

## Attribute
Berikut adalah konsep dan atribut utama yang berkaitan dengan pengujian program dalam bahasa C:
- **Kasus Uji (*Test Case*):** Sekumpulan data masukan tertentu beserta hasil keluaran yang diharapkan untuk memverifikasi kebenaran logika program.
- **Kasus Normal (*Normal Case*):** Pengujian menggunakan input standar yang paling sering terjadi dalam penggunaan sehari-hari.
- **Kasus Ekstrem (*Edge Case*):** Pengujian dengan nilai tidak biasa atau berada di batas ekstrem, seperti angka `0`, bilangan negatif, atau nilai maksimum.
- **Hasil yang Diharapkan (*Expected Output*):** Nilai kebenaran atau keluaran yang seharusnya dihasilkan oleh fungsi jika logikanya sudah tepat.
- **Pernyataan `assert()` (`<assert.h>`):** Makro standar C yang digunakan untuk memeriksa apakah suatu kondisi bernilai benar saat pengujian berlangsung.

## Example

Berikut adalah lima contoh implementasi kode sederhana yang berbeda untuk melakukan pengujian fungsi dalam bahasa C:

### code snipet 1
Menguji fungsi penjumlahan sederhana menggunakan perbandingan langsung terhadap hasil yang diharapkan (*expected output*).

```c
#include <stdio.h>

int tambah(int a, int b) {
    return a + b;
}

int main() {
    if (tambah(2, 3) == 5) {
        printf("Uji 1 Berhasil: 2 + 3 = 5\n");
    } else {
        printf("Uji 1 Gagal!\n");
    }

    if (tambah(-1, 1) == 0) {
        printf("Uji 2 Berhasil: -1 + 1 = 0\n");
    } else {
        printf("Uji 2 Gagal!\n");
    }

    return 0;
}
```

### code snipet 2
Menggunakan makro `assert()` dari header `<assert.h>` untuk memverifikasi hasil fungsi perkalian.

```c
#include <stdio.h>
#include <assert.h>

int kali(int x, int y) {
    return x * y;
}

int main() {
    assert(kali(4, 5) == 20);
    assert(kali(0, 10) == 0);
    assert(kali(-3, 2) == -6);

    printf("Semua pengujian perkalian berhasil!\n");
    return 0;
}
```

### code snipet 3
Menguji kondisi batas (*edge cases*) pada fungsi pemeriksaan kelulusan berdasarkan skor ujian.

```c
#include <stdio.h>

int isLulus(int nilai) {
    return nilai >= 75;
}

int main() {
    printf("Nilai 74 (batas bawah): %s\n", isLulus(74) ? "Lulus" : "Tidak Lulus");
    printf("Nilai 75 (tepat batas): %s\n", isLulus(75) ? "Lulus" : "Tidak Lulus");
    printf("Nilai 100 (maksimum): %s\n", isLulus(100) ? "Lulus" : "Tidak Lulus");
    return 0;
}
```

### code snipet 4
Menguji fungsi pencarian nilai minimum pada beberapa data array termasuk angka negatif.

```c
#include <stdio.h>

int cariMin(int arr[], int n) {
    int min = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] < min) {
            min = arr[i];
        }
    }
    return min;
}

int main() {
    int data1[] = {10, 5, 8};
    int data2[] = {-2, -10, -5};

    printf("Uji data positif: %s\n", (cariMin(data1, 3) == 5) ? "PASS" : "FAIL");
    printf("Uji data negatif: %s\n", (cariMin(data2, 3) == -10) ? "PASS" : "FAIL");
    return 0;
}
```

### code snipet 5
Menguji fungsi penentuan bilangan genap dengan nol, angka genap, dan angka ganjil.

```c
#include <stdio.h>

int isGenap(int n) {
    return (n % 2 == 0);
}

int main() {
    printf("Uji 0: %s\n", isGenap(0) ? "PASS" : "FAIL");
    printf("Uji 4: %s\n", isGenap(4) ? "PASS" : "FAIL");
    printf("Uji 7: %s\n", !isGenap(7) ? "PASS" : "FAIL");
    return 0;
}
```

## Security and Privacy
Pengujian yang menyeluruh turut memperkuat aspek keamanan dan keandalan aplikasi bahasa C:
- **Menemukan Celah Lebih Awal:** Pengujian *edge cases* membantu mendeteksi potensi *crash*, pembagian dengan nol, atau *integer overflow* sebelum kode dijalankan di lingkungan produksi.
- **Mencegah Akses Memori Ilegal:** Dengan menguji batas ukuran array (seperti panjang `0` atau `1`), kita dapat memastikan program tidak membaca/menulis di luar alokasi memori.
- **Menjaga Konsistensi Validasi:** Pengujian memastikan mekanisme pemeriksaan input atau hak akses selalu berperilaku konsisten terhadap input yang tidak biasa.

## Technical Summary
Secara teknis, pengujian dalam bahasa C dapat dilakukan secara manual maupun otomatis:
- **Pengujian Manual:** Memanggil fungsi dari `main()` dengan berbagai nilai input lalu memeriksa hasilnya di layar menggunakan `printf()`.
- **Pengujian dengan `assert()`:** Makro di dalam `<assert.h>` akan mengevaluasi ekspresi logika. Jika bernilai benar, program lanjut berjalan; jika bernilai salah, program langsung berhenti dan menampilkan baris tempat kegagalan terjadi.
- **Pemisahan Logika:** Agar mudah diuji, logika pemecahan masalah sebaiknya dibungkus ke dalam fungsi tersendiri yang mengembalikan nilai (*return value*), bukan langsung mencetak teks di dalamnya.

## Spesifications
- **Bahasa Pemrograman:** C (Standar ANSI C / C89, C99, C11, C17, C23)
- **Header Standar:** `<stdio.h>` untuk keluaran laporan uji (`printf`) dan `<assert.h>` untuk validasi otomatis (`assert`).
- **Pendekatan:** *Unit Testing* sederhana berbasis fungsi dan pengujian kasus batas (*Boundary & Edge Case Testing*).

## Compability
Tabel berikut menunjukkan kompatibilitas teknik pengujian bahasa C ini terhadap berbagai teknologi, kompiler, dan sistem operasi:

| Teknologi / Lingkungan | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **GCC (GNU Compiler Collection)** | Kompatibel Penuh | Mendukung `<stdio.h>` dan `<assert.h>` di seluruh standar C. |
| **Clang / LLVM** | Kompatibel Penuh | Berjalan normal dan menampilkan lokasi baris kegagalan `assert` dengan jelas. |
| **MSVC (Microsoft Visual C++)** | Kompatibel Penuh | Mendukung makro `assert()` dan pengujian fungsi standar C. |
| **Linux / macOS / UNIX** | Kompatibel Penuh | Seluruh contoh kode bersifat portabel lintas sistem operasi. |
| **Windows (CMD / PowerShell)** | Kompatibel Penuh | Dapat dikompilasi dan dijalankan secara langsung. |
| **C++** | Kompatibel Penuh | Dapat dijalankan di C++ menggunakan `<cstdio>` dan `<cassert>`. |

## Reference
- W3Schools. (n.d.). *C Problem Solving Tests*. https://www.w3schools.com/c/c_problem_solving_tests.php
