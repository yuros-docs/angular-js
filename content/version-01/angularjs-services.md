---
date: 2026-12-25 10:00:00+07:00
title: "AngularJS Services"
group: "AngularJS"
sorts: 21
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to using built-in and custom services in AngularJS, including dependency injection, $location, $http, $timeout, $interval, and filter integration."
---

## General
Dalam AngularJS, **service** adalah sebuah fungsi atau objek yang tersedia dan terbatas hanya untuk aplikasi AngularJS terkait. AngularJS menyediakan sekitar 30 layanan bawaan (*built-in services*) dan juga memungkinkan pengembang membuat layanan kustom sendiri.

Untuk menggunakan sebuah service di dalam controller, directive, filter, atau service lain, layanan tersebut harus disuntikkan sebagai **dependensi** (*dependency injection*). Contohnya, layanan `$location` disuntikkan ke controller untuk mengakses informasi lokasi halaman web saat ini.

Mengapa menggunakan service bawaan AngularJS daripada objek DOM biasa? Karena AngularJS secara terus-menerus mengawasi aplikasi dan menangani perubahan serta event. Menggunakan `$location` alih-alih `window.location` memastikan perubahan URL dan navigasi tertangani dengan benar di dalam siklus hidup AngularJS.

Beberapa layanan bawaan yang umum digunakan:
- `$location`: mengembalikan informasi tentang lokasi halaman web saat ini.
- `$http`: membuat permintaan ke server dan menangani respons untuk aplikasi.
- `$timeout`: versi AngularJS dari `window.setTimeout` yang aman terhadap *digest cycle*.
- `$interval`: versi AngularJS dari `window.setInterval` untuk eksekusi berulang berkala.

Untuk membuat layanan kustom, kita mendaftarkannya ke modul menggunakan `app.service()`, lalu menyuntikkannya ke controller atau filter.

## Attribute
Atribut dan komponen utama dalam penggunaan service pada AngularJS:

- **`angular.module('namaApp', [])`**: Mendefinisikan modul utama aplikasi AngularJS.
- **`app.service('namaService', fungsiKonstruktor)`**: Mendaftarkan custom service ke dalam modul. Service diinstansiasi menggunakan kata kunci `new`.
- **`app.controller('namaCtrl', function($scope, service) { ... })`**: Mendefinisikan controller dengan menyuntikkan `$scope` dan service sebagai parameter.
- **`app.filter('namaFilter', ['service', function(service) { ... }])`**: Mendefinisikan filter dengan dependensi service menggunakan *array annotation* agar aman saat minifikasi.
- **`$location.absUrl()`**: Mengembalikan URL lengkap halaman saat ini.
- **`$http.get(url).then(callback)`**: Mengirim permintaan HTTP GET dan menangani respons asinkron melalui promise `.then()`.
- **`$timeout(fn, delay)`**: Menjadwalkan eksekusi fungsi `fn` setelah `delay` milidetik dan otomatis memicu pembaruan tampilan.
- **`$interval(fn, delay)`**: Menjalankan fungsi `fn` secara berulang setiap `delay` milidetik.
- **`this` di dalam `app.service()`**: Merujuk pada instance service yang akan dibuat; properti/metode yang ditempelkan ke `this` akan tersedia bagi pengguna service.

## Example

###  code snipet 1

```javascript
var app = angular.module('appCuaca', []);

app.controller('ctrlLokasi', function($scope, $location) {
    $scope.hostAplikasi = $location.host();
    $scope.protokol = $location.protocol();
    $scope.pathAktif = $location.path();
});
```

Output (pada tampilan HTML dengan `{{hostAplikasi}}`, `{{protokol}}`, `{{pathAktif}}`):

```text
localhost
http
/dashboard/cuaca
```

###  code snipet 2

```javascript
var app = angular.module('appProfil', []);

app.controller('ctrlProfil', function($scope, $http) {
    $scope.statusMuat = "Memuat profil...";
    $http.get('data/pengguna.json').then(function(respons) {
        $scope.pengguna = respons.data;
        $scope.statusMuat = "Selesai";
    });
});
```

Output (pada tampilan HTML saat data JSON `{ "nama": "Sari", "kota": "Yogyakarta" }` dimuat):

```text
Status: Selesai
Nama: Sari
Kota: Yogyakarta
```

###  code snipet 3

```javascript
var app = angular.module('appNotifikasi', []);

app.controller('ctrlNotif', function($scope, $timeout) {
    $scope.pesan = "Menyimpan draf...";
    $timeout(function() {
        $scope.pesan = "Draf berhasil disimpan otomatis.";
    }, 2000);
});
```

Output (pada tampilan HTML dengan `{{pesan}}`):

```text
Menyimpan draf...
```
*(Setelah 2 detik, teks berubah menjadi: "Draf berhasil disimpan otomatis.")*

###  code snipet 4

```javascript
var app = angular.module('appTimer', []);

app.controller('ctrlTimer', function($scope, $interval) {
    $scope.detikBerjalan = 0;

    var proses = $interval(function() {
        $scope.detikBerjalan++;
    }, 1000);

    $scope.hentikan = function() {
        $interval.cancel(proses);
    };
});
```

Output (pada tampilan HTML dengan `{{detikBerjalan}}`):

```text
0
```
*(Nilai bertambah setiap detik: 1, 2, 3, ... hingga fungsi `hentikan()` dipanggil)*

###  code snipet 5

```javascript
var app = angular.module('appPajak', []);

// Custom service untuk menghitung PPN
app.service('kalkulatorPajak', function() {
    this.hitungPPN = function(hargaDasar) {
        return hargaDasar * 0.11;
    };
});

// Menggunakan custom service di dalam filter
app.filter('formatPPN', ['kalkulatorPajak', function(kalkulatorPajak) {
    return function(input) {
        var pajak = kalkulatorPajak.hitungPPN(input);
        return "Rp" + pajak.toFixed(0);
    };
}]);

app.controller('ctrlHarga', function($scope) {
    $scope.hargaBarang = 500000;
});
```

Output (pada tampilan HTML dengan `{{hargaBarang | formatPPN}}`):

```text
Rp55000
```

## Security and Privacy
- **Penggunaan HTTPS pada `$http`**: Selalu gunakan protokol HTTPS untuk permintaan data sensitif agar tidak rentan terhadap serangan *man-in-the-middle*.
- **Pencegahan XSS**: AngularJS memiliki perlindungan bawaan melalui *Strict Contextual Escaping* (`$sce`). Hindari penggunaan `ng-bind-html` pada data respons `$http` tanpa sanitasi yang memadai.
- **Kerahasiaan API Key**: Jangan menyimpan kunci rahasia atau token autentikasi permanen di dalam kode service sisi klien karena seluruh kode JavaScript dapat dilihat oleh pengguna melalui browser.
- **Manajemen Memori `$interval`**: Pastikan `$interval` selalu dibatalkan (`$interval.cancel`) saat scope dihancurkan (`$scope.$on('$destroy', ...)`) agar tidak terjadi kebocoran memori dan eksekusi latar belakang yang tak berujung.
- **Validasi Data Respons**: Data dari `$http` harus divalidasi sebelum ditampilkan atau diproses agar tidak memicu perilaku tak terduga.

## Technical Summary
- **Dependency Injection (DI)**: AngularJS membaca nama parameter fungsi untuk menyuntikkan service, tetapi saat kode diminifikasi (*minification*), disarankan memakai *array syntax* `['$http', function($http) {}]` atau `$inject`.
- **Siklus Digest**: `$timeout` dan `$interval` otomatis memanggil `$scope.$apply()` di dalamnya, sehingga perubahan variabel `$scope` langsung tercermin di tampilan. Sebaliknya, `setTimeout`/`setInterval` native tidak memicu pembaruan tampilan.
- **`service` vs `factory`**: `app.service()` menerima fungsi konstruktor dan dijalankan dengan `new`, sedangkan `app.factory()` menerima fungsi biasa yang mengembalikan objek/literal.
- **Asinkron `$http`**: Mengembalikan promise dengan metode `.then(success, error)` atau `.success()`/`.error()` (pada AngularJS 1.x awal).
- **Singleton**: Semua service di AngularJS bersifat *singleton* per aplikasi (satu instance dibagi ke seluruh controller dan filter).

## Spesifications
- **Framework**: AngularJS 1.x (JavaScript MVC Framework).
- **Bahasa**: JavaScript (ES5/ES6).
- **Modul Inti**: `ng` (sudah termasuk `$location`, `$http`, `$timeout`, `$interval`).
- **Mekanisme Pembuatan Service**: `module.service(name, constructor)`, `module.factory(name, fn)`, `module.provider(name, fn)`.
- **Status Dukungan**: AngularJS 1.x telah mencapai *End of Life* (EOL) sejak Januari 2022; proyek baru disarankan memakai Angular modern (v2+).
- **Jumlah Layanan Bawaan**: Sekitar 30 layanan bawaan (`$anchorScroll`, `$animate`, `$cacheFactory`, `$compile`, `$controller`, `$document`, `$exceptionHandler`, `$filter`, `$http`, `$interpolate`, `$interval`, `$location`, `$log`, `$parse`, `$q`, `$rootElement`, `$rootScope`, `$sce`, `$templateCache`, `$timeout`, `$window`, dll.).

## Compability

| Fitur AngularJS 1.x | AngularJS 1.x | Angular Modern (v2+) | Vanilla JS / DOM | Catatan Kompatibilitas |
|---|---|---|---|---|
| `$location` | Didukung | Diganti `Router` / `Location` | `window.location` | `$location` sinkron dengan digest cycle; `window.location` tidak. |
| `$http` | Didukung | Diganti `HttpClient` | `fetch()` / `XMLHttpRequest` | `$http` berbasis promise (mirip `fetch`), `HttpClient` memakai RxJS `Observable`. |
| `$timeout` | Didukung | `setTimeout` + Zone.js / signal | `setTimeout` | `$timeout` memicu digest; `setTimeout` biasa tidak memperbarui UI AngularJS. |
| `$interval` | Didukung | `interval()` RxJS | `setInterval` | `$interval` mengembalikan promise dan terintegrasi digest cycle. |
| `app.service()` | Didukung | `@Injectable()` DI | Class / Singleton manual | Konsep DI tetap ada di Angular modern dengan dekorator TypeScript. |
| Filter dengan service | Didukung (`app.filter`) | Diganti `Pipe` | Fungsi biasa | Pipe di Angular modern bersifat *pure/impure* dan di-cache. |

## Reference

- W3Schools. (n.d.). *AngularJS services*. W3Schools. https://www.w3schools.com/angularjs/angularjs_services.asp
