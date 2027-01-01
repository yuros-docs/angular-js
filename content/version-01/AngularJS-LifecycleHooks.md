---
date: 2026-12-27T22:30:00+07:00
title: "Angular Lifecycle Hooks"
group: "Angular"
sorts: 7
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara menjalankan kode di tiap tahap hidup komponen, mulai dibuat sampai dihapus."
---
 
## General
 
Lifecycle hooks adalah method yang otomatis dipanggil Angular pada tahap tertentu, sejak komponen dibuat sampai dihapus.
 
`ngOnChanges` berjalan saat input berubah, `ngOnInit` untuk persiapan awal, `ngAfterViewInit` saat tampilan sudah siap diakses, dan `ngOnDestroy` saat komponen akan hilang. Tahap terakhir ini penting untuk mematikan timer atau langganan data yang masih berjalan.
 
## Attribute
 
| Hook / API | Kapan / Fungsi |
|---|---|
| `ngOnChanges` | Saat input berubah |
| `ngOnInit` | Sekali setelah inisialisasi input |
| `ngAfterViewInit` | Sekali setelah view siap |
| `ngOnDestroy` | Sebelum komponen dihapus |
| `@ViewChild` | Referensi ke elemen di template |
| `SimpleChanges` | Nilai lama dan baru dari input |
 
## Example
 
### Code Snippet 1: ngOnInit
 
```typescript
export class Profile implements OnInit {
  status = signal('');
  ngOnInit() { this.status.set('Siap'); }
}
```
 
Di sinilah logika persiapan ditaruh.
 
### Code Snippet 2: ngOnChanges
 
```typescript
export class Child implements OnChanges {
  @Input() text = '';
  ngOnChanges(changes: SimpleChanges) {
    const c = changes['text'];
    console.log(c.previousValue, '->', c.currentValue);
  }
}
```
 
Nilai sebelumnya dan nilai terbaru bisa dibandingkan.
 
### Code Snippet 3: ngAfterViewInit
 
```typescript
// template: <input #box>
export class Search implements AfterViewInit {
  @ViewChild('box') box!: ElementRef<HTMLInputElement>;
  ngAfterViewInit() { this.box.nativeElement.focus(); }
}
```
 
Begitu tampilan siap, kursor langsung diarahkan ke input.
 
### Code Snippet 4: ngOnDestroy
 
```typescript
export class Timer implements OnInit, OnDestroy {
  seconds = signal(0);
  private id?: ReturnType<typeof setInterval>;
 
  ngOnInit() { this.id = setInterval(() => this.seconds.update(s => s + 1), 1000); }
  ngOnDestroy() { clearInterval(this.id); }
}
```
 
Timer dimatikan supaya memori tidak bocor.
 
### Code Snippet 5: Membersihkan event listener
 
```typescript
export class Resize implements OnInit, OnDestroy {
  private onResize = () => console.log(window.innerWidth);
 
  ngOnInit() { window.addEventListener('resize', this.onResize); }
  ngOnDestroy() { window.removeEventListener('resize', this.onResize); }
}
```
 
Listener yang dipasang sendiri harus dilepas sendiri.
 
## Security and Privacy
 
- Bersihkan timer, subscription, dan event listener di `ngOnDestroy` agar tidak terus berjalan.
 
## Technical Summary
 
- Elemen DOM jangan diakses di constructor.
- Hindari proses berat di `ngOnChanges`.
- `takeUntilDestroyed()` bisa membantu menghentikan subscription.
 
## Spesifications
 
Interface untuk hook ada di `@angular/core`. Dengan menulis `implements`, TypeScript ikut mengecek nama method-nya.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| `@if` / `*ngIf` | Membuat dan menghapus komponen sehingga hook berjalan |
| OnPush | Perubahan referensi input memicu pemeriksaan |
| Pipe `async` | Mengurangi kebutuhan unsubscribe manual |
 
## Reference
 
- W3Schools. (n.d.). *Angular lifecycle hooks*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_lifecycle.asp
