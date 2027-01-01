---
date: 2026-12-28T01:00:00+07:00
title: "AngularJS API"
group: "AngularJS"
sorts: 2
terms: "Programing"
owner: Nayla Izzati
description: "An introduction to AngularJS Global API functions for performing common tasks such as comparing objects, iterating objects, and converting data."
---

## General
API atau Application Programming Interface adalah fungsi yang digunakan dalam pengembangan aplikasi web, dalam AngularJS terdapat AngularJS Global API berisikan kumpulan fungsi JavaScript untuk membandingkan objek, mengiterasi objek, dan mengonversi data.

## Attribute
| Atribut | Keterangan |
|---|---|
|``angular.lowercase()`` | Mengubah teks menjadi huruf kecil |
|``angular.uppercase()`` | Mengubah teks menjadi huruf kapital |
|``angular.isString()`` | Mengidentifikasi suatu nilai merupakan teks atau string |
|``angular.isNumber()`` | Mengidentifikasi suatu nilai merupakan angka |

## Example
###  code snipet 1
    var x1 = "Jungwon";
    var x2 = angular.lowercase(x1);
fungsi ``angular.lowecase()`` digunakan untuk mengubah huruf pada variable ``x1`` menjadi huruf kecil. Teks yang ada pada variable "JUNGWON" akan diubah menjadi "jungwon", kemudian hasilnya di simpan dalam variable ``x2``

###  code snipet 2
    var x1 = "jungwon";
    var x2 = angular.uppercase(x1);
fungsi ``angular.uppercase()`` digunakan untuk mengubah huruf pada variable ``x1`` menjadi huruf kapital. Hasil yang ditampilkan "JUNGWON", kemudian hasilnya disimpan dalam variable ``x2``
###  code snipet 3
     var x1 = "jungwon";
     var x2 = angular.isString(x1);
fungsi ``angular.isString()`` digunakan untuk memeriksa nilai pada variable ``x1`` adalah tipe data string. Karena nilai tersebut berbentuk teks, maka hasil identifikasi adalah ``true``.
###  code snipet 4
    var x1 = 30112020;
    var x2 = angular.isNumber(x1);
fungsi ``angular.isNumber()`` digunakan untuk memeriksa nilai pada variable ``x1`` adalah tipe data angka. Karena nilai tersebut berisi angka 30112020, maka hasil identifikasi adalah ``true``.
###  code snipet 5
    var name = "Enhypen";
    var age = 6;

    var checkName = angular.isString (name);
    var checkAge = angular.isNumber (age);
fungsi ``angular.isString()`` dan ``angular.isNumber`` untuk memeriksa dua tipe data berbeda. Variable name di identifikasi sebagai tipe data string, sedangkan variable age di identifikasi sebagai tipe data angka.

## Security and Privacy
Fungsi dalam AngularJS Global API tidak berkaitan dengan pengelolaan informasi pribadi atau sistem keamanan aplikasi.

## Technical Summary
AngularJS API menyediakan fungsi yang digunakan untuk membantu pengolahan dan pemeriksaan data dalam sebuah aplikasi. 4 fungsi yang dibahas adalah ``angular.lowercase()`` untuk mengubah teks menjadi huruf kecil, ``angular.uppercase()`` untuk mengubah teks menjadi huruf kapital,``angular.isString()`` untuk mengidentifikasi tipe data string, dan``angular.isNumber()`` untuk mengidentifikasi tipe data angka. Hasil pemeriksaan tipe data dalam bentuk nilai boolean (true atau fase).

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang dibahas secara terpisah dalam halaman dokumentasi ini.

## Compability
AngularJS API dapat digunakan bersama teknologi pendukung dalam pengembangan website
| Teknologi | Kompabilitas |
| --- | --- |
| JavaScript | Menjadi bahasa pemrograman utnuk menjalankan fungsi AngularJS API |
| HTML | Menyusun tampilan halaman web dan menampilkan data |

## Reference
W3Schools. (n.d.). AngularJS API. Retrieved 28 December 2026, from https://www.w3schools.com/angularjs/angularjs_api.asp
