---
date: 2026-12-27T22:30:00+07:00
title: "Angular HttpClient"
group: "Angular"
sorts: 5
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara mengambil dan mengirim data lewat HTTP, menangani kegagalan, dan memakai interceptor."
---
 
## General
 
`HttpClient` dipakai aplikasi untuk mengambil dan mengirim data ke server, biasanya berbentuk JSON. Hasilnya berupa **Observable**, artinya permintaan baru berjalan setelah di-`subscribe()` atau dibaca dengan `async` pipe.
 
Selama menunggu, tampilkan tanda loading. Kalau gagal, beri pesan yang jelas dan kesempatan mencoba lagi. Tombol kirim dimatikan sementara supaya data tidak terkirim dua kali. Urusan yang berlaku untuk semua permintaan, seperti menambah token, bisa ditaruh di **interceptor**.
 
## Attribute
 
| API | Fungsi |
|---|---|
| `provideHttpClient()` | Mendaftarkan dan mengatur HttpClient |
| `get<T>()` / `post<T>()` | Membaca / mengirim data |
| `withInterceptors()` | Mendaftarkan interceptor |
| `HttpParams` / `HttpHeaders` | Parameter query / header |
| `error.status` | Kode status HTTP |
 
## Example
 
### Code Snippet 1: Setup
 
```typescript
bootstrapApplication(App, {
 providers: [provideHttpClient()],
});
```
 
Cukup didaftarkan satu kali saat aplikasi dinyalakan.
 
### Code Snippet 2: GET dengan loading dan error
 
```typescript
private http = inject(HttpClient);
users = signal<User[]>([]);
loading = signal(false);
error = signal('');
 
load() {
 this.loading.set(true);
 this.error.set('');
 this.http.get<User[]>('/api/users').subscribe({
   next: data => { this.users.set(data); this.loading.set(false); },
   error: () => { this.error.set('Gagal memuat'); this.loading.set(false); },
 });
}
```
 
Tampilan ikut diperbarui karena datanya disimpan di signal. `User` adalah tipe data yang kita buat sendiri.
 
### Code Snippet 3: POST
 
```typescript
this.http.post<Post>('/api/posts', { title: 'Halo', body: 'Isi' })
 .subscribe(result => this.result.set(result));
```
 
Objeknya dikirim dalam bentuk JSON.
 
### Code Snippet 4: Parameter query
 
```typescript
const params = new HttpParams().set('q', keyword);
this.http.get('/api/search', { params }).subscribe();
```
 
Cara ini lebih aman daripada menyambung input pengguna langsung ke teks URL.
 
### Code Snippet 5: Interceptor autentikasi
 
```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
 const cloned = req.clone({
   setHeaders: { Authorization: 'Bearer TOKEN' },
 });
 return next(cloned);
};
// provideHttpClient(withInterceptors([authInterceptor]))
```
 
Header ditambahkan ke setiap permintaan. `TOKEN` hanya contoh.
 
## Security and Privacy
 
- Periksa bagian URL yang berasal dari sumber tak terpercaya, dan jangan menempelkan input mentah pengguna ke URL.
- CORS adalah aturan keamanan browser tentang asal mana yang boleh memanggil API.
- Token autentikasi bisa ditambahkan secara terpusat lewat interceptor.
 
## Technical Summary
 
- Mengulang permintaan hanya berguna untuk gangguan sementara seperti error 5xx, bukan 4xx.
- `switchMap` berguna untuk membatalkan pencarian lama.
 
## Spesifications
 
Berasal dari paket `@angular/common/http` dan bekerja dengan Observable dari RxJS.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| REST API | Data umumnya JSON |
| RxJS | Observable dan operator seperti `switchMap` |
| Pipe `async` | Dapat membaca hasil Observable |
 
## Reference
 
- W3Schools. (n.d.). *Angular HttpClient*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_http.asp
