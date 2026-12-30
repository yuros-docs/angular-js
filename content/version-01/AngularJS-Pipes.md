---
date: 2026-12-27T22:30:00+07:00
title: "Angular Pipes"
group: "Angular"
sorts: 6
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara mengatur bentuk tampilan nilai di template dengan operator pipe."
---
 
## General
 
Pipe dipakai untuk mengubah bentuk tampilan data dengan tanda `|`, misalnya membuat huruf kapital atau merapikan tanggal. Data aslinya tidak ikut berubah.
 
Pipe biasa (*pure*) baru dihitung lagi kalau inputnya diganti, sehingga array atau objek perlu diganti dengan yang baru. `async` pipe membaca data dari Observable dan otomatis berhenti saat tampilan ditutup. Kalau format yang dibutuhkan belum ada, kita bisa membuat pipe sendiri dengan `@Pipe`.
 
## Attribute
 
| Pipe | Fungsi |
|---|---|
| `uppercase` / `lowercase` | Mengubah kapitalisasi |
| `currency` | Format mata uang |
| `date` | Format tanggal dan waktu |
| `percent` | Format persen |
| `async` | Membaca Observable atau Promise |
| `json` | Menampilkan objek untuk debugging |
 
## Example
 
### Code Snippet 1: Pipe teks dan tanggal
 
```html
<p>{{ title | uppercase }}</p>
<p>{{ today | date:'mediumDate' }}</p>
```
 
Komponennya perlu mengimpor `CommonModule`.
 
### Code Snippet 2: Mata uang dan persen
 
```html
<p>{{ price | currency:'IDR':'symbol':'1.0-0' }}</p>
<p>{{ ratio | percent:'1.0-2' }}</p>
```
 
Bagian setelah tanda `:` adalah parameter untuk pipe.
 
### Code Snippet 3: Async pipe
 
```html
@if (users$ | async; as users) {
 @for (u of users; track u.id) { <p>{{ u.name }}</p> }
} @else {
 <p>Memuat...</p>
}
```
 
Lewat alias `users`, cukup sekali berlangganan lalu dipakai lagi.
 
### Code Snippet 4: Membuat custom pipe
 
```typescript
@Pipe({ name: 'titleWords' })
export class TitleWordsPipe implements PipeTransform {
 transform(value: string | null): string {
   return (value ?? '').split(' ')
     .map(w => w.charAt(0).toUpperCase() + w.slice(1).toLowerCase())
     .join(' ');
 }
}
```
 
Nilai `null` tetap aman diproses.
 
### Code Snippet 5: Memakai custom pipe
 
```typescript
@Component({
 selector: 'app-root',
 imports: [TitleWordsPipe],
 template: `<h1>{{ 'belajar angular pipe' | titleWords }}</h1>`,
})
export class App {}
```
 
Yang tampil: **Belajar Angular Pipe**.
 
## Security and Privacy
 
- Pipe hanya mengubah tampilan, data aslinya tetap sama.
- Jangan memakai pipe untuk meloloskan input pengguna lewat `bypassSecurityTrust...`.
 
## Technical Summary
 
- Pipe sebaiknya ringan dan tidak mengubah apa pun di luar dirinya.
- Impure pipe lebih sering dijalankan, jadi pakai hanya bila terpaksa.
 
## Spesifications
 
Pipe bawaan ada di `@angular/common`, sedangkan pipe buatan sendiri menerapkan `PipeTransform`.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| CommonModule | Menyediakan pipe bawaan |
| RxJS | `async` pipe membaca Observable |
| FormsModule | Dipakai bersama custom pipe pada input |
 
## Reference
 
- W3Schools. (n.d.). *Angular pipes*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_pipes.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
