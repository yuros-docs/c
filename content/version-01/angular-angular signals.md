date: 2026-12-28 19:30:00 +0700
title: Angular Signals
group: Angular
sorts: 1
terms: programing
owner: Icha Rizki Nursalida
description: State reaktif di Angular dengan signal, computed, dan effect
---

## General

Signal adalah pembungkus sebuah nilai yang memberi tahu Angular ketika nilai tersebut berubah. Signal dibaca dengan cara memanggilnya (`count()`), diubah dengan `set()` atau `update()`, diturunkan menjadi nilai baru dengan `computed()`, dan efek sampingnya dijalankan dengan `effect()`. Signal juga dapat dihubungkan dengan RxJS melalui `toSignal()` dan `toObservable()`.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `signal(value)` | Membuat signal yang nilainya dapat diubah |
| `set(value)` | Mengganti nilai saat ini |
| `update(fn)` | Menghitung nilai berikutnya dari nilai saat ini |
| `computed(fn)` | Nilai hanya-baca yang diturunkan dari signal lain |
| `effect(fn)` | Menjalankan efek samping ketika signal yang dibacanya berubah |
| `toSignal(obs)` | Mengubah Observable menjadi signal |
| `toObservable(sig)` | Mengubah signal menjadi Observable |

## Example

### code snipet 1

Membuat dan membaca signal

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<p>Halo, {{ name() }}</p>`,
})
export class App {
  name = signal('Angular');
}
```

### code snipet 2

Memperbarui nilai dengan set() dan update()

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <p>Jumlah: {{ count() }}</p>
    <button (click)="add()">+1</button>
    <button (click)="reset()">Atur ulang</button>
  `,
})
export class App {
  count = signal(0);
  add() { this.count.update(n => n + 1); }
  reset() { this.count.set(0); }
}
```

### code snipet 3

Nilai turunan dengan computed()

```typescript
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <button (click)="addQty()">Tambah barang</button>
    <p>Total: {{ total() }}</p>
  `,
})
export class App {
  price = signal(15000);
  qty = signal(1);
  total = computed(() => this.price() * this.qty());
  addQty() { this.qty.update(q => q + 1); }
}
```

### code snipet 4

Efek samping dengan effect()

```typescript
import { Component, effect, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<button (click)="toggle()">Tema: {{ theme() }}</button>`,
})
export class App {
  theme = signal<'light' | 'dark'>('light');

  constructor() {
    effect(() => console.log('Tema diubah menjadi', this.theme()));
  }

  toggle() { this.theme.update(t => (t === 'light' ? 'dark' : 'light')); }
}
```

### code snipet 5

Integrasi RxJS dengan toSignal()

```typescript
import { Component } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { interval } from 'rxjs';

@Component({
  selector: 'app-root',
  template: `<p>Detik: {{ seconds() }}</p>`,
})
export class App {
  seconds = toSignal(interval(1000), { initialValue: 0 });
}
```

## Security and Privacy

Nilai signal tersimpan di memori browser sehingga dapat dilihat oleh pengguna. Jangan menyimpan kata sandi atau kunci rahasia di dalam signal, dan hindari mencatat data pribadi ke log di dalam `effect()`.

## Technical Summary

Signal melacak nilai mana yang dibaca oleh setiap template atau `computed()`, sehingga Angular tahu bagian mana yang harus diperbarui. Gunakan `computed()` untuk data turunan, dan gunakan `effect()` untuk pekerjaan di luar state, seperti logging atau penyimpanan.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/core` |
| Paket interop | `@angular/core/rxjs-interop` |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| `signal`, `computed`, `effect` | Diperkenalkan di Angular 16; `signal` dan `computed` stabil sejak versi 17, `effect` stabil sejak versi 20 |
| RxJS | Melalui `toSignal` / `toObservable` |
| Komponen OnPush | Pembaruan signal memicu penyegaran tampilan |

## Reference

- W3Schools. (t.t.). *Angular signals*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_signals.asp
