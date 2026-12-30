---
date: 2026-12-27T22:30:00+07:00
title: "Angular Lists"
group: "Angular"
sorts: 1
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara menampilkan daftar data pada template Angular memakai @for, track, dan @empty."
---
 
## General
 
Materi ini membahas cara menampilkan banyak data sekaligus, misalnya daftar nama atau produk. Di Angular versi baru, caranya memakai `@for`.
 
Setiap data perlu diberi penanda lewat `track` supaya Angular tahu baris mana yang berubah dan tidak menggambar ulang semuanya. Kalau datanya kosong, bagian `@empty` yang muncul. Datanya biasa disimpan di *signal*, lalu diganti dengan array baru memakai `set()` atau `update()`. Untuk mencari atau mengurutkan, buat salinan hasilnya dengan `computed()` agar data asli tidak berubah.
 
## Attribute
 
| Atribut / Sintaks | Fungsi |
|---|---|
| `track` | Kunci unik setiap data, misalnya `item.id` |
| `$index` | Nomor urut data, dimulai dari 0 |
| `@empty` | Tampilan ketika data kosong |
| `signal()` | Menyimpan state yang reaktif |
| `computed()` | Menghasilkan nilai turunan dari signal |
| `trackBy` | Padanan `track` pada sintaks lama `*ngFor` |
 
## Example
 
### Code Snippet 1: Daftar dasar
 
```html
<ul>
 @for (item of items(); track item) {
   <li>{{ item }}</li>
 } @empty {
   <li>Tidak ada data</li>
 }
</ul>
```
 
Setiap isi `items` ditampilkan, dan kalau kosong muncul pesan pengganti.
 
### Code Snippet 2: Nomor urut
 
```html
@for (item of items(); track item; let i = $index) {
 <p>{{ i + 1 }}. {{ item }}</p>
}
```
 
Karena `$index` dihitung dari 0, angkanya ditambah 1.
 
### Code Snippet 3: Menambah dan menghapus data
 
```typescript
items = signal(['Angular', 'React']);
 
add()   { this.items.update(list => [...list, 'Vue']); }
clear() { this.items.set([]); }
```
 
Yang dibuat adalah array baru, array lama tidak diutak-atik. Kalau memakai `track item`, tiap nilai tidak boleh kembar.
 
### Code Snippet 4: Track dengan id
 
```html
@for (user of users(); track user.id) {
 <li>{{ user.name }}</li>
}
```
 
Dengan `id` yang tetap, elemen DOM tidak tertukar walaupun urutannya berubah.
 
### Code Snippet 5: Filter dengan computed
 
```typescript
query = signal('');
items = signal(['Angular', 'React', 'Vue']);
 
view = computed(() =>
 this.items().filter(x => x.toLowerCase().includes(this.query().toLowerCase()))
);
```
 
Setiap `query` atau `items` berubah, `view` otomatis dihitung lagi.
 
## Security and Privacy
 
- Angular membersihkan (*sanitize*) nilai yang diikat ke template untuk mencegah serangan XSS.
- Kalau daftar berisi HTML atau URL, tampilkan lewat property binding, jangan dirangkai sebagai teks.
 
## Technical Summary
 
- Untuk data berupa objek, pakai id sebagai `track` dan pastikan tidak ada yang kembar.
- Hitungan yang berat sebaiknya dikerjakan di `computed()`, bukan di HTML.
 
## Spesifications
 
`@for` sudah menjadi *control flow* bawaan template sejak Angular 17, jadi tidak ada modul yang perlu diimpor.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Signals | Menyimpan data daftar dan turunannya dengan `computed()` |
| `*ngFor` | Cara lama; `trackBy` setara dengan `track` |
| CommonModule | Diperlukan untuk pipe seperti `currency` |
 
## Reference
 
- W3Schools. (n.d.). *Angular lists*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_lists.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
