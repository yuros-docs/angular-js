---
date: 2026-12-27T21:13:15+07:00
title: "AngularJS and W3.CSS"
group: "AngularJS"
sorts: 25
terms: "framework"
owner: Aisha Kamila
description: "Documentation on integrating the W3.CSS stylesheet with the AngularJS framework to build interactive user interfaces."
---

## General
W3.CSS adalah framework CSS modern yang dapat digunakan dengan mudah bersama AngularJS untuk membangun tampilan web yang responsif dan interaktif. Dengan menyertakan file stylesheet W3.CSS di bagian `<head>` dokumen HTML serta menghubungkannya dengan pustaka AngularJS, pengembang dapat menggabungkan direktif (*directives*) AngularJS seperti pengulangan data, validasi formulir, dan manipulasi status tampilan dengan kelas-kelas utilitas visual dari W3.CSS seperti tabel, tombol, dan input formulir[cite: 11].

## Attribute
Berikut adalah atribut direktif AngularJS, kelas W3.CSS, dan properti `$scope` utama yang digunakan:
- **AngularJS Directives**
  - `ng-app`: Mendefinisikan root aplikasi AngularJS pada elemen `<body>`.
  - `ng-controller`: Menentukan controller yang mengelola logika dan data pada elemen `<body>`.
  - `ng-repeat`: Mengulang elemen `<tr>` untuk setiap item di dalam array `users`.
  - `ng-click`: Memanggil fungsi `editUser()` ketika elemen `<button>` diklik.
  - `ng-show` & `ng-hide`: Menampilkan atau menyembunyikan elemen berdasarkan nilai boolean (`edit` dan `hideform`).
  - `ng-model`: Menghubungkan (*two-way data binding*) nilai elemen `<input>` dengan variabel di `$scope`.
  - `ng-disabled`: Menonaktifkan elemen `<button>` atau `<input>` apabila kondisi tertentu bernilai `true`.
- **W3.CSS Classes**
  - `w3-container`: Mendefinisikan wadah konten (*content container*).
  - `w3-table`, `w3-bordered`, `w3-striped`: Membentuk tampilan tabel dengan garis tepi dan baris belang.
  - `w3-btn`, `w3-green`, `w3-ripple`: Memberikan gaya tombol, warna hijau, dan efek gelombang saat diklik.
  - `w3-input`, `w3-border`: Memberikan gaya dan garis tepi pada kolom input.
- **JavaScript `$scope` Properties**
  - `$scope.fName`, `$scope.lName`, `$scope.passw1`, `$scope.passw2`: Variabel model untuk menyimpan data input pengguna.
  - `$scope.users`: Variabel model berupa array objek data pengguna.
  - `$scope.edit`, `$scope.hideform`, `$scope.error`, `$scope.incomplete`: Status boolean untuk mengontrol tampilan formulir dan validasi.
  - `$scope.editUser()`, `$scope.$watch()`, `$scope.test()`: Fungsi untuk mengisi variabel model, memantau perubahan input, dan memvalidasi kecocokan kata sandi serta kelengkapan data[cite: 11].

## Example

### code snipet 1
**Daftar Produk Interaktif dengan Kartu W3.CSS (`w3-card-4`)**
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="[https://www.w3schools.com/w3css/4/w3.css](https://www.w3schools.com/w3css/4/w3.css)">
  <script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
</head>
<body ng-app="shopApp" ng-controller="shopCtrl" class="w3-container">
  <h2>Katalog Produk</h2>
  <div class="w3-row-padding">
    <div class="w3-third w3-margin-bottom" ng-repeat="item in products">
      <div class="w3-card-4 w3-padding">
        <h4>{{ item.name }}</h4>
        <p class="w3-text-green">Rp{{ item.price }}</p>
        <button class="w3-button w3-blue w3-ripple" ng-click="addToCart(item)">Tambah</button>
      </div>
    </div>
  </div>
  <p><strong>Total Item di Keranjang:</strong> {{ cartCount }}</p>

  <script>
    angular.module('shopApp', []).controller('shopCtrl', function($scope) {
      $scope.cartCount = 0;
      $scope.products = [
        { name: 'Keyboard Mekanikal', price: 450000 },
        { name: 'Mouse Wireless', price: 150000 },
        { name: 'Headset Gaming', price: 320000 }
      ];
      $scope.addToCart = function(item) {
        $scope.cartCount++;
      };
    });
  </script>
</body>
</html>
```

### code snipet 2
**Filter Pencarian Tabel Real-Time dengan `w3-input` dan `ng-model`**
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="[https://www.w3schools.com/w3css/4/w3.css](https://www.w3schools.com/w3css/4/w3.css)">
  <script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
</head>
<body ng-app="searchApp" ng-controller="searchCtrl" class="w3-container">
  <h3>Pencarian Karyawan</h3>
  <input class="w3-input w3-border w3-margin-bottom" type="text" ng-model="keyword" placeholder="Cari nama atau divisi...">
  <table class="w3-table w3-bordered w3-striped">
    <tr class="w3-teal">
      <th>Nama</th>
      <th>Divisi</th>
    </tr>
    <tr ng-repeat="emp in employees | filter:keyword">
      <td>{{ emp.name }}</td>
      <td>{{ emp.role }}</td>
    </tr>
  </table>

  <script>
    angular.module('searchApp', []).controller('searchCtrl', function($scope) {
      $scope.employees = [
        { name: 'Andi Saputra', role: 'Frontend Developer' },
        { name: 'Budi Santoso', role: 'Backend Developer' },
        { name: 'Citra Lestari', role: 'UI/UX Designer' },
        { name: 'Dewi Anggraini', role: 'QA Engineer' }
      ];
    });
  </script>
</body>
</html>
```

### code snipet 3
**Daftar Tugas (*To-Do List*) dengan Panel Notifikasi `w3-panel`**
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="[https://www.w3schools.com/w3css/4/w3.css](https://www.w3schools.com/w3css/4/w3.css)">
  <script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
</head>
<body ng-app="todoApp" ng-controller="todoCtrl" class="w3-container">
  <h3>Daftar Tugas Harian</h3>
  <div class="w3-row">
    <div class="w3-threequarter">
      <input class="w3-input w3-border" type="text" ng-model="newTask" placeholder="Tulis tugas baru...">
    </div>
    <div class="w3-quarter">
      <button class="w3-button w3-green w3-block" ng-click="addTask()">Tambah</button>
    </div>
  </div>

  <div class="w3-panel w3-pale-red w3-border" ng-show="errorMsg">
    <p>{{ errorMsg }}</p>
  </div>

  <ul class="w3-ul w3-border w3-margin-top">
    <li ng-repeat="t in tasks" class="w3-display-container">
      {{ t }}
      <span ng-click="removeTask($index)" class="w3-button w3-transparent w3-display-right">&times;</span>
    </li>
  </ul>

  <script>
    angular.module('todoApp', []).controller('todoCtrl', function($scope) {
      $scope.tasks = ['Belajar AngularJS', 'Mencoba W3.CSS'];
      $scope.errorMsg = '';
      $scope.addTask = function() {
        if (!$scope.newTask) {
          $scope.errorMsg = 'Tugas tidak boleh kosong!';
          return;
        }
        $scope.errorMsg = '';
        $scope.tasks.push($scope.newTask);
        $scope.newTask = '';
      };
      $scope.removeTask = function(index) {
        $scope.tasks.splice(index, 1);
      };
    });
  </script>
</body>
</html>
```

### code snipet 4
**Tab Navigasi Dinamis dengan `w3-bar` dan `ng-show`**
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="[https://www.w3schools.com/w3css/4/w3.css](https://www.w3schools.com/w3css/4/w3.css)">
  <script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
</head>
<body ng-app="tabApp" ng-controller="tabCtrl" class="w3-container">
  <div class="w3-bar w3-black">
    <button class="w3-bar-item w3-button" ng-class="{'w3-red': activeTab === 'profil'}" ng-click="activeTab = 'profil'">Profil</button>
    <button class="w3-bar-item w3-button" ng-class="{'w3-red': activeTab === 'pengaturan'}" ng-click="activeTab = 'pengaturan'">Pengaturan</button>
  </div>

  <div class="w3-container w3-border w3-padding" ng-show="activeTab === 'profil'">
    <h4>Halaman Profil</h4>
    <p>Informasi akun pengguna ditampilkan di sini.</p>
  </div>

  <div class="w3-container w3-border w3-padding" ng-show="activeTab === 'pengaturan'">
    <h4>Halaman Pengaturan</h4>
    <p>Konfigurasi preferensi aplikasi berada di sini.</p>
  </div>

  <script>
    angular.module('tabApp', []).controller('tabCtrl', function($scope) {
      $scope.activeTab = 'profil';
    });
  </script>
</body>
</html>
```

### code snipet 5
**Validasi Formulir Email dan Kata Sandi dengan `w3-text-red` dan `ng-disabled`**
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="[https://www.w3schools.com/w3css/4/w3.css](https://www.w3schools.com/w3css/4/w3.css)">
  <script src="[https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js](https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js)"></script>
</head>
<body ng-app="formApp" ng-controller="formCtrl" class="w3-container">
  <form name="regForm" class="w3-card-4 w3-padding" style="max-width:400px;" novalidate>
    <h3>Registrasi</h3>
    <label>Email</label>
    <input class="w3-input w3-border" type="email" name="userEmail" ng-model="email" required>
    <span class="w3-text-red" ng-show="regForm.userEmail.$touched && regForm.userEmail.$invalid">
      Format email tidak valid.
    </span>

    <label class="w3-margin-top">Username</label>
    <input class="w3-input w3-border" type="text" name="username" ng-model="username" ng-minlength="4" required>
    <span class="w3-text-red" ng-show="regForm.username.$touched && regForm.username.$invalid">
      Username minimal 4 karakter.
    </span>

    <button class="w3-button w3-green w3-margin-top" ng-disabled="regForm.$invalid" ng-click="submitForm()">Daftar</button>
    <p class="w3-text-blue" ng-show="message">{{ message }}</p>
  </form>

  <script>
    angular.module('formApp', []).controller('formCtrl', function($scope) {
      $scope.submitForm = function() {
        $scope.message = 'Registrasi berhasil untuk ' + $scope.username;
      };
    });
  </script>
</body>
</html>
```

## Security and Privacy
- **Validasi Sisi Klien vs. Sisi Server**: Pengecekan menggunakan `$scope.$watch()` dan `$scope.test()` pada contoh AngularJS hanya berfungsi untuk meningkatkan pengalaman pengguna (*User Experience*). Validasi akhir (terutama kecocokan kata sandi dan keamanan input) tetap wajib dilakukan di sisi server (*backend*).
- **Pengelolaan Data Sensitif**: Jangan menyimpan kata sandi dalam bentuk teks biasa (*plain text*) di dalam variabel `$scope` atau array klien untuk aplikasi produksi. - **Keamanan CDN (*Content Delivery Network*)**: Memuat W3.CSS dan AngularJS melalui CDN eksternal sebaiknya dilengkapi dengan atribut *Subresource Integrity* (SRI) guna mencegah risiko modifikasi skrip oleh pihak ketiga[cite: 11].

## Technical Summary 
Integrasi AngularJS dan W3.CSS bekerja dengan memisahkan logika aplikasi dan lapisan presentasi. AngularJS versi `1.6.9` mengelola state aplikasi melalui pola *Model-View-Controller* (MVC) dan melakukan *two-way data binding* lewat siklus `$digest` serta `$scope.$watch()` untuk memantau perubahan pada `passw1`, `passw2`, `fName`, dan `lName`. Sementara itu, W3.CSS v4 menyediakan styling ringan berbasis kelas tanpa ketergantungan JavaScript tambahan sehingga tidak menimbulkan konflik dengan siklus hidup DOM milik AngularJS[cite: 11].

## Spesifications
- **Framework JavaScript**: AngularJS (`1.6.9` melalui Google Hosted Libraries CDN)
- **Framework CSS**: W3.CSS versi `4` (`https://www.w3schools.com/w3css/4/w3.css`)
- **Pola Arsitektur**: *Model-View-Controller* (MVC) / *Model-View-ViewModel* (MVVM)
- **Mekanisme Binding**: *Two-Way Data Binding* (`ng-model` dan ekspresi `{{ }}`)
- **Struktur File**: `HTML` (View), `myUsers.js` (Module & Controller)[cite: 11]

## Compability

| Teknologi / Platform | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Edge, Firefox, Safari)** | Penuh (100%) | Mendukung sepenuhnya HTML5, CSS3 dari W3.CSS, dan eksekusi skrip AngularJS. |
| **W3.CSS v4** | Penuh (100%) | Berjalan mulus bersama direktif AngularJS tanpa konflik DOM atau JavaScript. |
| **Bootstrap / Framework CSS Lain** | Tinggi | Dapat digabungkan, namun perlu penyesuaian agar tidak terjadi tumpang tindih nama kelas. |
| **Angular Modern (v2+)** | Tidak Kompatibel | AngularJS (v1.x) memiliki arsitektur dan sintaks yang berbeda dari Angular berbasis TypeScript. |
| **Perangkat Mobile (Responsif)** | Penuh (100%) | Kelas tata letak W3.CSS dirancang *mobile-first* dan responsif di berbagai ukuran layar. |

## Reference
- Google. (n.d.). *AngularJS API Documentation*. AngularJS. https://docs.angularjs.org/api
- W3Schools. (n.d.). *AngularJS and W3.CSS*. W3Schools Online Web Tutorials. https://www.w3schools.com/angular/angular_w3css.asp
