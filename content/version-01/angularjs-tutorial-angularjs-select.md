---
date: 2026-12-28T09:00:00+07:00
title: "AngularJS Select"
group: "Angularjs select"
sorts: 1
terms: "programing"
owner: Fathimah Al Zahra
description: "Penjelasan membuat dropdown di AngularJS beserta contohnya."

---

## General
Di AngularJS, daftar dropdown bisa dibuat dari data array atau object, umumnya memakai directive `ng-options`.
Dropdown juga bisa dibuat dengan `ng-repeat`. Dengan `ng-repeat` dan `value`, nilai yang dipilih berupa teks, sedangkan untuk object dipakai `ng-value`. Dengan `ng-options`, nilai terpilih bisa langsung berupa object. Jika sumber datanya object, penulisannya memakai `(x, y)`, dengan x sebagai key dan y sebagai value.

## Attribute
| Bagian | Keterangan |
| --- | --- |
| `ng-app` | menandai aplikasi AngularJS |
| `ng-controller` | menentukan controller |
| `ng-model` | menyimpan nilai yang dipilih |
| `ng-options` | membuat pilihan dari array atau object |
| `ng-repeat` | mengulang elemen untuk setiap data |

## Example

###  code 1
Pilih Kota
```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
</head>
<body ng-app="app" ng-controller="ctrl">

  <select ng-model="city" ng-options="c for c in cities"></select>
  <p id="out">Kota tujuan: {{city}}</p>

<script>
  angular.module("app", []).controller("ctrl", function ($scope) {
    $scope.cities = ["Jakarta", "Bandung", "Surabaya"];
    $scope.city = $scope.cities[0];
  });
</script>
</body>
</html>
```
Output (di bawah dropdown):

```
Kota tujuan: Jakarta

```
###  code 2
Ukuran Baju dengan ng-repeat

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
</head>
<body ng-app="app" ng-controller="ctrl">

  <select ng-model="size">
    <option ng-repeat="s in sizes" value="{{s}}">{{s}}</option>
  </select>
  <p id="out">Ukuran: {{size}}</p>

<script>
  angular.module("app", []).controller("ctrl", function ($scope) {
    $scope.sizes = ["S", "M", "L", "XL"];
    $scope.size = "M";
  });
</script>
</body>
</html>
```
Output (di bawah dropdown):

```
Ukuran: M

```

###  code 3
Menu Kantin

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
</head>
<body ng-app="app" ng-controller="ctrl">

  <select ng-model="order" ng-options="m.name for m in menu"></select>
  <p id="out">{{order.name}} harganya Rp{{order.price}}</p>

<script>
  angular.module("app", []).controller("ctrl", function ($scope) {
    $scope.menu = [
      { name: "Nasi goreng", price: 15000 },
      { name: "Mie ayam", price: 12000 }
    ];
    $scope.order = $scope.menu[0];
  });
</script>
</body>
</html>
```
Output (di bawah dropdown):
```
Nasi goreng harganya Rp15000

```

###  code 4
Kode Jurusan

```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
</head>
<body ng-app="app" ng-controller="ctrl">

  <select ng-model="major" ng-options="code as name for (code, name) in majors"></select>
  <p id="out">Kode jurusan: {{major}}</p>

<script>
  angular.module("app", []).controller("ctrl", function ($scope) {
    $scope.majors = {
      IF: "Informatika",
      SI: "Sistem Informasi"
    };
    $scope.major = "SI";
  });
</script>
</body>
</html>
```
Output (di bawah dropdown):
```
Kode jurusan: SI
```
###  code 5
Paket Internet
```html
<!DOCTYPE html>
<html>
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
</head>
<body ng-app="app" ng-controller="ctrl">

  <select ng-model="plan" ng-options="p.label for (key, p) in plans"></select>
  <p id="out">Kuota {{plan.quota}} GB, masa aktif {{plan.days}} hari</p>

<script>
  angular.module("app", []).controller("ctrl", function ($scope) {
    $scope.plans = {
      hemat: { label: "Paket Hemat", quota: 10, days: 7 },
      puas: { label: "Paket Puas", quota: 50, days: 30 }
    };
    $scope.plan = $scope.plans.puas;
  });
</script>
</body>
</html>
```
Output (di bawah dropdown):
```
Kuota 50 GB, masa aktif 30 hari
```
## Security and Privacy
- Dukungan resmi AngularJS sudah berakhir, jadi tidak disarankan untuk proyek baru.
- Pilihan di dropdown tetap harus dicek lagi di server.
## Technical Summary
AngularJS memakai two-way data binding, sehingga teks di halaman ikut berubah saat pilihan diganti. Contoh di atas memuat AngularJS versi 1.8.3 lewat CDN.
## Spesifications
AngularJS adalah framework JavaScript yang dipakai bersama HTML. Fitur dropdown berasal dari directive `ngOptions` dan `ngRepeat`.
## Compability
| Teknologi | Keterangan |
| --- | --- |
| Browser modern | dapat menjalankan AngularJS 1.8 |
| Angular (versi 2 ke atas) | sintaksnya berbeda, kode ini tidak bisa langsung dipakai |
| Koneksi internet | dibutuhkan untuk memuat CDN |
## Reference
- Google. (n.d.). ngOptions. AngularJS API reference. https://docs.angularjs.org/api/ng/directive/ngOptions
- W3Schools. (n.d.). AngularJS select boxes. https://www.w3schools.com/angular/angular_select.asp
