# angular js
---
date: 2026-12-28 19:30:00 +0700
title: Angular Router Advanced
group: Angular
sorts: 5
terms: framework
owner: Icha Rizki Nursalida
description: Guard fungsional, outlet bernama, lazy loading, dan preloading
---

## General

Routing tingkat lanjut mengatur siapa yang boleh membuka halaman, di mana tampilan diletakkan, dan kapan kode diunduh. Guard dan resolver dapat berupa fungsi biasa yang memakai `inject()`. Outlet bernama menampilkan lebih dari satu tampilan sekaligus, sedangkan lazy loading dengan preloading menjaga muatan awal tetap kecil.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `canActivate` | Menentukan apakah route boleh dibuka |
| `canMatch` | Menentukan apakah konfigurasi route cocok |
| `canDeactivate` | Menentukan apakah pengguna boleh meninggalkan halaman |
| `loadComponent` | Memuat komponen secara lazy |
| `data` | Informasi statis yang melekat pada route |
| `outlet` | Mengarah ke `<router-outlet>` bernama |
| `withPreloading()` | Memuat route lazy di latar belakang |

## Example

### code snipet 1

Guard fungsional dengan UrlTree

```typescript
import { Component, inject } from '@angular/core';
import { CanActivateFn, Router, Routes } from '@angular/router';

@Component({ template: `<p>Dasbor</p>` })
export class Dashboard {}

@Component({ template: `<p>Silakan masuk</p>` })
export class Login {}

export const authGuard: CanActivateFn = () => {
  const router = inject(Router);
  const loggedIn = sessionStorage.getItem('loggedIn') === 'yes';
  return loggedIn ? true : router.createUrlTree(['/login']);
};

export const routes: Routes = [
  { path: 'login', component: Login },
  { path: 'dashboard', component: Dashboard, canActivate: [authGuard] },
];
```

### code snipet 2

Konfirmasi sebelum meninggalkan halaman

```typescript
import { Component } from '@angular/core';
import { CanDeactivateFn, Routes } from '@angular/router';

@Component({ template: `<textarea (input)="dirty = true"></textarea>` })
export class Editor {
  dirty = false;
}

export const unsavedGuard: CanDeactivateFn<Editor> = component =>
  !component.dirty || confirm('Buang perubahan?');

export const routes: Routes = [
  { path: 'edit', component: Editor, canDeactivate: [unsavedGuard] },
];
```

### code snipet 3

Outlet bernama

```typescript
import { Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { RouterLink, RouterOutlet, provideRouter } from '@angular/router';

@Component({ template: `<p>Tulis pesan</p>` })
export class Compose {}

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, RouterLink],
  template: `
    <a [routerLink]="[{ outlets: { modal: ['compose'] } }]">Tulis</a>
    <router-outlet />
    <router-outlet name="modal" />
  `,
})
export class App {}

bootstrapApplication(App, {
  providers: [provideRouter([{ path: 'compose', component: Compose, outlet: 'modal' }])],
});
```

### code snipet 4

Lazy loading dan preloading

```typescript
import { Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { PreloadAllModules, RouterOutlet, Routes, provideRouter, withPreloading } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  template: `<router-outlet />`,
})
export class App {}

const routes: Routes = [
  // pada proyek nyata: () => import('./reports').then(m => m.Reports)
  { path: 'reports', loadComponent: () => Promise.resolve(App) },
];

bootstrapApplication(App, {
  providers: [provideRouter(routes, withPreloading(PreloadAllModules))],
});
```

### code snipet 5

Data route dengan canMatch

```typescript
import { Component, inject } from '@angular/core';
import { ActivatedRoute, CanMatchFn, Routes } from '@angular/router';

@Component({ template: `<h2>{{ title }}</h2>` })
export class Page {
  title = inject(ActivatedRoute).snapshot.data['heading'];
}

export const featureOn: CanMatchFn = route => route.data?.['enabled'] === true;

export const routes: Routes = [
  {
    path: 'beta',
    component: Page,
    canMatch: [featureOn],
    data: { heading: 'Fitur beta', enabled: true },
  },
];
```

## Security and Privacy

Guard hanya mengatur navigasi di browser dan dapat dilewati. Server tetap harus memeriksa autentikasi dan otorisasi pada setiap permintaan.

## Technical Summary

Buat guard tetap kecil dan cepat, kembalikan `UrlTree` untuk pengalihan, simpan penanda statis di `data`, dan muat fitur besar secara lazy. `canLoad` sudah usang; gunakan `canMatch`.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/router` |
| Pengaturan | `provideRouter()` |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| Guard fungsional | Angular 14.2 ke atas |
| `loadComponent` | Angular 14 ke atas |
| `canMatch` | Angular 14.1 ke atas |

## Reference

- W3Schools. (n.d.). *Angular router advanced*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_router_advanced.asp
