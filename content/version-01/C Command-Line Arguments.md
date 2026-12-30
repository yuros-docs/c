---
date: 2026-12-26T16:26:00+07:00
title: "C Command-Line Arguments"
group: "C"
sorts: 4
terms: "programming"
owner: Nasywaa Sabina Bashayeva
description: "Cara program C menerima input dari terminal melalui argc dan argv."
---
 
## General
 
Command-line arguments merupakan cara memberikan data kepada program pada saat program dijalankan melalui terminal, sehingga program tidak perlu memintanya melalui scanf. Parameter argc menyatakan jumlah argumen, termasuk nama program, sedangkan argv menyimpan daftar argumen tersebut. Seluruh argumen berbentuk teks, sehingga perlu dikonversi terlebih dahulu apabila akan digunakan dalam perhitungan.
 
### Sintaks
 
```c
int main(int argc, char *argv[])
```
 
- `argc` (*argument count*): jumlah argumen, termasuk nama program.
- `argv` (*argument vector*): daftar argumen dalam bentuk string.
 
### Contoh
 
```c
#include <stdio.h>
 
int main(int argc, char *argv[]) {
   for (int i = 0; i < argc; i++) {
       printf("argv[%d] = %s\n", i, argv[i]);
   }
   return 0;
}
```
 
Jalankan:
 
```sh
gcc program.c -o program
./program halo dunia
```
 
Hasil:
 
```text
argv[0] = ./program
argv[1] = halo
argv[2] = dunia
```
 
> **Catatan:** semua argumen berupa teks. Untuk menghitung, ubah dulu dengan `atoi()`, `atof()`, atau `strtol()` (lebih aman). Selalu cek `argc` sebelum memakai `argv[i]`.
 
### Cara Kerja
 
Saat program dijalankan, sistem operasi memecah baris perintah berdasarkan spasi, lalu mengirim potongannya ke `main()`. Untuk `./program halo dunia`:
 
| Indeks | Isi | Keterangan |
|---|---|---|
| `argv[0]` | `./program` | biasanya nama program |
| `argv[1]` | `halo` | argumen pertama |
| `argv[2]` | `dunia` | argumen kedua |
| `argv[3]` | `NULL` | penanda akhir |
 
Nilai `argc` di sini adalah 3. Kalau satu argumen mengandung spasi, apit dengan tanda kutip: `./program "halo dunia"`.
 
### Mengubah Teks Menjadi Angka
 
`atoi()` sederhana, tetapi tidak bisa memberi tahu kalau input salah. `strtol()` bisa:
 
```c
char *akhir;
long umur = strtol(argv[1], &akhir, 10);
if (akhir == argv[1] || *akhir != '\0') puts("Bukan angka");
```
 
### Kesalahan yang Sering Terjadi
 
- Memakai `argv[1]` tanpa cek `argc`, sehingga program bisa crash.
- Membandingkan string dengan `==`. Gunakan `strcmp()`.
- Lupa bahwa `"5" + "3"` tidak bisa dijumlahkan sebelum dikonversi.
 
## Attribute
 
| Nama | Keterangan |
|---|---|
| `argc` | jumlah argumen, termasuk nama program |
| `argv` | array berisi string argumen |
| `argv[0]` | biasanya nama program |
| `argv[argc]` | selalu `NULL` |
 
## Example
 
###  code snipet 1
 
**Menyapa pengguna**
 
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
   if (argc < 2) { printf("Pakai: %s nama\n", argv[0]); return 1; }
   printf("Halo, %s!\n", argv[1]);
   return 0;
}
```
  
**Contoh hasil:**
 
```text
$ ./program Nasywaa
Halo, Nasywaa!
```
 
###  code snipet 2
 
**Kalkulator penjumlahan**
 
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
   double total = 0;
   for (int i = 1; i < argc; i++) total += atof(argv[i]);
   printf("Total: %.2f\n", total);
   return 0;
}
```

**Contoh hasil:**
 
```text
$ ./program 10 20.5 5
Total: 35.50
```
 
###  code snipet 3
 
**Membaca isi file**
 
```c
#include <stdio.h>
int main(int argc, char *argv[]) {
   if (argc != 2) return 1;
   FILE *f = fopen(argv[1], "r");
   if (!f) { perror("Gagal"); return 1; }
   int c;
   while ((c = fgetc(f)) != EOF) putchar(c);
   fclose(f);
   return 0;
}
```
 
**Contoh hasil:**
 
```text
$ ./program catatan.txt
Belajar C itu asik.
```
 
###  code snipet 4
 
**Opsi huruf besar (`-u`)**
 
```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>
int main(int argc, char *argv[]) {
   if (argc < 2) return 1;
   int upper = argc > 2 && strcmp(argv[2], "-u") == 0;
   for (char *p = argv[1]; *p; p++)
       putchar(upper ? toupper((unsigned char)*p) : *p);
   putchar('\n');
   return 0;
}
```

**Contoh hasil:**
 
```text
$ ./program belajar -u
BELAJAR
```
 
###  code snipet 5
 
**Konversi suhu Celsius ke Fahrenheit**
 
```c
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
   if (argc != 2) return 1;
   printf("%.1f F\n", atof(argv[1]) * 9 / 5 + 32);
   return 0;
}
```

**Contoh hasil:**
 
```text
$ ./program 30
86.0 F
```
 
## Security and Privacy
 
- Cek `argc` sebelum membaca `argv[i]`.
- Anggap semua argumen tidak tepercaya: validasi angka dengan `strtol()` dan batasi panjang teks.
- Jangan kirim password lewat argumen, karena bisa terlihat di daftar proses atau riwayat terminal.
- Periksa nama file dari pengguna sebelum dibuka.
 
## Technical Summary
 
Sistem operasi mengirim argumen ke `main()` sebagai string. Menelusuri semua argumen butuh `O(n)`, dengan n jumlah argumen.
 
## Spesifications
 
-
 
## Compability
 
 Ini umum digunakan pada komputer dengan terminal, tetapi penggunaannya terbatas pada mikrokontroler tanpa sistem operasi.
 
## Reference
- W3Schools. (2026). *C command-line arguments*. https://www.w3schools.com/c/c_command_line_args.php