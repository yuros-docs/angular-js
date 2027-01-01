--- 
date: 2026-12-28T12:00:00+07:00
title: "AngularJS ng-model Directive"
group: "AngularJS"
sorts: 16
terms: "programing"
owner: "Davina Shafa Malika"
description: "Connecting HTML inputs to application data using ng-model"
---

## General

Direktif `ng-model` menghubungkan (*binding*) nilai `input`, `select`, atau `textarea` dengan data aplikasi AngularJS.

### Pengikatan Dua Arah
Hubungannya berlaku dua arah. Saat data di `$scope` berubah, isi input ikut berubah. Sebaliknya, ketikan pengguna juga memperbarui data tersebut. Jika properti yang disebut di `ng-model` belum ada, AngularJS akan membuatnya.

### Validasi Input
`ng-model` bekerja bersama aturan validasi, misalnya tipe angka, email, atau wajib diisi.

### Status Input
Di dalam form, status tiap input bisa diperiksa, misalnya `$valid` (sesuai aturan), `$dirty` (sudah diubah), `$touched` (sudah pernah dikunjungi lalu ditinggalkan), dan `$error`.

### Kelas CSS Otomatis
AngularJS menambah atau menghapus kelas sesuai status input, sehingga tampilannya bisa diatur dengan CSS: `ng-empty`, `ng-not-empty`, `ng-touched`, `ng-untouched`, `ng-valid`, `ng-invalid`, `ng-dirty`, `ng-pristine`, dan `ng-pending`.

## Attribute

| Informasi | Keterangan |
|---|---|
| Topik | Direktif `ng-model` |
| Teknologi | AngularJS |
| Tingkat | Pemula |
| Prasyarat | HTML, JavaScript, dan dasar AngularJS |
| Jalur materi | ANGULARJS TUTORIAL → AngularJS Model |

## Example

Tambahkan baris ini sebelum setiap contoh:

```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
```

###  code snipet 1: Sapaan Langsung
```html
<div ng-app="">
  <input ng-model="nama" placeholder="Nama kamu">
  <p>Halo, {{nama}}!</p>
</div>
```

###  code snipet 2: Nilai Awal dari Controller
```html
<div ng-app="app" ng-controller="ctrl">
  <input ng-model="kota">
  <p>Kota: {{kota}}</p>
</div>
<script>
  angular.module('app', []).controller('ctrl', function($scope) {
    $scope.kota = 'Bandung';
  });
</script>
```

###  code snipet 3: Menghitung Total Harga
```html
<div ng-app="" ng-init="harga=5000; jumlah=2">
  Harga: <input type="number" ng-model="harga">
  Jumlah: <input type="number" ng-model="jumlah">
  <p>Total: Rp{{harga * jumlah}}</p>
</div>
```

###  code snipet 4: Pilihan Dropdown
```html
<div ng-app="" ng-init="kelas='X'">
  <select ng-model="kelas">
    <option>X</option>
    <option>XI</option>
    <option>XII</option>
  </select>
  <p>Kelas dipilih: {{kelas}}</p>
</div>
```

###  code snipet 5: Validasi Email
```html
<style>
  input.ng-invalid.ng-touched { border: 2px solid red; }
</style>
<form ng-app="" name="daftar" novalidate>
  <input type="email" name="email" ng-model="email" required>
  <span ng-show="daftar.email.$touched && daftar.email.$invalid">
    Email belum benar
  </span>
</form>
```

## Security and Privacy

- Validasi di browser bisa dilewati, jadi data tetap harus diperiksa di server.
- Data pribadi yang diikat dengan `ng-model` bisa dilihat lewat alat pengembang di browser pengguna.
- Dukungan resmi AngularJS sudah berakhir sejak Januari 2022, sehingga tidak disarankan untuk proyek baru.

## Technical Summary

- `ng-model` memakai pengikatan data dua arah.
- Saat nilai tidak lolos validasi, data pada model menjadi `undefined` secara bawaan.

## Spesifications

- Teknologi: AngularJS 1.x
- Bahasa: HTML dan JavaScript
- Kebutuhan: library `angular.min.js`

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| `input`, `select`, `textarea` | Ya | Kontrol yang bisa diikat |
| CSS | Ya | Lewat kelas status otomatis |
| Angular (versi 2 ke atas) | Tidak langsung | Framework berbeda, memakai `ngModel` dengan sintaks lain |

## Reference

- AngularJS. (n.d.). *ngModel*. Retrieved December 28, 2026, from https://docs.angularjs.org/api/ng/directive/ngModel
- W3Schools. (n.d.). *AngularJS ng-model directive*. Retrieved December 28, 2026, from https://www.w3schools.com/angular/angular_model.asp
