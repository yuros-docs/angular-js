---
date: 2026-12-28 19:30:00 +0700
title: Angular Advanced DI
group: Angular
sorts: 4
terms: programing
owner: Icha Rizki Nursalida
description: Injector bertingkat, InjectionToken, multi provider, dan provider opsional
---

## General

Dependency injection (DI) menyediakan hal-hal yang dibutuhkan oleh class atau fungsi. Injector Angular bersifat bertingkat: tempat provider didaftarkan (aplikasi, route, atau komponen) menentukan instance mana yang diterima. `InjectionToken` digunakan untuk nilai yang bukan class, misalnya konfigurasi.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `InjectionToken<T>` | Kunci bertipe untuk nilai yang bukan class |
| `inject(token)` | Membaca sebuah dependensi |
| `useValue` | Menyediakan nilai tetap |
| `useClass` | Menyediakan implementasi class lain |
| `useFactory` | Membentuk nilai dengan sebuah fungsi |
| `multi: true` | Mengumpulkan beberapa provider menjadi array |
| `{ optional: true }` | Mengembalikan `null` jika tidak ada yang disediakan |

## Example

### code snipet 1

Konfigurasi dengan InjectionToken

```typescript
import { Component, InjectionToken, inject } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';

export const API_URL = new InjectionToken<string>('API_URL');

@Component({ selector: 'app-root', template: `<p>{{ url }}</p>` })
export class App {
  url = inject(API_URL);
}

bootstrapApplication(App, {
  providers: [{ provide: API_URL, useValue: 'https://api.example.com' }],
});
```

### code snipet 2

Multi provider

```typescript
import { Component, InjectionToken, inject } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';

export const PLUGINS = new InjectionToken<string[]>('PLUGINS');

@Component({ selector: 'app-root', template: `<p>{{ plugins.join(', ') }}</p>` })
export class App {
  plugins = inject(PLUGINS) as unknown as string[];
}

bootstrapApplication(App, {
  providers: [
    { provide: PLUGINS, useValue: 'logger', multi: true },
    { provide: PLUGINS, useValue: 'analytics', multi: true },
  ],
});
```

### code snipet 3

Dependensi opsional

```typescript
import { Component, InjectionToken, inject } from '@angular/core';

export const USER_NAME = new InjectionToken<string>('USER_NAME');

@Component({ selector: 'app-root', template: `<p>Halo, {{ name }}</p>` })
export class App {
  name = inject(USER_NAME, { optional: true }) ?? 'Tamu';
}
```

### code snipet 4

Provider di tingkat komponen

```typescript
import { Component, Injectable, inject, signal } from '@angular/core';

@Injectable()
export class Counter {
  value = signal(0);
}

@Component({
  selector: 'app-box',
  providers: [Counter], // setiap kotak mendapat instance sendiri
  template: `<button (click)="add()">{{ counter.value() }}</button>`,
})
export class Box {
  counter = inject(Counter);
  add() { this.counter.value.update(n => n + 1); }
}

@Component({
  selector: 'app-root',
  imports: [Box],
  template: `<app-box /><app-box />`,
})
export class App {}
```

### code snipet 5

Factory provider

```typescript
import { Component, InjectionToken, inject } from '@angular/core';

export const TODAY = new InjectionToken<string>('TODAY');

@Component({
  selector: 'app-root',
  providers: [{ provide: TODAY, useFactory: () => new Date().toDateString() }],
  template: `<p>{{ today }}</p>`,
})
export class App {
  today = inject(TODAY);
}
```

## Security and Privacy

Nilai provider seperti URL dan konfigurasi ikut terkirim di dalam kode sisi klien dan dapat dilihat pengguna. Jangan pernah menaruh data rahasia di dalam token.

## Technical Summary

Gunakan `InjectionToken` untuk konfigurasi dan interface, beri nama token yang jelas, batasi cakupan provider jika perlu isolasi, dan selalu tangani `null` pada dependensi opsional.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/core` |
| Tingkat injector | Platform, root, route, komponen/elemen |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| `InjectionToken` | Angular 4 ke atas |
| `inject()` di komponen dan fungsi | Angular 14 ke atas |
| `providers` pada route | Angular 14 ke atas |

## Reference

- W3Schools. (t.t.). *Angular advanced DI*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_di_advanced.asp
