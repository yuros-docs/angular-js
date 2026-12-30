---
date: 2026-12-29T09:00:00+07:00
title: "AngularJS DOM"
group: "ANGULARJS"
sorts: 7
terms: "programming"
owner: 
- "Bella Safana Azzahra"
description: "An introduction to AngularJS DOM directives for controlling HTML element attributes, visibility, and interactive behavior."
---

## General

AngularJS DOM merupakan fitur dalam AngularJS yang digunakan untuk menghubungkan data aplikasi dengan atribut elemen HTML DOM (Document Object Model). Fitur ini memungkinkan pengembang mengatur perilaku dan tampilan elemen HTML berdasarkan nilai data atau ekspresi tertentu.

AngularJS menyediakan beberapa directive untuk mengontrol elemen HTML, di antaranya `ng-disabled`, `ng-show`, dan `ng-hide`.

1. **ng-disabled**

   Directive `ng-disabled` digunakan untuk menghubungkan data aplikasi dengan atribut `disabled` pada elemen HTML. Apabila nilai yang diberikan bernilai `true`, elemen akan dinonaktifkan. Sebaliknya, jika bernilai `false`, elemen dapat digunakan kembali.

2. **ng-show**

   Directive `ng-show` digunakan untuk menampilkan atau menyembunyikan elemen HTML berdasarkan kondisi tertentu. Jika ekspresi menghasilkan nilai `true`, elemen akan ditampilkan. Jika menghasilkan `false`, elemen akan disembunyikan.

3. **ng-hide**

   Directive `ng-hide` memiliki fungsi yang berlawanan dengan `ng-show`. Directive ini menyembunyikan elemen ketika ekspresinya bernilai `true` dan menampilkan elemen ketika ekspresinya bernilai `false`.

Dengan menggunakan ketiga directive tersebut, pengembang dapat mengatur tampilan halaman web secara dinamis tanpa harus mengubah elemen HTML secara manual.

## Attribute

AngularJS DOM memiliki beberapa directive yang digunakan untuk mengatur atribut dan tampilan elemen HTML.

| Attribute / Directive | Fungsi |
|---|---|
| `ng-disabled` | Mengatur kondisi aktif atau nonaktif suatu elemen HTML berdasarkan nilai data. |
| `ng-show` | Menampilkan elemen HTML ketika kondisi bernilai `true`. |
| `ng-hide` | Menyembunyikan elemen HTML ketika kondisi bernilai `true`. |
| `ng-model` | Menghubungkan nilai elemen HTML, seperti input atau checkbox, dengan data aplikasi. |
| `ng-init` | Memberikan nilai awal pada variabel dalam aplikasi AngularJS. |
| `ng-app` | Menandai elemen HTML sebagai bagian dari aplikasi AngularJS. |

**Penjelasan atribut yang digunakan:**

- `ng-app`: Digunakan untuk memulai aplikasi AngularJS.
- `ng-init`: Digunakan untuk menentukan nilai awal variabel.
- `ng-model`: Digunakan untuk menghubungkan data pada elemen HTML dengan variabel aplikasi.
- `ng-disabled`: Mengatur apakah suatu elemen dapat digunakan atau tidak.
- `ng-show`: Mengatur apakah elemen ditampilkan berdasarkan kondisi.
- `ng-hide`: Mengatur apakah elemen disembunyikan berdasarkan kondisi.

## Example

Berikut lima contoh penerapan AngularJS DOM menggunakan directive `ng-disabled`, `ng-show`, dan `ng-hide`.

### Code Snippet 1 – Menggunakan ng-disabled

**Kode:**

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="" ng-init="mySwitch=true">

<p>
<button ng-disabled="mySwitch">Click Me!</button>
</p>

<p>
<input type="checkbox" ng-model="mySwitch">
Aktifkan tombol
</p>

<p>Status: {{ mySwitch }}</p>

</div>

</body>
</html>
```

**Output:**

- Pada awalnya, tombol Click Me! tidak dapat ditekan karena nilai `mySwitch` adalah `true`.
- Ketika checkbox diklik, nilai `mySwitch` berubah menjadi `false` sehingga tombol dapat digunakan.
- Jika checkbox diklik kembali, tombol akan dinonaktifkan.

**Penjelasan:** Directive `ng-disabled` menghubungkan variabel `mySwitch` dengan atribut `disabled` pada tombol. Perubahan nilai checkbox melalui `ng-model` akan memengaruhi kondisi tombol.

### Code Snippet 2 – Menampilkan Elemen dengan ng-show

**Kode:**

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">

<p ng-show="true">
Saya terlihat di halaman web.
</p>

<p ng-show="false">
Saya tidak terlihat di halaman web.
</p>

</div>

</body>
</html>
```

**Output:**

```text
Saya terlihat di halaman web.
```

**Penjelasan:** Directive `ng-show` menentukan tampilan elemen berdasarkan nilai kondisi. Paragraf pertama ditampilkan karena nilainya `true`, sedangkan paragraf kedua disembunyikan karena nilainya `false`.

### Code Snippet 3 – Menggunakan Kondisi pada ng-show

**Kode:**

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="" ng-init="hour=13">

<p ng-show="hour > 12">
Selamat siang!
</p>

<p ng-show="hour < 12">
Selamat pagi!
</p>

</div>

</body>
</html>
```

**Output:**

```text
Selamat siang!
```

**Penjelasan:** Directive `ng-show` dapat menggunakan ekspresi perbandingan. Pada contoh ini, variabel `hour` memiliki nilai 13. Karena 13 lebih besar dari 12, teks "Selamat siang!" ditampilkan. Sementara itu, teks "Selamat pagi!" disembunyikan.

### Code Snippet 4 – Menggunakan ng-hide

**Kode:**

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">

<p ng-hide="true">
Teks ini tidak ditampilkan.
</p>

<p ng-hide="false">
Teks ini ditampilkan.
</p>

</div>

</body>
</html>
```

**Output:**

```text
Teks ini ditampilkan.
```

**Penjelasan:** Directive `ng-hide` bekerja dengan cara menyembunyikan elemen ketika kondisi bernilai `true`. Pada contoh pertama, paragraf disembunyikan. Pada contoh kedua, paragraf tetap ditampilkan karena kondisinya bernilai `false`.

### Code Snippet 5 – Menggabungkan ng-show dan ng-hide

**Kode:**

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="" ng-init="isLoggedIn=false">

<p ng-show="isLoggedIn">
Selamat datang, pengguna!
</p>

<p ng-hide="isLoggedIn">
Silakan masuk terlebih dahulu.
</p>

<input type="checkbox" ng-model="isLoggedIn">
Sudah masuk

</div>

</body>
</html>
```

**Output:**

Pada kondisi awal:

```text
Silakan masuk terlebih dahulu.

[ ] Sudah masuk
```

Setelah checkbox diklik:

```text
Selamat datang, pengguna!

[x] Sudah masuk
```

**Penjelasan:** Contoh ini menggabungkan directive `ng-show` dan `ng-hide` dengan variabel `isLoggedIn`. Ketika nilainya `false`, pesan untuk masuk ditampilkan. Setelah checkbox diklik, nilainya berubah menjadi `true`, sehingga pesan selamat datang muncul dan pesan sebelumnya disembunyikan.

## Security and Privacy

AngularJS DOM membantu mengatur tampilan dan perilaku elemen HTML berdasarkan kondisi tertentu. Namun, penggunaan directive seperti `ng-show` dan `ng-hide` bukan merupakan metode untuk melindungi informasi sensitif.

Elemen yang disembunyikan melalui directive tersebut tidak otomatis terlindungi dari akses pengguna. Oleh karena itu, informasi penting tidak boleh hanya diamankan dengan menyembunyikan elemen pada halaman web.

Beberapa hal yang perlu diperhatikan:

1. Jangan menyimpan informasi rahasia pada bagian halaman yang hanya disembunyikan menggunakan directive.
2. Gunakan autentikasi dan otorisasi pada sisi server untuk membatasi akses pengguna.
3. Pastikan data yang dikirim dan diterima aplikasi divalidasi dengan baik.
4. Gunakan koneksi HTTPS untuk melindungi pertukaran data antara pengguna dan server.

Dengan demikian, directive AngularJS DOM sebaiknya digunakan untuk mengatur tampilan antarmuka, bukan sebagai sistem keamanan utama aplikasi.

## Technical Summary

AngularJS DOM menggunakan directive untuk menghubungkan data aplikasi dengan elemen HTML. Directive tersebut bekerja berdasarkan nilai variabel atau ekspresi yang dievaluasi oleh AngularJS.

Ringkasan teknis:

- **Framework:** AngularJS.
- **Konsep utama:** Document Object Model (DOM).
- **Bahasa yang digunakan:** HTML dan JavaScript.
- **Sistem pengaturan:** Directive dan data binding.
- **Directive utama:** `ng-disabled`, `ng-show`, dan `ng-hide`.
- **Penghubung data:** `ng-model`.
- **Inisialisasi aplikasi:** `ng-app` dan `ng-init`.
- **Hasil penerapan:** Mengatur kondisi aktif, menampilkan, dan menyembunyikan elemen HTML secara dinamis.

## Specifications

Spesifikasi teknologi yang digunakan dalam AngularJS DOM:

| Komponen | Keterangan |
|---|---|
| Nama teknologi | AngularJS DOM |
| Framework | AngularJS |
| Bahasa pemrograman | JavaScript |
| Bahasa markup | HTML |
| Model dokumen | Document Object Model (DOM) |
| Jenis fitur | Directive |
| Pengolahan data | Data binding |
| Directive utama | ng-disabled, ng-show, ng-hide |
| Penggunaan | Pengaturan atribut dan tampilan elemen HTML |
| Library | AngularJS JavaScript Library |

## Compatibility

AngularJS DOM digunakan bersama teknologi web yang mendukung aplikasi AngularJS.

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| HTML | Kompatibel | Digunakan untuk membentuk elemen halaman web. |
| JavaScript | Kompatibel | Menjalankan fungsi dan mekanisme AngularJS. |
| CSS | Kompatibel | Mengatur tampilan visual halaman web. |
| DOM | Kompatibel | Menjadi struktur dokumen yang diatur oleh directive AngularJS. |
| Browser modern | Mendukung AngularJS 1.x | Dapat menjalankan aplikasi selama fitur JavaScript yang dibutuhkan tersedia. |
| Angular (versi modern) | Berbeda framework | AngularJS dan Angular merupakan dua framework yang berbeda dan tidak menggunakan directive yang sama. |

## Reference

W3Schools. (n.d.). *AngularJS HTML DOM*. https://www.w3schools.com/angularjs/angularjs_htmldom.asp

Google. (n.d.). *AngularJS*. https://angularjs.org/
