---
date: 2026-12-28 19:30:00 +0700
title: Angular Change Detection
group: Angular
sorts: 2
terms: programing
owner: Icha Rizki Nursalida
description: Cara Angular memperbarui tampilan dan bagaimana OnPush mengurangi beban kerjanya
---

## General

Change detection adalah proses yang menjaga tampilan tetap sesuai dengan state aplikasi. Dengan strategi `OnPush`, komponen hanya diperiksa pada kondisi tertentu, misalnya ada referensi input baru, event dari template-nya, nilai dari pipe `async`, atau pembaruan signal yang dibaca oleh template.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `changeDetection` | Opsi `@Component` untuk memilih strategi |
| `ChangeDetectionStrategy.OnPush` | Memeriksa komponen hanya ketika ditandai berubah |
| `track` | Kunci identitas pada `@for` agar elemen DOM dipakai ulang |
| `trackBy` | Konsep yang sama untuk `*ngFor` versi lama |
| `ChangeDetectorRef.markForCheck()` | Menandai tampilan OnPush agar diperiksa secara manual |

## Example

### code snipet 1

Mengaktifkan OnPush

```typescript
import { ChangeDetectionStrategy, Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<button (click)="add()">Jumlah: {{ count() }}</button>`,
})
export class App {
  count = signal(0);
  add() { this.count.update(n => n + 1); }
}
```

### code snipet 2

Pembaruan secara immutable

```typescript
import { ChangeDetectionStrategy, Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>{{ user().name }} ({{ user().age }})</p>
    <button (click)="birthday()">Ulang tahun</button>
  `,
})
export class App {
  user = signal({ name: 'Sari', age: 20 });

  birthday() {
    // buat objek baru, jangan mengubah objek lama
    this.user.update(u => ({ ...u, age: u.age + 1 }));
  }
}
```

### code snipet 3

Daftar yang stabil dengan track

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <button (click)="reverse()">Balik urutan</button>
    <ul>
      @for (item of items(); track item.id) {
        <li>{{ item.name }}</li>
      }
    </ul>
  `,
})
export class App {
  items = signal([{ id: 1, name: 'Go' }, { id: 2, name: 'Angular' }]);
  reverse() { this.items.update(list => [...list].reverse()); }
}
```

### code snipet 4

computed() dan effect()

```typescript
import { Component, computed, effect, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<button (click)="add()">{{ label() }}</button>`,
})
export class App {
  count = signal(0);
  label = computed(() => `Diklik ${this.count()} kali`);

  constructor() {
    effect(() => console.log(this.label()));
  }

  add() { this.count.update(n => n + 1); }
}
```

### code snipet 5

markForCheck() secara manual

```typescript
import { ChangeDetectionStrategy, ChangeDetectorRef, Component, inject } from '@angular/core';

@Component({
  selector: 'app-root',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ message }}</p>`,
})
export class App {
  private cdr = inject(ChangeDetectorRef);
  message = 'Menunggu...';

  constructor() {
    setTimeout(() => {
      this.message = 'Selesai';
      this.cdr.markForCheck(); // perubahan field biasa memerlukan ini
    }, 1000);
  }
}
```

## Security and Privacy

Topik ini terutama membahas performa. Perlu diingat bahwa tidak menyegarkan tampilan bukanlah bentuk perlindungan data: apa pun yang sudah sampai ke browser dapat dibaca oleh pengguna.

## Technical Summary

Padukan OnPush dengan signal, buat referensi baru saat memperbarui objek atau array, lacak item daftar dengan id yang unik, dan buat effect tetap ringan.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/core` |
| Strategi | `Default` (disebut juga `Eager` pada versi yang lebih baru) dan `OnPush` |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| OnPush | Tersedia sejak Angular 2 |
| Signals | Angular 16 ke atas |
| `@for ... track` | Angular 17 ke atas |

## Reference

- W3Schools. (t.t.). *Angular change detection*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_change_detection.asp
