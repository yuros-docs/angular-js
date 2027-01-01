---
date: 2026-12-27T22:30:00+07:00
title: "Angular Forms"
group: "Angular"
sorts: 2
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara menerima dan memeriksa input pengguna dengan template-driven dan reactive forms."
---
 
## General
 
Form adalah tempat pengguna mengisi atau mengubah data. Angular punya dua cara membuatnya.
 
Cara pertama, **template-driven**, sebagian besar ditulis di HTML memakai `[(ngModel)]` dan butuh `FormsModule`. Cara ini enak untuk form kecil. Cara kedua, **reactive**, diatur dari TypeScript dengan `FormGroup` dan `FormControl`, serta butuh `ReactiveFormsModule`. Cara ini lebih pas kalau validasinya banyak atau form-nya berubah-ubah.
 
Pesan kesalahan baiknya muncul setelah pengguna menyentuh input atau menekan kirim. Pilihan berupa objek pada `<select>` memakai `[ngValue]`, radio memakai `[value]`, dan file dibaca lewat `(change)`.
 
## Attribute
 
| Atribut | Fungsi |
|---|---|
| `[(ngModel)]` | Two-way binding pada template-driven form |
| `name` | Wajib untuk input ber-`ngModel` di dalam `<form>` |
| `formGroup` / `formControlName` | Menghubungkan HTML ke reactive form |
| `required`, `minlength`, `email` | Aturan validasi |
| `(ngSubmit)` | Event pengiriman form |
| `dirty` / `touched` | Status input sudah diubah / disentuh |
 
## Example
 
### Code Snippet 1: Template-driven form
 
```html
<form #f="ngForm" (ngSubmit)="save()">
 <input name="username" [(ngModel)]="username" required>
 <button [disabled]="f.invalid">Kirim</button>
</form>
```
 
Selama form belum valid, tombolnya tidak bisa diklik.
 
### Code Snippet 2: Pesan validasi
 
```html
<input name="email" ngModel email required #email="ngModel">
@if (email.invalid && email.touched) {
 <small>Email tidak valid</small>
}
```
 
Pesan baru terlihat setelah input pernah disentuh.
 
### Code Snippet 3: Membuat reactive form
 
```typescript
private fb = inject(FormBuilder);
 
form = this.fb.group({
 name:  ['', [Validators.required, Validators.minLength(3)]],
 email: ['', [Validators.required, Validators.email]],
});
```
 
Susunan form dan aturan validasinya ditulis di TypeScript.
 
### Code Snippet 4: Template reactive form
 
```html
<form [formGroup]="form" (ngSubmit)="save()">
 <input formControlName="name">
 <input formControlName="email">
 <button [disabled]="form.invalid">Kirim</button>
</form>
```
 
Input dan control disambungkan lewat `formControlName`.
 
### Code Snippet 5: Select berisi objek
 
```html
<select [(ngModel)]="pet" [compareWith]="byId">
 <option [ngValue]="{ id: 1, name: 'Kucing' }">Kucing</option>
 <option [ngValue]="{ id: 2, name: 'Anjing' }">Anjing</option>
</select>
```
 
Fungsi pembandingnya ditulis di komponen: `byId = (a: any, b: any) => a?.id === b?.id;`
 
## Security and Privacy
 
- Isi form berasal dari pengguna, jadi jangan diteruskan ke `bypassSecurityTrust...`.
- Angular sudah membersihkan nilai berbahaya saat ditampilkan lewat binding.
 
## Technical Summary
 
- Satu input cukup diatur dengan satu cara, jangan dicampur.
- Nilai reactive form diganti lewat `setValue()` atau `patchValue()`.
 
## Spesifications
 
`FormsModule` dan `ReactiveFormsModule` berasal dari paket `@angular/forms` dan didaftarkan di `imports` komponen standalone.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| FormsModule | Untuk template-driven form |
| ReactiveFormsModule | Untuk reactive form |
| HTML form | Input, textarea, checkbox, radio, select, dan file |
 
## Reference
 
- W3Schools. (n.d.). *Angular forms*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_forms.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
