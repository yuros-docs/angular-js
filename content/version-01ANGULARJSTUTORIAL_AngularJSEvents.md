---
date: 2026-12-28T09:00:00+07:00
title: "AngularJS Events"
group: "AngularJS"
sorts: 8
terms: "programing"
owner: Syifa Nayla Putri
description: "Dokumentasi penanganan event pada AngularJS"
---

## General

*Event* adalah kejadian yang dipicu pengguna, misalnya klik atau gerakan *mouse*. AngularJS menyediakan *directive* khusus untuk menangkap kejadian tersebut pada elemen HTML, sehingga fungsi atau ekspresi AngularJS dapat dijalankan. *Event* AngularJS tidak menimpa *event* HTML bawaan, jadi keduanya tetap berjalan.

## Attribute

| Kelompok | Directive |
|---|---|
| Klik dan *mouse* | `ng-click`, `ng-dblclick`, `ng-mousedown`, `ng-mouseup`, `ng-mouseenter`, `ng-mouseleave`, `ng-mousemove`, `ng-mouseover` |
| Papan ketik | `ng-keydown`, `ng-keypress`, `ng-keyup` |
| Formulir | `ng-focus`, `ng-blur`, `ng-change` |
| *Clipboard* | `ng-copy`, `ng-cut`, `ng-paste` |

Urutan saat kursor melewati elemen: `ng-mouseover`, `ng-mouseenter`, `ng-mousemove`, `ng-mouseleave`.

Urutan saat tombol *mouse* diklik: `ng-mousedown`, `ng-mouseup`, `ng-click`.

## Example

### code snipet 1

Menghitung jumlah klik dengan `ng-click`.

```html
<!DOCTYPE html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="" ng-init="jumlah = 0">
  <button ng-click="jumlah = jumlah + 1">Pinjam Buku</button>
  <p>Dipinjam: {{ jumlah }}</p>
</div>
```

Output setelah tombol diklik 3 kali:

```text
Dipinjam: 3
```

### code snipet 2

Memanggil fungsi dari *controller*.

```html
<!DOCTYPE html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="app" ng-controller="ctrl">
  <button ng-click="sapa()">Sapa</button>
  <p>{{ pesan }}</p>
</div>
<script>
  angular.module('app', []).controller('ctrl', function($scope) {
    $scope.sapa = function() {
      $scope.pesan = "Selamat datang di perpustakaan";
    };
  });
</script>
```

Output setelah tombol diklik:

```text
Selamat datang di perpustakaan
```

### code snipet 3

Mendeteksi kursor dengan `ng-mouseenter` dan `ng-mouseleave`.

```html
<!DOCTYPE html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="" ng-init="status = 'Di luar'">
  <h2 ng-mouseenter="status = 'Di dalam'" ng-mouseleave="status = 'Di luar'">Arahkan kursor</h2>
  <p>{{ status }}</p>
</div>
```

Output saat kursor berada di atas judul:

```text
Di dalam
```

### code snipet 4

Menampilkan dan menyembunyikan menu (*toggle*).

```html
<!DOCTYPE html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="" ng-init="tampil = false">
  <button ng-click="tampil = !tampil">Menu</button>
  <ul ng-show="tampil">
    <li>Katalog</li>
    <li>Peminjaman</li>
  </ul>
</div>
```

Output setelah tombol diklik sekali (klik lagi untuk menyembunyikan):

```text
Katalog
Peminjaman
```

### code snipet 5

Mengambil data kejadian dengan objek `$event`.

```html
<!DOCTYPE html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="app" ng-controller="ctrl">
  <input ng-keyup="cek($event)">
  <p>Tombol terakhir: {{ tombol }}</p>
</div>
<script>
  angular.module('app', []).controller('ctrl', function($scope) {
    $scope.cek = function(e) {
      $scope.tombol = e.key;
    };
  });
</script>
```

Output setelah mengetik huruf `a`:

```text
Tombol terakhir: a
```

## Security and Privacy

- Dukungan resmi AngularJS sudah berakhir sejak Januari 2022, sehingga tidak disarankan untuk proyek baru.
- Validasi data tetap harus dilakukan di server, bukan hanya di *browser*.
- Hati-hati saat menangkap *event* `ng-keyup` atau `ng-paste`; jangan menyimpan data pribadi tanpa izin pengguna.

## Technical Summary

- *Event directive* ditulis sebagai atribut pada elemen HTML.
- Nilainya berupa ekspresi atau pemanggilan fungsi pada `$scope`.
- Objek `$event` meneruskan informasi kejadian dari *browser*.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | AngularJS (versi 1.x) |
| Bahasa | JavaScript dan HTML |
| Versi pada contoh | 1.8.3 |
| Ekstensi file | `.html`, `.js` |

## Compability

| Teknologi | Keterangan |
|---|---|
| HTML event | Dapat dipakai bersamaan dengan *event* AngularJS |
| JavaScript | Didukung penuh karena AngularJS ditulis dengan JavaScript |
| Angular (versi 2 ke atas) | Berbeda; klik ditulis `(click)`, bukan `ng-click` |

## Reference

- W3Schools. (n.d.). *AngularJS events*. Retrieved December 28, 2026, from https://www.w3schools.com/angularjs/angularjs_events.asp
