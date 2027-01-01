---
date: 2026-12-27T23:05:00+07:00
title: Kontroler pada AngularJS (AngularJS Controllers)
group: "AngularJS"
sorts: 4
terms: programming, angularjs, controllers, scope, ng-controller
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide on how AngularJS controllers work, including the creation of properties, methods, and the separation of external files.
---

## General
Dalam ekosistem AngularJS, **Controllers** bertugas untuk mengendalikan dan mengelola aliran data di dalam aplikasi. Secara teknis, sebuah kontroler pada AngularJS hanyalah objek JavaScript biasa yang dibuat melalui konstruktor objek standar JavaScript.

Aplikasi AngularJS dikendalikan oleh kontroler yang didefinisikan menggunakan direktif `ng-controller` pada elemen HTML. Saat aplikasi berjalan, AngularJS akan memanggil fungsi kontroler tersebut dengan menyertakan objek khusus bernama `$scope`, yang bertindak sebagai pemilik seluruh variabel (properti) dan fungsi (metode) yang terhubung langsung dengan tampilan antarmuka (*view*).

## Attribute
Berikut adalah komponen, direktif, dan konsep utama dalam materi AngularJS Controllers:

* **Direktif `ng-app`**: Mendefinisikan elemen root tempat aplikasi AngularJS berjalan (misalnya `ng-app="myApp"`).
* **Direktif `ng-controller`**: Atribut HTML yang menghubungkan elemen DOM tertentu dengan fungsi kontroler yang telah didaftarkan di modul AngularJS (misalnya `ng-controller="myCtrl"`).
* **Objek `$scope`**: Objek penghubung (*glue*) antara kontroler (JavaScript) dan tampilan (HTML). Semua properti dan metode yang ditempelkan pada `$scope` dapat diakses langsung oleh ekspresi AngularJS di dalam HTML.
* **Direktif `ng-model`**: Mengikat nilai elemen input HTML (seperti `<input>`) secara dua arah (*two-way data binding*) dengan properti yang ada di dalam `$scope`.
* **Controller Methods**: Selain menyimpan variabel data, `$scope` di dalam kontroler juga dapat menampung fungsi (*method*) untuk memproses logika tertentu sebelum ditampilkan ke layar.
* **External Controller Files**: Pada aplikasi berskala besar, kode kontroler umumnya dipisahkan dari file HTML ke dalam file JavaScript eksternal tersendiri (seperti `personController.js`) agar struktur proyek lebih rapi dan mudah dikelola.

## Example
Berikut adalah 5 contoh implementasi AngularJS Controllers beserta variasi penggunaannya lengkap dengan simulasi output tampilan di browser.

### Code Snippet 1: Kontroler Dasar dengan Properti `$scope`
Contoh utama dari materi yang mendefinisikan kontroler `myCtrl` dengan dua properti (`firstName` dan `lastName`) serta mengikatnya ke elemen input HTML.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="myCtrl">
  First Name: <input type="text" ng-model="firstName"><br>
  Last Name: <input type="text" ng-model="lastName"><br>
  <br>
  Full Name: {{firstName + " " + lastName}}
</div>

<script>
var app = angular.module('myApp', []);
app.controller('myCtrl', function($scope) {
  $scope.firstName = "John";
  $scope.lastName = "Doe";
});
</script>

</body>
</html>
```

**Output (Tampilan Awal di Browser):**
```text
First Name: [ John ]
Last Name:  [ Doe  ]

Full Name: John Doe
```

### Code Snippet 2: Controller Methods (Fungsi di dalam Kontroler)
Menambahkan metode `fullName()` ke dalam objek `$scope` untuk menggabungkan nama depan dan nama belakang secara dinamis.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="personCtrl">
  First Name: <input type="text" ng-model="firstName"><br>
  Last Name: <input type="text" ng-model="lastName"><br>
  <br>
  Full Name: {{fullName()}}
</div>

<script>
var app = angular.module('myApp', []);
app.controller('personCtrl', function($scope) {
  $scope.firstName = "John";
  $scope.lastName = "Doe";
  $scope.fullName = function() {
    return $scope.firstName + " " + $scope.lastName;
  };
});
</script>

</body>
</html>
```

**Output (Tampilan Awal di Browser):**
```text
First Name: [ John ]
Last Name:  [ Doe  ]

Full Name: John Doe
```

### Code Snippet 3: Mengelola Array Objek dan `ng-repeat`
Contoh penggunaan kontroler `namesCtrl` untuk menyimpan daftar objek (nama dan negara) di dalam `$scope` dan menampilkannya sebagai daftar list menggunakan direktif `ng-repeat`.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="namesCtrl">
  <ul>
    <li ng-repeat="x in names">
      {{ x.name + ', ' + x.country }}
    </li>
  </ul>
</div>

<script>
angular.module('myApp', []).controller('namesCtrl', function($scope) {
  $scope.names = [
    {name:'Jani', country:'Norway'},
    {name:'Hege', country:'Sweden'},
    {name:'Kai', country:'Denmark'}
  ];
});
</script>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
• Jani, Norway
• Hege, Sweden
• Kai, Denmark
```

### Code Snippet 4: Pemisahan Kontroler ke File Eksternal
Simulasi struktur proyek modular di mana kode kontroler dipisahkan ke dalam file eksternal (`personController.js`) dan dipanggil melalui tag `<script src="...">`.

```html
<!-- File: index.html -->
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="myApp" ng-controller="personCtrl">
  First Name: <input type="text" ng-model="firstName"><br>
  Last Name: <input type="text" ng-model="lastName"><br>
  <br>
  Full Name: {{fullName()}}
</div>

<script src="personController.js"></script>

</body>
</html>
```

```javascript
// File: personController.js
var app = angular.module('myApp', []);
app.controller('personCtrl', function($scope) {
  $scope.firstName = "Budi";
  $scope.lastName = "Santoso";
  $scope.fullName = function() {
    return $scope.firstName + " " + $scope.lastName;
  };
});
```

**Output (Tampilan Awal di Browser):**
```text
First Name: [ Budi    ]
Last Name:  [ Santoso ]

Full Name: Budi Santoso
```

### Code Snippet 5: Kontroler untuk Kalkulasi Harga & Event Klik (`ng-click`)
Variasi kontroler yang mengelola interaksi tombol menggunakan `ng-click` untuk menghitung total harga belanja secara langsung.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="shopApp" ng-controller="cartCtrl">
  Harga Satuan: Rp {{price}}<br>
  Jumlah Beli: {{quantity}}<br>
  <button ng-click="addItem()">Tambah Jumlah (+1)</button>
  <p><strong>Total Bayar: Rp {{getTotal()}}</strong></p>
</div>

<script>
var app = angular.module('shopApp', []);
app.controller('cartCtrl', function($scope) {
  $scope.price = 15000;
  $scope.quantity = 1;
  $scope.addItem = function() {
    $scope.quantity += 1;
  };
  $scope.getTotal = function() {
    return $scope.price * $scope.quantity;
  };
});
</script>

</body>
</html>
```

**Output (Setelah Tombol Diklik 2 Kali):**
```text
Harga Satuan: Rp 15000
Jumlah Beli: 3
[ Tambah Jumlah (+1) ]

Total Bayar: Rp 45000
```

## Security and Privacy
* **Isolasi Lingkup `$scope`**: Setiap elemen dengan direktif `ng-controller` menciptakan objek `$scope` baru yang terisolasi pada subtree DOM tersebut. Variabel di dalam satu kontroler tidak akan membocorkan atau menimpa data di luar elemen induknya, kecuali secara eksplisit didefinisikan pada `$rootScope`.
* **Perlindungan Injeksi HTML (*Automatic Escaping*)**: Ekspresi AngularJS seperti `{{firstName}}` secara bawaan melakukan sanitasi dan *escaping* terhadap karakter HTML berbahaya. Hal ini melindungi aplikasi dari serangan *Cross-Site Scripting* (XSS) saat pengguna memasukkan skrip berbahaya melalui input `ng-model`.
* **Minification Safety (Dependency Injection)**: Pada lingkungan produksi di mana file kontroler eksternal dikompresi (*minified*), nama parameter `$scope` dapat berubah menjadi huruf acak (seperti `a`). Untuk mencegah kerusakan injeksi dependensi, disarankan menggunakan sintaks *inline array annotation*: `app.controller('myCtrl', ['$scope', function($scope) { ... }]);`.

## Technical Summary
* **Arsitektur MVC / MVVM**: Kontroler berperan sebagai jembatan logika yang menginisialisasi status awal objek `$scope` dan menambahkan perilaku (*behavior*) melalui fungsi-fungsi ke dalamnya.
* **Two-Way Data Binding**: Perubahan nilai pada elemen HTML dengan `ng-model` langsung memperbarui properti di `$scope`, dan sebaliknya, perubahan pada `$scope` di JavaScript langsung memperbarui tampilan DOM melalui mekanisme *digest cycle*.
* **Modularitas Kode**: Pemisahan kontroler ke file `.js` eksternal menjaga prinsip *Separation of Concerns* antara struktur tampilan (HTML) dan logika bisnis (JavaScript).

## Specifications
| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Framework** | AngularJS (Versi 1.x, umumnya 1.6.x / 1.8.x) |
| **Direktif Utama** | `ng-app`, `ng-controller`, `ng-model`, `ng-repeat`, `ng-click` |
| **Objek Injeksi Inti** | `$scope` (Scope Object) |
| **Sintaks Ekspresi** | Kurung kurawal ganda `{{ expression }}` |
| **Paradigma** | Model-View-Controller (MVC) / Model-View-Whatever (MVW) |

## Compatibility
Tabel berikut merangkum kompatibilitas AngularJS Controllers terhadap berbagai browser dan lingkungan pengembangan web:

| Teknologi / Browser | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge / Firefox / Safari** | Kompatibel Penuh | Berjalan lancar di seluruh peramban web modern tanpa memerlukan plugin tambahan. |
| **Internet Explorer (IE 9 - 11)** | Kompatibel (Legacy) | AngularJS 1.x dirancang mendukung peramban lama (IE9+ untuk versi 1.3 ke atas). |
| **HTML5 & DOM Standar** | Kompatibel Penuh | Direktif `ng-controller` dapat dipasang pada tag standar seperti `<div>`, `<body>`, atau `<section>`. |
| **Angular (Versi 2+ / Modern)** | Tidak Kompatibel Langsung | Angular modern meninggalkan konsep `$scope` dan `ng-controller`, beralih ke arsitektur berbasis *Component* dan TypeScript. |

## Reference
- Refsnes Data. (2026). *AngularJS Controllers*. W3Schools. https://www.w3schools.com/angularjs/angularjs_controllers.asp