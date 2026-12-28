---
date: 2026-12-28
title: "C Function Parameters"
group: "Paket 27"
sorts: 23
terms: "programing"
owner: Raden Zaky Anwar-1251170157
description: "Dokumentasi bahasa pemrograman C mengenai parameter dan argumen fungsi, banyak parameter, penerusan array ke fungsi, nilai kembalian (`return`), dan contoh nyata konversi suhu."
---

## General

### Parameter dan Argumen
Informasi dapat diteruskan ke dalam fungsi sebagai sebuah **parameter**. Parameter bertindak sebagai variabel di dalam fungsi.

Parameter ditentukan setelah nama fungsi, di dalam tanda kurung. Kamu dapat menambahkan sebanyak mungkin parameter yang diinginkan, cukup pisahkan dengan koma:

#### Sintaks (*Syntax*)
```c
returnType functionName(parameter1, parameter2, parameter3) {
  // code to be executed
}
```

Pada contoh di bawah ini, fungsi menerima sebuah *string of characters* dengan nama `name` sebagai parameter. Ketika fungsi dipanggil, kita meneruskan sebuah nama, yang digunakan di dalam fungsi untuk mencetak `"Hello"` dan nama masing-masing orang:

```c
void myFunction(char name[]) {
  printf("Hello %s\n", name);
}

int main() {
  myFunction("Liam");
  myFunction("Jenny");
  myFunction("Anja");
  return 0;
}

// Hello Liam
// Hello Jenny
// Hello Anja
```

> Nilai yang diteruskan ke dalam fungsi disebut **argumen (*argument*)**. Jadi, dari contoh di atas: `name` adalah **parameter**, sedangkan `Liam`, `Jenny`, dan `Anja` adalah **argumen**.

### Banyak Parameter
Pada contoh ini, fungsi menerima dua parameter: sebuah string dan sebuah `int`:

```c
void myFunction(char name[], int age) {
  printf("Hello %s. You are %d years old.\n", name, age);
}

int main() {
  myFunction("Liam", 3);
  myFunction("Jenny", 14);
  myFunction("Anja", 30);
  return 0;
}

// Hello Liam. You are 3 years old.
// Hello Jenny. You are 14 years old.
// Hello Anja. You are 30 years old.
```

Jika kita meninjau contoh "**Calculate the Sum of Numbers**" dari halaman sebelumnya, kita dapat membuat program yang lebih fleksibel dengan menggunakan parameter fungsi:

```c
void calculateSum(int x, int y) {
  int sum = x + y;
  printf("The sum of %d + %d is: %d\n", x, y, sum);
}

int main() {
  calculateSum(5, 3);
  calculateSum(8, 2);
  calculateSum(15, 15);
  return 0;
}
```

#### Catatan tentang Parameter (*Notes on Parameters*)
> Perhatikan bahwa saat bekerja dengan banyak parameter, pemanggilan fungsi harus memiliki jumlah argumen yang sama dengan jumlah parameter, dan argumen harus diteruskan dalam urutan yang sama.

### Meneruskan Array sebagai Parameter Fungsi
Kamu juga dapat meneruskan **array** ke dalam sebuah fungsi:

```c
void myFunction(int myNumbers[5]) {
  for (int i = 0; i < 5; i++) {
    printf("%d\n", myNumbers[i]);
  }
}

int main() {
  int myNumbers[5] = {10, 20, 30, 40, 50};
  myFunction(myNumbers);
  return 0;
}
```

#### Penjelasan Contoh (*Example Explained*)
Fungsi (`myFunction`) menerima sebuah array sebagai parameternya (`int myNumbers[5]`), lalu melakukan perulangan melalui elemen-elemen array menggunakan `for` *loop*.

Saat fungsi dipanggil di dalam `main()`, kita meneruskan array `myNumbers`, yang kemudian menampilkan elemen-elemen array tersebut.

> **Catatan:** Saat memanggil fungsi, kamu hanya perlu menggunakan nama array ketika meneruskannya sebagai argumen `myFunction(myNumbers)`. Namun, parameter fungsi harus ditulis sebagai array menggunakan tanda kurung siku (`int myNumbers[5]`).

### Nilai Kembalian
Kata kunci `void`, yang digunakan pada contoh-contoh sebelumnya, menunjukkan bahwa fungsi tidak mengembalikan nilai. Jika kamu ingin fungsi mengembalikan sebuah nilai, gunakan tipe data (seperti `int`, `float`, dll.) sebagai pengganti `void`, dan gunakan kata kunci `return` di dalam fungsi:

```c
int myFunction(int x) {
  return 5 + x;
}

int main() {
  printf("Result is: %d", myFunction(3));
  return 0;
}

// Outputs 8 (5 + 3)
```

Contoh ini mengembalikan hasil penjumlahan dari **dua parameter**:

```c
int myFunction(int x, int y) {
  return x + y;
}

int main() {
  printf("Result is: %d", myFunction(5, 3));
  return 0;
}

// Outputs 8 (5 + 3)
```

Kamu juga dapat menyimpan hasilnya di dalam sebuah variabel:

```c
int myFunction(int x, int y) {
  return x + y;
}

int main() {
  int result = myFunction(5, 3);
  printf("Result is = %d", result);
  return 0;
}
// Outputs 8 (5 + 3)
```

Jika kita meninjau contoh "**Calculate the Sum of Numbers**" sekali lagi, kita dapat menggunakan `return` dan menyimpan hasilnya ke dalam variabel yang berbeda. Ini akan membuat program menjadi lebih fleksibel dan mudah dikendalikan:

```c
int calculateSum(int x, int y) {
  return x + y;
}

int main() {
  int result1 = calculateSum(5, 3);
  int result2 = calculateSum(8, 2);
  int result3 = calculateSum(15, 15);

  printf("Result1 is: %d\n", result1);
  printf("Result2 is: %d\n", result2);
  printf("Result3 is: %d\n", result3);

  return 0;
}
```

> **Tip:** Jika kamu memiliki banyak "variabel hasil", lebih baik simpan hasilnya di dalam sebuah array:

```c
int calculateSum(int x, int y) {
  return x + y;
}

int main() {
  // Create an array
  int resultArr[6];

  // Call the function with different arguments and store the results in the array
  resultArr[0] = calculateSum(5, 3);
  resultArr[1] = calculateSum(8, 2);
  resultArr[2] = calculateSum(15, 15);
  resultArr[3] = calculateSum(9, 1);
  resultArr[4] = calculateSum(7, 7);
  resultArr[5] = calculateSum(1, 1);

  for (int i = 0; i < 6; i++) {
    printf("Result%d is = %d\n", i + 1, resultArr[i]);
  }

  return 0;
}
```

### Contoh Kehidupan Nyata
Untuk mendemonstrasikan contoh praktis penggunaan fungsi, mari kita buat program yang mengonversi nilai dari Fahrenheit ke Celsius:

```c
// Function to convert Fahrenheit to Celsius
float toCelsius(float fahrenheit) {
  return (5.0 / 9.0) * (fahrenheit - 32.0);
}

int main() {
  // Set a fahrenheit value
  float f_value = 98.8;

  // Call the function with the fahrenheit value
  float result = toCelsius(f_value);

  // Print the fahrenheit value
  printf("Fahrenheit: %.2f\n", f_value);

  // Print the result
  printf("Convert Fahrenheit to Celsius: %.2f\n", result);

  return 0;
}
```

### Latihan
Apa output dari kode berikut?

```c
void myFunction(char name[]) {
  printf("Hello %s\n", name);
}
```

## Attribute

- Bahasa pemrograman: C
- Topik: Parameter, argumen, *multiple parameters*, penerusan array, nilai kembalian (`return`)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

void myFunction(char name[], int age) {
  printf("Hello %s. You are %d years old.\n", name, age);
}

int main() {
  myFunction("Liam", 3);
  myFunction("Jenny", 14);
  myFunction("Anja", 30);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

void myFunction(int myNumbers[5]) {
  for (int i = 0; i < 5; i++) {
    printf("%d\n", myNumbers[i]);
  }
}

int main() {
  int myNumbers[5] = {10, 20, 30, 40, 50};
  myFunction(myNumbers);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int myFunction(int x, int y) {
  return x + y;
}

int main() {
  int result = myFunction(5, 3);
  printf("Result is = %d", result);
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int calculateSum(int x, int y) {
  return x + y;
}

int main() {
  int resultArr[6];
  resultArr[0] = calculateSum(5, 3);
  resultArr[1] = calculateSum(8, 2);
  resultArr[2] = calculateSum(15, 15);
  resultArr[3] = calculateSum(9, 1);
  resultArr[4] = calculateSum(7, 7);
  resultArr[5] = calculateSum(1, 1);

  for (int i = 0; i < 6; i++) {
    printf("Result%d is = %d\n", i + 1, resultArr[i]);
  }
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

float toCelsius(float fahrenheit) {
  return (5.0 / 9.0) * (fahrenheit - 32.0);
}

int main() {
  float f_value = 98.8;
  float result = toCelsius(f_value);

  printf("Fahrenheit: %.2f\n", f_value);
  printf("Convert Fahrenheit to Celsius: %.2f\n", result);
  return 0;
}
```

## Security and Privacy

Saat meneruskan array ke fungsi, selalu pastikan ukuran array diketahui atau dikirim bersama sebagai parameter agar tidak terjadi pembacaan di luar batas array.

## Technical Summary

- Parameter didefinisikan pada tanda tangan fungsi, sedangkan argumen adalah nilai nyata yang dikirim saat pemanggilan.
- Urutan dan jumlah argumen harus sesuai dengan parameter fungsi.
- Fungsi dapat mengembalikan nilai dengan mengganti `void` menggunakan tipe data tertentu dan memakai pernyataan `return`.

## Spesifications

- Standar bahasa: C
- Library standar: `<stdio.h>`

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Mendukung penuh parameter dan `return` standar C |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Function Parameters*. https://www.w3schools.com/c/c_functions_parameters.php
