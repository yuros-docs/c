---
date: 2026-12-28T09:16:00+07:00
title: "C Queues"
group: "C"
sorts: 9
terms: "programing"
owner: Nasywaa Sabina Bashayeva
description: "Struktur data FIFO beserta enqueue, dequeue, dan circular queue."
---
 
## General
 
Queue merupakan struktur data dengan prinsip First In, First Out (FIFO), yaitu data yang pertama masuk akan keluar pertama kali. Operasi enqueue menambahkan data di bagian belakang, sedangkan dequeue mengambil data dari bagian depan. Salah satu penerapannya adalah antrean printer.
 
### Operasi Dasar
 
| Operasi | Fungsi |
|---|---|
| `enqueue` | menambah data di belakang |
| `dequeue` | mengambil data dari depan |
| `peek` | melihat data terdepan |
| `isEmpty` | cek apakah kosong |
 
### Circular Queue
 
Pada array biasa, tempat di depan yang sudah kosong terbuang. Circular queue memakai `%` agar indeks kembali ke awal.
 
```c
#define MAX 5
int q[MAX], depan = 0, jumlah = 0;
 
int enqueue(int x) {
   if (jumlah == MAX) return 0; /* penuh */
   q[(depan + jumlah) % MAX] = x;
   jumlah++;
   return 1;
}
 
int dequeue(int *x) {
   if (jumlah == 0) return 0; /* kosong */
   *x = q[depan];
   depan = (depan + 1) % MAX;
   jumlah--;
   return 1;
}
```
 
Kedua operasi berjalan dalam `O(1)`.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `depan` | posisi data terdepan |
| `jumlah` | banyak data |
| `enqueue` | menambah di belakang |
| `dequeue` | mengambil dari depan |
 
## Example
 
###  code snipet 1
 
**Antrean kasir**
 
```c
#include <stdio.h>
int main(void) {
   const char *q[] = {"Ani", "Budi", "Citra"};
   for (int f = 0; f < 3; f++) printf("Layani %s\n", q[f]);
   return 0;
}
```
 
**Cara kerja:** Indeks `f` adalah penunjuk depan yang maju setiap selesai melayani.
 
**Contoh hasil:**
 
```text
Layani Ani
Layani Budi
Layani Citra
```
 
###  code snipet 2
 
**Antrean printer**
 
```c
#include <stdio.h>
int main(void) {
   const char *q[5];
   int f = 0, r = 0;
   q[r++] = "tugas.pdf";
   q[r++] = "foto.png";
   while (f < r) printf("Cetak %s\n", q[f++]);
   return 0;
}
```
 
**Cara kerja:** `r` menunjuk belakang (enqueue), `f` menunjuk depan (dequeue).
 
**Contoh hasil:**
 
```text
Cetak tugas.pdf
Cetak foto.png
```
 
###  code snipet 3
 
**Nomor tiket bank**
 
```c
#include <stdio.h>
int main(void) {
   int q[5], f = 0, r = 0;
   for (int i = 101; i <= 103; i++) q[r++] = i;
   printf("Dipanggil: %d\n", q[f++]);
   printf("Berikutnya: %d", q[f]);
   return 0;
}
```
 
**Cara kerja:** Nomor pertama di-dequeue, lalu nomor berikutnya hanya di-peek.
 
**Contoh hasil:**
 
```text
Dipanggil: 101
Berikutnya: 102
```
 
###  code snipet 4
 
**Giliran proses CPU (round robin)**
 
```c
#include <stdio.h>
int main(void) {
   int sisa[] = {3, 1, 2}, q[10] = {0, 1, 2}, f = 0, r = 3;
   while (f < r) {
       int p = q[f++];
       printf("P%d jalan\n", p + 1);
       if (--sisa[p] > 0) q[r++] = p;
   }
   return 0;
}
```
 
**Cara kerja:** Proses yang belum selesai masuk lagi ke belakang antrean.
 
**Contoh hasil:**
 
```text
P1 jalan
P2 jalan
P3 jalan
P1 jalan
P3 jalan
P1 jalan
```
 
###  code snipet 5
 
**Buffer pesan melingkar**
 
```c
#include <stdio.h>
int main(void) {
   int q[3] = {1, 2, 3}, depan = 0;
   q[depan] = 4;
   depan = (depan + 1) % 3;
   for (int i = 0; i < 3; i++) printf("%d ", q[(depan + i) % 3]);
   return 0;
}
```
 
**Cara kerja:** Saat penuh, data terlama (1) ditimpa dengan data baru (4). Ini variasi circular queue.
 
**Contoh hasil:**
 
```text
2 3 4
```
 
## Security and Privacy
 
- Cek penuh dan kosong sebelum mengubah antrean.
- Batasi ukuran antrean agar memori tidak dihabiskan permintaan berlebihan.
- Antrean yang dipakai banyak thread perlu sinkronisasi.
 
## Technical Summary
 
`enqueue` dan `dequeue` pada circular queue berjalan `O(1)`.
 
## Spesifications
 
-
 
## Compability
 
Queue berbasis array dapat diterapkan di berbagai platform. Jika digunakan oleh banyak thread, diperlukan mekanisme sinkronisasi.
 
## Reference

- W3Schools. (2026). *C Queues*. https://www.w3schools.com/c/c_dsa_queues.php