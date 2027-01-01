---
date: 2026-12-26T14:10:00+07:00
title: "AngularJS Routing"
group: "AngularJS"
sorts: 18 
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of AngularJS Routing using the ngRoute module, ng-view directive, $routeProvider, controllers, inline templates, and the otherwise method with 5 custom code examples."
---

## General

Dalam **AngularJS**, jika kita ingin berpindah antar halaman dalam sebuah aplikasi **SPA (*Single Page Application*)** tanpa memuat ulang seluruh halaman (*no page reloading*), kita dapat menggunakan modul **`ngRoute`**. Modul ini mengatur navigasi dan menampilkan konten halaman yang berbeda di dalam satu wadah utama.

Untuk menggunakannya, kita harus memuat pustaka `angular-route.js`, menambahkan `"ngRoute"` sebagai dependensi pada modul aplikasi, menyediakan satu kontainer tampilan dengan direktif **`ng-view`**, dan mengonfigurasi rute menggunakan layanan **`$routeProvider`** di dalam blok `app.config()`.

## Attribute

- `ngRoute` : Modul eksternal AngularJS (`angular-route.js`) yang menyediakan fitur *routing* untuk SPA.
- `ng-view` : Direktif wadah (*placeholder*) tempat konten rute ditampilkan. Hanya boleh ada **satu** `ng-view` dalam satu aplikasi (dapat ditulis sebagai `<div ng-view></div>`, `<ng-view></ng-view>`, atau `<div class="ng-view"></div>`).
- `$routeProvider` : Layanan konfigurasi di dalam `app.config()` untuk menentukan aturan perpindahan halaman.
- `.when(path, route)` : Menentukan halaman/template yang akan dimuat ketika URL cocok dengan `path`.
- `.otherwise(params)` : Menentukan rute bawaan (*fallback*) jika tidak ada URL yang cocok dengan daftar `.when()`.
- `templateUrl` : Menunjuk ke file HTML eksternal sebagai konten tampilan.
- `template` : Menulis kode HTML secara langsung (*inline*) di dalam konfigurasi rute.
- `controller` : Menghubungkan sebuah *controller* (`$scope`) ke tampilan rute tertentu.

## Example

Berikut adalah 5 contoh kode orisinal implementasi **AngularJS Routing** di luar contoh bawaan W3Schools (*red/green/blue*, *London/Paris*, dan *Banana/Tomato*).

#### code snipet 1 — Routing Dasar dengan `templateUrl`
Menghubungkan navigasi menu profil kampus ke file HTML terpisah:
```html
<body ng-app="kampusApp">
  <a href="#/!">Beranda</a>
  <a href="#!profil">Profil</a>
  <a href="#!kontak">Kontak</a>

  <div ng-view></div>

  <script>
    var app = angular.module("kampusApp", ["ngRoute"]);
    app.config(function($routeProvider) {
      $routeProvider
        .when("/", { templateUrl: "beranda.htm" })
        .when("/profil", { templateUrl: "profil.htm" })
        .when("/kontak", { templateUrl: "kontak.htm" });
    });
  </script>
</body>
```

#### code snipet 2 — Variasi Penulisan Direktif `ng-view`
Tiga cara valid untuk meletakkan wadah *routing* di dalam HTML:
```html
<!-- Cara 1: Sebagai atribut -->
<div ng-view></div>

<!-- Cara 2: Sebagai elemen tag -->
<ng-view></ng-view>

<!-- Cara 3: Sebagai class CSS -->
<div class="ng-view"></div>
```

#### code snipet 3 — Menambahkan Controller pada Setiap Rute
Mengirimkan data dinamis melalui `$scope` ke masing-masing halaman:
```javascript
var app = angular.module("tokoApp", ["ngRoute"]);
app.config(function($routeProvider) {
  $routeProvider
    .when("/laptop", {
      templateUrl: "laptop.htm",
      controller: "laptopCtrl"
    })
    .when("/hp", {
      templateUrl: "hp.htm",
      controller: "hpCtrl"
    });
});

app.controller("laptopCtrl", function($scope) {
  $scope.pesan = "Katalog Laptop Terbaru 2026";
});
app.controller("hpCtrl", function($scope) {
  $scope.pesan = "Promo Smartphone Terbaik";
});
```

#### code snipet 4 — Routing Menggunakan Inline `template`
Menulis HTML langsung di properti `template` tanpa file terpisah:
```javascript
var app = angular.module("infoApp", ["ngRoute"]);
app.config(function($routeProvider) {
  $routeProvider
    .when("/", {
      template: "<h1>Menu Utama</h1><p>Pilih kategori minuman di atas.</p>"
    })
    .when("/kopi", {
      template: "<h1>Kopi</h1><p>Tersedia espresso, latte, dan americano.</p>"
    })
    .when("/teh", {
      template: "<h1>Teh</h1><p>Tersedia teh hijau, melati, dan lemon tea.</p>"
    });
});
```

#### code snipet 5 — Menangani Rute Tidak Dikenal dengan `.otherwise()`
Menampilkan pesan default saat tautan tidak cocok dengan rute mana pun:
```javascript
var app = angular.module("portalApp", ["ngRoute"]);
app.config(function($routeProvider) {
  $routeProvider
    .when("/jadwal", {
      template: "<h1>Jadwal Kuliah</h1><p>Senin - Jumat, 08.00 - 15.00</p>"
    })
    .when("/nilai", {
      template: "<h1>Transkrip Nilai</h1><p>IPK Semester ini: 3.85</p>"
    })
    .otherwise({
      template: "<h1>Halaman Tidak Ditemukan</h1><p>Silakan pilih menu yang tersedia.</p>"
    });
});
```

## Security and Privacy

Saat menggunakan properti `template` atau ekspresi AngularJS di dalam tampilan, pastikan konten HTML tidak berasal langsung dari input pengguna yang belum disanitasi untuk mencegah kerentanan *Cross-Site Scripting (XSS)*. Selain itu, gunakan pustaka dari CDN tepercaya dan pertimbangkan migrasi ke framework modern karena AngularJS 1.x sudah memasuki masa *End of Life (EOL)*.

## Technical Summary

- Modul `ngRoute` memungkinkan navigasi *Single Page Application* (SPA) tanpa reload halaman.
- Setiap aplikasi hanya boleh memiliki satu kontainer `ng-view`.
- Gunakan `templateUrl` untuk halaman yang kompleks, `template` untuk konten ringkas, `controller` untuk logika/data per rute, dan `.otherwise()` sebagai halaman *fallback*.

## Spesifications

- **Framework:** AngularJS 1.6.9 (`angular-route.js`)
- **Konsep:** Client-side Routing, SPA (Single Page Application)

## Compability

| Browser | Status Kompatibilitas |
| :--- | :--- |
| Chrome / Edge / Firefox / Safari | Didukung |
| Internet Explorer 9–11 | Didukung (AngularJS 1.6.x) |

## Reference

- W3Schools. (n.d.). *AngularJS Routing*. W3Schools Online Web Tutorials. https://www.w3schools.com/angular/angular_routing.asp
- AngularJS Docs. (n.d.). *ngRoute Module*. https://docs.angularjs.org/api/ngRoute
