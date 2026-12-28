---
date: 2026-12-27T13:00:00+07:00
title: "C Sorting"
group: "C"
sorts: 7
terms: "programing"
owner: Nasywaa Sabina Bashayeva
description: "Algoritma pengurutan data di C dan penggunaan qsort."
---
 
## General
 
Sorting adalah proses mengurutkan data, baik dari nilai terkecil ke terbesar maupun sebaliknya. Bubble sort menukar dua data bersebelahan yang urutannya belum sesuai. Selection sort memilih data terkecil lalu menempatkannya di bagian depan. Insertion sort menyisipkan setiap data ke posisi yang tepat. Selain itu, bahasa C menyediakan fungsi qsort untuk mengurutkan data.


### Bubble Sort
 
Bandingkan dua elemen bersebelahan, tukar jika urutannya salah, lalu ulangi. Setiap putaran, nilai terbesar yang tersisa "naik" ke belakang.
 
| Putaran | Isi array |
|---|---|
| Awal | 5 1 4 2 |
| 1 | 1 4 2 5 |
| 2 | 1 2 4 5 |
 
### Perbandingan Algoritma
 
| Algoritma | Ide | Rata-rata |
|---|---|---|
| Bubble | tukar yang bersebelahan | `O(n²)` |
| Selection | pilih yang terkecil | `O(n²)` |
| Insertion | sisipkan ke posisi yang pas | `O(n²)` |
| Quick (umum) | bagi berdasarkan pivot | `O(n log n)` |
 
C menyediakan `qsort()` di `<stdlib.h>`. Namanya tidak menjamin algoritma di dalamnya quick sort.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| Ascending | urutan naik |
| Descending | urutan turun |
| Swap | menukar dua elemen |
| Comparator | fungsi pembanding untuk `qsort()` |
 
## Example
 
###  code snipet 1
 
**Bubble sort nilai ujian**
 
```c
#include <stdio.h>
int main(void) {
   int a[] = {70, 95, 60, 85}, n = 4;
   for (int i = 0; i < n - 1; i++)
       for (int j = 0; j < n - 1 - i; j++)
           if (a[j] > a[j+1]) { int t = a[j]; a[j] = a[j+1]; a[j+1] = t; }
   for (int i = 0; i < n; i++) printf("%d ", a[i]);
   return 0;
}
```
 
**Cara kerja:** Loop dalam menukar pasangan yang salah urut. Bagian belakang yang sudah urut tidak dicek lagi.
 
**Contoh hasil:**
 
```text
60 70 85 95
```
 
###  code snipet 2
 
**Selection sort harga termurah**
 
```c
#include <stdio.h>
int main(void) {
   int a[] = {9000, 3000, 7000}, n = 3;
   for (int i = 0; i < n - 1; i++) {
       int min = i;
       for (int j = i + 1; j < n; j++)
           if (a[j] < a[min]) min = j;
       int t = a[i]; a[i] = a[min]; a[min] = t;
   }
   for (int i = 0; i < n; i++) printf("%d ", a[i]);
   return 0;
}
```
 
**Cara kerja:** Cari nilai terkecil di sisa data, lalu tukar ke posisi terdepan.
 
**Contoh hasil:**
 
```text
3000 7000 9000
```
 
###  code snipet 3
 
**Insertion sort kartu**
 
```c
#include <stdio.h>
int main(void) {
   int a[] = {8, 3, 10, 2}, n = 4;
   for (int i = 1; i < n; i++) {
       int k = a[i], j = i - 1;
       while (j >= 0 && a[j] > k) { a[j+1] = a[j]; j--; }
       a[j+1] = k;
   }
   for (int i = 0; i < n; i++) printf("%d ", a[i]);
   return 0;
}
```
 
**Cara kerja:** Elemen yang lebih besar digeser ke kanan sampai ada tempat untuk menyisipkan `k`.
 
**Contoh hasil:**
 
```text
2 3 8 10
```
 
###  code snipet 4
 
**Papan peringkat game**
 
```c
#include <stdio.h>
#include <stdlib.h>
int turun(const void *a, const void *b) {
   int x = *(const int *)a, y = *(const int *)b;
   return (y > x) - (y < x);
}
int main(void) {
   int s[] = {120, 450, 300};
   qsort(s, 3, sizeof s[0], turun);
   for (int i = 0; i < 3; i++) printf("#%d %d\n", i + 1, s[i]);
   return 0;
}
```
 
**Cara kerja:** Fungsi `turun` membalik perbandingan sehingga hasilnya descending.
 
**Contoh hasil:**
 
```text
#1 450
#2 300
#3 120
```
 
###  code snipet 5
 
**Urutkan nama absen**
 
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int abjad(const void *a, const void *b) {
   return strcmp(*(const char *const *)a, *(const char *const *)b);
}
int main(void) {
   const char *n[] = {"Citra", "Ani", "Budi"};
   qsort(n, 3, sizeof n[0], abjad);
   for (int i = 0; i < 3; i++) puts(n[i]);
   return 0;
}
```
 
**Cara kerja:** `qsort()` mengirim alamat elemen, lalu `strcmp()` menentukan urutan abjadnya.
 
**Contoh hasil:**
 
```text
Ani
Budi
Citra
```
 
## Security and Privacy
 
- Jaga indeks tetap di dalam batas array.
- Hindari comparator `return a - b`, karena bisa overflow.
- Data besar dari pengguna bisa membuat algoritma `O(n²)` sangat lambat.
 
## Technical Summary
 
Bubble, selection, dan insertion sort rata-rata `O(n²)` dengan memori tambahan `O(1)`. Standar C tidak menetapkan algoritma maupun kompleksitas `qsort()`.
 
## Spesifications
 -

## Compability

 Algoritma pengurutan dapat diterapkan di berbagai platform, dan fungsi qsort tersedia melalui pustaka standar stdlib.h.

## Reference

- W3Schools. (2026). *C Sorting*. https://www.w3schools.com/c/c_dsa_sort.php
