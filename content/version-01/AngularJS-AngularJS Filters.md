---
date: 2026-12-25T13:22:00+07:00
title: "AngularJS Filters"
group: "AngularJS"
sorts: 10
terms: "framework"
owner: Azmia El Fakhira Averus
description: "Penjelasan mengenai pengenalan AngularJS serta penggunaan Filters (bawaan, ekspresi, direktif, input pengguna, sorting, dan custom filter) berdasarkan W3Schools."
---

## General
AngularJS adalah framework JavaScript yang ditambahkan ke halaman HTML melalui tag `<script>`, memperluas atribut HTML dengan direktif `ng-*`, dan menghubungkan data ke tampilan dengan ekspresi. Salah satu fitur utamanya adalah **filter**, yang dipakai untuk memformat atau menyaring data menggunakan karakter pipe (`|`) di dalam ekspresi maupun direktif seperti `ng-repeat`. Filter bawaan mencakup `currency`, `date`, `filter`, `json`, `limitTo`, `lowercase`, `number`, `orderBy`, dan `uppercase`, serta mendukung penyaringan berbasis input pengguna, pengurutan tabel interaktif, hingga pembuatan *custom filter* lewat `app.filter()`.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`ng-app` / `ng-model` / `ng-bind`** | Direktif inti untuk mendefinisikan aplikasi, mengikat input, dan menampilkan data |
| **`currency` / `number` / `date`** | Filter bawaan untuk memformat mata uang, angka, dan tanggal |
| **`uppercase` / `lowercase`** | Filter untuk mengubah kapitalisasi string |
| **`orderBy` / `filter` / `limitTo`** | Filter untuk mengurutkan, menyaring array, atau membatasi jumlah elemen/karakter |
| **`json`** | Filter untuk mengubah objek menjadi string JSON |
| **`app.filter()`** | Factory untuk mendaftarkan *custom filter* pada modul AngularJS |

## Example

### code snipet 1
```html
<div ng-app="storeApp" ng-controller="menuCtrl">
  <p>Menu: {{ menuName | uppercase }} ({{ category | lowercase }})</p>
</div>
```

### code snipet 2
```html
<div ng-app="storeApp" ng-controller="menuCtrl">
  <input type="text" ng-model="cariKopi" placeholder="Cari kopi...">
  <ul>
    <li ng-repeat="item in daftarKopi | filter:cariKopi | orderBy:'nama'">
      {{ item.nama }} - {{ item.harga | currency:'Rp ' }}
    </li>
  </ul>
</div>
```

### code snipet 3
```html
<div ng-app="storeApp" ng-controller="menuCtrl">
  <p>3 pesanan teratas: {{ pesanan | limitTo:3 }}</p>
  <pre>{{ pesanan | json }}</pre>
</div>
```

### code snipet 4
```html
<div ng-app="storeApp" ng-controller="menuCtrl">
  <p>Tanggal cetak: {{ tanggalTransaksi | date:'dd-MM-yyyy' }}</p>
</div>
```

### code snipet 5
```html
<div ng-app="storeApp" ng-controller="menuCtrl">
  <p>{{ kodeVoucher | sensorKode }}</p>
</div>
<script>
  angular.module('storeApp', [])
    .filter('sensorKode', function() {
      return function(input) {
        if (!input) return '';
        return input.slice(0, 2) + '****';
      };
    });
</script>
```

## Security and Privacy
- Binding data melalui ekspresi dan direktif `ng-bind` membantu memisahkan logika tampilan dari manipulasi DOM langsung, meski input pengguna pada filter tetap perlu divalidasi di sisi aplikasi.
- Pemformatan seperti `sensorKode` pada contoh di atas hanya bersifat tampilan (*masking* UI) dan bukan pengganti enkripsi atau proteksi data sensitif di *server*.

## Technical Summary
- Operator `|` merangkai ekspresi atau koleksi ke fungsi filter sebelum dirender ke *view*.
- Filter `filter` bekerja pada array dan bereaksi otomatis terhadap perubahan model pada `ng-model`.
- *Custom filter* mengembalikan fungsi transformasi murni agar mudah digunakan ulang lintas *controller*.

## Spesifications
- Framework: AngularJS (contoh CDN pada materi: `1.6.9`).
- Sintaks pemanggilan: `{{ ekspresi | namaFilter }}` dan `ng-repeat="x in list | filter:query"`.
- Registrasi filter kustom: `module.filter('nama', factoryFn)`.

## Compatibility

| Browser / Platform | Support | Notes |
| :--- | :---: | :--- |
| Chrome | Supported | Mendukung HTML standar, `angular.module`, dan `ng-click` untuk pengurutan kolom tabel. |
| Edge | Supported | Didukung penuh pada Chromium/modern Edge. |
| Firefox | Supported | Didukung penuh pada versi modern. |
| Safari | Supported | Didukung penuh pada versi modern. |
| Opera | Supported | Didukung penuh pada versi modern. |

## Reference
- W3Schools. (n.d.). AngularJS filters. W3Schools. [https://www.w3schools.com/angular/angular_filters.asp]
