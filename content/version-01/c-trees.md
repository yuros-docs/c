---
date: 2026-12-28
title: "C Trees"
group: "3D"
sorts: 1
terms: "programing"
owner: Shafina Dwi Aniska
description: "Terjemahan materi C Trees beserta 5 contoh kode"
---

## General
Materi ini membahas cara menyimpan data yang bercabang, mirip folder di komputer. Di C, bentuk ini disebut `tree`, dan data paling atasnya disebut `root`.
 
Setiap data disimpan dalam `node` yang dihubungkan dengan pointer. Pada `binary search tree`, tiap node punya paling banyak dua anak, yaitu `left` dan `right`. Nilai yang lebih kecil masuk ke kiri, nilai yang lebih besar masuk ke kanan. Karena aturan ini, pencarian jadi cepat dan data bisa dicetak secara urut.

## Attribute
| Atribut / Sintaks | Fungsi |
|---|---|
| `struct Node` | Membuat satu node pada tree |
| `left / right` | Pointer ke anak kiri dan anak kanan |
| `->` | Mengakses isi node lewat pointer |
| `NULL` | Menandai tidak ada node |

## Example

Conain of example of code

###  code snipet 1 : Silsilah keluarga
```c
#include <stdio.h>

struct Node {
  char isi[10];
  struct Node *left, *right;
};

int main() {
  struct Node kiri = {"Ibu"};
  struct Node kanan = {"Tante"};
  struct Node root = {"Nenek", &kiri, &kanan};

  printf("Atas  : %s\n", root.isi);
  printf("Kiri  : %s\n", root.left->isi);
  printf("Kanan : %s\n", root.right->isi);
}
```

Menampilkan data di atas, anak kiri, dan anak kanan.

###  code snipet 2 : Folder di HP
```c
#include <stdio.h>

struct Node {
  char isi[10];
  struct Node *left, *right;
};

int main() {
  struct Node kiri = {"Foto"};
  struct Node kanan = {"Video"};
  struct Node root = {"Galeri", &kiri, &kanan};

  printf("%s berisi %s dan %s\n", root.isi, root.left->isi, root.right->isi);
}
```

Satu folder utama punya dua folder di dalamnya.

###  code snipet 3 : Nilai ujian di urutkan
```c
#include <stdio.h>

struct Node {
  int isi;
  struct Node *left, *right;
};

void cetak(struct Node *p) {
  if (p == NULL) return;
  cetak(p->left);
  printf("%d ", p->isi);
  cetak(p->right);
}

int main() {
  struct Node kiri = {60};
  struct Node kanan = {90};
  struct Node root = {75, &kiri, &kanan};

  cetak(&root);
  printf("\n");
}
```

Tree dicetak dari kiri, node, lalu kanan sehingga urut.

###  code snipet 4 : Cari Harga jajan
```c
#include <stdio.h>

struct Node {
  int isi;
  struct Node *left, *right;
};

int main() {
  struct Node kiri = {3000};
  struct Node kanan = {8000};
  struct Node root = {5000, &kiri, &kanan};

  struct Node *p = &root;
  int cari = 8000;

  while (p != NULL && p->isi != cari) {
    if (cari < p->isi) p = p->left;
    else p = p->right;
  }
  if (p != NULL) printf("Ketemu\n");
  else printf("Tidak ada\n");
}
```

Pencarian bergerak ke kiri atau kanan sampai harga ketemu.

###  code snipet 5 : Umur paling muda dan tua
```c
#include <stdio.h>

struct Node {
  int isi;
  struct Node *left, *right;
};

int main() {
  struct Node kiri = {17};
  struct Node kanan = {25};
  struct Node root = {20, &kiri, &kanan};

  printf("Paling muda: %d\n", root.left->isi);
  printf("Paling tua : %d\n", root.right->isi);
}
```

Anak kiri berisi umur termuda, anak kanan umur tertua.

## Security and Privacy
- Kalau pakai `malloc`, cek dulu hasilnya supaya program tidak memakai pointer `NULL`.
- Bebaskan memori dengan `free` setelah selesai dipakai.

## Technical Summary
- Cetak `in order` (kiri, node, kanan) menghasilkan data yang urut.
- Kalau data dimasukkan sudah urut, tree jadi satu garis panjang dan pencarian melambat.

## Spesifications
Tidak ada spesifikasi teknis khusus.

## Compability
| Teknologi | Keterangan |
|---|---|
| Compiler C (misalnya GCC) | Bisa dijalankan |
| Compiler online (Try it Yourself) | Bisa dijalankan |

Reference

- W3Schools. (n.d.). *C Trees*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_dsa_trees.php