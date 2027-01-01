---
date: 2026-12-29T00:00:00+07:00
title: "AngularJS HOME"
group: "AngularJS"
sorts: 12
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Simple overview of AngularJS framework, directives, and basic expressions for extending HTML."
---

## General

AngularJS adalah *framework* JavaScript berbasis *front-end* yang digunakan untuk memperluas fungsionalitas HTML dengan atribut baru. *Framework* ini memudahkan pembuatan aplikasi web satu halaman (*Single Page Application* / SPA) dan sangat praktis untuk melakukan pengikatan data (*data binding*) antara tampilan HTML dan logika JavaScript.

Halaman utama AngularJS mengenalkan tiga arahan (*directive*) dasar untuk memulai:
* **`ng-app`**: Mendefinisikan area aplikasi AngularJS di dalam dokumen HTML.
* **`ng-model`**: Mengikat nilai dari kontrol HTML (seperti `<input>`) ke data aplikasi.
* **`ng-bind`** atau **`{{ }}`**: Menampilkan data aplikasi ke dalam tampilan HTML.

## Attribute

* **`ng-app`**: Menandai elemen induk sebagai aplikasi AngularJS.
* **`ng-model`**: Menghubungkan elemen input dengan variabel di dalam *scope* AngularJS.
* **`ng-bind`**: Mengganti isi elemen HTML dengan nilai dari variabel aplikasi.
* **Ekspresi `{{ }}`**: Sintaks singkat untuk menampilkan hasil evaluasi data langsung di HTML.

## Example

### code snipet 1

Mengikat input nama produk ke teks tampilan secara langsung menggunakan `ng-model` dan `ng-bind`.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">
  <p>Produk: <input type="text" ng-model="product"></p>
  <p ng-bind="product"></p>
</div>

</body>
</html>
```

**Output:**
Teks di bawah kotak input akan langsung mengikuti apa pun yang diketik pengguna.

### code snipet 2

Menampilkan teks sapaan menggunakan ekspresi `{{ }}` berdasarkan input nama pengguna.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="">
  <p>Nama: <input type="text" ng-model="username"></p>
  <h3>Halo, {{ username }}!</h3>
</div>

</body>
</html>
```

**Output:**
Menampilkan sapaan dinamis seperti `Halo, Haikal!` saat pengguna mengetik `Haikal`.

### code snipet 3

Menghitung total harga secara otomatis di dalam ekspresi AngularJS.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="" ng-init="price=15000; qty=3">
  <p>Total bayar: Rp{{ price * qty }}</p>
</div>

</body>
</html>
```

**Output:**

```text
Total bayar: Rp45000
```

### code snipet 4

Menginisialisasi nilai teks awal dengan `ng-init` dan menampilkannya pada paragraf.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="" ng-init="city='Tangerang'">
  <p>Lokasi saat ini: <span ng-bind="city"></span></p>
</div>

</body>
</html>
```

**Output:**

```text
Lokasi saat ini: Tangerang
```

### code snipet 5

Membuat kalkulator penjumlahan sederhana dari dua buah kotak input angka.

```html
<!DOCTYPE html>
<html>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular.min.js"></script>
<body>

<div ng-app="" ng-init="a=0; b=0">
  <input type="number" ng-model="a"> + 
  <input type="number" ng-model="b">
  <p>Hasil: {{ a + b }}</p>
</div>

</body>
</html>
```

**Output:**
Menampilkan hasil penjumlahan kedua angka secara langsung setiap kali nilainya diubah.

## Security and Privacy

Tidak ada dampak langsung pada contoh dasar, namun gunakan sanitasi untuk data dari pengguna.

## Technical Summary

AngularJS berjalan di sisi klien (*client-side*) dengan memproses atribut `ng-*` dan memperbarui DOM secara otomatis saat data model berubah.

## Spesifications

* Memerlukan pustaka eksternal `angular.min.js` (versi 1.x).
* Tidak memerlukan kompilasi tambahan di sisi *server*.

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers | Kompatibel | Berjalan pada HTML dan JavaScript standar (versi 1.x sudah *end-of-life*). |

## Reference

* W3Schools. (n.d.). *AngularJS Tutorial*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/angularjs/default.asp
