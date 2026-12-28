---
date: 2026-12-28T07:05:00+07:00
title: "C Stacks"
group: "C"
sorts: 8
terms: "programing"
owner: Nasywaa Sabina Bashayeva
description: "Struktur data LIFO beserta operasi push dan pop."
---
 
## General
 
Stack merupakan struktur data dengan prinsip Last In, First Out (LIFO), yaitu data yang terakhir masuk akan keluar pertama kali. Operasi menambahkan data disebut push, sedangkan operasi mengambil data disebut pop. Salah satu penerapannya adalah fitur undo.
 
### Operasi Dasar
 
| Operasi | Fungsi |
|---|---|
| `push` | menambah data ke puncak |
| `pop` | mengambil data dari puncak |
| `peek` | melihat puncak tanpa mengambil |
| `isEmpty` | cek apakah kosong |
 
Semua operasi ini `O(1)`.
 
### Implementasi dengan Array
 
```c
#define MAX 100
int data[MAX], top = -1;
 
int push(int x) {
   if (top == MAX - 1) return 0; /* overflow */
   data[++top] = x;
   return 1;
}
 
int pop(int *x) {
   if (top == -1) return 0; /* underflow */
   *x = data[top--];
   return 1;
}
```
 
> **Overflow** terjadi saat menambah ke stack penuh. **Underflow** terjadi saat mengambil dari stack kosong.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `top` | penunjuk puncak |
| `push` | menambah data |
| `pop` | mengambil data |
| `peek` | melihat puncak |
| `MAX` | kapasitas |
 
## Example
 
###  code snipet 1
 
**Membalik kata**
 
```c
#include <stdio.h>
int main(void) {
   char s[] = "KODE", st[10];
   int top = 0;
   for (int i = 0; s[i]; i++) st[top++] = s[i];
   while (top > 0) putchar(st[--top]);
   return 0;
}
```
 
**Cara kerja:** Semua huruf di-push, lalu di-pop sehingga urutannya terbalik.
 
**Contoh hasil:**
 
```text
EDOK
```
 
###  code snipet 2
 
**Cek tanda kurung**
 
```c
#include <stdio.h>
int main(void) {
   const char *s = "((a+b)*c)";
   int top = 0, ok = 1;
   for (; *s; s++) {
       if (*s == '(') top++;
       else if (*s == ')') {
           if (top == 0) { ok = 0; break; }
           top--;
       }
   }
   puts(ok && top == 0 ? "Seimbang" : "Tidak seimbang");
   return 0;
}
```
 
**Cara kerja:** Karena jenis kurungnya satu, cukup hitung tinggi stack: `(` menambah, `)` mengurangi.
 
**Contoh hasil:**
 
```text
Seimbang
```
 
###  code snipet 3
 
**Tombol Back browser**
 
```c
#include <stdio.h>
int main(void) {
   const char *h[10];
   int top = 0;
   h[top++] = "beranda";
   h[top++] = "produk";
   h[top++] = "keranjang";
   top--;
   printf("Kembali ke: %s", h[top - 1]);
   return 0;
}
```
 
**Cara kerja:** Halaman aktif di-pop, sehingga halaman sebelumnya menjadi puncak.
 
**Contoh hasil:**
 
```text
Kembali ke: produk
```
 
###  code snipet 4
 
**Desimal ke biner**
 
```c
#include <stdio.h>
int main(void) {
   int n = 13, st[32], top = 0;
   while (n > 0) { st[top++] = n % 2; n /= 2; }
   while (top > 0) printf("%d", st[--top]);
   return 0;
}
```
 
**Cara kerja:** Sisa bagi muncul dari bit paling kanan, jadi stack dipakai untuk membaliknya.
 
**Contoh hasil:**
 
```text
1101
```
 
###  code snipet 5
 
**Kalkulator postfix**
 
**Kegunaan:** Menghitung ekspresi `23+4*`, yaitu (2+3)×4.
 
```c
#include <stdio.h>
int main(void) {
   const char *e = "23+4*";
   int st[20], top = 0;
   for (; *e; e++) {
       if (*e >= '0' && *e <= '9') st[top++] = *e - '0';
       else {
           int b = st[--top], a = st[--top];
           st[top++] = *e == '+' ? a + b : a * b;
       }
   }
   printf("Hasil: %d", st[0]);
   return 0;
}
```
 
**Cara kerja:** Angka di-push. Saat bertemu operator, dua angka di-pop, dihitung, lalu hasilnya di-push. Contoh ini hanya mendukung satu digit, `+`, dan `*`.
 
**Contoh hasil:**
 
```text
Hasil: 20
```
 
## Security and Privacy
 
- Cek penuh sebelum `push` (overflow).
- Cek kosong sebelum `pop` (underflow).
- Contoh pendek belum mengecek batas, jadi jangan langsung dipakai untuk input pengguna.
 
## Technical Summary
 
`push`, `pop`, dan `peek` berjalan `O(1)`. Memori `O(n)`.
 
## Spesifications
 
 -

## Compability
 
Stack berbasis array dapat diterapkan di berbagai platform, termasuk mikrokontroler, dengan memperhatikan kapasitas memori.
 
## Reference
 
- W3Schools. (2026). *C Stacks*. https://www.w3schools.com/c/c_dsa_stacks.php
