---
date: 2026-12-28T09:00:00+07:00
title: "C Memory Example"
group: "c"
sorts: 4
terms: "programing"
owner: "Muhammad Malik Ihsan"
description: "Dokumentasi contoh penerapan dynamic memory untuk membuat dan mengelola list dengan panjang yang dapat berubah dalam bahasa C."
---

## General

### Contoh Pengelolaan Memori dalam Kehidupan Nyata

Untuk menunjukkan contoh praktis penggunaan memori dinamis (*dynamic memory*), kita membuat sebuah program yang dapat menghasilkan daftar (*list*) dengan panjang berapa pun.

Array biasa dalam bahasa C memiliki panjang tetap dan tidak dapat diubah. Namun, dengan menggunakan memori dinamis, kita dapat membuat daftar dengan panjang sesuai kebutuhan.

## Attribute

Program ini menggunakan beberapa fungsi, struktur, dan variabel untuk mengelola daftar secara dinamis.

- `struct list`: Struktur yang menyimpan informasi mengenai daftar.
- `data`: Pointer yang menunjuk ke memori tempat item daftar disimpan.
- `numItems`: Menunjukkan jumlah item yang saat ini terdapat dalam daftar.
- `size`: Menunjukkan jumlah item yang dapat ditampung dalam memori yang telah dialokasikan.
- `malloc()`: Mengalokasikan memori untuk daftar.
- `realloc()`: Mengubah ukuran memori ketika kapasitas daftar sudah penuh.
- `free()`: Membebaskan memori ketika sudah tidak digunakan.
- `addToList()`: Fungsi untuk menambahkan item ke dalam daftar.
- `->`: Operator untuk mengakses anggota struktur melalui pointer.

## Example

### Code Snippet 1 – Program Pengelolaan Memori Dinamis

Program berikut membuat daftar yang dimulai dengan kapasitas 10 item. Jika kapasitas sudah penuh, program akan menambah ruang memori untuk 10 item berikutnya.

```c
struct list {
  int *data; // Menunjuk ke memori tempat item daftar disimpan
  int numItems; // Menunjukkan jumlah item yang ada dalam daftar
  int size; // Menunjukkan jumlah item yang dapat ditampung dalam memori
};

void addToList(struct list *myList, int item);

int main() {
  struct list myList;
  int amount;
  int i, j;

  // Membuat daftar dengan kapasitas awal 10 item
  myList.numItems = 0;
  myList.size = 10;
  myList.data = malloc(myList.size * sizeof(int));

  // Memeriksa apakah alokasi memori berhasil
  if (myList.data == NULL) {
    printf("Alokasi memori gagal");
    return 1; // Keluar dari program dengan kode kesalahan
  }

  // Menambahkan sejumlah item sesuai variabel amount
  amount = 44;
  for (i = 0; i < amount; i++) {
    addToList(&myList, i + 1);
  }

  // Menampilkan isi daftar
  for (j = 0; j < myList.numItems; j++) {
    printf("%d ", myList.data[j]);
  }

  // Membebaskan memori ketika sudah tidak diperlukan
  free(myList.data);
  myList.data = NULL;

  return 0;
}

// Fungsi untuk menambahkan item ke dalam daftar
void addToList(struct list *myList, int item) {

  // Jika daftar penuh, ubah ukuran memori untuk menampung 10 item tambahan
  if (myList->numItems == myList->size) {
    int newSize = myList->size + 10;

    // Menggunakan pointer sementara agar alamat awal tidak hilang jika gagal
    int *tmp = realloc(myList->data, newSize * sizeof(int));
    if (tmp == NULL) {
      printf("Pengubahan ukuran memori gagal\n");
      return; // Mempertahankan daftar tanpa perubahan
    }

    // Memperbarui anggota struktur setelah realokasi berhasil
    myList->data = tmp;
    myList->size = newSize;
  }

  // Menambahkan item ke bagian akhir daftar
  myList->data[myList->numItems] = item;
  myList->numItems++;
}
```

### Code Snippet 2 – Penjelasan Pointer pada Structure

Contoh ini menggunakan pointer ke struktur `myList`.

Karena kita menggunakan pointer ke struktur, bukan struktur secara langsung, maka digunakan operator panah (`->`) untuk mengakses anggota struktur.

### Code Snippet 3 – Penjelasan Struktur List

Struktur `list` menyimpan seluruh informasi mengenai daftar, termasuk isi dari daftar tersebut.

Struktur ini memiliki tiga anggota:

- `data`: Pointer ke memori dinamis yang berisi data daftar.
- `numItems`: Menunjukkan jumlah item yang terdapat dalam daftar.
- `size`: Menunjukkan jumlah item yang dapat ditampung dalam memori yang telah dialokasikan.

Kita menggunakan struktur agar seluruh informasi tersebut dapat dengan mudah diteruskan ke dalam sebuah fungsi.

### Code Snippet 4 – Fungsi main()

Fungsi `main()` dimulai dengan menginisialisasi daftar yang memiliki kapasitas untuk 10 item.

```c
// Membuat daftar dengan kapasitas awal 10 item
myList.numItems = 0;
myList.size = 10;
myList.data = malloc(myList.size * sizeof(int));
```

Penjelasan:

- `myList.numItems` diatur menjadi `0` karena daftar masih kosong.
- `myList.size` digunakan untuk mencatat jumlah kapasitas memori yang tersedia. Nilainya diatur menjadi `10` karena kita menyediakan ruang untuk 10 item.
- `myList.data` digunakan untuk menyimpan pointer ke memori yang telah dialokasikan.

Selanjutnya, dilakukan pemeriksaan untuk mengetahui apakah alokasi memori berhasil.

```c
// Memeriksa apakah alokasi memori berhasil
if (myList.data == NULL) {
  printf("Alokasi memori gagal");
  return 1; // Keluar dari program dengan kode kesalahan
}
```

Jika tidak terdapat masalah, sebuah perulangan akan menambahkan 44 item ke dalam daftar menggunakan fungsi `addToList()`.

```c
// Menambahkan item sesuai jumlah yang ditentukan
amount = 44;
for (i = 0; i < amount; i++) {
  addToList(&myList, i + 1);
}
```

Pada kode tersebut:

- `&myList` merupakan alamat atau pointer dari daftar.
- `i + 1` merupakan angka yang akan ditambahkan ke dalam daftar.

Kita menggunakan `i + 1` agar daftar dimulai dari angka 1, bukan 0. Kita juga dapat menggunakan angka lain sesuai kebutuhan.

Setelah seluruh item ditambahkan, perulangan berikutnya digunakan untuk menampilkan isi daftar.

```c
// Menampilkan isi daftar
for (j = 0; j < myList.numItems; j++) {
  printf("%d ", myList.data[j]);
}
```

Setelah selesai menampilkan daftar, memori dibebaskan untuk mencegah *memory leak*.

```c
// Membebaskan memori ketika sudah tidak diperlukan
free(myList.data);
myList.data = NULL;
```

### Code Snippet 5 – Fungsi addToList()

Fungsi `addToList()` digunakan untuk menambahkan item ke dalam daftar.

Fungsi ini memiliki dua parameter:

```c
void addToList(struct list *myList, int item)
```

- `myList`: Pointer yang menunjuk ke daftar.
- `item`: Nilai yang akan ditambahkan ke dalam daftar.

Pertama, fungsi memeriksa apakah daftar sudah penuh dengan membandingkan jumlah item (`numItems`) dengan kapasitas daftar (`size`).

Jika daftar sudah penuh, fungsi akan mencoba memperbesar memori agar dapat menampung 10 item tambahan.

```c
// Jika daftar penuh, ubah ukuran memori untuk menampung 10 item tambahan
if (myList->numItems == myList->size) {
  int newSize = myList->size + 10;

  // Menggunakan pointer sementara agar alamat awal tidak hilang jika gagal
  int *tmp = realloc(myList->data, newSize * sizeof(int));
  if (tmp == NULL) {
    printf("Pengubahan ukuran memori gagal\n");
    return; // Mempertahankan daftar tanpa perubahan
  }

  // Memperbarui anggota setelah realokasi berhasil
  myList->data = tmp;
  myList->size = newSize;
}
```

Pointer sementara `tmp` digunakan agar alamat memori awal tidak hilang jika proses realokasi gagal.

Anggota `data` dan `size` hanya diperbarui setelah proses realokasi berhasil.

Terakhir, fungsi menambahkan item ke bagian akhir daftar.

```c
// Menambahkan item ke bagian akhir daftar
myList->data[myList->numItems] = item;
myList->numItems++;
```

Indeks pada `myList->numItems` selalu menunjukkan posisi berikutnya di bagian akhir daftar karena nilainya bertambah satu setiap kali item baru ditambahkan.

### Pertumbuhan Kapasitas List

Berikut proses pertumbuhan daftar ketika 44 item ditambahkan:

| Kondisi | numItems | size | Keterangan |
|---|---:|---:|---|
| Awal | 0 | 10 | Tersedia ruang untuk 10 item. |
| Setelah 10 item | 10 | 10 | Daftar sudah penuh. |
| Item ke-11 | 11 | 20 | `realloc()` menambah kapasitas menjadi 20. |
| Setelah 20 item | 20 | 20 | Daftar kembali penuh. |
| Setelah 30 item | 30 | 30 | Kapasitas bertambah menjadi 30. |
| Setelah 40 item | 40 | 40 | Kapasitas bertambah menjadi 40. |
| Setelah 44 item | 44 | 50 | Kapasitas menjadi 50 dan masih tersedia 6 ruang. |

Dengan demikian, memori mengalami empat kali penambahan kapasitas selama proses penambahan 44 item.

## Security and Privacy

Beberapa hal yang perlu diperhatikan dalam pengelolaan memori dinamis:

- Selalu periksa apakah alokasi memori berhasil dengan memeriksa pointer `NULL`.
- Gunakan pointer sementara ketika melakukan realokasi menggunakan `realloc()`.
- Jangan menggunakan pointer yang sudah tidak valid.
- Pastikan kapasitas memori diperbarui hanya setelah realokasi berhasil.
- Bebaskan memori menggunakan `free()` ketika sudah tidak diperlukan.
- Atur pointer menjadi `NULL` setelah memori dibebaskan untuk menghindari penggunaan pointer secara tidak sengaja.

## Technical Summary

Pengelolaan memori dinamis memungkinkan program membuat daftar dengan panjang yang dapat berubah sesuai kebutuhan.

Dalam contoh ini, daftar dimulai dengan kapasitas 10 item dan akan bertambah 10 item setiap kali kapasitas sebelumnya penuh.

Beberapa fungsi yang digunakan:

1. `malloc()`: Mengalokasikan memori awal untuk daftar.
2. `realloc()`: Memperbesar kapasitas memori ketika daftar penuh.
3. `free()`: Membebaskan memori ketika daftar sudah tidak digunakan.
4. `addToList()`: Menambahkan item baru ke dalam daftar.
5. `sizeof()`: Menghitung ukuran memori yang dibutuhkan untuk setiap item.

### Mengapa Kapasitas Ditambah 10 Item Sekaligus?

Mengoptimalkan penggunaan memori merupakan proses menyeimbangkan antara penggunaan memori dan kinerja program.

Meskipun terdapat beberapa ruang memori yang belum digunakan, melakukan realokasi terlalu sering dapat menyebabkan program menjadi tidak efisien.

Oleh karena itu, perlu ada keseimbangan antara mengalokasikan terlalu banyak memori dan terlalu sering melakukan realokasi.

Dalam contoh ini, angka 10 dipilih sebagai jumlah penambahan kapasitas. Namun, jumlah tersebut bergantung pada banyaknya data yang diperkirakan akan digunakan dan seberapa sering jumlah data berubah.

Sebagai contoh, jika kita sudah mengetahui bahwa jumlah item yang dibutuhkan tepat 44, maka kita dapat langsung mengalokasikan memori untuk 44 item dan hanya melakukan alokasi satu kali.

## Specifications

| Komponen | Keterangan |
|---|---|
| Bahasa Pemrograman | C |
| Struktur Data | `struct list` |
| Tipe Data Item | Integer (`int`) |
| Alokasi Memori | `malloc()` |
| Realokasi Memori | `realloc()` |
| Pembebasan Memori | `free()` |
| Ukuran Awal | 10 item |
| Penambahan Kapasitas | 10 item |
| Jumlah Item Contoh | 44 item |
| Pengelolaan Data | Dynamic Memory |

## Compatibility

Pengelolaan memori dinamis pada contoh ini menggunakan fungsi dari pustaka standar C.

| Teknologi | Kompatibilitas |
|---|---|
| C | Didukung |
| GCC | Didukung |
| Clang | Didukung |
| Microsoft Visual C | Didukung |

Header yang digunakan:

```c
#include <stdio.h>
#include <stdlib.h>
```

- `stdio.h`: Digunakan untuk fungsi input dan output seperti `printf()`.
- `stdlib.h`: Digunakan untuk fungsi pengelolaan memori seperti `malloc()`, `realloc()`, dan `free()`.

## Reference

- W3Schools. (n.d.). *C Memory Example*. https://www.w3schools.com/c/c_memory_example.php
