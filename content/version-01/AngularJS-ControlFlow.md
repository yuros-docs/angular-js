---
date: 2026-12-27T22:30:00+07:00
title: "Angular Control Flow"
group: "Angular"
sorts: 10
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara mengatur percabangan dan perulangan di template dengan @if, @for, dan @switch."
---
 
## General
 
Control flow dipakai untuk menentukan apa yang muncul di halaman. `@if` memilih berdasarkan kondisi, `@for` mengulang tampilan untuk setiap data, dan `@switch` memilih salah satu dari beberapa kemungkinan nilai.
 
Sintaks ini menggantikan cara lama (`*ngIf`, `*ngFor`, `[ngSwitch]`) untuk kode baru. Perhitungan yang rumit tetap lebih baik ditulis di TypeScript.
 
## Attribute
 
| Sintaks | Fungsi |
|---|---|
| `@if` | Menampilkan blok jika kondisi benar |
| `@else if` / `@else` | Kondisi tambahan / cadangan |
| `@for ...; track` | Perulangan |
| `$index` | Variabel bantu perulangan |
| `@empty` | Saat data kosong |
| `@switch` | Pemilihan berdasarkan nilai |
 
## Example
 
### Code Snippet 1: Percabangan nilai
 
```html
@if (score() > 90) {
 <p>A</p>
} @else if (score() > 75) {
 <p>B</p>
} @else {
 <p>C</p>
}
```
 
Syaratnya dicek satu per satu dari atas.
 
### Code Snippet 2: Tampil atau sembunyi
 
```html
@if (show()) {
 <p>Terlihat</p>
} @else {
 <p>Tersembunyi</p>
}
```
 
Isi yang tampil mengikuti nilai `show()`.
 
### Code Snippet 3: Perulangan
 
```html
@for (item of items(); track item.id; let i = $index) {
 <li>{{ i + 1 }}. {{ item.label }}</li>
} @empty {
 <li>Tidak ada data</li>
}
```
 
Tiap data punya identitas tetap saat diulang.
 
### Code Snippet 4: Switch
 
```html
@switch (status()) {
 @case ('pending') { <p>Menunggu</p> }
 @case ('done') { <p>Selesai</p> }
 @default { <p>Tidak diketahui</p> }
}
```
 
Tidak perlu menulis `break`.
 
### Code Snippet 5: Toggle dengan signal
 
```typescript
@Component({
 selector: 'app-root',
 template: `
   <button (click)="show.set(!show())">Toggle</button>
   @if (show()) { <p>Terlihat</p> } @else { <p>Tersembunyi</p> }
 `,
})
export class App {
 show = signal(true);
}
```
 
Ini contoh komponen utuh, hanya baris import yang tidak ditulis.
 
## Security and Privacy
 
- Nilai yang ditampilkan di dalam blok `@if`, `@for`, atau `@switch` tetap dibersihkan Angular lewat binding.
- Jangan memasukkan input tak terpercaya ke `bypassSecurityTrust...`.
 
## Technical Summary
 
- Jangan mengubah data dari dalam blok tampilan.
- `track item.id` untuk objek, sedangkan `track item` untuk nilai sederhana yang tidak kembar.
 
## Spesifications
 
Control flow sudah termasuk dalam compiler template Angular, jadi tidak perlu diimpor.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Signals | Dibaca dengan memanggilnya, misalnya `show()` |
| `*ngIf`, `*ngFor`, `[ngSwitch]` | Masih didukung, tetapi kode baru disarankan memakai sintaks baru |
| Angular 17+ | Sintaks baru disarankan mulai versi ini |
 
## Reference
 
- W3Schools. (n.d.). *Angular control flow*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_control_flow.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
