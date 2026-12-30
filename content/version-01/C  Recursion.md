---
date: 2026-12-29 T09:00:00+45:00.
title: C Recursion
group: C
sorts: 1
terms: programing
owner: Salsabiila Khulaida
description: terjemahan Rekursi kode C
---

## General
**Rekursi**  
Rekursi adalah teknik pemrograman ketika suatu fungsi memanggil dirinya sendiri untuk menyelesaikan suatu masalah kompleks menjadi sub-masalah kecil yang lebih mudah diselesaikan.  
Rekursi bisa agak sulit dimengerti. cara terbaik untuk dipahaminya adalah bereksperimen langsung.  
**Contoh Rekursi: menjumlahkan angka**  
Menjumlahkan dua angka itu mudah, tapi menjumlahkan rentang angka lebih rumit. Contoh berikut memakai rekursi untuk menjumlahkan semua angka dari 1 sampai 10, dengan memecahnya menjadi penjumlahan dua angka:
```C
#include <stdio.h>

int sum(int k);
int main() {
    int result = sum(10);
    printf("%d", result);
    return 0;
}
int sum(int k) {
    if (k > 0) {
        return k + sum(k - 1);
    } else {
        return 0;
    }
}  
```
Penjelasan Contoh
Saat `sum()` dipanggil, fungsi ini menambahkan parameter `k` dengan jumlah seluruh angka yang lebih kecil dari `k`, lalu mengembalikan hasilnya. Ketika `k` mencapai `0`, fungsi langsung mengembalikan `0`.
Coba telusuri dengan angka kecil, misalnya `sum(3)`, untuk melihat bagaimana fungsi memanggil dirinya sendiri dan bagaimana hasilnya dikembalikan satu per satu.  
```C
int sum(int k) {
  if (k > 0) {
    return k + sum(k - 1);
  } else {
    return 0;
  }
}

int main() {
  int result = sum(3);
  printf("%d", result);
  return 0;
}
```
**Penjelasan:** `main()` memanggil `sum(3)`, jadi `k` adalah 3  
Karena fungsi tersebut tidak memanggil dirinya sendiri ketika `K` nilainya `0`, program berhenti di situ dan mengembalikan hasilnya.

**Kondisi penghentian Rekursi**
sama seperti `loop` yang bisa berulang tanpa henti, fungsi rekursif juga bisa mengalami infinite recursion, yaitu fungsi yang memanggil dirinya sendiri tanpa pernah berhenti.  
setiap fungsi rekursif harus punya halting condition, yaitu kondisi dimana fungsi berhenti memanggil dirinya sendiri. pada contoh sebelumnya kondisi berhenti saat `k` menjadi `0.  

**Contoh hitung mundur**
```C
#include <stdio.h>

void countdown(int n);

int main() {
    countdown(5);
    return 0;
}

void countdown(int n) {
    if (n > 0) {
        printf("%d ", n);
        countdown(n - 1);
    }
}
```
Fungsi memanggil dirinya sendiri dengan `n - 1` sampai `n` menjadi 0.  

**Menghitung faktorial dengan rekursi**
```C
#include <stdio.h>

int factorial(int n);

int main() {
    printf("Factorial of 5 is %d", factorial(5));
    return 0;
}

int factorial(int n) {
    if (n > 1) {
        return n * factorial(n - 1);
    } else {
        return 1;
    }
}
```
Faktorial berarti mengalikan sebuah bilangan dengan semua bilangan di bawahnya sampai 1. Misalnya, faktorial 5 adalah 5 × 4 × 3 × 2 × 1 = 120. Menurut definisi, 0! juga bernilai 1.
## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| Rekursi C|
|fungsi| `<stdio.h>`, `main()`, `int`, `result`, `return`, `%d` |
## Example

###  code snipet 1  
**Menghitung mundur**   

```C
#include <stdio.h>

void hitungMundur(int n) {
    if (n > 0) {
        printf("%d ", n);
        hitungMundur(n - 1);
    } else {
        printf("Mulai!\n");
    }
}

int main() {
    hitungMundur(5);
    return 0;
}
```

**Output**

```text
5 4 3 2 1 Mulai!
```
###  code snipet 2
**Tabungan harian**   

```C
#include <stdio.h>

int tabungan(int hari) {
    if (hari > 0) {
        return 1000 * hari + tabungan(hari - 1);
    } else {
        return 0;
    }
}

int main() {
    printf("Total: Rp%d\n", tabungan(5));
    return 0;
}
```

**Output**

```text
Total: Rp15.000
```
###  code snipet 3
**Menyusun urutan(faktorial)**   

```C
#include <stdio.h>

int faktorial(int n) {
    if (n > 1) {
        return n * faktorial(n - 1);
    } else {
        return 1;
    }
}

int main() {
    printf("Cara duduk: %d\n", faktorial(4));
    return 0;
}
```

**Output**

```text
Cara duduk: 24
```
###  code snipet 4
**menghitung pangkat tanpa `pow()`**   

```C
#include <stdio.h>

int pangkat(int a, int b) {
    if (b == 0) {
        return 1;
    }
    return a * pangkat(a, b - 1);
}

int main() {
    printf("2 pangkat 5 = %d\n", pangkat(2, 5));
    return 0;
}
```

**Output**

```text
2 pangkat 5 = 32
```
###  code snipet 5
**mencetak salam berulang kali**   

```C
#include <stdio.h>

void cetak_salam(int jumlah) {
    if (jumlah == 0) { // Syarat berhenti
        return;
    }
    printf("Halo, selamat belajar C!\n");
    cetak_salam(jumlah - 1);
}

int main() {
    cetak_salam(3);
    return 0;
}
```

**Output**

```text
Halo, selamat belajar C!
Halo, selamat belajar C!
Halo, selamat belajar C!
```
## Security and Privacy
**Stack overflow.** Setiap pemanggilan fungsi mengambil satu stack frame berisi parameter dan variabel lokalnya, dan tumpukan itu terbatas ukurannya. Standar C tidak menetapkan batas kedalaman, jadi batas praktisnya adalah ukuran stack yang disediakan sistem. Jika fungsi memanggil dirinya terlalu dalam, stack habis. Di Linux gejalanya segmentation fault, bukan pesan error yang mudah dibaca.

## Technical Summary
- Header: `<stdio.h>` dibutuhkan untuk output menggunakan fungsi `printf`
- `main()`: Prototipe fungsi diatas `main()` karena compiler membaca kode dari atas ke bawah. tanpa `main()`, compiler tidak tahu `add` sebelum baris pemanggilan.
- base case: kondidsi berhenti untuk menghindari rekursi tak terbatas. sehingga apabila suatu kondisi yang, jika terpenuhi, mencegah panggilan rekursif lebih lanjut.
- memory: Setiap pemanggilan memakai satu frame memori stack untuk parameter dan variabel lokalnya, sehingga penggunaan memori bergantung pada kedalaman pemanggilan.
-  batasan kedalaman: Setiap pemanggilan fungsi butuh tempat untuk menyimpan parameternya, variabel lokalnya, dan alamat untuk kembali. sehingga, Kedalaman terlalu besar menyebabkan stack overflow.


## Spesifications
- Bergantung algoritma: O(n) untuk sum, O(2ⁿ) untuk bilangan Fibonacci
- tail call: teknik yang memungkinkan compiler untuk mengoptimalkan call recursive ekor dan menggunakan kembali frame tumpukan fungsi saat ini.

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah seperti `gcc program.c -o program`. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |
| Ukuran stack | Kode yang jalan di Linux (8 MB) bisa crash di Windows (1 MB) pada kedalaman yang sama. |

## Reference

- W3Schools. (n.d.). *C Recursion*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_functions_recursion.php
- CoddyDocs. (n.d.). *Rekursi di C: base case, faktorial, dan kedalaman stack*. Retrieved December 29, 2026, from https://coddy.tech/docs/id/c/recursion
