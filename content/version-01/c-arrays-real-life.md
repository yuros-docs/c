| title | C Arrays - Real-Life Examples |
| :--- | :--- |
| date | 2026-12-28 |
| group | Paket 27 |
| sorts | 4 |
| terms | programing |
| owner | Raden Zaky Anwar-1251170157 |
| description | Dokumentasi contoh penggunaan nyata array di bahasa pemrograman C berdasarkan W3Schools. |

## General

### Contoh Kehidupan Nyata
Untuk mendemonstrasikan contoh praktis penggunaan array, mari kita buat program yang menghitung rata-rata dari beberapa umur yang berbeda:

**Contoh**

```c
// An array storing different ages
int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};

float avg, sum = 0;
int i;

// Get the length of the array
int length = sizeof(ages) / sizeof(ages[0]);

// Loop through the elements of the array
for (i = 0; i < length; i++) {
  sum += ages[i];
}

// Calculate the average by dividing the sum by the length
avg = sum / length;

// Print the average
printf("The average age is: %.2f", avg);
```

Dan pada contoh ini, kita membuat program yang mencari umur terendah di antara beberapa umur yang berbeda:

**Contoh**

```c
// An array storing different ages
int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};

int i;

// Get the length of the array
int length = sizeof(ages) / sizeof(ages[0]);

// Create a variable and assign the first array element of ages to it
int lowestAge = ages[0];

// Loop through the elements of the ages array to find the lowest age
for (i = 0; i < length; i++) {
  if (lowestAge > ages[i]) {
    lowestAge = ages[i];
  }
}
```

Pada contoh ini, kita menelusuri daftar angka. Kita melewati nilai negatif, namun menghentikan perulangan sepenuhnya jika menemukan angka nol:

**Contoh**

```c
int myNumbers[] = {3, -1, 7, 0, 9};
int length = sizeof(myNumbers) / sizeof(myNumbers[0]);
int i;

for (i = 0; i < length; i++) {
  if (myNumbers[i] < 0) {
    continue; // skip negative numbers
  }
  if (myNumbers[i] == 0) {
    break; // stop loop when zero is found
  }
  printf("%d\n", myNumbers[i]);
}
```

## Attribute

- Bahasa pemrograman: C
- Topik: Contoh nyata penggunaan array (rata-rata, nilai minimum, `continue`, dan `break`)
- Header yang dibutuhkan: `<stdio.h>`

## Example

### code snipet 1
```c
#include <stdio.h>

int main() {
  int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
  float avg, sum = 0;
  int i;
  int length = sizeof(ages) / sizeof(ages[0]);

  for (i = 0; i < length; i++) {
    sum += ages[i];
  }

  avg = sum / length;
  printf("The average age is: %.2f", avg);
  return 0;
}
```

### code snipet 2
```c
#include <stdio.h>

int main() {
  int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
  int i;
  int length = sizeof(ages) / sizeof(ages[0]);
  int lowestAge = ages[0];

  for (i = 0; i < length; i++) {
    if (lowestAge > ages[i]) {
      lowestAge = ages[i];
    }
  }

  printf("The lowest age in the array is: %d", lowestAge);
  return 0;
}
```

### code snipet 3
```c
#include <stdio.h>

int main() {
  int myNumbers[] = {3, -1, 7, 0, 9};
  int length = sizeof(myNumbers) / sizeof(myNumbers[0]);
  int i;

  for (i = 0; i < length; i++) {
    if (myNumbers[i] < 0) {
      continue;
    }
    if (myNumbers[i] == 0) {
      break;
    }
    printf("%d\n", myNumbers[i]);
  }
  return 0;
}
```

### code snipet 4
```c
#include <stdio.h>

int main() {
  int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
  int length = sizeof(ages) / sizeof(ages[0]);
  printf("%d", length);
  return 0;
}
```

### code snipet 5
```c
#include <stdio.h>

int main() {
  int ages[] = {20, 22, 18, 35, 48, 26, 87, 70};
  float sum = 0;
  int length = sizeof(ages) / sizeof(ages[0]);

  for (int i = 0; i < length; i++) {
    sum += ages[i];
  }

  printf("%.2f", sum);
  return 0;
}
```

## Security and Privacy

Pastikan jumlah elemen array (`length`) tidak bernilai `0` sebelum melakukan pembagian (`sum / length`) atau mengakses `ages[0]` agar tidak memicu error pembagian dengan nol atau akses memori di luar batas.

## Technical Summary

- Array dapat dikombinasikan dengan perulangan `for`, kondisi `if`, serta pernyataan `continue` dan `break`.
- `sizeof(array) / sizeof(array[0])` dipakai untuk mengetahui jumlah elemen array secara aman.

## Spesifications

- Standar bahasa: C

## Compability

| Teknologi / Komponen | Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Compiler GCC / Clang | Didukung | Dapat dikompilasi dan dijalankan langsung |
| Visual Studio Code | Didukung | Menggunakan ekstensi C/C++ dan compiler lokal |
| Sistem Operasi (Linux, Windows, macOS) | Didukung | Bergantung pada ketersediaan compiler C |

## Reference

- W3Schools. (n.d.). *C Arrays - Real-Life Examples*. 
https://www.w3schools.com/c/c_arrays_reallife.php
