---
date: 2026-12-29T07:26:00+07:00
title: "AngularJS Application"
group: "AngularJS Tutorial"
sorts: 3
terms: "programming"
owner: Safarah Nadia Shifa
description: "An introduction to building basic AngularJS applications using modules, controllers, $scope, and two-way data binding."
---

## General
Aplikasi AngularJS (Angular 1.x) dibangun di atas konsep *module* dan *controller*. Module bertindak sebagai wadah utama yang mendefinisikan aplikasi kita, sementara controller mengatur logika dan data yang akan ditampilkan ke halaman HTML melalui objek `$scope`.

Kekuatan utama AngularJS terletak pada *two-way data binding*. Begitu nilai di input HTML berubah, data di dalam controller ikut berubah secara otomatis, dan sebaliknya—tampilan HTML langsung memperbarui diri tanpa kita perlu menulis kode manipulasi DOM secara manual.

## Attribute
- **`ng-app`**: Directive yang menandai elemen HTML sebagai akar (root) dari aplikasi AngularJS.
- **`ng-controller`**: Menghubungkan elemen HTML dengan fungsi controller tertentu.
- **`ng-model`**: Mengikat nilai elemen form (seperti `<input>`) ke variabel di `$scope`.
- **Ekspresi `{{ }}`**: Menampilkan nilai variabel dari `$scope` langsung ke dalam tampilan HTML.

## Example

### code snipet 1
Struktur dasar module dan controller AngularJS.
```html
<div ng-app="myApp" ng-controller="myCtrl">
  Nama Lengkap: {{firstName + " " + lastName}}
</div>

<script>
var app = angular.module("myApp", []);
app.controller("myCtrl", function($scope) {
  $scope.firstName = "Dina";
  $scope.lastName = "Pratama";
});
</script>
```

### code snipet 2
Two-way data binding menggunakan `ng-model`.
```html
<div ng-app="myApp" ng-controller="myCtrl">
  <input type="text" ng-model="pesan">
  <p>Hasil: {{pesan}}</p>
</div>

<script>
var app = angular.module("myApp", []);
app.controller("myCtrl", function($scope) {
  $scope.pesan = "Halo AngularJS!";
});
</script>
```

### code snipet 3
Menampilkan daftar item menggunakan `ng-repeat`.
```html
<div ng-app="listApp" ng-controller="listCtrl">
  <ul>
    <li ng-repeat="item in daftar">{{item}}</li>
  </ul>
</div>

<script>
angular.module("listApp", []).controller("listCtrl", function($scope) {
  $scope.daftar = ["Buku", "Pena", "Penggaris"];
});
</script>
```

### code snipet 4
Menangani klik tombol dengan `ng-click`.
```html
<div ng-app="counterApp" ng-controller="counterCtrl">
  <button ng-click="tambah()">Tambah</button>
  <span>Jumlah: {{hitung}}</span>
</div>

<script>
angular.module("counterApp", []).controller("counterCtrl", function($scope) {
  $scope.hitung = 0;
  $scope.tambah = function() {
    $scope.hitung++;
  };
});
</script>
```

### code snipet 5
Memisahkan logika aplikasi ke dalam file JavaScript eksternal (`myApp.js`).
```javascript
var app = angular.module("myApp", []);
app.controller("myCtrl", function($scope) {
  $scope.judul = "Aplikasi Modular";
});
```

## Security and Privacy
Perlu diperhatikan bahwa dukungan resmi (Long Term Support) untuk AngularJS 1.x sudah berakhir. Untuk aplikasi produksi baru, sangat disarankan beralih ke Angular modern, React, atau Vue. Jika masih memelihara aplikasi AngularJS lama, selalu hindari menonaktifkan *Strict Contextual Escaping* (`$sce`) untuk mencegah serangan XSS (Cross-Site Scripting).

## Technical Summary
AngularJS bekerja dengan siklus *digest* (`$digest` loop) untuk memantau perubahan pada properti `$scope` dan menyinkronkannya ke tampilan DOM. Penempatan `<script>` library AngularJS sebaiknya diletakkan di bagian `<head>` atau sebelum skrip aplikasi dijalankan agar fungsi `angular.module` sudah tersedia.

## Spesifications
- **Teknologi**: AngularJS (1.x, versi akhir 1.8.x)
- **Bahasa**: HTML + JavaScript (ES5/ES6)
- **Pola arsitektur**: MVC / MVVM
- **Status dukungan**: End of Life (EOL) per Desember 2021

## Compability

| Teknologi / Browser | Status Dukungan | Keterangan |
| --- | --- | --- |
| Google Chrome | Berjalan normal | Mendukung penuh HTML/JS standar |
| Mozilla Firefox | Berjalan normal | Mendukung penuh |
| Microsoft Edge | Berjalan normal | Mendukung penuh |
| Angular (v2+) | Tidak kompatibel langsung | Memerlukan migrasi / `ngUpgrade` |

## Reference
- AngularJS Team. (n.d.). *Introduction—AngularJS developer guide*. Retrieved December 28, 2026, from https://docs.angularjs.org/guide/introduction
- W3Schools. (n.d.). *AngularJS application*. Retrieved December 28, 2026, from https://www.w3schools.com/angular/angular_application.asp
