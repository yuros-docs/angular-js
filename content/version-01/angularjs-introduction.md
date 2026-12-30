---
date: 2026-12-29T13:07:00+07:00
title: "AngularJS Introduction"
group: "AngularJS"
sorts: 15
terms: "programming"
owner: Sarah Nabila Ramadhanti
description: "Documentation for an introduction to the basics of AngularJS, a JavaScript framework that extends HTML with directives, expressions, modules, and controllers."
---

## General
AngularJS adalah sebuah *framework* JavaScript yang ditulis dengan JavaScript. Framework ini didistribusikan sebagai file JavaScript dan dapat ditambahkan ke halaman web HTML menggunakan tag `<script>`. AngularJS memperluas atribut HTML dengan **Directives** (seperti `ng-directives`) untuk mendefinisikan aplikasi dan mengikat data, serta menggunakan **Expressions** untuk menampilkan data secara dinamis langsung di dalam HTML.

## Attribute
Berikut adalah atribut direktif utama AngularJS yang dibahas pada pengenalan:
- **`ng-app`**: Mendefinisikan sebuah aplikasi AngularJS dan memberi tahu AngularJS bahwa elemen HTML tersebut (misalnya `<div>`) adalah "pemilik" dari aplikasi.
- **`ng-model`**: Mengikat nilai dari kontrol input HTML (`input`, `select`, `textarea`) ke data/variabel aplikasi.
- **`ng-bind`**: Mengikat data aplikasi ke tampilan (*view*) HTML (misalnya isi dari elemen `<p>` atau `<span>`).
- **`ng-init`**: Menginisialisasi nilai awal variabel aplikasi AngularJS.
- **`ng-controller`**: Mendefinisikan *controller* yang bertugas mengontrol aplikasi AngularJS.
- **`data-ng-*`**: Alternatif awalan untuk direktif `ng-` (seperti `data-ng-app`, `data-ng-init`, `data-ng-bind`) agar halaman HTML tetap valid sesuai standar HTML.

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari halaman pengenalan AngularJS di W3Schools:

### Code snippet 1
Contoh dasar penggunaan direktif `ng-app`, `ng-model`, dan `ng-bind` untuk mengikat nilai input ke elemen paragraf.

```html
<!DOCTYPE html>
<html>
<script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
<body>

<div ng-app="">
  <p>Name: <input type="text" ng-model="name"></p>
  <p ng-bind="name"></p>
</div>

</body>
</html>
```

### Code snippet 2
Contoh penggunaan direktif `ng-init` untuk menginisialisasi variabel, lengkap dengan versi alternatif menggunakan awalan `data-ng-` agar valid secara HTML.

```html
<div ng-app="" ng-init="firstName='John'">
  <p>The name is <span ng-bind="firstName"></span></p>
</div>

<!-- Alternatif dengan HTML yang valid -->
<div data-ng-app="" data-ng-init="firstName='John'">
  <p>The name is <span data-ng-bind="firstName"></span></p>
</div>
```

### Code snippet 3
Contoh penggunaan *AngularJS Expressions* (`{{ expression }}`) untuk menghitung operasi aritmatika sederhana langsung di dalam HTML.

```html
<!DOCTYPE html>
<html>
<script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
<body>

<div ng-app="">
  <p>My first expression: {{ 5 + 5 }}</p>
</div>

</body>
</html>
```

### Code snippet 4
Contoh penggunaan *expression* `{{name}}` yang mengikat data dari `ng-model` ke HTML dengan cara yang sama seperti direktif `ng-bind`.

```html
<!DOCTYPE html>
<html>
<script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
<body>

<div ng-app="">
  <p>Name: <input type="text" ng-model="name"></p>
  <p>{{name}}</p>
</div>

</body>
</html>
```

### Code snippet 5
Contoh lengkap aplikasi AngularJS yang menggabungkan *module* (`angular.module`) dan *controller* (`app.controller`) menggunakan `$scope` untuk menggabungkan nama depan dan nama belakang.

```html
<div ng-app="myApp" ng-controller="myCtrl">

First Name: <input type="text" ng-model="firstName"><br>
Last Name: <input type="text" ng-model="lastName"><br>
<br>
Full Name: {{firstName + " " + lastName}}

</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstName= "John";
  $scope.lastName= "Doe";
});
</script>
```

## Security and Privacy
AngularJS berjalan sepenuhnya di sisi klien (*client-side*) di dalam *browser* pengguna. Saat memuat skrip dari CDN eksternal seperti Google Hosted Libraries (`ajax.googleapis.com`), pengembang perlu memastikan penggunaan protokol HTTPS serta memperhatikan kebijakan keamanan konten (*Content Security Policy*). Karena AngularJS mengeksekusi ekspresi langsung di dalam templat HTML (`{{ }}`), input pengguna yang tidak disanitasi dengan baik berisiko memicu kerentanan *Cross-Site Scripting* (XSS). Selain itu, AngularJS versi 1.x telah mencapai akhir masa dukungannya (*End of Life*), sehingga tidak lagi menerima pembaruan keamanan resmi.

## Technical Summary
AngularJS mulai berjalan secara otomatis ketika halaman web selesai dimuat (*loaded*). Arsitektur aplikasinya dibagi menjadi dua komponen utama: **Modules** yang mendefinisikan aplikasi (`angular.module`), dan **Controllers** yang mengontrol logika serta data aplikasi melalui objek `$scope`. Pengikatan data (*data binding*) antara model (input) dan tampilan (*view*) terjadi secara otomatis melalui direktif `ng-model`, `ng-bind`, atau ekspresi kurung kurawal ganda `{{ }}`.

## Spesifications
- **Nama Framework**: AngularJS
- **Versi Referensi**: 1.6.9 (`angular.min.js`)
- **Bahasa Pemrograman**: JavaScript
- **Tipe Integrasi**: Tag HTML `<script>` melalui CDN (`https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js`)
- **Sintaks Ekspresi**: Kurung kurawal ganda `{{ expression }}`
- **Awalan Direktif**: `ng-` atau `data-ng-` (untuk validitas standar HTML)

## Compability
Berikut adalah kompatibilitas AngularJS dengan teknologi web lainnya berdasarkan implementasi pada dokumen:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| HTML / HTML5 | Kompatibel | Menggunakan atribut `ng-` atau `data-ng-` agar sesuai standar validasi HTML. |
| JavaScript | Kompatibel | Dibangun di atas JavaScript dan terintegrasi langsung melalui tag `<script>`. |
| Google Hosted Libraries (CDN) | Kompatibel | Mendukung pemuatan file `angular.min.js` versi 1.6.9 secara eksternal. |
| Elemen Form HTML (`input`, `select`, `textarea`) | Kompatibel | Dapat diikat secara langsung ke variabel aplikasi menggunakan direktif `ng-model`. |
| Angular (Versi 2+) | Tidak Kompatibel Langsung | Angular modern menggunakan arsitektur berbasis TypeScript dan komponen yang berbeda dari AngularJS 1.x. |

## Reference
- W3Schools. (n.d.). *AngularJS Introduction*. W3Schools Online Web Tutorials. https://www.w3schools.com/angular/angular_intro.asp
- fitzchak, & dlandau. (2018, March 18). angularjs (Version 1.6.9) [Computer software]. NuGet Gallery. https://www.nuget.org/packages/angularjs/1.6.9
