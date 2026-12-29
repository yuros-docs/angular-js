---
date: 2026-12-29T20:17:00+07:00
title: "AngularJS Tables: Menampilkan dan Mengolah Data Tabel"
group: "JavaScript Framework"
sorts: 1
terms: "programming, AngularJS, ng-repeat, tables, orderBy"
owner: "Maulana Malik Ibrahim"
description: "Documentation on using the ng-repeat directive to display data in AngularJS."
---

## General

### 1. Pengertian AngularJS Tables

AngularJS adalah framework JavaScript yang digunakan untuk membangun aplikasi web. Pada AngularJS, data dapat ditampilkan berulang kali menggunakan direktif `ng-repeat`.

Untuk membuat tabel, `ng-repeat` biasanya diletakkan pada elemen baris tabel (`<tr>`). AngularJS kemudian membuat satu baris untuk setiap item dalam koleksi data.

Contoh sederhana:

```html
<table>
  <tr ng-repeat="item in data">
    <td>{{ item.nama }}</td>
    <td>{{ item.kota }}</td>
  </tr>
</table>
```

Pada contoh tersebut:
- `data` merupakan kumpulan data yang akan ditampilkan.
- `item` merupakan variabel sementara untuk setiap elemen data.
- `{{ item.nama }}` dan `{{ item.kota }}` merupakan ekspresi interpolasi untuk menampilkan nilai properti objek.

Agar contoh dapat dijalankan, halaman harus memuat AngularJS 1.x dan elemen aplikasi harus berada di dalam area yang dikelola AngularJS, misalnya elemen dengan `ng-app`.

### 2. Direktif `ng-repeat`

`ng-repeat` adalah direktif yang mengulang elemen HTML berdasarkan koleksi, seperti array atau objek. Direktif ini membuat salinan elemen untuk setiap item dalam koleksi.

Bentuk umum:

```html
<tr ng-repeat="item in data">
  <td>{{ item.nama }}</td>
</tr>
```

Keterangan:
- `item`: nama variabel lokal yang mewakili satu item.
- `data`: array atau koleksi yang akan diulang.
- Isi elemen di dalam `ng-repeat` dapat menggunakan properti dari item tersebut.

Jika `data` memiliki tiga objek, AngularJS akan membuat tiga elemen `<tr>`.

### 3. Menampilkan Data dengan Interpolasi

AngularJS menggunakan ekspresi `{{ ... }}` untuk menampilkan nilai dari model atau scope ke dalam HTML.

Contoh:

```html
<td>{{ item.nama }}</td>
```

Jika `item.nama` bernilai `"Ana"`, teks yang ditampilkan adalah `Ana`.

Untuk menampilkan nilai teks biasa, interpolasi atau direktif `ng-bind` dapat digunakan. `ng-bind` menempatkan hasil ekspresi sebagai teks pada elemen.

### 4. Mengambil Data dari Server dengan `$http`

Data tabel tidak harus ditulis langsung di dalam HTML. Aplikasi AngularJS dapat mengambil data dari server menggunakan layanan `$http`.

Contoh pola penggunaan:

```javascript
app.controller("TableController", function ($scope, $http) {
  $http.get("/api/mahasiswa")
    .then(function (response) {
      $scope.data = response.data;
    });
});
```

Penjelasan:
- `$http.get()` mengirim permintaan HTTP GET ke alamat API.
- `response.data` berisi data yang diterima dari server.
- `$scope.data` menyimpan data agar dapat digunakan oleh tampilan.
- Data kemudian dapat ditampilkan menggunakan `ng-repeat`.

Contoh ini mengasumsikan aplikasi telah membuat modul dan controller AngularJS serta server menyediakan endpoint `/api/mahasiswa` yang mengembalikan data dengan format yang sesuai, misalnya JSON.

### 5. Mengurutkan Data dengan `orderBy`

Filter `orderBy` digunakan untuk mengurutkan item dalam koleksi berdasarkan properti tertentu.

Contoh:

```html
<tr ng-repeat="item in data | orderBy:'nama'">
  <td>{{ item.nama }}</td>
</tr>
```

Pengurutan dilakukan secara menaik (*ascending*) sedangkan untuk pengurutan menurun (*descending*), gunakan tanda minus di depan nama properti:

```html
<tr ng-repeat="item in data | orderBy:'-nama'">
  <td>{{ item.nama }}</td>
</tr>
```

Filter ini mengurutkan data yang digunakan untuk tampilan. Pengurutan tersebut tidak berarti data asli di server ikut berubah.

### 6. Menggunakan Filter `uppercase`

Filter `uppercase` mengubah teks yang ditampilkan menjadi huruf kapital.

Contoh:

```html
<td>{{ item.nama | uppercase }}</td>
```

Jika nilai `item.nama` adalah `"dam"`, hasil tampilannya menjadi `"DAM"`. Filter ini mengubah hasil tampilan, bukan nilai asli pada model.

### 7. Penomoran dengan `$index`

Di dalam `ng-repeat`, AngularJS menyediakan variabel khusus `$index` yang menunjukkan posisi item dalam pengulangan. Nilainya dimulai dari `0`.

Untuk menampilkan nomor urut yang dimulai dari `1`, gunakan `$index + 1`.

```html
<tr ng-repeat="item in data">
  <td>{{ $index + 1 }}</td>
  <td>{{ item.nama }}</td>
</tr>
```

### 8. Penanda `$even` dan `$odd`

AngularJS menyediakan variabel lokal `$even` dan `$odd` di dalam `ng-repeat`:
- `$even` bernilai `true` untuk indeks genap (0, 2, 4, dan seterusnya).
- `$odd` bernilai `true` untuk indeks ganjil (1, 3, 5, dan seterusnya).

Penanda tersebut dapat digunakan untuk memberikan kelas CSS atau menampilkan keterangan berdasarkan posisi item.

Contoh:

```html
<tr ng-repeat="item in data" ng-class="{ 'baris-genap': $even, 'baris-ganjil': $odd }">
  <td>{{ item.nama }}</td>
</tr>
```

### 9. Zebra Striping dengan CSS

*Zebra striping* adalah tampilan tabel dengan warna latar baris yang berselang-seling agar data lebih mudah dibaca.

Cara sederhana adalah menggunakan pseudo-class CSS `:nth-child()`:

```css
tbody tr:nth-child(odd) {
  background-color: #eeeeee;
}
```

Baris ganjil pada elemen yang dipilih akan memiliki latar abu-abu. Selector CSS disesuaikan dengan struktur tabel. Jika tabel memiliki baris header, penggunaan `tbody` membantu agar penghitungan baris data dimulai dari isi tabel.

---

## Attributes

Bagian ini memuat direktif, layanan, filter, dan variabel lokal yang digunakan dalam dokumentasi.

| Elemen | Jenis | Fungsi |
|---|---|---|
| `ng-app` | Direktif | Menentukan elemen akar aplikasi AngularJS. |
| `ng-init` | Direktif | Menginisialisasi ekspresi dalam scope; umumnya lebih baik menggunakan controller untuk logika aplikasi. |
| `ng-repeat` | Direktif | Mengulang elemen HTML untuk setiap item koleksi. |
| `ng-class` | Direktif | Menambahkan atau mengubah kelas CSS berdasarkan ekspresi. |
| `{{ ... }}` | Interpolasi | Menampilkan hasil ekspresi pada HTML. |
| `$http` | Layanan | Mengirim permintaan HTTP ke server. |
| `orderBy` | Filter | Mengurutkan koleksi berdasarkan ekspresi atau properti. |
| `uppercase` | Filter | Mengubah hasil teks menjadi huruf kapital. |
| `$index` | Variabel lokal | Menunjukkan indeks item saat ini, dimulai dari 0. |
| `$even` | Variabel lokal | Bernilai `true` ketika indeks item genap. |
| `$odd` | Variabel lokal | Bernilai `true` ketika indeks item ganjil. |
| `:nth-child()` | Pseudo-class CSS | Memilih elemen berdasarkan urutan posisinya di antara saudara kandung. |

---

## Example

Contoh berikut mengembangkan penggunaan `ng-repeat` untuk menampilkan data tabel.

### Code Snippet 1 — Tabel Dasar (`ng-repeat`)

Menampilkan nama dan kota dari setiap objek pada array `data`.

```html
<!DOCTYPE html>
<html ng-app="tableApp">
<head>
  <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
</head>
<body ng-controller="TableController">
  <table>
    <tr ng-repeat="x in data">
      <td>{{ x.nama }}</td>
      <td>{{ x.kota }}</td>
    </tr>
  </table>

  <script>
    angular.module("tableApp", [])
      .controller("TableController", function ($scope) {
        $scope.data = [
          { nama: "Ana", kota: "ID" },
          { nama: "Budi", kota: "SG" }
        ];
      });
  </script>
</body>
</html>
```

Output:

```text
Ana  | ID
Budi | SG
```

### Code Snippet 2 — CSS Selang-Seling

Menggunakan `:nth-child(odd)` untuk memberi warna pada baris ganjil.

```html
<style>
  table {
    border-collapse: collapse;
  }

  td {
    border: 1px solid #ccc;
    padding: 4px;
  }

  tbody tr:nth-child(odd) {
    background-color: #eee;
  }
</style>

<table>
  <tbody>
    <tr ng-repeat="x in data">
      <td>{{ x }}</td>
    </tr>
  </tbody>
</table>
```

Contoh data:

```javascript
$scope.data = ["A", "B"];
```

Gambaran output:

```text
[abu-abu] A
[putih]   B
```

### Code Snippet 3 — Mengurutkan Data dengan `orderBy`

Mengurutkan daftar berdasarkan properti `k` secara menaik.

```html
<div ng-repeat="x in data | orderBy:'k'">
  {{ x.n }} - {{ x.k }}
</div>
```

Contoh data:

```javascript
$scope.data = [
  { n: "Rina", k: "SG" },
  { n: "Adi", k: "ID" }
];
```

Output:

```text
Adi - ID
Rina - SG
```

### Code Snippet 4 — Nomor Urut (`$index`) dan `uppercase`

Menampilkan nomor urut dan mengubah nama kota menjadi huruf kapital.

```html
<div ng-repeat="x in kota">
  {{ $index + 1 }}. {{ x | uppercase }}
</div>
```

Contoh data:

```javascript
$scope.kota = ["bandung", "medan"];
```

Output:

```text
1. BANDUNG
2. MEDAN
```

### Code Snippet 5 — Penanda `$even` dan `$odd`

Menampilkan keterangan berdasarkan indeks item. `$even` bernilai benar pada indeks 0, 2, dan seterusnya.

```html
<div ng-repeat="x in angka">
  {{ x }} - {{ $even ? 'genap' : 'ganjil' }}
</div>
```

Contoh data:

```javascript
$scope.angka = [10, 20, 30];
```

Output:

```text
10 - genap
20 - ganjil
30 - genap
```

---

## Security and Privacy

AngularJS 1.x telah mencapai akhir masa dukungan resmi (*end of life*). Artinya, proyek AngularJS tidak lagi menerima pembaruan pemeliharaan dan perbaikan keamanan reguler. Penggunaan AngularJS pada aplikasi baru atau aplikasi yang terbuka ke internet perlu dipertimbangkan dengan hati-hati.

Hal-hal yang perlu diperhatikan:

1. **Gunakan versi dan dependensi dengan kesadaran risiko.** AngularJS 1.x sudah tidak didukung secara resmi. Menggunakan versi lama dapat membuat aplikasi tidak memperoleh perbaikan keamanan terbaru.
2. **Validasi data dari server.** Data yang diterima melalui `$http` harus diperiksa format dan isinya sebelum digunakan oleh aplikasi.
3. **Hindari menampilkan HTML tidak tepercaya.** Interpolasi AngularJS menampilkan nilai sebagai teks, tetapi penggunaan fitur seperti `ng-bind-html` untuk HTML dari sumber tidak tepercaya memerlukan sanitasi yang sesuai, misalnya melalui `ngSanitize` dan kebijakan sanitasi yang benar.
4. **Lindungi endpoint API.** Penggunaan `$http` tidak otomatis mengamankan API. Server tetap perlu menerapkan autentikasi, otorisasi, validasi input, dan perlindungan terhadap serangan yang relevan.
5. **Jangan menyimpan informasi rahasia di tabel atau log.** Hindari menampilkan kata sandi, token, nomor identitas, atau data pribadi yang tidak diperlukan.
6. **Gunakan HTTPS.** Pertukaran data antara browser dan server sebaiknya menggunakan HTTPS agar data terlindungi selama transmisi.

Untuk contoh tabel statis dengan nama dan kode kota, risikonya relatif rendah. Risiko menjadi lebih besar ketika tabel menampilkan data pribadi atau memproses data dari pengguna dan server.

---

## Technical Summary

- `ng-repeat` digunakan untuk mengulang elemen HTML berdasarkan koleksi data.
- `{{ ... }}` menampilkan nilai dari scope ke halaman.
- `$http` digunakan untuk mengambil atau mengirim data melalui HTTP.
- `orderBy` mengurutkan data untuk kebutuhan tampilan.
- `uppercase` mengubah hasil teks menjadi huruf kapital.
- `$index`, `$even`, dan `$odd` menyediakan informasi posisi item di dalam pengulangan.
- CSS `:nth-child()` dapat digunakan untuk membuat zebra striping.
- Untuk aplikasi nyata, data sebaiknya dikelola melalui controller atau komponen aplikasi, bukan mengandalkan `ng-init` untuk logika utama.

---

## Specifications

Tidak ada spesifikasi perangkat keras khusus untuk fitur tabel ini. Implementasi memerlukan:
- Dokumen HTML untuk struktur tabel.
- AngularJS 1.x untuk menjalankan direktif dan ekspresi.
- CSS untuk mengatur tampilan tabel.
- JavaScript untuk mendefinisikan modul, controller, dan data.
- Server/API apabila data diambil dari sumber eksternal menggunakan `$http`.

AngularJS 1.8.3 merupakan rilis terakhir dari lini AngularJS 1.x. Versi pustaka yang digunakan sebaiknya dicatat dan diperiksa sumber serta integritasnya sebelum dipakai.

---

## Compatibility

Tabel AngularJS menggabungkan AngularJS dengan teknologi web standar. Kompatibilitas aktual bergantung pada versi AngularJS, browser, serta lingkungan server yang digunakan.

| Teknologi | Hubungan/Kompabilitas | Keterangan |
|---|---|---|
| HTML | Terintegrasi | AngularJS menggunakan elemen HTML sebagai struktur tampilan. |
| CSS | Terintegrasi | CSS mengatur warna, batas, jarak, dan zebra striping tabel. |
| JavaScript | Terintegrasi | AngularJS merupakan framework JavaScript; modul dan controller ditulis dengan JavaScript. |
| JSON | Umum digunakan | Data dari API sering dikirim dalam format JSON dan dapat diproses melalui `$http`. |
| REST API | Dapat digunakan | `$http` dapat mengirim permintaan ke endpoint REST, selama server menyediakan API yang sesuai. |
| Browser modern | Bergantung versi dan dukungan | Dukungan browser harus diperiksa terhadap versi AngularJS dan kebutuhan aplikasi. |
| Angular modern | Bukan kompatibilitas langsung | Angular (2+) merupakan platform berbeda dari AngularJS 1.x; migrasi memerlukan penyesuaian kode. |

---

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
