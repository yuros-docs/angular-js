---
date: 2026-12-27T22:30:00+07:00
title: "Angular App Bootstrap & Providers"
group: "Angular"
sorts: 9
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara menyalakan aplikasi dengan komponen utama standalone dan mendaftarkan provider."
---
 
## General
 
*Bootstrap* di Angular berarti menyalakan aplikasi. Fungsinya `bootstrapApplication()`, yang menjalankan komponen utama sekaligus mendaftarkan **provider**, yaitu petunjuk bagi Angular tentang cara menyediakan suatu layanan.
 
Layanan yang dipakai di mana-mana, seperti Router, didaftarkan saat awal. Layanan yang hanya untuk satu bagian bisa didaftarkan pada route-nya. Dengan lazy loading, aplikasi juga lebih cepat tampil pertama kali.
 
## Attribute
 
| API | Fungsi |
|---|---|
| `bootstrapApplication()` | Menjalankan aplikasi |
| `providers` | Daftar provider |
| `provideRouter()` | Mengaktifkan routing |
| `provideHttpClient()` | Mengatur HttpClient |
| `Routes` | Tipe daftar route |
 
## Example
 
### Code Snippet 1: Bootstrap dasar
 
```typescript
bootstrapApplication(App);
```
 
Komponen utama `App` dijalankan.
 
### Code Snippet 2: Provider global
 
```typescript
bootstrapApplication(App, {
 providers: [provideRouter(routes), provideHttpClient()],
});
```
 
Seluruh bagian aplikasi bisa memakai Router dan HttpClient.
 
### Code Snippet 3: Routes dan bootstrap
 
```typescript
const routes: Routes = [
 { path: '', component: Home },
];
 
bootstrapApplication(App, {
 providers: [provideRouter(routes)],
});
```
 
Daftar route diberikan ke Router saat aplikasi dinyalakan.
 
### Code Snippet 4: Provider pada route
 
```typescript
const routes: Routes = [
 {
   path: 'admin',
   providers: [provideHttpClient()],
   loadComponent: () => import('./admin').then(m => m.Admin),
 },
];
```
 
Provider tambahan hanya berlaku di bagian admin.
 
### Code Snippet 5: Token konfigurasi
 
```typescript
export const APP_NAME = new InjectionToken<string>('APP_NAME');
 
bootstrapApplication(App, {
 providers: [{ provide: APP_NAME, useValue: 'Toko Online' }],
});
```
 
Untuk mengambil nilainya, pakai `inject(APP_NAME)`.
 
## Security and Privacy
 
- Pengaturan keamanan seperti interceptor dapat didaftarkan saat bootstrap.
- Untuk perlindungan tambahan terhadap XSS, aktifkan Content Security Policy (CSP) dan pertimbangkan Trusted Types.
 
## Technical Summary
 
- Daftarkan provider hanya di bagian yang memerlukan.
- Provider yang didaftarkan lagi di route bisa membuat salinan layanan baru.
 
## Spesifications
 
Fungsi `bootstrapApplication` ada di `@angular/platform-browser`.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Router | Lewat `provideRouter()` |
| HttpClient | Lewat `provideHttpClient()` |
| NgModule lama | Diganti dengan fungsi provider pada aplikasi standalone |
 
## Reference
 
- W3Schools. (n.d.). *Angular app bootstrap & providers*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_app_bootstrap.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
