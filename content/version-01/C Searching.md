---
date: 2026-12-27T09:05:21+07:00
title: "C Searching"
group: "C"
sorts: 6
terms: "programing"
owner: Nasywaa Sabina Bashayeva
description: "Linear search dan binary search untuk menemukan data dalam array."
---
 
## General
 
Searching adalah proses mencari data dalam suatu kumpulan data. Pada linear search, data diperiksa satu per satu dari awal hingga ditemukan. Pada binary search, pencarian dimulai dari data tengah, kemudian setengah bagian yang tidak mungkin memuat data tersebut diabaikan. Binary search lebih cepat untuk data berjumlah besar, tetapi datanya harus sudah terurut.
 
### Linear Search
 
Periksa elemen satu per satu dari awal. Data **tidak harus** urut. Waktu: `O(n)`.
 
```c
int linearSearch(int a[], int n, int target) {
   for (int i = 0; i < n; i++)
       if (a[i] == target) return i;
   return -1; /* tidak ketemu */
}
```
 
### Binary Search
 
Cek elemen tengah, lalu buang setengah bagian yang tidak mungkin. Data **harus urut**. Waktu: `O(log n)`.
 
```c
int binarySearch(int a[], int n, int target) {
   int kiri = 0, kanan = n - 1;
   while (kiri <= kanan) {
       int tengah = kiri + (kanan - kiri) / 2;
       if (a[tengah] == target) return tengah;
       if (a[tengah] < target) kiri = tengah + 1;
       else kanan = tengah - 1;
   }
   return -1;
}
```
 
### Simulasi Binary Search
 
Mencari `23` pada `{5, 8, 12, 16, 23, 38, 56}`:
 
| Langkah | kiri | kanan | tengah | Nilai | Keputusan |
|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | 16 | terlalu kecil, ke kanan |
| 2 | 4 | 6 | 5 | 38 | terlalu besar, ke kiri |
| 3 | 4 | 4 | 4 | 23 | ketemu |
 
### Perbandingan
 
| Aspek | Linear | Binary |
|---|---|---|
| Data harus urut | Tidak | Ya |
| Kasus terbaik | `O(1)` | `O(1)` |
| Kasus terburuk | `O(n)` | `O(log n)` |
| Cocok untuk | data kecil atau acak | data besar dan urut |
 
### Tips
 
- Kembalikan `-1` jika tidak ketemu, karena indeks array tidak pernah negatif.
- Pakai `kiri + (kanan - kiri) / 2` agar penjumlahan tidak overflow.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `target` | nilai yang dicari |
| `n` | jumlah elemen |
| `kiri`, `kanan` | batas pencarian |
| `tengah` | indeks yang diperiksa |
| `-1` | tanda tidak ditemukan |
 
## Example
 
###  code snipet 1
 
**Cari NIM mahasiswa (linear)**
 
**Kegunaan:** Mencari mahasiswa pada daftar NIM yang belum urut.
 
```c
#include <stdio.h>
int main(void) {
   int nim[] = {105, 101, 109}, cari = 109, posisi = -1;
   for (int i = 0; i < 3; i++)
       if (nim[i] == cari) { posisi = i; break; }
   printf("Indeks: %d\n", posisi);
   return 0;
}
```
 
**Cara kerja:** NIM diperiksa satu per satu. Saat cocok, indeks disimpan dan `break` menghentikan loop.
 
**Contoh hasil:**
 
```text
$ ./program
Indeks: 2
```
 
###  code snipet 2
 
**Cari nama kontak (string)**
 
**Kegunaan:** Fitur cari di daftar kontak.
 
```c
#include <stdio.h>
#include <string.h>
int main(void) {
   const char *kontak[] = {"Ani", "Budi", "Citra"};
   for (int i = 0; i < 3; i++)
       if (strcmp(kontak[i], "Budi") == 0) printf("Ketemu di indeks %d\n", i);
   return 0;
}
```
 
**Cara kerja:** Setiap nama dibandingkan memakai `strcmp()`, yang menghasilkan 0 bila sama.
 
**Contoh hasil:**
 
```text
$ ./program
Ketemu di indeks 1
```
 
###  code snipet 3
 
**Cari harga barang (binary, `bsearch`)**
 
**Kegunaan:** Mengecek harga pada daftar yang sudah urut.
 
```c
#include <stdio.h>
#include <stdlib.h>
int banding(const void *a, const void *b) {
   int x = *(const int *)a, y = *(const int *)b;
   return (x > y) - (x < y);
}
int main(void) {
   int harga[] = {2000, 5000, 7500, 10000}, cari = 7500;
   int *h = bsearch(&cari, harga, 4, sizeof harga[0], banding);
   puts(h ? "Ada" : "Tidak ada");
   return 0;
}
```
 
**Cara kerja:** `bsearch()` adalah fungsi pustaka standar. Fungsi `banding` memberi tahu mana yang lebih kecil.
 
**Contoh hasil:**
 
```text
$ ./program
Ada
```
 
###  code snipet 4
 
**Hitung berapa kali nilai muncul**
 
**Kegunaan:** Menghitung suara atau kemunculan suatu nilai.
 
```c
#include <stdio.h>
int main(void) {
   int data[] = {3, 7, 3, 1, 3}, jumlah = 0;
   for (int i = 0; i < 5; i++)
       if (data[i] == 3) jumlah++;
   printf("Angka 3 muncul %d kali\n", jumlah);
   return 0;
}
```
 
**Cara kerja:** Seluruh data harus dilewati, dan penghitung bertambah setiap kali cocok.
 
**Contoh hasil:**
 
```text
$ ./program
Angka 3 muncul 3 kali
```
 
###  code snipet 5
 
**Tebak angka 1-100 (binary)**
  
```c
#include <stdio.h>
int main(void) {
   int rahasia = 73, lo = 1, hi = 100, langkah = 0, tebak;
   do {
       tebak = (lo + hi) / 2;
       langkah++;
       if (tebak < rahasia) lo = tebak + 1;
       else hi = tebak - 1;
   } while (tebak != rahasia);
   printf("Ketemu %d dalam %d langkah\n", tebak, langkah);
   return 0;
}
```
 
**Cara kerja:** Komputer selalu menebak tengah rentang, lalu mempersempit batas. Maksimal 7 tebakan untuk 1-100.
 
**Contoh hasil:**
 
```text
$ ./program
Ketemu 73 dalam 6 langkah
```
 
## Security and Privacy
 
- Pastikan `n` sesuai ukuran array.
- Hitung titik tengah dengan `kiri + (kanan - kiri) / 2`.
- Jangan tampilkan data pribadi pengguna lain pada hasil pencarian.
 
## Technical Summary
 
Linear search: waktu `O(n)`. Binary search: waktu `O(log n)` dan butuh data urut. Versi iteratif keduanya memakai memori tambahan `O(1)`.
 
## Spesifications
 -
 
## Compability
-
 
## Reference
 
- W3Schools. (2026). *C DSA searching*. https://www.w3schools.com/c/c_dsa_search.php