---
date: 2026-12-28 19:30:00 +0700
title: Angular HTTP Interceptors
group: Angular
sorts: 6
terms: programing
owner: Icha Rizki Nursalida
description: Penanganan terpusat untuk request, response, error, dan percobaan ulang
---

## General

HTTP interceptor adalah fungsi di dalam alur `HttpClient`. Fungsi ini dapat mengubah request, memantau response, menangani error, atau mencoba ulang, sehingga logika yang sama tidak perlu ditulis berulang di setiap service. Interceptor didaftarkan dengan `withInterceptors([...])` di dalam `provideHttpClient()`.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `HttpInterceptorFn` | Tipe interceptor fungsional `(req, next)` |
| `req.clone()` | Menyalin request disertai perubahan |
| `next(req)` | Meneruskan request ke tahap berikutnya |
| `withInterceptors([])` | Mendaftarkan interceptor sesuai urutan |
| `catchError` | Menangani error di satu tempat |
| `retry` | Mengulang request yang gagal |

## Example

### code snipet 1

Menambahkan header otorisasi

```typescript
import { HttpInterceptorFn } from '@angular/common/http';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = sessionStorage.getItem('token');
  if (!token || !req.url.startsWith('/api/')) return next(req);

  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

### code snipet 2

Mendaftarkan interceptor

```typescript
import { Component } from '@angular/core';
import { HttpInterceptorFn, provideHttpClient, withInterceptors } from '@angular/common/http';
import { bootstrapApplication } from '@angular/platform-browser';

const first: HttpInterceptorFn = (req, next) => next(req);
const second: HttpInterceptorFn = (req, next) => next(req);

@Component({ selector: 'app-root', template: `<p>Siap</p>` })
export class App {}

bootstrapApplication(App, {
  // urutan request: first -> second; urutan response: second -> first
  providers: [provideHttpClient(withInterceptors([first, second]))],
});
```

### code snipet 3

Mencatat durasi request

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { finalize } from 'rxjs';

export const logInterceptor: HttpInterceptorFn = (req, next) => {
  const start = Date.now();
  return next(req).pipe(
    finalize(() => console.log(`${req.method} ${req.url} - ${Date.now() - start} ms`)),
  );
};
```

### code snipet 4

Penanganan error terpusat

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { catchError, throwError } from 'rxjs';

export const errorInterceptor: HttpInterceptorFn = (req, next) =>
  next(req).pipe(
    catchError((err: HttpErrorResponse) => {
      const message = err.status === 0 ? 'Tidak ada koneksi' : `Permintaan gagal (${err.status})`;
      return throwError(() => new Error(message));
    }),
  );
```

### code snipet 5

Mengulang hanya request yang aman

```typescript
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { retry, throwError, timer } from 'rxjs';

export const retryInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.method !== 'GET' && req.method !== 'HEAD') return next(req);

  return next(req).pipe(
    retry({
      count: 2,
      delay: (err: HttpErrorResponse) =>
        err.status >= 400 && err.status < 500 ? throwError(() => err) : timer(1000),
    }),
  );
};
```

## Security and Privacy

Sisipkan token hanya ke API milik sendiri, jangan ke URL pihak ketiga. Jangan mencatat header, token, atau data pribadi ke log, dan tampilkan pesan error yang umum kepada pengguna.

## Technical Summary

Buat setiap interceptor kecil, tanpa state, dan fokus pada satu tugas. Urutan berpengaruh. Ulangi hanya request yang idempoten dan jangan mengulang error 4xx.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/common/http` |
| Pengaturan | `provideHttpClient(withInterceptors(...))` |
| Pustaka terkait | RxJS |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| Interceptor fungsional | Angular 15 ke atas |
| Interceptor berbasis class | Masih dapat dipakai dengan `withInterceptorsFromDi()` |

## Reference

- W3Schools. (t.t.). *Angular HTTP interceptors*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_http_interceptors.asp
