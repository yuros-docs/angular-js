---
date: 2026-12-27 22:30:00 +0700
title: "Angular Styling"
group: "Angular"
sorts: 8
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara mengatur penampilan komponen lewat binding class dan style, encapsulation, dan CSS variables."
---
 
## General
 
Materi ini tentang mengatur penampilan komponen. Class bisa dinyalakan dengan `[class.nama]` atau `[ngClass]`, sedangkan nilai CSS bisa diubah dengan `[style.properti]` atau `[ngStyle]`.
 
CSS milik sebuah komponen secara bawaan tidak memengaruhi komponen lain, dan ini disebut *encapsulation*. Untuk mengganti tema, misalnya terang dan gelap, CSS variables sangat membantu.
 
## Attribute
 
| Atribut / Selector | Fungsi |
|---|---|
| `[class.active]` | Toggle satu class |
| `[style.color]` | Mengatur satu style |
| `[ngClass]` / `[ngStyle]` | Beberapa class / style |
| `:host` | Elemen pembungkus komponen |
| `:host-context()` | Menyesuaikan dengan elemen induk |
| `encapsulation` | Mode isolasi style |
 
## Example
 
### Code Snippet 1: Class binding
 
```html
<div [class.highlight]="isOn()">Kotak</div>
```
 
Pakai nilai boolean sungguhan, jangan teks `"false"`.
 
### Code Snippet 2: Style binding
 
```html
<div [style.color]="color()" [style.padding.px]="pad()">Teks</div>
```
 
Tambahan `.px` otomatis memberi satuan.
 
### Code Snippet 3: ngClass dan ngStyle
 
```html
<div [ngClass]="{ big: big(), rounded: rounded() }"
    [ngStyle]="{ color: color(), fontSize: size() + 'px' }">Contoh</div>
```
 
`NgClass` dan `NgStyle` perlu diimpor di komponen.
 
### Code Snippet 4: :host
 
```css
:host { display: block; }
:host(.dense) { padding: 4px; }
:host-context(.theme-dark) { color: #eee; }
```
 
Komponen bisa ditata tanpa CSS-nya menyebar ke seluruh halaman.
 
### Code Snippet 5: Tema dengan CSS variables
 
```css
:host { --bg: #fff; --fg: #222; }
.theme-dark { --bg: #121212; --fg: #eee; }
.box { background: var(--bg); color: var(--fg); }
```
 
Template-nya: `<div [class.theme-dark]="dark()"><div class="box">Isi</div></div>`
 
## Security and Privacy
 
- Angular membersihkan nilai berbahaya sebelum ditulis ke DOM.
- Jangan melewati perlindungan itu untuk style atau HTML yang berasal dari pengguna.
 
## Technical Summary
 
- Lebih rapi memakai class daripada banyak inline style.
- `prefers-color-scheme` bisa dipakai untuk mengikuti tema perangkat.
 
## Spesifications
 
Ada tiga mode encapsulation: `ViewEncapsulation.Emulated` (bawaan), `None`, dan `ShadowDom`.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| CommonModule | Untuk `ngClass` dan `ngStyle` |
| CSS variables | Untuk tema |
| `prefers-color-scheme` | Mengikuti preferensi tema pengguna |
 
## Reference
 
- W3Schools. (n.d.). *Angular styling*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_css_styling.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp