---
date: 2026-12-28 19:30:00 +0700
title: Angular Animations
group: Angular
sorts: 9
terms: programing
owner: Icha Rizki Nursalida
description: Animasi deklaratif dengan trigger, state, dan transition
---

## General

Animasi Angular dideklarasikan di komponen dan digerakkan oleh state. Trigger dipasang di template, state menentukan gaya akhir, dan transition menentukan cara berpindah di antaranya.

> Catatan: paket `@angular/animations` sudah usang (deprecated) sejak Angular 20.2. Untuk proyek baru, Angular menyarankan CSS native dengan `animate.enter` dan `animate.leave`. Paket ini tetap didokumentasikan di sini karena diajarkan dalam materi W3Schools.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `trigger()` | Animasi yang diberi nama |
| `state()` | Gaya untuk suatu state |
| `transition()` | Waktu animasi dijalankan |
| `animate()` | Durasi dan easing |
| `style()` | Properti CSS |
| `animation() / useAnimation()` | Definisi yang dapat dipakai ulang dengan parameter |
| `provideAnimations()` | Mengaktifkan animasi |
| `provideNoopAnimations()` | Mematikan gerakan, misalnya saat pengujian |

## Example

### code snipet 1

Mengaktifkan animasi

```typescript
import { Component } from '@angular/core';
import { bootstrapApplication } from '@angular/platform-browser';
import { provideAnimations } from '@angular/platform-browser/animations';

// pasang dulu: npm install @angular/animations
@Component({ selector: 'app-root', template: `<p>Siap</p>` })
export class App {}

bootstrapApplication(App, { providers: [provideAnimations()] });
```

### code snipet 2

State terbuka dan tertutup

```typescript
import { animate, state, style, transition, trigger } from '@angular/animations';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  animations: [
    trigger('openClose', [
      state('open', style({ opacity: 1, transform: 'scale(1)' })),
      state('closed', style({ opacity: 0.3, transform: 'scale(0.9)' })),
      transition('open <=> closed', animate('200ms ease-in-out')),
    ]),
  ],
  template: `
    <button (click)="open = !open">Ganti</button>
    <div [@openClose]="open ? 'open' : 'closed'">Panel</div>
  `,
})
export class App {
  open = true;
}
```

### code snipet 3

Animasi masuk dan keluar

```typescript
import { animate, style, transition, trigger } from '@angular/animations';
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  animations: [
    trigger('fade', [
      transition(':enter', [style({ opacity: 0 }), animate('200ms', style({ opacity: 1 }))]),
      transition(':leave', [animate('200ms', style({ opacity: 0 }))]),
    ]),
  ],
  template: `
    <button (click)="show = !show">Ganti</button>
    @if (show) { <p @fade>Halo</p> }
  `,
})
export class App {
  show = false;
}
```

### code snipet 4

Animasi yang dapat dipakai ulang

```typescript
import { animate, animation, style, transition, trigger, useAnimation } from '@angular/animations';
import { Component } from '@angular/core';

export const fadeIn = animation(
  [style({ opacity: 0 }), animate('{{ time }} ease-out', style({ opacity: 1 }))],
  { params: { time: '200ms' } },
);

@Component({
  selector: 'app-root',
  animations: [
    trigger('appear', [transition(':enter', useAnimation(fadeIn, { params: { time: '500ms' } }))]),
  ],
  template: `<p @appear>Selamat datang</p>`,
})
export class App {}
```

### code snipet 5

Alternatif native dengan animate.enter

```typescript
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  styles: `
    .enter { animation: fade 200ms ease-out; }
    @keyframes fade { from { opacity: 0; } }
    @media (prefers-reduced-motion: reduce) { .enter { animation: none; } }
  `,
  template: `
    <button (click)="toggle()">Ganti</button>
    @if (show()) { <p animate.enter="enter">Halo</p> }
  `,
})
export class App {
  show = signal(false);
  toggle() { this.show.update(v => !v); }
}
```

## Security and Privacy

Animasi tidak memiliki fungsi keamanan secara langsung. Demi aksesibilitas, hormati pengaturan `prefers-reduced-motion` dengan memperpendek atau mematikan gerakan.

## Technical Summary

Jalankan animasi melalui state komponen, utamakan `opacity` dan `transform` daripada `width` dan `height`, dan kurangi efek berat pada perangkat yang lambat.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/animations` (usang) |
| Pengaturan | `provideAnimations()` |
| Alternatif | CSS dengan `animate.enter` / `animate.leave` |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| `@angular/animations` | Usang sejak Angular 20.2 |
| `animate.enter` / `animate.leave` | Angular 20.2 ke atas |

## Reference

- W3Schools. (t.t.). *Angular animations*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_animations.asp
