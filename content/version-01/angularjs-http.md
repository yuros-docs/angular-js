---
date: 2026-12-28T09:00:00+07:00
title: "AngularJS Http"
group: "AngularJS"
sorts: 13
terms: "programing"
owner: Kaesya Nursyafitri
description: "Fetching data from a server using the $http service in AngularJS"
---
## General
`$http` adalah layanan AngularJS untuk mengirim permintaan ke server dan menerima responsnya. Hasilnya diproses lewat `.then()`: fungsi pertama untuk berhasil, fungsi kedua untuk gagal.
- **Layanan $http:** halaman web dapat meminta data dari server, lalu menampilkan jawabannya.
- **Metode:** tersedia cara singkat seperti `.get()` dan `.post()`. Bentuk lengkapnya berupa objek berisi metode, alamat, serta fungsi untuk hasil berhasil dan gagal.
- **Properti respons:** jawaban server memuat `config` (pengaturan permintaan), `data` (isi), `headers` (informasi header), `status` (kode), dan `statusText` (keterangan).
- **Penanganan error:** fungsi kedua pada `.then()` dijalankan jika permintaan gagal.
- **JSON:** format pertukaran data yang mudah dipakai JavaScript. Daftar data dapat ditampilkan dengan `ng-repeat`.
## Attribute
| Atribut | Fungsi |
|---|---|
| `$http.get()` | Mengambil data |
| `.then()` | Memproses hasil |
| `.data` | Isi respons |
| `.status` | Kode status HTTP |
| `.statusText` | Keterangan status |
| `ng-repeat` | Mengulang tampilan untuk tiap data |
Metode singkat lainnya: `post`, `put`, `patch`, `delete`, `head`, dan `jsonp`.
## Example
Siapkan `sapaan.txt` berisi `Selamat datang!` dan `buku.json` berisi:
```json
{"records": [{"judul": "Katalogisasi"}, {"judul": "Klasifikasi"}]}
```
Simpan semua file di satu folder, lalu buka lewat server lokal seperti XAMPP.
### code snippet 1: GET sederhana
`$http.get()` mengambil isi file dari server, lalu hasilnya ditampilkan di halaman.
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="a" ng-controller="c"><p>{{pesan}}</p></div>
<script>
angular.module('a', []).controller('c', function($scope, $http) {
  $http.get('sapaan.txt').then(function(res) {
    $scope.pesan = res.data;
  });
});
</script>
```
Output:
```text
Selamat datang!
```
### code snippet 2: Bentuk objek
Permintaan juga bisa ditulis sebagai objek berisi metode dan alamat tujuan.
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="a" ng-controller="c"><p>{{pesan}}</p></div>
<script>
angular.module('a', []).controller('c', function($scope, $http) {
  $http({ method: 'GET', url: 'sapaan.txt' }).then(function(res) {
    $scope.pesan = 'Pesan: ' + res.data;
  });
});
</script>
```
Output:
```text
Pesan: Selamat datang!
```
### code snippet 3: Properti respons
Respons membawa informasi status. `statusText` bisa kosong pada server HTTP/2.
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="a" ng-controller="c"><p>{{pesan}}</p></div>
<script>
angular.module('a', []).controller('c', function($scope, $http) {
  $http.get('sapaan.txt').then(function(res) {
    $scope.pesan = res.status + ' ' + res.statusText;
  });
});
</script>
```
Output:
```text
200 OK
```
### code snippet 4: Penanganan error
Jika file tidak ditemukan, fungsi kedua di `.then()` yang dijalankan.
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="a" ng-controller="c"><p>{{pesan}}</p></div>
<script>
angular.module('a', []).controller('c', function($scope, $http) {
  $http.get('tidakada.txt').then(function(res) {
    $scope.pesan = res.data;
  }, function(res) {
    $scope.pesan = 'Gagal: ' + res.status;
  });
});
</script>
```
Output:
```text
Gagal: 404
```
### code snippet 5: Data JSON
Data JSON berupa daftar ditampilkan satu per satu dengan `ng-repeat`.
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>
<div ng-app="a" ng-controller="c">
  <ul><li ng-repeat="b in daftar">{{b.judul}}</li></ul>
</div>
<script>
angular.module('a', []).controller('c', function($scope, $http) {
  $http.get('buku.json').then(function(res) {
    $scope.daftar = res.data.records;
  });
});
</script>
```
Output:
```text
- Katalogisasi
- Klasifikasi
```
## Security and Privacy
Gunakan HTTPS, periksa hak akses di sisi server, dan jangan menaruh kunci API di kode halaman.
## Technical Summary
`$http` memakai `XMLHttpRequest` dan bekerja secara asinkron.
## Spesifications
Contoh memakai AngularJS 1.8.3. Dukungan resmi AngularJS sudah berakhir sejak Januari 2022.
## Compability
| Teknologi | Keterangan |
|---|---|
| Browser modern | Dapat menjalankan contoh |
| PHP, Node.js | Dapat menjadi penyedia data |
| Angular (2+) | Berbeda, memakai `HttpClient` |
## References
- W3Schools. (n.d.). *AngularJS AJAX - $http*. Retrieved December 28, 2026, from https://www.w3schools.com/angularjs/angularjs_http.asp
