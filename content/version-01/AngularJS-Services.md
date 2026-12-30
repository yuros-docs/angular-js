---
date: 2026-12-27T22:30:00+07:00
title: "Angular Services & Dependency Injection"
group: "Angular"
sorts: 4
terms: programing
owner: "Rhea Ayudya Shaverina"
description: "Cara memisahkan logika dan data dari komponen memakai service dan dependency injection."
---
 
## General
 
**Service** adalah tempat menaruh logika atau data yang dipakai berulang, supaya komponen tidak terlalu penuh. **Dependency Injection** adalah cara Angular menyediakan service itu untuk bagian yang memerlukannya, sehingga kita tidak membuatnya sendiri dengan `new`.
 
Kalau didaftarkan dengan `providedIn: 'root'`, seluruh aplikasi memakai satu service yang sama. Kalau didaftarkan di `providers` milik komponen, komponen itu dan anaknya mendapat salinan sendiri.
 
## Attribute
 
| API | Fungsi |
|---|---|
| `@Injectable()` | Menandai class yang dapat menerima dependency |
| `providedIn: 'root'` | Singleton tingkat aplikasi |
| `providers` | Mendaftarkan service pada cakupan tertentu |
| `inject()` | Mengambil dependency, termasuk di fungsi guard |
| `InjectionToken` | Kunci unik untuk nilai konfigurasi |
 
## Example
 
### Code Snippet 1: Membuat service
 
```typescript
@Injectable({ providedIn: 'root' })
export class CounterService {
 value = 0;
 inc() { this.value++; }
}
```
 
Data dan aksinya dikumpulkan dalam satu service.
 
### Code Snippet 2: Constructor injection
 
```typescript
export class App {
 constructor(public counter: CounterService) {}
}
```
 
Instance service disediakan otomatis oleh Angular.
 
### Code Snippet 3: Fungsi inject()
 
```typescript
export class App {
 counter = inject(CounterService);
}
```
 
Cara lain yang lebih singkat karena tidak perlu constructor.
 
### Code Snippet 4: Instance per komponen
 
```typescript
@Component({
 selector: 'app-panel',
 providers: [CounterService],
 template: `<button (click)="counter.inc()">{{ counter.value }}</button>`,
})
export class Panel {
 counter = inject(CounterService);
}
```
 
Tiap `Panel` punya hitungan masing-masing.
 
### Code Snippet 5: InjectionToken
 
```typescript
export const API_URL = new InjectionToken<string>('API_URL');
 
// providers: [{ provide: API_URL, useValue: 'https://api.example.com' }]
// di service: private url = inject(API_URL);
```
 
Saat pengujian, nilai konfigurasinya gampang diganti.
 
## Security and Privacy
 
- Penggunaan `DomSanitizer`, misalnya di dalam service, sebaiknya hanya pada kasus khusus yang sudah diperiksa.
- Atur cakupan service sesuai kebutuhan supaya data tidak terbagi ke bagian yang tidak memerlukannya.
 
## Technical Summary
 
- Jangan sampai dua service saling membutuhkan.
- Data di dalam service sebaiknya disimpan privat dan diakses lewat method yang jelas.
 
## Spesifications
 
DI di Angular bertingkat (**hierarkis**): dicari dulu di injector terdekat, baru naik ke induknya.
 
## Compability
 
| Teknologi | Kompatibilitas |
|---|---|
| Komponen | Memakai service lewat DI |
| Router | Guard dapat memakai service dengan `inject()` |
| HttpClient | Service cocok untuk mengambil data |
 
## Reference
 
- W3Schools. (n.d.). *Angular services & dependency injection*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_services.asp
- W3Schools. (n.d.). *Angular security*. Retrieved December 27, 2026, from https://www.w3schools.com/angular/angular_security.asp
