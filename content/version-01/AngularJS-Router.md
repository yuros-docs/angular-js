---
date: 2026-12-27T22:30:00+07:00
title: "Angular Router"
group: "Angular"
sorts: 3
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara memasangkan URL dengan komponen serta mengatur perpindahan halaman."
---
 
## General
 
Router bertugas mencocokkan alamat URL dengan halaman yang harus ditampilkan. Pengguna bisa pindah halaman tanpa aplikasi dimuat ulang.
 
Daftar alamat ditulis dalam `routes`, halamannya muncul di `<router-outlet>`, dan perpindahannya memakai `routerLink`. URL juga bisa membawa nilai, contohnya `product/:id`. Ada pula *lazy loading* agar kode halaman diambil saat dibuka saja, serta *guard* untuk mengizinkan atau menolak akses.
 
## Attribute
 
| Atribut / API | Fungsi |
|---|---|
| `routerLink` | Tujuan navigasi |
| `routerLinkActive` | Menambah class pada tautan aktif |
| `routerLinkActiveOptions` | `{ exact: true }` untuk tautan root |
| `loadComponent` | Lazy loading komponen |
| `canActivate` | Memasang guard |
| `withHashLocation()` | URL berbentuk `/#/path` |
 
## Example
 
### Code Snippet 1: Konfigurasi route
 
```typescript
const routes: Routes = [
 { path: '', component: Home },
 { path: 'about', component: About },
];
 
bootstrapApplication(App, { providers: [provideRouter(routes)] });
```
 
Contoh ini mendaftarkan dua halaman.
 
### Code Snippet 2: Navigasi
 
```html
<a routerLink="/" routerLinkActive="active"
  [routerLinkActiveOptions]="{ exact: true }">Home</a>
<a routerLink="/about" routerLinkActive="active">About</a>
<router-outlet />
```
 
`RouterOutlet`, `RouterLink`, dan `RouterLinkActive` harus diimpor oleh komponennya.
 
### Code Snippet 3: Membaca parameter URL
 
```typescript
private route = inject(ActivatedRoute);
id = '';
 
ngOnInit() {
 this.id = this.route.snapshot.paramMap.get('id') ?? '';
}
```
 
Nilai diambil sekali. Kalau parameter bisa berubah di komponen yang sama, berlangganan ke `paramMap`.
 
### Code Snippet 4: Lazy loading
 
```typescript
{
 path: 'about',
 loadComponent: () => import('./about').then(m => m.About),
}
```
 
Kode `about` baru diambil ketika halamannya dibuka.
 
### Code Snippet 5: Route guard
 
```typescript
export const authGuard = () => {
 if (loggedIn) return true;
 return inject(Router).createUrlTree(['/']);
};
// { path: 'protected', component: Protected, canActivate: [authGuard] }
```
 
Kalau belum login, pengguna diarahkan ke halaman utama. `loggedIn` adalah variabel contoh.
 
## Security and Privacy
 
- Guard dipakai untuk mengizinkan, menolak, atau mengalihkan navigasi ke halaman tertentu.
- Untuk tautan yang berisi URL, pakai property binding agar Angular bisa membersihkannya.
 
## Technical Summary
 
- Route `**` ditaruh paling bawah.
- Kalau server belum diatur, me-refresh halaman dalam bisa menghasilkan error 404.
 
## Spesifications
 
Fitur ini ada di paket `@angular/router`. Secara standar URL memakai History API, dan mode hash bisa dipakai lewat `withHashLocation()`.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Komponen standalone | Mengimpor `RouterOutlet` dan `RouterLink` |
| Web server | Tanpa rewrite, refresh pada URL dalam bisa 404 |
| Sandbox/runner | Gunakan `withHashLocation()` |
 
## Reference
 
- W3Schools. (n.d.). *Angular router*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_router.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
