---
date: 2026-12-28T09:00:00+07:00
title: "AngularJS Form Validation"
group: "angularjs"
sorts: 24
terms: "framework"
owner: "nayla-farah-nursetyowati" 
description: "Penjelasan dan contoh validasi form pada AngularJS"
---

## General

AngularJS menyediakan validasi form di sisi klien. Framework ini memantau status form dan field (`input`, `textarea`, `select`) sehingga pengguna bisa diberi tahu jika isiannya belum benar. Validasi dapat memakai atribut HTML5 atau fungsi buatan sendiri.

## Attribute

| Atribut / properti | Arti |
|---|---|
| `ng-model` | Menghubungkan input dengan data |
| `required`, `type="email"` | Aturan validasi bawaan |
| `novalidate` | Mematikan validasi bawaan browser |
| `$untouched` / `$touched` | Field belum / sudah disentuh |
| `$pristine` / `$dirty` | Belum / sudah diubah |
| `$valid` / `$invalid` | Isi valid / tidak valid |
| `$submitted` | Form sudah dikirim |
| `$error` | Daftar aturan yang gagal |

## Example

Semua contoh dijalankan dengan AngularJS 1.8.3 di Node.js memakai jsdom (browser simulasi). Pengetikan dan perpindahan fokus disimulasikan oleh skrip penguji, lalu hasilnya dicatat sebagai output.

### code snippet 1

**Validasi `required`**
 atribut `required` mewajibkan input diisi. Status validnya dapat dibaca lewat `$valid`.

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
</head>
<body>
<form name="myForm">
  <input name="myInput" ng-model="myInput" required>
  <h1>{{myForm.myInput.$valid}}</h1>
</form>
<script>
var app = angular.module('myApp', []);
</script>
</body>
</html>
```

Output (hasil interaksi):

```text
Awal (kosong) -> false
Diisi "Budi"  -> true
Dikosongkan   -> false
```

### code snippet 2

**Validasi e-mail**

 `type="email"` memastikan isian berbentuk alamat e-mail. Tanpa `required`, input kosong tetap dianggap valid.

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
</head>
<body>
<form name="myForm" novalidate>
  <input type="email" name="myInput" ng-model="myInput">
  <h1>{{myForm.myInput.$valid}}</h1>
</form>
<script>
var app = angular.module('myApp', []);
</script>
</body>
</html>
```

Output (hasil interaksi):

```text
"" -> true
"budi" -> false
"budi@contoh.com" -> true
```

### code snippet 3

**Status form dan input, serta pesan kesalahan**

 AngularJS terus memantau apakah field sudah disentuh (`$touched`), sudah diubah (`$dirty`), dan valid. Status ini dipakai untuk menampilkan pesan pada saat yang tepat.

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
</head>
<body>
<form name="myForm" novalidate>
  <input name="myName" ng-model="myName" required>
  <span ng-show="myForm.myName.$touched && myForm.myName.$invalid">The name is required.</span>
  <p>touched={{myForm.myName.$touched}}, dirty={{myForm.myName.$dirty}}, valid={{myForm.$valid}}</p>
</form>
<script>
var app = angular.module('myApp', []);
</script>
</body>
</html>
```

Output (hasil interaksi):

```text
Awal: touched=false, dirty=false, valid=false | pesan: (tersembunyi)
Ditinggalkan kosong: touched=true, dirty=false, valid=false | pesan: The name is required.
Diisi "Sari": touched=true, dirty=true, valid=true | pesan: (tersembunyi)
```

### code snippet 4

**Class CSS otomatis**

 AngularJS menambah dan menghapus class seperti `ng-valid`, `ng-invalid`, `ng-pristine`, dan `ng-dirty` sesuai status, sehingga tampilannya bisa diatur dengan CSS biasa.

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
<style>
  input.ng-invalid { background-color: pink; }
  input.ng-valid { background-color: lightgreen; }
</style>
</head>
<body>
<form name="myForm">
  <input name="myInput" ng-model="myInput" required>
</form>
<script>
var app = angular.module('myApp', []);
</script>
</body>
</html>
```

Output (hasil interaksi):

```text
Awal: class="ng-pristine ng-untouched ng-empty ng-invalid ng-invalid-required" warna=rgb(255, 192, 203)
Diisi: class="ng-untouched ng-not-empty ng-dirty ng-valid-parse ng-valid ng-valid-required" warna=rgb(144, 238, 144)
```

### code snippet 5

**Validasi kustom dengan directive**

 aturan sendiri dibuat lewat directive yang memakai `ngModelController`. Di contoh ini isian harus mengandung huruf "e". Nama `myDirective` di JavaScript dipanggil sebagai `my-directive` di HTML.

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
</head>
<body>
<form name="myForm">
  <input name="myInput" ng-model="myInput" required my-directive>
  <h1>{{myForm.myInput.$valid}}</h1>
</form>
<script>
var app = angular.module('myApp', []);
app.directive('myDirective', function() {
  return {
    require: 'ngModel',
    link: function(scope, element, attr, mCtrl) {
      function myValidation(value) {
        mCtrl.$setValidity('charE', value.indexOf('e') > -1);
        return value;
      }
      mCtrl.$parsers.push(myValidation);
    }
  };
});
</script>
</body>
</html>
```

Output (hasil interaksi):

```text
"abc" -> false
"hello" -> true
```

## Security and Privacy

- Validasi di sisi klien bisa dilewati, jadi server **wajib** memvalidasi ulang semua input.
- Dukungan resmi AngularJS berakhir sejak Januari 2022, sehingga tidak disarankan untuk proyek baru.
- Jangan menyusun template AngularJS dari input pengguna karena berisiko disisipi kode (*template injection*).
- Kirim data pribadi seperti e-mail melalui HTTPS dan jangan mencatatnya di console.

## Technical Summary

- Status validasi tersedia di `namaForm.namaInput`.
- Jika input tidak valid, nilai model menjadi `undefined` secara bawaan.
- `$parsers` hanya berjalan saat nilai berubah dari tampilan, bukan saat model diisi lewat kode. Untuk mencakup keduanya, gunakan `$validators`.

## Spesifications

| Item | Keterangan |
|---|---|
| Teknologi | AngularJS (1.x) |
| Bahasa | JavaScript, HTML |
| Versi pengujian | 1.8.3 |
| Status | Dukungan resmi berakhir (Januari 2022) |

## Compability

| Teknologi | Cara validasi | Kompatibel dengan kode di atas |
|---|---|---|
| AngularJS 1.x | `ng-model`, `$valid`, directive | Ya (diuji pada 1.8.3) |
| Angular (2+) | Template-driven atau Reactive Forms | Tidak, perlu ditulis ulang |
| React | State atau pustaka form | Tidak |
| Vue | `v-model` atau pustaka validasi | Tidak |
| HTML5 murni | `required`, `type="email"` | Sebagian (atributnya saja) |

## Reference

- AngularJS. (n.d.). *Version support status*. https://docs.angularjs.org/misc/version-support-status
- W3Schools. (n.d.). *AngularJS form validation*. https://www.w3schools.com/angularjs/angularjs_validation.asp
