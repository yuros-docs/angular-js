---
date: 2026-12-25T16:50:00+07:00
title: "AngularJS Expressions"
group: "AngularJS"
sorts: 9
terms: "programing"
owner: Rio Surya Saputra
description: "Ekspresi pada AngularJS"
---

## General
Ekspresi AngularJS ditulis di dalam kurung kurawal ganda `{{ }}` atau di dalam directive `ng-bind`. AngularJS menghitung ekspresi tersebut lalu menampilkan hasilnya tepat di posisi penulisannya.

- Ekspresi dapat berisi angka, teks, operator, variabel, objek, dan array.
- Data awal bisa disiapkan dengan `ng-init`.
- Berbeda dari ekspresi JavaScript: dapat ditulis langsung di HTML, mendukung filter, dan tidak mendukung percabangan, perulangan, atau penanganan exception.

## Attribute
- `ng-app` : awal aplikasi
- `ng-init` : data awal
- `ng-bind` : menampilkan nilai
- `{{ }}` : ekspresi

## Example
### code snipet 1: Perhitungan sederhana

```html
<div ng-app="">
  <p>Hasil: {{ 5 + 7 }}</p>
</div>
```

**Output:**

```text
Hasil: 12
```

### code snipet 2: Menggabungkan teks

```html
<div ng-app="" ng-init="depan='Rio'; belakang='Saputra'">
  <p>Nama: {{ depan + " " + belakang }}</p>
</div>
```

**Output:**

```text
Nama: Rio Saputra
```

### code snipet 3: Operasi angka dengan ng-bind

```html
<div ng-app="" ng-init="jumlah=3; harga=5000">
  <p>Total: <span ng-bind="jumlah * harga"></span></p>
</div>
```

**Output:**

```text
Total: 15000
```

### code snipet 4: Mengakses objek

```html
<div ng-app="" ng-init="buku={judul:'Laskar Pelangi', tahun:2005}">
  <p>{{ buku.judul }} ({{ buku.tahun }})</p>
</div>
```

**Output:**

```text
Laskar Pelangi (2005)
```

### code snipet 5: Mengakses array

```html
<div ng-app="" ng-init="nilai=[70,85,90]">
  <p>Nilai kedua: {{ nilai[1] }}</p>
</div>
```

**Output:**

```text
Nilai kedua: 85
```

## Security and Privacy
Jangan membentuk template dari masukan pengguna karena berisiko disisipi skrip. AngularJS tidak lagi menerima perbaikan resmi.

## Technical Summary
Ekspresi dievaluasi terhadap scope, bukan objek window.

## Spesifications
AngularJS 1.8.3, berjalan di browser.

## Compability
| Teknologi | Dukungan / padanan |
|---|---|
| Angular | interpolasi {{ }} |
| Vue | interpolasi {{ }} |
| React | ekspresi { } di JSX |
| JavaScript | ekspresi biasa |

## Reference
- W3Schools. (2026). *AngularJS Expressions*. https://www.w3schools.com/angularjs/angularjs_expressions.asp
