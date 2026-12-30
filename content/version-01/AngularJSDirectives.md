---
date: 2026-12-29T09:00:00+07:00
title: "AngularJS Directives"
group: "AngularJS"
sorts: 6
terms: "programing"
owner: Mutiara Rengganis
description: "Penjelasan directive pada AngularJS beserta contoh kode dan outputnya"
---

## General

**Directive** adalah cara AngularJS menambah kemampuan HTML. Bentuk yang paling sering ditemui adalah atribut berawalan `ng-`. AngularJS menyediakan banyak directive bawaan, dan kita juga bisa membuat directive sendiri.

**Data binding** menghubungkan data aplikasi dengan tampilan. Ekspresi di dalam `{{ }}` akan diperbarui otomatis ketika datanya berubah.

## Attribute

| Atribut | Kegunaan |
|---|---|
| `ng-app` | Menandai elemen akar aplikasi dan menjalankannya otomatis |
| `ng-init` | Memberi nilai awal (umumnya diganti dengan *controller*) |
| `ng-model` | Menghubungkan `input`, `select`, atau `textarea` dengan data |
| `ng-repeat` | Mengulang elemen HTML untuk setiap data |
| `.directive()` | Membuat directive baru |
| `template` | Isi HTML yang ditampilkan directive |
| `restrict` | Membatasi cara pemanggilan: `E` elemen, `A` atribut, `C` class, `M` komentar |
| `replace` | Mengganti elemen pemanggil dengan template (sudah *deprecated*) |

Nama directive ditulis dengan *camelCase* di JavaScript (`infoPerpus`), tetapi dipanggil dengan tanda hubung di HTML (`info-perpus`).

## Example

Semua contoh dijalankan dengan AngularJS 1.8.3 pada browser simulasi (jsdom). Output di bawah adalah teks yang tampil pada paragraf, daftar, dan judul, tanpa kotak input.

### code snipet 1: ng-app, ng-init, dan ng-model

Nilai awal `nama` adalah `Budi`. Saat isi kotak input diubah, tulisan di bawahnya ikut berubah.

```html
<!DOCTYPE html>
<html>
<body ng-app="" ng-init="nama='Budi'">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
  <input id="nama" type="text" ng-model="nama">
  <p>Nama anggota: {{ nama }}</p>
</body>
</html>
```

Output:

```text
Nama anggota: Budi

(setelah input diisi "Sinta")
Nama anggota: Sinta
```

### code snipet 2: Data Binding dengan Ekspresi

Ekspresi `{{ hari * tarif }}` dihitung ulang setiap kali jumlah hari berubah.

```html
<!DOCTYPE html>
<html>
<body ng-app="" ng-init="hari=3; tarif=1000">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
  <input id="hari" type="number" ng-model="hari">
  <p>Total denda: Rp{{ hari * tarif }}</p>
</body>
</html>
```

Output:

```text
Total denda: Rp3000

(setelah input diisi 5)
Total denda: Rp5000
```

### code snipet 3: ng-repeat

`ng-repeat` menggandakan elemen `<li>` sebanyak data di dalam *array*.

```html
<!DOCTYPE html>
<html>
<body ng-app="" ng-init="buku=[{judul:'Katalogisasi', tahun:2021}, {judul:'Preservasi', tahun:2024}]">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
  <ul>
    <li ng-repeat="b in buku">{{ b.judul }} ({{ b.tahun }})</li>
  </ul>
</body>
</html>
```

Output:

```text
Katalogisasi (2021)
Preservasi (2024)
```

### code snipet 4: Directive Buatan Sendiri

Satu directive dipanggil dengan empat cara: elemen, atribut, class, dan komentar. Secara bawaan `restrict` bernilai `EA`, sehingga class dan komentar harus diizinkan dengan `C` dan `M`. Cara komentar juga memerlukan `replace: true` agar hasilnya terlihat.

```html
<!DOCTYPE html>
<html>
<body ng-app="perpus">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
  <info-perpus></info-perpus>
  <div info-perpus></div>
  <div class="info-perpus"></div>
  <!-- directive: info-perpus -->

  <script>
    angular.module("perpus", []).directive("infoPerpus", function () {
      return {
        restrict: "EACM",
        replace: true,
        template: "<h3>Perpustakaan buka</h3>"
      };
    });
  </script>
</body>
</html>
```

Output:

```text
Perpustakaan buka
Perpustakaan buka
Perpustakaan buka
Perpustakaan buka
```

### code snipet 5: Membatasi dengan restrict

Karena `restrict` bernilai `A`, hanya pemanggilan lewat atribut yang diproses. Elemen `<pengumuman>` diabaikan sehingga kalimatnya hanya muncul sekali.

```html
<!DOCTYPE html>
<html>
<body ng-app="perpus">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.8.3/angular.min.js"></script>
  <div pengumuman></div>
  <pengumuman></pengumuman>

  <script>
    angular.module("perpus", []).directive("pengumuman", function () {
      return {
        restrict: "A",
        template: "<p>Kembalikan buku tepat waktu</p>"
      };
    });
  </script>
</body>
</html>
```

Output:

```text
Kembalikan buku tepat waktu
```

## Security and Privacy

- **Dukungan sudah berakhir:** AngularJS tidak lagi didukung resmi sejak Januari 2022, sehingga tidak disarankan untuk proyek baru.
- **Template dari pengguna:** jangan menyusun template AngularJS dari masukan pengguna karena berisiko XSS (*cross-site scripting*).
- **Data di browser:** data pada `ng-init` dan *scope* dapat dilihat pengguna. Jangan menyimpan kata sandi atau data rahasia di sana.
- **Validasi:** validasi di browser harus tetap diulang di server.

## Technical Summary

- `ng-app` menjalankan (*bootstrap*) aplikasi secara otomatis saat halaman dimuat.
- `ng-model` mendukung *two-way data binding*, yaitu perubahan pada input mengubah data, dan sebaliknya.
- `ng-model` juga dapat membantu validasi dan menunjukkan status input, seperti *invalid* atau *touched*.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Teknologi | AngularJS (framework JavaScript) |
| Versi yang diuji | 1.8.3 |
| Bahasa | HTML dan JavaScript |
| Pemuatan | Tag `<script>` dari CDN atau paket npm `angular` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Umumnya berjalan | Tidak ada lagi pembaruan resmi |
| Angular (versi 2 ke atas) | Tidak langsung | Framework berbeda, perlu migrasi |
| jQuery | Ya | Opsional |
| Node.js | Terbatas | Membutuhkan DOM simulasi seperti jsdom |

## Reference

- Google. (n.d.). *Directives*. AngularJS developer guide. https://docs.angularjs.org/guide/directive
- Google. (n.d.). *Version support status*. AngularJS. https://docs.angularjs.org/misc/version-support-status
- W3Schools. (n.d.). *AngularJS directives*. https://www.w3schools.com/angularjs/angularjs_directives.asp
