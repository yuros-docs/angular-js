---
Date: 2026-12-27T09:00:00+07:00
Title: "AngularJS Scopes"
Group: AngularJS
sorts: 19
Terms: "Programing"
Owner: Nur Adelia Sispa
Description: "Explanation of scope in AngularJS along with some code examples."
---

## General

Scope adalah objek yang digunakan untuk menyimpan data dan fungsi yang menghubungkan tampilan (HTML) dengan controller (JavaScript) pada AngularJS. Data atau fungsi yang disimpan di dalam `$scope` bisa digunakan oleh HTML. Di HTML, data tersebut dipanggil tanpa menuliskan `$scope`, misalnya {{nama}}.

Dalam satu aplikasi bisa terdapat beberapa scope. Setiap controller mempunyai scope sendiri yang biasanya menjadi bagian dari scope utama. `$rootScope` merupakan scope utama yang dapat diakses oleh bagian aplikasi melalui hubungan antar-scope. Jika terdapat nama variabel yang sama, maka variabel pada scope terdekat yang akan digunakan.

## Atribute

| Istilah | Penjelasan |
|---|---|
| `$scope` | Objek yang menyimpan data dan fungsi milik controller. |
| `$rootScope` | Scope utama yang menjadi induk dari scope lainnya. |
| `ng-app` | Menandai elemen tempat aplikasi AngularJS dijalankan. |
| `ng-controller` | Menhubungkan controller dengan bagian tampilan HTML. |
| `ng-model` | Menghubungkan input dengan data yang ada di scope. |
| `ng-click` | Menjalankan fungsi atau perintah ketika elemen diklik. |

## Example

Bentuk umum:

```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.min.js"></script>

<div ng-app="namaApp" ng-controller="namaCtrl">
    {{namaData}}
</div>  

<script>
angular.module('namaApp', []).controller('namaCtrl', function($scope) {
    $scope.namaData = "nilai";
});
</script>
```

Setiap contoh dijalankan dalam file terpisah, dengan baris `<script src>` diletakkan paling atas.

### code snipet 1

Data buku yang dipinjam

```html
<div ng-app="perpus" ng-controller="pinjamCtrl">
    <p>{{buku.judul}} dikembalikan hari {{buku.batas}}</p>
</div>

<script>
angular.module('perpus', []).controller('pinjamCtrl', function($scope) {
    $scope.buku = { judul: "Basis Data", batas: "Jumat" };
});
</script>
```

Output:

```
Basis Data dikembalikan hari Jumat
```

### code snipet 2

Menghitung biaya parkir.

```html
<div ng-app="parkir" ng-controller="parkirCtrl">
    Lama (jam): <input type="number" ng-model="jam">
    <p>Biaya: Rp{{jam * 2000}}</p>
</div>

<script>
angular.module('parkir', []).controller('parkirCtrl', function($scope) {
    $scope.jam = 3;
});
</script>
```

Output (teks di bawah input):

```
Biaya: Rp6000
```

### code snipet 3

Isi celengan.

```html
<div ng-app="celengan" ng-controller="tabungCtrl">
    <button ng-click="nabung()">Isi celengan 5000</button>
    <p>Saldo: Rp{{saldo}}</p>
</div>

<script>
angular.module('celengan', []).controller('tabungCtrl', function($scope) {
    $scope.saldo = 0;
    $scope.nabung = function() {
        $scope.saldo += 5000;
    };
});
</script>
```

Output setelah tombol diklik 2 kali:

```
Saldo: Rp10000
```

### code snipet 4

Scope anak membaca data scope induk.

```html
<div ng-app="kuliah" ng-controller="kelasCtrl">
    <div ng-controller="kelompokCtrl">
        <p>Kelas {{kelas}}, {{kelompok}}</ p>
    </div>
</div>

<script>
var app = angular.module('kelasCtrl', function($scope){
    $scope.kelas = "A";
});
app.controller('kelompokCtrl', function($scope) {
    $scope.kelompok = "Kelompok 10";
});
</script>
```

Output:

```
Kelas A, Kelompok 10
```

### code snipet 5

Status lampu teras dan kamar.

```html
<div ng-app="rumah">
    <p ng-controller="terasCtrl">Lampu teras: {{status}}</p>
    <p ng-controller="kamarCtrl">Lampu kamar: {{status}}</p>
</div>

<script>
var app = angular.module('rumah', []);
app.controller('terasCtrl', function($scope) {
    $scope.status = "Menyala";
});
app.controller('kamarCtrl', function($scope) {
    $scope.status = "Mati";
});
</script>
```

Output:

```
Lampu teras: Menyala
Lampu kamar: Mati
```

## Security and Privacy

- Dukungan resmi AngularJS sudah berakhir, sehingga tidak ada lagi pembaruan keamanan resmi dari tim pengembang.
- Data yang disimpan di scope berada di browser dan dapat dilihat oleh pengguna, Oleh karena itu jangan menyimpan kata sandi atau informasi rahasia di dalamnya.
- Jangan memasukkan input dari pengguna secara langsung ke dalam template AngularJS karena dapat menimbulkan risiko keamanan.

## Techinal Summary

- Scope tersusun secara bertingkat dan saling berhubungan dalam aplikasi AngularJS.
- Scope anak dapat mengakses data dari scope induknya.
- Perubahan data pada scope dapat diperbarui secara otomatis pada tampilan melalui mekanisme `data binding` dan proses `digest cycle`.

## Compatibility

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| HTML | Ya | Digunakan untuk membuat tampilan dengan bantuan directive AngularJS.|
| JavaScript | Ya | AngularJS dikembangkan menggunnakan JavaScript. |
| Browser | Ya | Berjalan di dalam browser yang mendukung AngularJS. |
| Angular (versi 2 ke atas) | Tidak langsung | Menggunakan sistem yang berbeda dan tidak memakai `$scope`. |

## Reference

- AngularJS. (n.d.). Scopes. AngularJS Developer Guide. https://docs.angularjs.org/guide/scope
- W3Schools. (n.d.). AngularJS scopes. https://www.w3schools.com/angularjs/angularjs_scopes.asp
