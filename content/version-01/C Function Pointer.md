---
date: 2026-12-28 01:54:00 +0700
title: C Function Pointer & C Function Callback
group: C
sorts: 1
terms: programing
owner: Salsabiila Khulaida
description: terjemahan Fungsi Pointer C
---

## General
**Fungsi Pointer**  
Function pointer mirip pointer biasa, tetapi menunjuk ke sebuah fungsi, bukan ke variabel. Artinya ia menyimpan alamat fungsi, sehingga fungsi tersebut bisa dipanggil lewat pointer itu.  
  
Function pointer bermanfaat ketika program perlu menentukan fungsi yang akan dijalankan pada saat program sedang berjalan (runtime), atau ketika suatu fungsi perlu diberikan sebagai argumen kepada fungsi lainnya.

Analogi sederhananya adalah menyimpan nomor telepon seseorang. Nomor tersebut memungkinkan kita menghubungi orang yang dituju ketika diperlukan. Demikian pula, function pointer menyimpan alamat fungsi sehingga fungsi tersebut dapat dipanggil melalui pointer.  
  
**Contoh Fungsi Pointer**  
Pointer ke fungsi yang menjumlahkan dua angka:
```C
#include <stdio.h>

int add(int a, int b) { return a + b; }

int main() {
    int (*ptr)(int, int) = add;
    int result = ptr(5, 3);
    printf("Result: %d", result);
    return 0;
}  
```
Disini:  
- `ptr` merupakan pointer yang menunjuk pada fungsi `add()`.
- `ptr(5, 3)` menjalankan fungsi `add()` melalui pointer.
  Hasilnya sama seperti pemanggilan langsung `add(5, 3)`.

  Catatan: nama fungsi sendiri sudah menunjuk ke awal kodenya di memori, jadi nama fungsi sebenarnya sudah berperilaku seperti pointer. Mendeklarasikan function pointer hanya memberi lo variabel yang bisa menyimpan alamat itu, sehingga bisa diganti-ganti atau dikirim ke tempat lain.

**Deklarasi fungsi pointer**    
  Bentuk umum deklarasi function pointer adalah:
```C
returnType (*pointerName)(parameterType1, parameterType2, ...);
```  
Contoh:  
```
int (*ptr)(int, int);
```
Artinya `ptr` adalah pointer `(*ptr)` ke fungsi yang menerima dua `int` dan mengembalikan `int`.  
Tanda kurung di sekitar `*ptr` penting. Tanpa kurung, `int *ptr(int, int);` berarti fungsi yang mengembalikan pointer, bukan pointer ke fungsi.  

**Mengisi pointer dengan fungsi**
Ada dua cara, dan hasilnya sama karena nama fungsi sudah mewakili alamatnya:
```C
ptr = add;
ptr = &add;
```

**Memanggil fungsi lewat pointer**    

Dua cara, keduanya valid dan setara:
```C
ptr(5, 3);
(*ptr)(5, 3);
``` 

**Mengirim fungsi sebagai argumen**
```#include <stdio.h>

void greetMorning() { printf("Good morning!\n"); }
void greetEvening() { printf("Good evening!\n"); }

void greet(void (*func)()) { func(); }

int main() {
    greet(greetMorning);
    greet(greetEvening);
    return 0;
}
```
`greet()` menerima fungsi lain sebagai parameter lalu memanggilnya. Dengan begitu, fungsi yang sama bisa melakukan hal berbeda tergantung fungsi apa yang diberikan. Parameter `void (*func)()` berarti pointer ke fungsi yang tidak menerima parameter dan tidak mengembalikan nilai `void`.  

**Array of function pointer**    

Beberapa function pointer bisa disimpan dalam array, sehingga lo bisa memilih fungsi yang dijalankan saat program berjalan:
```C
#include <stdio.h>

void add()      { printf("Add\n"); }
void subtract() { printf("Subtract\n"); }
void multiply() { printf("Multiply\n"); }

int main() {
    void (*operations[3])() = { add, subtract, multiply };
    for (int i = 0; i < 3; i++) {
        operations[i]();
    }
    return 0;
}
``` 
`operations` adalah array berisi 3 pointer ke fungsi yang tidak menerima parameter dan tidak mengembalikan nilai. Pola ini sering dipakai untuk menu sederhana, daftar perintah, atau kalkulator, yaitu di mana pun lo ingin memanggil fungsi berbeda berdasarkan input pengguna.  

**Contoh kalkulator sederhana**    

```C
#include <stdio.h>

void add(int a, int b)      { printf("Result: %d\n", a + b); }
void subtract(int a, int b) { printf("Result: %d\n", a - b); }
void multiply(int a, int b) { printf("Result: %d\n", a * b); }

int main() {
    int choice, x = 10, y = 5;
    void (*operations[3])(int, int) = { add, subtract, multiply };

    printf("x = %d, y = %d\n\n", x, y);
    printf("Choose an operation:\n");
    printf("0: Add\n1: Subtract\n2: Multiply\n");
    scanf("%d", &choice);

    if (choice >= 0 && choice < 3) {
        operations[choice](x, y);
    } else {
        printf("Invalid choice!\n");
    }
    return 0;
}
```
Pada program ini:  
- Fungsi `add()`, `subtract()`, dan `multiply()` disimpan dalam array function pointer.
- Pengguna memilih operasi dengan memasukkan angka.
- Fungsi yang sesuai dijalankan melalui array pointer.

Ini contoh sederhana bagaimana array of function pointer membuat program lebih fleksibel dan mudah dipakai ulang.
| Fungsi biasa | Fungsi Pointer|
|---|---|
|Dipanggil langsung dengan namanya| Dipanggil lewat pointer |
|Fungsi ditentukan sebelum program berjalan| Fungsi yang dipanggil bisa dipilih saat program berjalan |
|Cocok untuk kode sederhana| Cocok untuk kode yang fleksibel dan reusable |  

**Ringkasan**
- Function pointer menyimpan alamat sebuah fungsi.
- Pointer dapat dideklarasikan, dihubungkan dengan fungsi, dan digunakan untuk menjalankan fungsi.
- Function pointer memungkinkan fungsi diberikan sebagai argumen kepada fungsi lainnya.
- Berguna untuk callback, menu, dan desain program yang fleksibel.

    **Callback Function**
Callback function adalah fungsi yang dikirim sebagai argumen ke fungsi lain. Fungsi penerima kemudian dapat memanggilnya kembali ("call back") kapan pun diperlukan.

Dalam bahasa C, mekanisme callback umumnya diimplementasikan menggunakan function pointer.

Callback memungkinkan suatu fungsi menjalankan perilaku yang berbeda tanpa harus mengubah logika utama fungsi tersebut.

Dengan demikian, kode menjadi lebih fleksibel dan dapat digunakan kembali.

**Contoh callback sederhana**
```C
#include <stdio.h>

void sayHello() {
    printf("Hello from the callback!\n");
}

void runCallback(void (*callback)()) {
    printf("Before calling the callback...\n");
    callback();
    printf("After calling the callback.\n");
}

int main() {
    runCallback(sayHello);
    return 0;
}
```
Penjelasan:
- `sayHello()` merupakan fungsi biasa yang menampilkan pesan.
- `runCallback()` menerima function pointer sebagai parameter.
- Saat `runCallback(sayHello)` dijalankan, fungsi ini memanggil `sayHello()` dari dalam dirinya.

Catatan: istilah "callback" berasal dari kenyataan bahwa satu fungsi "memanggil balik" fungsi lain yang sebelumnya diberikan kepadanya.

**Callback dengan parameter**  

Fungsi yang dikirim boleh punya parameter. Pastikan tipe function pointer-nya cocok:
```C
#include <stdio.h>

void addNumbers(int a, int b) {
    printf("The sum is: %d\n", a + b);
}

void calculate(void (*callback)(int, int), int x, int y) {
    callback(x, y);
}

int main() {
    calculate(addNumbers, 5, 3);
    return 0;
}
```
`calculate()` menerima sebuah fungsi dan dua angka, lalu memanggil fungsi itu dengan angka tersebut sebagai argumen (di sini `addNumbers()`). Parameter `void (*callback)(int, int)` adalah pointer ke fungsi yang menerima dua `int` dan tidak mengembalikan nilai.  

**Beberapa callback**  

Callback memungkinkan sebuah fungsi berperilaku berbeda tergantung fungsi yang dikirim. Ini umum pada kode yang mengurutkan atau menyaring data:  
```C
#include <stdio.h>

void greetMorning() { printf("Good morning!\n"); }
void greetEvening() { printf("Good evening!\n"); }

void greet(void (*callback)()) { callback(); }

int main() {
    greet(greetMorning);
    greet(greetEvening);
    return 0;
}
```
Output program berbeda tergantung fungsi yang dikirim, tanpa mengubah greet() sedikit pun.

**Contoh callback pada `qsort()`**  

Banyak fungsi di C Standard Library memakai callback. Contohnya qsort() di <stdlib.h>, Fungsi qsort() digunakan untuk mengurutkan elemen dalam array. Untuk menentukan urutan elemen, program perlu menyediakan fungsi pembanding (comparison function).    

Fungsi pembanding diberikan kepada qsort() sebagai callback dan akan dipanggil selama proses pengurutan.

```C
#include <stdio.h>
#include <stdlib.h>

int compare(const void *a, const void *b) {
    int x = *(int*)a;   // angka pertama
    int y = *(int*)b;   // angka kedua
    return x - y;       // negatif: x lebih dulu, positif: y lebih dulu
}

int main() {
    int numbers[] = { 5, 2, 9, 1, 7 };
    int size = sizeof(numbers) / sizeof(numbers[0]);

    qsort(numbers, size, sizeof(int), compare);

    for (int i = 0; i < size; i++) {
        printf("%d ", numbers[i]);
    }
    return 0;
}
```
`compare()` adalah callback yang dipakai `qsort()` untuk menentukan urutan angka.

`qsort()` bisa mengurutkan data bertipe apa pun, sehingga ia memberi fungsi lo dua pointer generik `const void *`. Ekspresi `(int*)a` memberi tahu C bahwa `a` menunjuk ke sebuah `int`, dan tanda `*` di depannya mengambil nilai `int` tersebut.    

**Ringkasan**
- Callback function adalah fungsi yang dikirim sebagai argumen ke fungsi lain.
- Fungsi penerima bisa memanggilnya tanpa perlu tahu namanya sebelumnya.
- Callback membuat kode lebih fleksibel dan reusable.
- Dipakai di C Standard Library, misalnya qsort().

## Attribute
| Attribute | Keterangan |
|---|---|
|sumber materi| W3Schools |
|Bahasa Pemrograman| C |
|Jenis| RCallabck C|
|fungsi| `void parameter()`, `callback()`, `runCallback()`, `main()`, `void (*callback)(int, int)`, `greet()`, `type *name`, `type *name = &object`, `*name`, `&object`, `NULL,nullptr` |
## Example

###  code snipet 1  
**sapaan sebelum masuk kelas**     

Fungsi `mulai_kelas` menyiapkan suasana, lalu memanggil fungsi sapaan apa pun yang dititipkan kepadanya.
```C
#include <stdio.h>

void salam_semangat() {
    printf("Selamat pagi, ayo semangat belajar!\n");
}

void mulai_kelas(void (*pesan)()) {
    printf("Bel berbunyi... ");
    pesan(); // Memanggil kembali fungsi yang dititipkan
}

int main() {
    mulai_kelas(salam_semangat);
    return 0;
}
```

**Output**

```text
Bel berbunyi... Selamat pagi, ayo semangat belajar!
```
###  code snipet 2
**Pengumuman Hadiah Lomba**     
  
Satu fungsi `umumkan` bisa dipakai untuk berbagai cara menyampaikan skor, cukup dengan mengganti fungsi callback-nya.
```C
#include <stdio.h>

void cetak_biasa(int skor) {
    printf("Skor kamu: %d\n", skor);
}

void cetak_juara(int skor) {
    printf("Hebat! Juara dengan skor: %d\n", skor);
}

void umumkan(void (*cara_cetak)(int), int nilai) {
    cara_cetak(nilai); 
}

int main() {
    umumkan(cetak_biasa, 75);
    umumkan(cetak_juara, 98);
    return 0;
}
```

**Output**

```text
Skor kamu: 75
Hebat! Juara dengan skor: 98
```
###  code snipet 3
**Memproses setiap harga barang**   

```C
#include <stdio.h>

void cetakHarga(int h)  { printf("Rp%d\n", h); }
void cetakDiskon(int h) { printf("Rp%d\n", h - h / 10); }

void untukSetiap(int a[], int n, void (*callback)(int)) {
    for (int i = 0; i < n; i++) {
        callback(a[i]);
    }
}

int main() {
    int harga[3] = { 10000, 25000, 40000 };

    untukSetiap(harga, 3, cetakHarga);
    printf("--- diskon 10%% ---\n");
    untukSetiap(harga, 3, cetakDiskon);
    return 0;
}
```

**Output**

```text
Rp10000
Rp25000
Rp40000
--- diskon 10% ---
Rp9000
Rp22500
Rp36000
```
###  code snipet 4
**Menghitung Jajan di Warung**     

Fungsi `proses_hitung` menerima dua angka dan satu "rumus" (callback) yang boleh diganti-ganti—misalnya tambah atau kali.
```C
#include <stdio.h>

void tambah(int a, int b) {
    printf("Total belanja: %d\n", a + b);
}

void kali(int a, int b) {
    printf("Harga borongan: %d\n", a * b);
}

void proses_hitung(void (*rumus)(int, int), int x, int y) {
    rumus(x, y);
}

int main() {
    proses_hitung(tambah, 5000, 3000);
    proses_hitung(kali, 2000, 4);
    return 0;
}
```

**Output**

```text
Total belanja: 8000
Harga borongan: 8000
```
###  code snipet 5
**Peringatan suhu**   

```C
#include <stdio.h>

void peringatanPanas(int s) { printf("Peringatan: %d C terlalu panas!\n", s); }
void infoNormal(int s)      { printf("Suhu normal: %d C\n", s); }

void cekSuhu(int suhu, void (*onPanas)(int), void (*onNormal)(int)) {
    if (suhu > 35) {
        onPanas(suhu);
    } else {
        onNormal(suhu);
    }
}

int main() {
    cekSuhu(30, peringatanPanas, infoNormal);
    cekSuhu(38, peringatanPanas, infoNormal);
    return 0;
}
```

**Output**

```text
Suhu normal: 30 C
Peringatan: 38 C terlalu panas!
```
## Security and Privacy
- `Callback berisi NULL` : Memanggil function pointer yang `NULL` adalah undefined behavior, jadi callback opsional harus dicek dulu dengan `if (callback != NULL)` sebelum dipanggil. Pada contoh dokumen, `runCallback(sayHello)` selalu mengirim fungsi yang valid, tapi dalam program yang lebih besar, pointer bisa saja belum diisi. Biasakan menginisialisasi function pointer dengan `NULL` dan memeriksanya.
- `Function pointer yang dioverwrite (diubah paksa)` : Jika sebuah function pointer tersimpan di memori yang bisa ditimpa, misalnya berdekatan dengan buffer yang bisa meluap, penyerang dapat mengganti alamatnya dengan alamat berbahaya. Eksekusi lalu melompat ke kode penyerang saat pointer dipanggil. Buffer overflow yang mengubah return address atau function pointer adalah cara umum membelokkan alur program. 

## Technical Summary
- Header: `<stdio.h>` dibutuhkan untuk output menggunakan fungsi `printf` dan `<stdlib.h>` untuk `qsort()`
- bentuk deklarasi: `returnType (*pointerName)(parameterTypes)`, `void (*callback)()` atau `void (*callback)(int, int)`
- Fungsi: `Callback`, `menu`, `kalkulator`, `array of function pointer`

## Spesifications
karena tujuan panggilan baru diketahui saat program berjalan, compiler biasanya tidak bisa meng-inline panggilan lewat pointer. Hasilnya bisa sedikit lebih lambat dibanding panggilan langsung.  

Errors / undefined behavior: dereferencing a null, uninitialized, dangling (freed or out-of-scope) or misaligned pointer is undefined behavior. Reading through a pointer of an incompatible type violates strict aliasing.

## Compability

| Kategori | Keterangan |
|---|---|
| Compiler | `GCC` berfungsi untuk menerjemahkan kode bahasa C menjadi program yang dapat dijalankan komputer dengan perintah seperti `gcc program.c -o program`. |
| Code editor | Digunakan untuk menulis dan mengedit kode program C. VS Code membutuhkan compiler tambahan agar kode dapat dijalankan. |
| Sistem operasi | Program dapat dikembangkan dan dijalankan pada Windows, Linux, maupun macOS selama tersedia compiler C yang sesuai. |

## Reference

- W3Schools. (n.d.). *C Function Pointer*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_functions_pointers.php
- W3Schools. (n.d.). *C Callback Functions*. Retrieved December 28, 2026, from https://www.w3schools.com/c/c_functions_callback.php
- Tutorials Center. (n.d.). *Pointers in C*. Retrieved December 29, 2026, from https://tutorialscenter.com/c-reference/type-pointers

