---
date: 2026-12-24T09:00:00+07:00
title: Angular Dynamic Components
group: Angular
sorts: 3
terms: programing
owner: Icha Rizki Nursalida
description: Membuat dan menampilkan komponen saat aplikasi berjalan
---

## General

Komponen dinamis dibuat ketika aplikasi sedang berjalan, bukan ditulis langsung di template. Cara yang sederhana adalah dengan direktif `*ngComponentOutlet`. Untuk kendali lebih besar, panggil `createComponent()`, misalnya pada `ViewContainerRef`, lalu atur sendiri input, output, dan penghapusannya.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `*ngComponentOutlet` | Menampilkan class komponen di dalam template |
| `ViewContainerRef.createComponent()` | Membuat komponen di dalam sebuah wadah |
| `ref.setInput(name, value)` | Mengisi input pada komponen yang sudah dibuat |
| `ref.instance` | Akses ke instance komponen, termasuk output |
| `ref.destroy()` | Menghapus komponen yang dibuat |
| `EnvironmentInjector` | Membuat komponen dinamis dapat memperoleh provider |

## Example

### code snipet 1

Menampilkan dengan *ngComponentOutlet

```typescript
import { Component } from '@angular/core';
import { NgComponentOutlet } from '@angular/common';

@Component({ template: `<p>Halo dari komponen dinamis</p>` })
export class Hello {}

@Component({
  selector: 'app-root',
  imports: [NgComponentOutlet],
  template: `<ng-container *ngComponentOutlet="widget" />`,
})
export class App {
  widget = Hello;
}
```

### code snipet 2

Mengirim input ke outlet

```typescript
import { Component, Input } from '@angular/core';
import { NgComponentOutlet } from '@angular/common';

@Component({ template: `<p>Halo, {{ name }}</p>` })
export class Greeting {
  @Input() name = '';
}

@Component({
  selector: 'app-root',
  imports: [NgComponentOutlet],
  template: `<ng-container *ngComponentOutlet="widget; inputs: { name: 'Budi' }" />`,
})
export class App {
  widget = Greeting;
}
```

### code snipet 3

Membuat dengan createComponent()

```typescript
import { Component, Input, ViewChild, ViewContainerRef } from '@angular/core';

@Component({ template: `<p>{{ text }}</p>` })
export class Notice {
  @Input() text = '';
}

@Component({
  selector: 'app-root',
  template: `<button (click)="show()">Tampilkan</button><ng-container #host />`,
})
export class App {
  @ViewChild('host', { read: ViewContainerRef }) host!: ViewContainerRef;

  show() {
    const ref = this.host.createComponent(Notice);
    ref.setInput('text', 'Berhasil disimpan');
  }
}
```

### code snipet 4

Mendengarkan output

```typescript
import { Component, EventEmitter, Output, ViewChild, ViewContainerRef } from '@angular/core';

@Component({ template: `<button (click)="closed.emit()">Tutup</button>` })
export class Dialog {
  @Output() closed = new EventEmitter<void>();
}

@Component({
  selector: 'app-root',
  template: `<button (click)="open()">Buka</button><ng-container #host />`,
})
export class App {
  @ViewChild('host', { read: ViewContainerRef }) host!: ViewContainerRef;

  open() {
    const ref = this.host.createComponent(Dialog);
    ref.instance.closed.subscribe(() => ref.destroy());
  }
}
```

### code snipet 5

Outlet bersyarat

```typescript
import { Component, signal } from '@angular/core';
import { NgComponentOutlet } from '@angular/common';

@Component({ template: `<p>Panel lanjutan</p>` })
export class Panel {}

@Component({
  selector: 'app-root',
  imports: [NgComponentOutlet],
  template: `
    <button (click)="toggle()">Ganti</button>
    @if (visible()) {
      <ng-container *ngComponentOutlet="panel" />
    }
  `,
})
export class App {
  panel = Panel;
  visible = signal(false);
  toggle() { this.visible.update(v => !v); }
}
```

## Security and Privacy

Buat komponen hanya dari daftar tetap yang Anda tentukan sendiri. Jangan memilih class komponen langsung dari URL atau teks dari server tanpa memeriksanya terhadap daftar tersebut.

## Technical Summary

Utamakan `*ngComponentOutlet` untuk kasus sederhana dan `createComponent()` jika perlu mengendalikan siklus hidupnya. Selalu hancurkan referensi yang Anda hapus sendiri.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/core`, `@angular/common` |
| Direktif | `NgComponentOutlet` |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| `ViewContainerRef.createComponent(Class)` | Angular 13 ke atas |
| `ComponentRef.setInput()` | Angular 14.1 ke atas |
| Input pada `ngComponentOutlet` | Angular 16.2 ke atas |

## Reference

- W3Schools. (t.t.). *Angular dynamic components*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_dynamic_components.asp
