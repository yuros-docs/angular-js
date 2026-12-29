---
date: 2026-12-28 19:30:00 +0700
title: Angular State Management
group: Angular
sorts: 8
terms: programing
owner: Icha Rizki Nursalida
description: State lokal, service store, dan state turunan dengan signal
---

## General

State management menjelaskan bagaimana data aplikasi disimpan dan diubah. Mulailah dengan state lokal pada signal milik komponen. Jika beberapa komponen membutuhkan data yang sama, pindahkan ke service bersama (store kecil). Tambahkan RxJS hanya jika benar-benar membutuhkan stream.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `signal()` | Menyimpan state |
| `computed()` | Menurunkan nilai dari state |
| `asReadonly()` | Membuka state tanpa akses tulis |
| `@Injectable({ providedIn: 'root' })` | Satu service bersama untuk seluruh aplikasi |
| `inject()` | Mengambil store di dalam komponen |

## Example

### code snipet 1

State lokal komponen

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<button (click)="toggle()">{{ open() ? 'Tutup' : 'Buka' }}</button>`,
})
export class App {
  open = signal(false);
  toggle() { this.open.update(v => !v); }
}
```

### code snipet 2

Store penghitung bersama

```typescript
import { Component, Injectable, inject, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class CounterStore {
  private readonly _count = signal(0);
  readonly count = this._count.asReadonly();
  increment() { this._count.update(n => n + 1); }
}

@Component({
  selector: 'app-root',
  template: `<button (click)="store.increment()">{{ store.count() }}</button>`,
})
export class App {
  store = inject(CounterStore);
}
```

### code snipet 3

State turunan

```typescript
import { Injectable, computed, signal } from '@angular/core';

export interface CartItem { name: string; price: number; }

@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly _items = signal<CartItem[]>([]);
  readonly items = this._items.asReadonly();
  readonly total = computed(() => this._items().reduce((sum, i) => sum + i.price, 0));

  add(item: CartItem) { this._items.update(list => [...list, item]); }
}
```

### code snipet 4

Penyimpanan permanen di dalam service

```typescript
import { Injectable, effect, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ThemeStore {
  readonly theme = signal(localStorage.getItem('theme') ?? 'light');

  constructor() {
    effect(() => localStorage.setItem('theme', this.theme()));
  }
}
```

### code snipet 5

Data server terpisah dari state UI

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable, inject, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class UserStore {
  private http = inject(HttpClient);
  readonly users = signal<string[]>([]);
  readonly loading = signal(false);

  load() {
    this.loading.set(true);
    this.http.get<string[]>('/api/users').subscribe({
      next: data => this.users.set(data),
      error: () => this.loading.set(false),
      complete: () => this.loading.set(false),
    });
  }
}
```

## Security and Privacy

State di memori atau `localStorage` dapat dibaca oleh pengguna dan oleh skrip yang disusupkan. Jangan menyimpan kata sandi atau data pribadi sensitif di sana, dan bersihkan state saat logout.

## Technical Summary

Jaga sebagian besar state tetap lokal, gunakan satu sumber kebenaran untuk tiap fitur, ubah state melalui method, dan letakkan efek samping seperti penyimpanan di dalam service.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/core` |
| Pola | Store berbasis service dengan signal |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| Signals | Angular 16 ke atas |
| RxJS | Opsional, untuk perilaku stream |
| Server-side rendering | `localStorage` tidak tersedia di server |

## Reference

- W3Schools. (t.t.). *Angular state management*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_state_management.asp
