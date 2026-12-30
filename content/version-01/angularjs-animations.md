---
date: 2026-12-29T19:38:00+07:00
title: "AngularJS Animations"
group: "AngularJS"
sorts: 1
terms: "framework"
owner: Annisa Salsabila
description: "An introduction to animations in AngularJS using the ngAnimate module, covering directives, animation classes, transitions, and CSS animations, along with examples of their implementation"
---  

## General
Animasi adalah perubahan elemen HTML dengan memberikan ilusi gerakan. Penggunaan animasi dalam aplikasi sebaiknya tidak berlebihan, tetapi beberapa animasi dapat membuat aplikasi lebih mudah dipahami.  
Contoh: Centang kotak untuk menyembunyikan DIV
<body ng-app="ngAnimate">
Hide the DIV: <input type="checkbox" ng-model="myCheck">
<div ng-hide="myCheck"></div>
</body>  

## Attribute
Direktif-direktif di AngularJS yang menambahkan /menghapus kelas adalah:
* `ng-show`  
* `ng-hide`  
* `ng-class`  
* `ng-view`  
* `ng-include`  
* `ng-repeat`  
* `ng-if`  
* `ng-switch`

Direktif menambahkan `ng-show` dan `ng-hide` atau menghapus nilai kelas `ng-hide`.
    
Direktif lainnya menambahkan kelas ng-enter saat masuk ke DOM, dan ng-leave atribut saat dihapus dari DOM.
    
Direktif ini ng-repeat juga menambahkan ng-move nilai kelas elemen HTML berubah posisi.
    
Selama proses animasi berlangsung, elemen HTML memiliki beberapa kelas tambahan. Kelas tersebut akan dihapus setelah animasi selesai.

Contohnya pada direksi ng-hide saat dijalankan, AngularJS dapat menambahkan kelas berikut:  
* `ng-animate` 
* `ng-hide-animate`
* `ng-hide-add` (Digunakan saat proses elemen akan disembunyikan)
* `ng-hide-remove` (Digunakan saat proses elemen akan ditampilkan)
* `ng-hide-add-active` (elemen sedang disembunyikan)
* `ng-hide-remove-active` (elemen sedang ditampilkan)

## Example
### Code Snippet 1
```html
<body ng-app="ngAnimate">
Hide the text: <input type="checkbox" ng-model="hideText">
<p ng-hide="hideText">
    Selamat melaksanakan ujian akhir semester!
</p>
</body>

<style>
p.ng-hide-add {
    animation: hilang 0.5s ease-in;
}
p.ng-hide-remove {
    animation: muncul 0.5s ease-in;
}
@keyframes hilang {
    from {
        opacity: 1;
    }
    to {
        opacity: 0;
    }
}
</style>
```
### Code Snippet 2
```html
<body ng-app="ngAnimate">
Ubah tampilan teks <input type="checkbox" ng-model="changeText">
<p ng-class="{'highlight' : changeText}">
    Selamat Datang Peserta Jambore
</p>
</body>

<style>
.highlight {
    color: red;
    font-size: 25px;
    transition: all 0.5s ease;
}
</style>
```
### Code Snippet 3
```html
<body ng-app="ngAnimate">
<button ng-click="ubahTeks='css-class'">Perbesar</button>
<button ng-click="ubahTeks=''">Hapus</button>
<br>
<p ng-class="ubahTeks">Buku Jendela Dunia</p>

<style>
.css-class {
    font-size: 30px; transition: font-size 0.5s;
}
</style>
```
### Code Snippet 4
```html
<body ng-app="ngAnimate">
Sembunyikan Tombol <input type="checkbox" ng-model="hideButton">
<button ng-hide="hideButton">
    Pilih
</button>
</body>
```
### Code Snippet 5
```html
<body ng-app="ngAnimate">
<input
    type="{{showPassword ? 'text' : 'password'}}" 
    ng-model="password"
    placeholder="Ketik password">
<input type="checkbox" ng-model="showPassword>

Show the password <p ng-show="showPassword"></p>
</body>
```
## Security and Privacy
* Dukungan resmi AngularJS telah berakhir sejak Januari 2022, sehingga celah keamanan baru tidak lagi diperbaiki oleh pengembang resminya. Untuk aplikasi baru, gunakan framework yang masih didukung.
* Jangan menyimpan atau mencatat password di konsol maupun log.
* Data formulir harus dikirim melalui HTTPS dan divalidasi juga di sisi server.

## Technical Summary
### Menyiapkan AngularJS Animate
Supaya aplikasi dapat menampilkan animasi, developer harus menyertakan pustaka AngularJS Animate:  
<script scr="https://ajax.googleapis.com/ajax/libs/angularjs/1.6.9/angular-animate.js"></script>  
Code di atas digunakan untuk memanggil library AngularJS Animate dari Google.

Kemudian hubungkan modul ngAnimate ke aplikasi
<body ng-app="ngAnimate">

Jika aplikasi memiliki nama, tambahkan ngAnimate sebagai dependensi di modul aplikasi
<body ng-app="myapp">
<h1>Hide the DIV: <input type="checkbox" ng-model="myCheck"></h1>
<div ng-hide="myCheck"></div>
<script>
var app = angular.module('myApp', ['ngAnimate']);
</script> 
</body> 

### Fungsi ngAnimate
Fungsi modul ngAnimate menambahkan dan mngehapus kelas. Modul ngAnimate tidak langsung membuat animasi, tetapi dengan mendeteksi peristiwa tertentu seperti menyembunykan atau menampilkan elemen HTML. Elemen tersebut akan mendapat beberapa kelas yang telah ditentukan sebelumnya untuk digunakan membuat animasi.

### Transisi CSS
Transisi CSS memungkinkan perubahan nilai properti secara halus dalam durasi tertentu.

Contoh: Saat elemen DIV mendapatkan kelas `.ng-hide`, tinggi elemen akan berubah secara perlahan dari 100px menjadi 0 dalam waktu 0,5 detik.

<style>
div {
    transition: all linear 0,5s;  
    backgraund-color: lightblue;  
    height: 100px;
}

.ng-hide {
    height: 0;
}
</style>

### Animasi CSS  
Animasi CSS memungkinkan perubahan tampilah pada elemen melalui tahapan animasi. Perubahan nilai properti CSS terjadi secara halus dalam durasi tertentu.  

Contoh: Saat elemen DIV mendapatkan kelas `.ng-hide`,  `myChange` akan berjalan, yang akan mengubah tinggi elemen secara halus dari 100px menjadi 0.
<style>
@keyframes myChange {
    from {
        height: 100px;
    }   to {
        height: 0;
    }
}
div {
    height: 100px;
    background-color: lightblue;
}
div.ng-hide {
    animation: 0.5s myChange;
}
</style>

## Spesifications
| Komponen| Spesifikasi |
| --- | --- |
| Komponen	| Spesifikasi |
| Framework |	AngularJS 1.6.9 (versi yang dipakai pada contoh) |
| Pustaka tambahan	| angular-animate.js |
| Nama modul |	ngAnimate |
| Teknik animasi	| Transisi CSS, animasi CSS, dan animasi JavaScript |
| Bahasa |	HTML, CSS, JavaScript |

## Compability
| Teknologi| Kompatibilitas dengan ngAnimate |
| --- | --- |
| CSS Transitions | Didukung pada browser modern dan Internet Explorer 10 ke atas |
| CSS Animations | Didukung pada browser modern dan Internet Explorer 10 ke atas |
| JavaScript | Didukung melalui module.animation() |
| Internet Explorer 8 | Hanya sampai AngularJS 1.2 |
| Angular (versi 2 ke atas)	| Tidak kompatibel langsung, karena memakai sistem animasi yang berbeda |

## Reference
* W3Schools. (n.d.). AngularJS animations. https://www.w3schools.com/angularjs/angularjs_animations.asp
