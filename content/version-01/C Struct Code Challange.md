---
date: 2026-12-30T09:00:00+07:00
title: Tantangan Kode: Struct di C
group: C
sorts: 1
terms: "programing"
owner: Salsabiila Khulaida
description: menerjemahkan Tantangan Kode: Struct dalam bahasa C
---

## General
**Tantangan Kode: Struct di C**      
    

**Tantangan: menyimpan usia seseorang**      

Uji pemahaman struct lo dengan tantangan kecil ini. Kerjakan berurutan:

1. Di atas main(), definisikan struct bernama Person.
2. Struct harus berisi member int bernama age.
3. Di dalam main(), deklarasikan variabel bertipe struct Person bernama p.
4. Isi p.age dengan 25.
5. Cetak p.age dengan format specifier yang tepat.

```C
#include <stdio.h>

struct Person {
  int age;
};

int main() {
  struct Person p;
  p.age = 25;
  printf("%d", p.age);

  return 0;
}
```


## Attribute
| Atribut | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| Tantangan Kode: Struct di C |
|fungsi| `<string.h>`, `<stdio.h>`, `sizeof`, `strcpy()`, `offsetof()`, `stddef.h`, `memset()`, `struct`, `main()`. |

## Example


###  code snipet 1
**Menyimpan usia seseorang**

```C
#include <stdio.h>

struct Person {
    int age;
};

int main() {
    struct Person p;
    p.age = 25;
    printf("%d\n", p.age);
    return 0;
}
```
**Output**
```
25
```
###  code snipet 2
**Kartu hewan ternak**  
```C
#include <stdio.h>
#include <string.h>

struct Hewan {
    char nama[20];
    int kaki;
};

int main() {
    struct Hewan h;
    strcpy(h.nama, "Ayam");
    h.kaki = 2;
    printf("%s punya %d kaki\n", h.nama, h.kaki);
    return 0;
}
```

**Output**
```
Ayam punya 2 kaki
```


###  code snipet 3
**Stok barang di warung**
```C
#include <stdio.h>

struct Produk {
    char nama[20];
    int harga;
    int stok;
};

int main() {
    struct Produk g = {"Gula", 14000, 10};

    g.stok = g.stok - 3;

    printf("%s: stok %d, nilai Rp%d\n", g.nama, g.stok, g.harga * g.stok);
    return 0;
}
```
**Output**
```
Gula: stok 7, nilai Rp98000
```
###  code snipet 4
**Menyalin titik di peta**
```C
#include <stdio.h>

struct Titik {
    int x;
    int y;
};

int main() {
    struct Titik a = {3, 4};
    struct Titik b;

    b = a;
    b.x = 10;

    printf("%d %d | %d %d\n", a.x, a.y, b.x, b.y);
    return 0;
}
```

**Output**
```
3 4 | 10 4
```

###  code snipet 5
**Rata-rata nilai kelas**
```C
#include <stdio.h>

struct Siswa {
    char nama[20];
    int nilai;
};

int main() {
    struct Siswa kelas[3] = {
        {"Ani", 80},
        {"Budi", 90},
        {"Citra", 70}
    };
    int total = 0;

    for (int i = 0; i < 3; i++) {
        total += kelas[i].nilai;
    }

    printf("%.1f\n", (double)total / 3);
    return 0;
}
```

**Output**
```
80.0
```
## Security and Privacy

Program hanya menyimpan satu angka contoh di memori dan menampilkannya, tanpa input pengguna, file, atau data pribadi. Jika nanti variabelnya diganti dengan data asli seseorang, barulah privasi relevan.

## Technical Summary
- struct parameter { ... } : Harus berada di atas main supaya dikenali; titik koma di akhir wajib.
- deklarasi: `struct myStructure { int myNum; char myLetter; }`
- fungsi yang digunakan:  `<string.h>`, `<stdio.h>`, `sizeof`, `strcpy()`, `offsetof()`, `stddef.h`, `memset()`, `struct`


## Spesifications

- Padding dan alignment: setiap member harus berada di alamat kelipatan syarat penjajarannya, jadi compiler menyisipkan byte kosong.
- Mengukur ukuran dan posisi: pakai sizeof untuk ukuran dan offsetof untuk posisi member. Jangan menghitung manual.
- Pembanding: struct tidak bisa dibandingkan dengan ==; bandingkan member satu per satu.
- Header: `stdio.h`, karena hanya printf yang dipakai. string.h tidak diperlukan karena tidak ada member string.

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah seperti `gcc program.c -o program`. Di Linux dan Termux, kompilasi dengan `-lm`, misalnya `gcc program.c -o program -lm`. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |


## Reference

- W3Schools. (n.d.). *C Structs Code Challenge*. Retrieved December 30, 2026, from https://www.w3schools.com/c/c_challenges_structs.php



