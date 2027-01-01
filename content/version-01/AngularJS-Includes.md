---
date: 2026-12-29T03:48:00+07:00
title: "AngularJS Includes"
group: "AngularJS"
sorts: 14
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on AngularJS Includes using the ng-include directive to embed external HTML files and reuse components across web pages."
---

## General
**AngularJS Includes** adalah fitur di **AngularJS** yang memungkinkan pengembang menyisipkan (mengimpor) file HTML eksternal ke dalam halaman HTML utama menggunakan direktif **`ng-include`**. Fitur ini sangat berguna untuk menggunakan ulang komponen antarmuka (seperti *header*, *footer*, navigasi, atau tabel data) tanpa harus menulis ulang kode yang sama di banyak halaman.

## Attribute
Berikut adalah aturan dan kemampuan utama dari `ng-include` di AngularJS:
1. **Direktif `ng-include`**
   Digunakan sebagai atribut HTML atau elemen untuk memuat konten dari file HTML lain secara dinamis. Nilai berupa nama file statis harus dibungkus tanda kutip tunggal di dalam tanda kutip ganda (contoh: `ng-include="'header.html'"`).
2. **Dapat Menggunakan Ekspresi / Model**
   Selain nama file statis, `ng-include` juga dapat membaca nama file dari variabel `$scope` di controller sehingga konten dapat berubah secara dinamis.
3. **Berbagi Scope (*Child Scope*)**
   File HTML yang disisipkan secara otomatis dapat mengakses data, fungsi, dan ekspresi AngularJS (`{{ }}`) dari controller induknya.

## Example
Berikut adalah 5 contoh kode AngularJS yang mendemonstrasikan penggunaan `ng-include` beserta penjelasan output-nya:

### code snipet 1
Menyisipkan file HTML eksternal (misalnya `header.html`) ke dalam halaman utama Daydream Inc.:

```html
<div ng-app="">
  <div ng-include="'header.html'"></div>
</div>
```

**Output:**
```text
(Isi dari file header.html ditampilkan langsung di dalam elemen <div> tersebut.)
```

### code snipet 2
Menyisipkan file daftar agen (`agents.html`) yang berisi tabel data menggunakan `ng-include` pada tag `<div ng-controller>`:

```html
<div ng-app="myApp" ng-controller="agentCtrl">
  <div ng-include="'agents.html'"></div>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('agentCtrl', function($scope) {
  $scope.team = "Hyunmoo Team 1";
});
</script>
```

**Output:**
```text
(File agents.html dimuat dan dapat langsung menampilkan variabel {{ team }} yaitu "Hyunmoo Team 1".)
```

### code snipet 3
Menggunakan variabel `$scope` untuk memuat file HTML secara dinamis berdasarkan pilihan halaman:

```html
<div ng-app="myApp" ng-controller="pageCtrl">
  <div ng-include="activePage"></div>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('pageCtrl', function($scope) {
  $scope.activePage = "mission-report.html";
});
</script>
```

**Output:**
```text
(Browser memuat dan menampilkan isi file mission-report.html sesuai nilai variabel activePage.)
```

### code snipet 4
Menggunakan fungsi `onload` untuk menjalankan kode setelah file eksternal selesai dimuat:

```html
<div ng-app="myApp" ng-controller="loadCtrl">
  <div ng-include="'status.html'" onload="onLoaded()"></div>
  <p>{{ message }}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('loadCtrl', function($scope) {
  $scope.onLoaded = function() {
    $scope.message = "Status Agent Grapes berhasil dimuat.";
  };
});
</script>
```

**Output:**
```text
Status Agent Grapes berhasil dimuat.
```

### code snipet 5
Menggunakan `ng-include` bersama menu pilihan untuk berpindah tampilan komponen tanpa memuat ulang halaman:

```html
<div ng-app="">
  <select ng-model="selectedFile">
    <option value="team1.html">Hyunmoo Team 1</option>
    <option value="team3.html">Hyunmoo Team 3</option>
  </select>
  <div ng-include="selectedFile"></div>
</div>
```

**Output:**
```text
(Saat pengguna memilih opsi di dropdown, konten di dalam <div> otomatis berganti sesuai file yang dipilih.)
```

## Security and Privacy
Secara default, AngularJS membatasi **`ng-include`** hanya untuk memuat file dari **domain yang sama (*Same-Origin Policy*)** guna mencegah serangan *Cross-Site Scripting* (XSS). Jika perlu memuat file dari domain eksternal, sumber tersebut harus secara eksplisit didaftarkan ke dalam *whitelist* menggunakan `$sceDelegateProvider` dan pastikan hanya berasal dari server yang benar-benar tepercaya.

## Technical Summary
Direktif `ng-include` bekerja dengan mengirimkan permintaan HTTP AJAX (menggunakan layanan `$http` di balik layar) ke URL file HTML yang ditentukan. Setelah respons diterima dan di-cache oleh `$templateCache`, AngularJS akan mengompilasi (*compile*) HTML tersebut terhadap *child scope* yang baru lalu memasukkannya ke dalam DOM.

## Spesifications
* **Sintaks Dasar:** `<div ng-include="'nama-file.html'"></div>`.
* **Atribut Pendukung:** Mendukung `onload` (ekspresi saat file selesai dimuat) dan `autoscroll` (menggulir otomatis ke elemen).
* **Penyimpanan Cache:** Template HTML yang sudah pernah dimuat disimpan di `$templateCache` untuk mempercepat pemuatan ulang.
* **Batasan Keamanan:** Tunduk pada kebijakan *Same-Origin* (CORS) dan sistem `$sce` (*Strict Contextual Escaping*) di AngularJS.

## Compability
* Didukung pada **AngularJS 1.x** di seluruh browser modern (Chrome, Edge, Firefox, Safari) yang mendukung XMLHttpRequest / AJAX.

## Reference
- W3Schools. (n.d.). *AngularJS Includes*. Retrieved December 29, 2026, from https://www.w3schools.com/angular/angular_includes.asp
- AngularJS Official Documentation. (n.d.). *ngInclude*. Retrieved December 29, 2026, from https://docs.angularjs.org/api/ng/directive/ngInclude
