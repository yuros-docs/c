---
date: 2026-12-27T19:16:00+07:00
title: "C Syllabus"
group: "C Programming"
sorts: 3
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Urutan materi pembelajaran bahasa C dari tingkat dasar"
---

## General

Silabus ini memuat urutan materi bahasa C yang dirancang untuk pemula dan dibagi ke dalam bagian kecil. Urutannya meliputi dasar (sintaks, variabel, operator), alur program (if, switch, loop), data (array, string, pointer), fungsi, berkas, serta struct, enum, dan manajemen memori. Bahasa C relevan bagi bidang ilmu komputer, teknik elektro, robotika, keamanan siber, dan pengembangan gim.

### Capaian Pembelajaran
Peserta diharapkan memahami struktur bahasa C, menggunakan variabel dan tipe data, melakukan masukan dan keluaran, membuat percabangan serta perulangan, menulis fungsi, menggunakan array dan pointer, mengolah berkas, dan menjalankan program.

### Aktivitas Belajar
Tersedia materi, latihan, dan kuis gratis, serta editor untuk mencoba kode secara langsung. Pengguna yang membuat akun dapat memantau kemajuan belajarnya.

### Sertifikasi
Ujian akhir bersifat adaptif, yaitu tingkat kesulitan soal menyesuaikan jawaban peserta. Peserta yang lulus memperoleh sertifikat "Certified C Developer".

## Attribute

- **Capaian:** memahami sintaks, masukan/keluaran, percabangan, perulangan, fungsi, array, pointer, dan berkas.
- **Aktivitas:** materi, latihan, dan kuis.
- **Sertifikat:** diperoleh melalui ujian berbayar yang soalnya menyesuaikan kemampuan peserta.

## Example

###  code snipet 1

**Percabangan**

```c
#include <stdio.h>

int main(void) {
    int nilai = 82;
    if (nilai >= 80) puts("A");
    else if (nilai >= 70) puts("B");
    else puts("C");
    return 0;
}
```

Program memeriksa syarat satu per satu hingga menemukan yang terpenuhi.

###  code snipet 2

**Array**

```c
#include <stdio.h>

int main(void) {
    int stok[3] = {5, 8, 2};
    for (int i = 0; i < 3; i++)
        printf("Rak %d: %d\n", i + 1, stok[i]);
    return 0;
}
```

Array menyimpan sekumpulan data sejenis secara berurutan dengan indeks mulai dari 0.

###  code snipet 3

**Pointer**

```c
#include <stdio.h>

int main(void) {
    int buku = 10;
    int *p = &buku;
    *p = 12;
    printf("%d\n", buku);
    return 0;
}
```

Pointer adalah variabel yang menyimpan alamat memori variabel lain.

###  code snipet 4

**Fungsi**

```c
#include <stdio.h>

int tambah(int a, int b) {
    return a + b;
}

int main(void) {
    printf("%d\n", tambah(2, 3));
    return 0;
}
```

Fungsi menerima masukan, memprosesnya, dan mengembalikan hasil.

###  code snipet 5

**Struct**

```c
#include <stdio.h>

struct Buku {
    char judul[50];
    int tahun;
};

int main(void) {
    struct Buku b = {"Klasifikasi DDC", 2020};
    printf("%s (%d)\n", b.judul, b.tahun);
    return 0;
}
```

Struct menggabungkan beberapa data yang saling berkaitan, seperti pada kartu katalog.

## Security and Privacy

Pada materi array dan memori, hindari akses di luar batas karena dapat menimbulkan galat dan celah keamanan.

## Technical Summary

C merupakan bahasa terkompilasi, bertipe statis, dan memungkinkan pengaturan memori secara manual.

## Spesifications

- Tingkat: pemula
- Prasyarat: tidak ada
- Format: materi, latihan, kuis, dan ujian

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| Ilmu komputer | Ya | Dasar struktur data dan algoritma |
| Mikrokontroler | Ya | Umum digunakan pada sistem tertanam |
| Robotika | Ya | Cepat dan dekat dengan perangkat keras |

## Reference

- W3Schools. (n.d.). *C syllabus*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_syllabus.php
