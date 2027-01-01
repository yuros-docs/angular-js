---
date: 2026-12-24T09:00:00+07:00
title: "AngularJS Forms"
group: "AngularJS"
sorts: 11
terms: "framework"
owner: Insan Muliananda Hafiizh
description: "Guide to AngularJS forms covering data-binding and validation for input controls using ng-model, ng-show, ng-click, and novalidate."
---

# AngularJS Forms

## General
Formulir (*forms*) di AngularJS menyediakan *data-binding* serta validasi untuk kontrol input HTML (seperti `input`, `select`, `button`, dan `textarea`). Dengan direktif `ng-model`, nilai pada elemen input terhubung langsung ke properti di aplikasi dan *controller* AngularJS.

## Attribute
| Direktif / Atribut | Pengertian |
|---|---|
| `ng-model` | Menghubungkan nilai kontrol input (*input*, *checkbox*, *radio*, *select*) ke properti/objek pada aplikasi atau *scope* |
| `ng-app` | Mendefinisikan akar aplikasi AngularJS |
| `ng-controller` | Mendefinisikan *controller* yang mengatur data dan fungsi pada bagian tertentu |
| `ng-show` | Menampilkan atau menyembunyikan elemen HTML berdasarkan nilai boolean (`true` atau `false`) |
| `ng-click` | Menjalankan fungsi atau ekspresi tertentu saat elemen (seperti tombol) diklik |
| `novalidate` | Atribut HTML5 untuk menonaktifkan validasi bawaan peramban agar divalidasi oleh AngularJS |

## Example

### Data-Binding
Kontrol input terhubung ke aplikasi menggunakan direktif `ng-model` sehingga nilai input dapat diakses di *controller* maupun ditampilkan langsung di tampilan HTML.

#### Contoh asli
```html
<input type="text" ng-model="firstname">
```

#### 5 contoh tambahan
**1.**
```html
<input type="text" ng-model="namasiswa">
```

**2.**
```html
<input type="text" ng-model="kotaasal">
```

**3.**
```html
<input type="text" ng-model="judulbuku">
```

**4.**
```html
<input type="text" ng-model="warnafavorit">
```

**5.**
```html
<input type="text" ng-model="namahewan">
```

#### Contoh asli (Menampilkan Nilai di Aplikasi)
```html
<div ng-app="">
  <form>
    First Name: <input type="text" ng-model="firstname">
  </form>
  <h1>You entered: {{firstname}}</h1>
</div>
```

#### 5 contoh tambahan
**1.**
```html
<div ng-app="">
  <form>
    Nama Lengkap: <input type="text" ng-model="namalengkap">
  </form>
  <h1>Nama yang diketik: {{namalengkap}}</h1>
</div>
```

**2.**
```html
<div ng-app="">
  <form>
    Kota: <input type="text" ng-model="kota">
  </form>
  <h1>Kota tujuan: {{kota}}</h1>
</div>
```

**3.**
```html
<div ng-app="">
  <form>
    Makanan Kesukaan: <input type="text" ng-model="makanan">
  </form>
  <h1>Pilihan kamu: {{makanan}}</h1>
</div>
```

**4.**
```html
<div ng-app="">
  <form>
    Hobi: <input type="text" ng-model="hobi">
  </form>
  <h1>Hobi kamu: {{hobi}}</h1>
</div>
```

**5.**
```html
<div ng-app="">
  <form>
    Pelajaran Favorit: <input type="text" ng-model="pelajaran">
  </form>
  <h1>Pelajaran favorit: {{pelajaran}}</h1>
</div>
```

### Checkbox
Sebuah *checkbox* memiliki nilai `true` atau `false`. Terapkan `ng-model` pada *checkbox* lalu gunakan nilainya di aplikasi.

#### Contoh asli
```html
<div ng-app="">
  <form>
    Check to show a header:
    <input type="checkbox" ng-model="myVar">
  </form>
  <h1 ng-show="myVar">My Header</h1>
</div>
```

#### 5 contoh tambahan
**1.**
```html
<div ng-app="">
  <form>
    Centang untuk menampilkan catatan:
    <input type="checkbox" ng-model="tampilCatatan">
  </form>
  <h1 ng-show="tampilCatatan">Catatan Penting</h1>
</div>
```

**2.**
```html
<div ng-app="">
  <form>
    Centang jika setuju:
    <input type="checkbox" ng-model="setuju">
  </form>
  <h1 ng-show="setuju">Kamu sudah menyetujui</h1>
</div>
```

**3.**
```html
<div ng-app="">
  <form>
    Tampilkan sapaan:
    <input type="checkbox" ng-model="tampilSapaan">
  </form>
  <h1 ng-show="tampilSapaan">Halo, Selamat Belajar!</h1>
</div>
```

**4.**
```html
<div ng-app="">
  <form>
    Tampilkan info diskon:
    <input type="checkbox" ng-model="infoDiskon">
  </form>
  <h1 ng-show="infoDiskon">Ada Diskon Hari Ini!</h1>
</div>
```

**5.**
```html
<div ng-app="">
  <form>
    Tampilkan pengingat:
    <input type="checkbox" ng-model="pengingat">
  </form>
  <h1 ng-show="pengingat">Jangan Lupa Kerjakan Tugas</h1>
</div>
```

### Radiobuttons
Hubungkan *radio button* ke aplikasi dengan `ng-model`. Tombol radio dengan `ng-model` yang sama dapat memiliki nilai berbeda, tetapi hanya nilai yang dipilih yang akan dipakai.

#### Contoh asli
```html
<div ng-app="">
  <form>
    Pick a topic:
    <input type="radio" ng-model="myVar" value="dogs">Dogs
    <input type="radio" ng-model="myVar" value="tuts">Tutorials
    <input type="radio" ng-model="myVar" value="cars">Cars
  </form>
</div>
```

#### 5 contoh tambahan
**1.**
```html
<div ng-app="">
  <form>
    Pilih buah:
    <input type="radio" ng-model="pilihanBuah" value="apel">Apel
    <input type="radio" ng-model="pilihanBuah" value="mangga">Mangga
    <input type="radio" ng-model="pilihanBuah" value="pisang">Pisang
  </form>
</div>
```

**2.**
```html
<div ng-app="">
  <form>
    Pilih minuman:
    <input type="radio" ng-model="minuman" value="teh">Teh
    <input type="radio" ng-model="minuman" value="kopi">Kopi
    <input type="radio" ng-model="minuman" value="susu">Susu
  </form>
</div>
```

**3.**
```html
<div ng-app="">
  <form>
    Pilih waktu belajar:
    <input type="radio" ng-model="waktu" value="pagi">Pagi
    <input type="radio" ng-model="waktu" value="siang">Siang
    <input type="radio" ng-model="waktu" value="malam">Malam
  </form>
</div>
```

**4.**
```html
<div ng-app="">
  <form>
    Pilih warna:
    <input type="radio" ng-model="warna" value="merah">Merah
    <input type="radio" ng-model="warna" value="biru">Biru
    <input type="radio" ng-model="warna" value="hijau">Hijau
  </form>
</div>
```

**5.**
```html
<div ng-app="">
  <form>
    Pilih ukuran baju:
    <input type="radio" ng-model="ukuran" value="S">S
    <input type="radio" ng-model="ukuran" value="M">M
    <input type="radio" ng-model="ukuran" value="L">L
  </form>
</div>
```

### Selectbox
Hubungkan *select box* ke aplikasi menggunakan `ng-model`. Properti pada `ng-model` akan berisi nilai dari opsi yang terpilih.

#### Contoh asli
```html
<div ng-app="">
  <form>
    Select a topic:
    <select ng-model="myVar">
      <option value="">
      <option value="dogs">Dogs
      <option value="tuts">Tutorials
      <option value="cars">Cars
    </select>
  </form>
</div>
```

#### 5 contoh tambahan
**1.**
```html
<div ng-app="">
  <form>
    Pilih hari:
    <select ng-model="hari">
      <option value="">
      <option value="senin">Senin
      <option value="selasa">Selasa
      <option value="rabu">Rabu
    </select>
  </form>
</div>
```

**2.**
```html
<div ng-app="">
  <form>
    Pilih kota:
    <select ng-model="kota">
      <option value="">
      <option value="jakarta">Jakarta
      <option value="bandung">Bandung
      <option value="surabaya">Surabaya
    </select>
  </form>
</div>
```

**3.**
```html
<div ng-app="">
  <form>
    Pilih kelas:
    <select ng-model="kelas">
      <option value="">
      <option value="x">Kelas X
      <option value="xi">Kelas XI
      <option value="xii">Kelas XII
    </select>
  </form>
</div>
```

**4.**
```html
<div ng-app="">
  <form>
    Pilih metode bayar:
    <select ng-model="bayar">
      <option value="">
      <option value="tunai">Tunai
      <option value="transfer">Transfer
      <option value="ewallet">E-Wallet
    </select>
  </form>
</div>
```

**5.**
```html
<div ng-app="">
  <form>
    Pilih bahasa:
    <select ng-model="bahasa">
      <option value="">
      <option value="indonesia">Indonesia
      <option value="inggris">Inggris
      <option value="jepang">Jepang
    </select>
  </form>
</div>
```

### An AngularJS Form Example
Contoh lengkap formulir dengan *controller*, objek data `user` dan `master`, serta tombol `RESET` menggunakan `ng-click`.

#### Contoh asli
```html
<div ng-app="myApp" ng-controller="formCtrl">
  <form novalidate>
    First Name:<br>
    <input type="text" ng-model="user.firstName"><br>
    Last Name:<br>
    <input type="text" ng-model="user.lastName">
    <br><br>
    <button ng-click="reset()">RESET</button>
  </form>
  <p>form = {{user}}</p>
  <p>master = {{master}}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('formCtrl', function($scope) {
  $scope.master = {firstName: "John", lastName: "Doe"};
  $scope.reset = function() {
    $scope.user = angular.copy($scope.master);
  };
  $scope.reset();
});
</script>
```

#### 5 contoh tambahan
**1.**
```html
<div ng-app="myApp" ng-controller="formCtrl">
  <form novalidate>
    Nama Depan:<br>
    <input type="text" ng-model="user.namaDepan"><br>
    Nama Belakang:<br>
    <input type="text" ng-model="user.namaBelakang">
    <br><br>
    <button ng-click="reset()">RESET</button>
  </form>
  <p>form = {{user}}</p>
  <p>master = {{master}}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('formCtrl', function($scope) {
  $scope.master = {namaDepan: "Budi", namaBelakang: "Santoso"};
  $scope.reset = function() {
    $scope.user = angular.copy($scope.master);
  };
  $scope.reset();
});
</script>
```

**2.**
```html
<div ng-app="myApp" ng-controller="formCtrl">
  <form novalidate>
    Nama Barang:<br>
    <input type="text" ng-model="produk.nama"><br>
    Kategori:<br>
    <input type="text" ng-model="produk.kategori">
    <br><br>
    <button ng-click="reset()">RESET</button>
  </form>
  <p>form = {{produk}}</p>
  <p>master = {{master}}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('formCtrl', function($scope) {
  $scope.master = {nama: "Buku Tulis", kategori: "Alat Tulis"};
  $scope.reset = function() {
    $scope.produk = angular.copy($scope.master);
  };
  $scope.reset();
});
</script>
```

**3.**
```html
<div ng-app="myApp" ng-controller="formCtrl">
  <form novalidate>
    Kota Asal:<br>
    <input type="text" ng-model="alamat.kota"><br>
    Provinsi:<br>
    <input type="text" ng-model="alamat.provinsi">
    <br><br>
    <button ng-click="reset()">RESET</button>
  </form>
  <p>form = {{alamat}}</p>
  <p>master = {{master}}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('formCtrl', function($scope) {
  $scope.master = {kota: "Bandung", provinsi: "Jawa Barat"};
  $scope.reset = function() {
    $scope.alamat = angular.copy($scope.master);
  };
  $scope.reset();
});
</script>
```

**4.**
```html
<div ng-app="myApp" ng-controller="formCtrl">
  <form novalidate>
    Judul Buku:<br>
    <input type="text" ng-model="buku.judul"><br>
    Penulis:<br>
    <input type="text" ng-model="buku.penulis">
    <br><br>
    <button ng-click="reset()">RESET</button>
  </form>
  <p>form = {{buku}}</p>
  <p>master = {{master}}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('formCtrl', function($scope) {
  $scope.master = {judul: "Belajar Dasar", penulis: "Rani"};
  $scope.reset = function() {
    $scope.buku = angular.copy($scope.master);
  };
  $scope.reset();
});
</script>
```

**5.**
```html
<div ng-app="myApp" ng-controller="formCtrl">
  <form novalidate>
    Nama Siswa:<br>
    <input type="text" ng-model="siswa.nama"><br>
    Kelas:<br>
    <input type="text" ng-model="siswa.kelas">
    <br><br>
    <button ng-click="reset()">RESET</button>
  </form>
  <p>form = {{siswa}}</p>
  <p>master = {{master}}</p>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('formCtrl', function($scope) {
  $scope.master = {nama: "Siti", kelas: "XI IPA 1"};
  $scope.reset = function() {
    $scope.siswa = angular.copy($scope.master);
  };
  $scope.reset();
});
</script>
```

## Security and Privacy
Tidak ada dampak langsung terhadap keamanan atau privasi pada contoh dasar ini. Namun, menonaktifkan validasi bawaan peramban dengan `novalidate` harus diimbangi dengan validasi sisi klien dan sisi server (*backend*) serta sanitasi input agar terhindar dari celah keamanan seperti *Cross-Site Scripting* (XSS) dan jangan memasukkan data pribadi sensitif ke dalam nilai bawaan (*master*) di kode klien.

## Technical Summary
AngularJS menyinkronkan data antara elemen DOM dan *scope* melalui *two-way data binding* serta *digest cycle*. Pada contoh formulir, `angular.copy()` digunakan agar perubahan pada data form tidak langsung mengubah data awal (`master`) sebelum direset.

## Spesifications
Fitur kontrol formulir, *two-way data binding* (`ng-model`), dan direktif *event* (`ng-show`, `ng-click`) pada *framework* JavaScript AngularJS.

## Compability
| Lingkungan / Pustaka | Status Kompatibilitas |
|---|---|
| Peramban Web Modern (JavaScript ES5) & AngularJS 1.x | Kompatibel; atribut `novalidate` mengikuti standar HTML5 |

## Reference
W3Schools AngularJS Forms: https://www.w3schools.com/angularjs/angularjs_forms.asp
