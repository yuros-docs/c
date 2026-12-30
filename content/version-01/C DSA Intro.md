---
date: 2026-12-27T05:21:00+07:00
title: "C DSA Intro"
group: "C"
sorts: 5
terms: "programing"
owner: Nasywaa Sabina Bashayeva
description: "Pengenalan struktur data, algoritma, dan notasi Big O dalam bahasa C."
---
 
## General

DSA merupakan singkatan dari Data Structures and Algorithms. Struktur data adalah cara menyimpan dan menyusun data agar mudah digunakan, sedangkan algoritma adalah urutan langkah untuk mengolah data atau menyelesaikan masalah. Dalam materi ini juga dikenal notasi Big O, yaitu ukuran pertumbuhan jumlah langkah program seiring bertambahnya data.

### Struktur data yang umum
 
| Struktur | Cara kerja |
|---|---|
| Array | Elemen berurutan, diakses lewat indeks |
| Linked List | Node yang saling tersambung dengan pointer |
| Stack | Yang terakhir masuk, pertama keluar (LIFO) |
| Queue | Yang pertama masuk, pertama keluar (FIFO) |
 
### Algoritma yang umum
 
- **Searching:** mencari data.
- **Sorting:** mengurutkan data.
 
### Efisiensi (Big O)
 
Big O menggambarkan pertumbuhan jumlah langkah saat data makin banyak.
 
- `O(1)`: tetap, misalnya mengambil `arr[0]`.
- `O(log n)`: tumbuh pelan, misalnya binary search.
- `O(n)`: sebanding dengan jumlah data.
- `O(n²)`: cepat membesar, misalnya bubble sort.
 
### Mengapa Belajar DSA?
 
Program yang hasilnya benar belum tentu cepat atau hemat memori. Dengan DSA kita bisa memilih cara yang sesuai. Contoh: pada 1.000.000 data urut, linear search bisa butuh 1.000.000 perbandingan, sedangkan binary search cukup sekitar 20.
 
### Jenis Struktur Data
 
- **Linear:** data berbaris, misalnya array, linked list, stack, dan queue.
- **Non-linear:** data bercabang atau saling terhubung, misalnya tree (folder komputer) dan graph (peta jalan).
 
### Memilih Struktur Data
 
| Kebutuhan | Pilihan | Alasan |
|---|---|---|
| Sering ambil data lewat posisi | Array | akses `O(1)` |
| Sering sisip di awal | Linked List | cukup ubah pointer |
| Batalkan aksi terakhir | Stack | LIFO |
| Layani sesuai urutan datang | Queue | FIFO |
 
### Ciri Algoritma yang Baik
 
Langkahnya jelas, menerima input, menghasilkan output, pasti berhenti, dan efisien dalam waktu serta memori.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| Array | elemen berurutan dengan indeks |
| Linked list | node yang tersambung pointer |
| Stack | LIFO |
| Queue | FIFO |
| Big O | ukuran pertumbuhan langkah |
 
## Example
 
###  code snipet 1
 
**Daftar nilai (Array)**
 
```c
#include <stdio.h>
int main(void) {
   int nilai[] = {80, 75, 90}, total = 0;
   for (int i = 0; i < 3; i++) total += nilai[i];
   printf("Rata-rata: %.2f\n", total / 3.0);
   return 0;
}
```
 
**Cara kerja:** Nilai disimpan di array, dijumlahkan dengan loop, lalu dibagi `3.0` agar hasilnya desimal.
 
**Contoh hasil:**
 
```text
$ ./program
Rata-rata: 81.67
```
 
###  code snipet 2
 
**Fitur undo (Stack)**
 
```c
#include <stdio.h>
int main(void) {
   const char *aksi[10];
   int top = 0;
   aksi[top++] = "ketik A";
   aksi[top++] = "hapus B";
   printf("Undo: %s\n", aksi[--top]);
   return 0;
}
```
 
**Cara kerja:** Tiap aksi ditaruh di puncak stack. Undo mengambil aksi paling akhir dengan `--top`.
 
**Contoh hasil:**
 
```text
$ ./program
Undo: hapus B
```
 
###  code snipet 3
 
**Antrean loket (Queue)**
 
```c
#include <stdio.h>
int main(void) {
   const char *antrean[] = {"Ani", "Budi", "Citra"};
   for (int depan = 0; depan < 3; depan++)
       printf("Melayani %s\n", antrean[depan]);
   return 0;
}
```
 
**Cara kerja:** Nama dilayani mulai dari depan, sesuai urutan datang. Ini contoh queue sederhana.
 
**Contoh hasil:**
 
```text
$ ./program
Melayani Ani
Melayani Budi
Melayani Citra
```
 
###  code snipet 4
 
**Playlist lagu (Linked List)**
 
```c
#include <stdio.h>
struct Lagu { const char *judul; struct Lagu *next; };
int main(void) {
   struct Lagu b = {"Lagu B", NULL};
   struct Lagu a = {"Lagu A", &b};
   for (struct Lagu *p = &a; p; p = p->next) puts(p->judul);
   return 0;
}
```
 
**Cara kerja:** Tiap node menyimpan judul dan alamat lagu berikutnya. Loop berjalan sampai `NULL`.
 
**Contoh hasil:**
 
```text
$ ./program
Lagu A
Lagu B
```
 
###  code snipet 5
 
**Mencari nilai tertinggi (Algoritma)**
 
```c
#include <stdio.h>
int main(void) {
   int skor[] = {40, 95, 60}, maks = skor[0];
   for (int i = 1; i < 3; i++)
       if (skor[i] > maks) maks = skor[i];
   printf("Tertinggi: %d\n", maks);
   return 0;
}
```
 
**Cara kerja:** Anggap skor pertama tertinggi, lalu ganti jika ada yang lebih besar. Waktu: `O(n)`.
 
**Contoh hasil:**
 
```text
$ ./program
Tertinggi: 95
```
 
## Security and Privacy
 
- Cek batas array agar tidak terjadi *buffer overflow*.
- Inisialisasi variabel sebelum dipakai.
- Simpan data pribadi seperlunya saja.
 
## Technical Summary
 
Akses array `O(1)`, penelusuran `O(n)`, binary search `O(log n)`, bubble sort `O(n²)`.
 
## Spesifications
 
-

## Compability
 
Konsep struktur data dan algoritma tidak terbatas pada bahasa C, tetapi juga dapat diterapkan pada bahasa lain seperti Java dan Python.
 
## Reference

- W3Schools. (2026). *C data structures and algorithms*. https://www.w3schools.com/c/c_dsa.php