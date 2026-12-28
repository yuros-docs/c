---
date: 2026-12-27T19:16:00+07:00
title: "C Study Plan"
group: "C Programming"
sorts: 4
terms: "programing"
owner: Chavia Alayda Putri (1251170166)
description: "Contoh rencana pembelajaran bahasa C untuk kelas"
---

## General

Halaman ini menjelaskan rencana belajar yang ditujukan bagi pengajar melalui W3Schools Campus (berbayar, tertulis $49.99 per siswa per tahun). Durasinya dapat disesuaikan. Contoh rencana 5 minggu: (1) pengenalan serta masukan dan keluaran; (2) tipe data, variabel, operator, dan kondisi; (3) perulangan, array, string, dan pointer; (4) memori, fungsi, dan berkas; (5) struct, enum, dan ujian.

### Fitur Rencana Belajar
- **Jalur belajar:** urutan bawaan dapat diubah dan ditambah aktivitas sendiri.
- **Konten interaktif:** tutorial, percobaan kode, latihan, kuis, tantangan, dan lab.
- **Jadwal:** contohnya 4, 8, 12, atau 24 minggu, dan dapat berbeda untuk tiap siswa.
- **Pemantauan:** kemajuan bab serta hasil latihan, kuis, dan ujian dapat dilihat pengajar.
- **Ujian akhir:** selaras dengan ujian sertifikasi C.
- **Akses:** dapat dibuka melalui komputer, tablet, dan ponsel.

## Attribute

- **Jalur belajar** dapat diubah urutannya.
- **Kemajuan siswa** dapat dipantau, dan sebagian tugas dinilai otomatis.
- **Durasi fleksibel**, misalnya 4 hingga 24 minggu.

## Example

###  code snipet 1

**Minggu 1: masukan dan keluaran**

```c
#include <stdio.h>

int main(void) {
    int a, b;
    if (scanf("%d %d", &a, &b) != 2) return 1;
    printf("Jumlah: %d\n", a + b);
    return 0;
}
```

Program membaca dua bilangan, lalu menjumlahkannya.

###  code snipet 2

**Minggu 2: switch**

```c
#include <stdio.h>

int main(void) {
    int hari = 2;
    switch (hari) {
    case 1: puts("Senin"); break;
    case 2: puts("Selasa"); break;
    default: puts("Lainnya");
    }
    return 0;
}
```

`break` menghentikan eksekusi agar tidak berlanjut ke case berikutnya.

###  code snipet 3

**Minggu 3: string**

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char kata[] = "Chavia";
    printf("%zu huruf\n", strlen(kata));
    return 0;
}
```

String adalah deretan karakter yang diakhiri dengan `\0`.

###  code snipet 4

**Minggu 4: menulis berkas**

```c
#include <stdio.h>

int main(void) {
    FILE *f = fopen("catatan.txt", "w");
    if (f == NULL) return 1;
    fprintf(f, "Belajar C\n");
    fclose(f);
    return 0;
}
```

Berkas dibuka, ditulisi, kemudian ditutup.

###  code snipet 5

**Minggu 5: enum**

```c
#include <stdio.h>

int main(void) {
    enum Status { TERSEDIA, DIPINJAM };
    enum Status s = DIPINJAM;
    puts(s == DIPINJAM ? "Dipinjam" : "Tersedia");
    return 0;
}
```

Enum memberikan nama pada nilai bilangan agar kode lebih mudah dibaca.

## Security and Privacy

Jika platform kelas menyimpan nilai siswa, pengajar perlu menjaga akses akun dan mengumpulkan data seperlunya.

## Technical Summary

Urutan 5 minggu ini juga dapat digunakan untuk belajar mandiri tanpa fitur berbayar.

## Spesifications

- Contoh durasi: 5 minggu
- Pengguna utama: pengajar
- Fitur rencana belajar memerlukan langganan

## Compability

| Teknologi | Cocok? | Catatan |
|---|---|---|
| Laptop | Ya | Paling nyaman digunakan |
| Tablet | Ya | Disebutkan didukung |
| Ponsel | Ya | Disebutkan didukung |

## Reference

- W3Schools. (n.d.). *C study plan*. Retrieved December 27, 2026, from https://www.w3schools.com/c/c_study_plan.php
