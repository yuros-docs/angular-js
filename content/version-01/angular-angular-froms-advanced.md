---
date: 2026-12-24T09-00-00+07:00
title: Angular Forms Advanced
group: Angular
sorts: 7
terms: programing
owner: Icha Rizki Nursalida
description: Reactive forms dengan FormArray dan validator kustom
---

## General

Reactive forms membangun model formulir di TypeScript. `FormGroup` mengelompokkan control, `FormArray` menampung daftar yang dapat bertambah, dan validator memeriksa nilai pada satu control atau satu grup. Validator asinkron dipakai untuk pemeriksaan yang membutuhkan waktu, misalnya bertanya ke server.

## Attribute

| Atribut / API | Keterangan |
| --- | --- |
| `FormBuilder` | Cara ringkas membuat group, array, dan control |
| `FormArray` | Daftar control yang berurutan dan dinamis |
| `[formGroup]` | Menghubungkan model ke `<form>` |
| `formControlName` | Menghubungkan input ke control |
| `formArrayName` | Menghubungkan suatu bagian ke `FormArray` |
| `setValue / patchValue` | Mengisi seluruh nilai / sebagian nilai |
| `updateOn` | Memperbarui nilai saat `change`, `blur`, atau `submit` |

## Example

### code snipet 1

Reactive form dasar

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-root',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="save()">
      <input formControlName="name" placeholder="Nama">
      <button [disabled]="form.invalid">Simpan</button>
    </form>
  `,
})
export class App {
  form = inject(FormBuilder).nonNullable.group({ name: ['', Validators.required] });
  save() { console.log(this.form.getRawValue()); }
}
```

### code snipet 2

Baris dinamis dengan FormArray

```typescript
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule } from '@angular/forms';

@Component({
  selector: 'app-root',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form">
      <div formArrayName="skills">
        @for (skill of skills.controls; track skill) {
          <input [formControlName]="$index">
        }
      </div>
      <button type="button" (click)="addSkill()">Tambah keahlian</button>
    </form>
  `,
})
export class App {
  private fb = inject(FormBuilder);
  form = this.fb.group({ skills: this.fb.array([this.fb.control('')]) });
  get skills() { return this.form.controls.skills; }
  addSkill() { this.skills.push(this.fb.control('')); }
}
```

### code snipet 3

Validator antar-field

```typescript
import { Component, inject } from '@angular/core';
import { AbstractControl, FormBuilder, ReactiveFormsModule, ValidationErrors } from '@angular/forms';

function samePassword(group: AbstractControl): ValidationErrors | null {
  return group.get('password')?.value === group.get('confirm')?.value ? null : { mismatch: true };
}

@Component({
  selector: 'app-root',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form">
      <input type="password" formControlName="password">
      <input type="password" formControlName="confirm">
      @if (form.hasError('mismatch') && form.controls.confirm.touched) {
        <p>Kata sandi tidak sama</p>
      }
    </form>
  `,
})
export class App {
  form = inject(FormBuilder).group(
    { password: [''], confirm: [''] },
    { validators: samePassword },
  );
}
```

### code snipet 4

Validator asinkron

```typescript
import { AbstractControl, AsyncValidatorFn, FormControl } from '@angular/forms';
import { map, timer } from 'rxjs';

export const usernameAvailable: AsyncValidatorFn = (control: AbstractControl) =>
  timer(500).pipe( // tunggu sebelum "bertanya ke server"
    map(() => (control.value === 'admin' ? { taken: true } : null)),
  );

export const username = new FormControl('', { asyncValidators: usernameAvailable });
```

### code snipet 5

updateOn, setValue, dan patchValue

```typescript
import { FormControl, FormGroup, Validators } from '@angular/forms';

export const profile = new FormGroup(
  {
    name: new FormControl('', Validators.required),
    city: new FormControl(''),
  },
  { updateOn: 'blur' },
);

profile.setValue({ name: 'Rina', city: 'Bandung' }); // semua field
profile.patchValue({ city: 'Jakarta' });             // sebagian field
```

## Security and Privacy

Validasi di sisi klien hanya membantu pengguna. Validasi dan bersihkan kembali semua data di server, dan hindari mencatat nilai formulir yang sensitif ke log.

## Technical Summary

Gunakan validator sinkron untuk sebagian besar aturan dan validator asinkron untuk pemeriksaan ke server, serta tampilkan error setelah field berstatus `touched` atau `dirty`. Gunakan validator grup untuk aturan antar-field.

## Spesifications

| Item | Rincian |
| --- | --- |
| Paket | `@angular/forms` |
| Modul | `ReactiveFormsModule` |
| Bahasa | TypeScript |

## Compability

| Teknologi / Fitur | Kompatibilitas |
| --- | --- |
| Typed reactive forms | Angular 14 ke atas |
| `@for` di template | Angular 17 ke atas |

## Reference

- W3Schools. (t.t.). *Angular advanced reactive forms*. Diakses 27 Desember 2026, dari https://www.w3schools.com/angular/angular_forms_reactive_advanced.asp
