# angular-js
Documentation angular js language assigned by class A
---
date: 2026-12-28 19:30:00 +0700
title: Angular Testing
group: Angular
sorts: 10
terms: framework
owner: Icha Rizki Nursalida
description: Pengujian unit dan komponen dengan TestBed serta HTTP tiruan
---

## General

Pengujian memastikan aplikasi berjalan sesuai harapan. Fungsi murni diuji dengan unit test, komponen diuji berdasarkan apa yang ditampilkan template, dan integration test mencakup perilaku antar-komponen. HTTP dan routing dibuat tiruan agar pengujian tidak menyentuh jaringan.

> Catatan: proyek Angular CLI yang lebih baru memakai Vitest secara bawaan (Angular 21 ke atas). `HttpClientTestingModule`, yang dipakai dalam materi W3Schools, sudah usang; contoh di bawah menggunakan `provideHttpClientTesting()`.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `describe / it` | Mengelompokkan dan mendefinisikan pengujian |
| `expect().toBe()` | Kesamaan ketat |
| `expect().toEqual()` | Kesamaan isi secara mendalam |
| `TestBed` | Membuat lingkungan pengujian |
| `HttpTestingController` | Meniru request HTTP |
| `expectOne() / flush() / verify()` | Mencocokkan, menjawab, dan memeriksa request |
| `fakeAsync / tick` | Waktu virtual (pengujian berbasis zone.js) |

## Example

### code snipet 1

Menguji fungsi murni

```typescript
import { describe, expect, it } from 'vitest';

export function add(a: number, b: number) {
  return a + b;
}

describe('fungsi add', () => {
  it('menjumlahkan dua angka', () => {
    expect(add(2, 3)).toBe(5);
  });
});
```

### code snipet 2

Menguji komponen

```typescript
import { Component, signal } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { expect, it } from 'vitest';

@Component({
  selector: 'app-counter',
  template: `<button (click)="add()">{{ count() }}</button>`,
})
class Counter {
  count = signal(0);
  add() { this.count.update(n => n + 1); }
}

it('bertambah setelah diklik', async () => {
  const fixture = TestBed.createComponent(Counter);
  await fixture.whenStable();
  const button: HTMLButtonElement = fixture.nativeElement.querySelector('button');

  button.click();
  await fixture.whenStable();

  expect(button.textContent?.trim()).toBe('1');
});
```

### code snipet 3

Menguji service

```typescript
import { Injectable, signal } from '@angular/core';
import { TestBed } from '@angular/core/testing';
import { expect, it } from 'vitest';

@Injectable({ providedIn: 'root' })
class TodoStore {
  readonly todos = signal<string[]>([]);
  add(todo: string) { this.todos.update(list => [...list, todo]); }
}

it('menyimpan tugas', () => {
  const store = TestBed.inject(TodoStore);
  store.add('Belajar');
  expect(store.todos()).toEqual(['Belajar']);
});
```

### code snipet 4

HTTP tiruan

```typescript
import { HttpClient, provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { TestBed } from '@angular/core/testing';
import { expect, it } from 'vitest';

it('membaca data pengguna', () => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()],
  });
  const http = TestBed.inject(HttpClient);
  const backend = TestBed.inject(HttpTestingController);
  let result: string[] = [];

  http.get<string[]>('/api/users').subscribe(data => (result = data));
  backend.expectOne('/api/users').flush(['Ani']);

  expect(result).toEqual(['Ani']);
  backend.verify();
});
```

### code snipet 5

Timer tiruan

```typescript
import { expect, it, vi } from 'vitest';

it('berjalan setelah satu detik', () => {
  vi.useFakeTimers();
  let done = false;
  setTimeout(() => (done = true), 1000);

  vi.advanceTimersByTime(1000);

  expect(done).toBe(true);
  vi.useRealTimers();
});
```

## Security and Privacy

Gunakan data contoh dalam pengujian. Jangan menyalin kredensial, token, atau data pelanggan yang asli ke dalam berkas pengujian.

## Technical Summary

Tulis pengujian yang kecil dan dapat diulang, hindari timer dan panggilan jaringan asli, utamakan selector yang stabil, dan panggil `verify()` setelah pengujian HTTP.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/core/testing`, `@angular/common/http/testing` |
| Runner | Vitest (Jasmine/Karma pada proyek lama) |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| `provideHttpClientTesting()` | Angular 15 ke atas |
| Vitest sebagai bawaan CLI | Angular 21 ke atas |
| `fakeAsync` / `tick` | Memerlukan dukungan pengujian zone.js |

## Reference

- W3Schools. (t.t.). *Angular testing*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_testing.asp
