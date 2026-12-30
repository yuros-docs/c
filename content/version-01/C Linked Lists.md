---
date: 2026-12-28T09:14:00+07:00
title: "C Linked Lists"
group: "C"
sorts: 10
terms: "programing"
owner: Nasywaa Sabina Bashayeva
description: "Node, pointer, dan operasi dasar linked list di C."
---
 
## General
 
Linked list merupakan struktur data yang terdiri atas node yang saling terhubung. Setiap node berisi data dan pointer yang menunjuk ke node berikutnya. Node pertama disebut head, sedangkan node terakhir menunjuk ke NULL. Penyisipan node (insert) dilakukan dengan mengatur sambungan antarnode tanpa menggeser data lain. Penghapusan node (delete) dilakukan dengan menghubungkan node sebelumnya ke node sesudahnya, kemudian membebaskan memori node tersebut menggunakan free.
 
```text
head -> [10 | *] -> [20 | *] -> [30 | NULL]
```
 
### Array vs Linked List
 
| Aspek | Array | Linked List |
|---|---|---|
| Ukuran | tetap | bisa bertambah |
| Akses posisi ke-i | `O(1)` | `O(n)` |
| Sisip di awal | `O(n)` | `O(1)` |
| Memori | hemat | tambahan untuk pointer |
 
### Jenis
 
- **Singly:** hanya menunjuk ke depan.
- **Doubly:** menunjuk ke depan dan belakang.
- **Circular:** node terakhir kembali ke node pertama.
 
### Membuat Node
 
Memori node dipesan dengan `malloc()` dan harus dikembalikan dengan `free()`.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `data` | isi node |
| `next` | pointer ke node berikutnya |
| `head` | node pertama |
| `NULL` | akhir list |
 
## Example
 
###  code snipet 1
 
**Menampilkan daftar**
 
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *next; };
struct Node *baru(int x, struct Node *next) {
   struct Node *n = malloc(sizeof *n);
   if (!n) exit(1);
   n->data = x; n->next = next;
   return n;
}
void cetak(struct Node *p) {
   for (; p; p = p->next) printf("%d ", p->data);
}
void bebaskan(struct Node *p) {
   while (p) { struct Node *n = p->next; free(p); p = n; }
}
int main(void) {
   struct Node *h = baru(10, baru(20, NULL));
   cetak(h);
   bebaskan(h);
   return 0;
}
```
 
**Cara kerja:** Pointer berjalan dari `head` sampai `NULL`.
 
**Contoh hasil:**
 
```text
10 20
```
 
###  code snipet 2
 
**Tambah notifikasi terbaru**
 
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *next; };
struct Node *baru(int x, struct Node *next) {
   struct Node *n = malloc(sizeof *n);
   if (!n) exit(1);
   n->data = x; n->next = next;
   return n;
}
void cetak(struct Node *p) {
   for (; p; p = p->next) printf("%d ", p->data);
}
void bebaskan(struct Node *p) {
   while (p) { struct Node *n = p->next; free(p); p = n; }
}
int main(void) {
   struct Node *h = baru(1, NULL);
   h = baru(2, h);
   cetak(h);
   bebaskan(h);
   return 0;
}
```
 
**Cara kerja:** Node baru menunjuk ke `head` lama, lalu menjadi `head`.
 
**Contoh hasil:**
 
```text
2 1
```
 
###  code snipet 3
 
**Hapus item pertama**
 
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *next; };
struct Node *baru(int x, struct Node *next) {
   struct Node *n = malloc(sizeof *n);
   if (!n) exit(1);
   n->data = x; n->next = next;
   return n;
}
void cetak(struct Node *p) {
   for (; p; p = p->next) printf("%d ", p->data);
}
void bebaskan(struct Node *p) {
   while (p) { struct Node *n = p->next; free(p); p = n; }
}
int main(void) {
   struct Node *h = baru(5, baru(6, NULL));
   struct Node *lama = h;
   h = h->next;
   free(lama);
   cetak(h);
   bebaskan(h);
   return 0;
}
```
 
**Cara kerja:** `head` dipindah ke node kedua sebelum node lama dibebaskan.
 
**Contoh hasil:**
 
```text
6
```
 
###  code snipet 4
 
**Total keranjang belanja**
 
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *next; };
struct Node *baru(int x, struct Node *next) {
   struct Node *n = malloc(sizeof *n);
   if (!n) exit(1);
   n->data = x; n->next = next;
   return n;
}
void cetak(struct Node *p) {
   for (; p; p = p->next) printf("%d ", p->data);
}
void bebaskan(struct Node *p) {
   while (p) { struct Node *n = p->next; free(p); p = n; }
}
int main(void) {
   struct Node *h = baru(5000, baru(7000, NULL));
   int total = 0;
   for (struct Node *p = h; p; p = p->next) total += p->data;
   printf("Total: %d", total);
   bebaskan(h);
   return 0;
}
```
 
**Cara kerja:** Setiap node dikunjungi sekali sambil dijumlahkan.
 
**Contoh hasil:**
 
```text
Total: 12000
```
 
###  code snipet 5
 
**Sisip lagu di tengah playlist**
 
```c
#include <stdio.h>
#include <stdlib.h>
struct Node { int data; struct Node *next; };
struct Node *baru(int x, struct Node *next) {
   struct Node *n = malloc(sizeof *n);
   if (!n) exit(1);
   n->data = x; n->next = next;
   return n;
}
void cetak(struct Node *p) {
   for (; p; p = p->next) printf("%d ", p->data);
}
void bebaskan(struct Node *p) {
   while (p) { struct Node *n = p->next; free(p); p = n; }
}
int main(void) {
   struct Node *h = baru(1, baru(3, NULL));
   h->next = baru(2, h->next);
   cetak(h);
   bebaskan(h);
   return 0;
}
```
 
**Cara kerja:** Node baru menyambung ke node 3, lalu node 1 menunjuk ke node baru. Data lain tidak perlu digeser.
 
**Contoh hasil:**
 
```text
1 2 3
```
 
## Security and Privacy
 
- Periksa hasil `malloc()`.
- Bebaskan node dengan `free()` agar tidak terjadi *memory leak*.
- Jangan akses node setelah di-`free()` (*use-after-free*).
- Hapus data sensitif sebelum memori dibebaskan, idealnya dengan fungsi yang tidak dibuang optimisasi compiler.
 
## Technical Summary
 
Sisip atau hapus di awal `O(1)`. Mencari atau mengakses posisi tertentu `O(n)`.
 
## Spesifications

-
 
## Compability
 
Linked list dapat diterapkan pada sistem yang mendukung pointer. Apabila node dibuat dengan malloc, sistem juga harus mendukung alokasi memori dinamis.
 
## Reference
 
- W3Schools. (2026). *C Linked Lists*. https://www.w3schools.com/c/c_dsa_linkedlists.php