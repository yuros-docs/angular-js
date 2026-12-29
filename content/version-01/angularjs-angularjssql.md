---
date: 2026-12-29 07:16:00 +0700
title: AngularJS SQL
group: AngularJS 
sorts: 22
terms: programing
owner: Salma Talitha Hidayat
description: Displaying data from a database in AngularJS in JSON format
---

## General

AngularJS sangat cocok untuk menampilkan data dari database. Data tersebut harus dikirim server dalam format JSON.

### Alur Pengambilan Data

1. AngularJS meminta data ke server dengan `$http.get()`.
2. Server mengambil data dari database.
3. Server mengubah data menjadi JSON.
4. AngularJS menampilkannya ke tabel dengan `ng-repeat`.

### Server ASP.NET yang Menjalankan SQL

Kode AngularJS-nya sama dengan versi PHP. Bedanya hanya alamat yang dipanggil, yaitu `customers_sql.aspx`.

### Kode Server

- PHP dan MySQL
- PHP dan MS Access
- ASP.NET, VB, dan MS Access
- ASP.NET, Razor, dan SQLite

### Permintaan HTTP Lintas Situs

Permintaan data ke server yang berbeda dari server halaman disebut *cross-site HTTP request*. Peramban membatasi permintaan seperti ini dari skrip demi keamanan. Server dapat mengizinkannya dengan header berikut:

```php
header("Access-Control-Allow-Origin: *");
```

## Attribute

| Atribut | Keterangan |
|---|---|
| `ng-app` | Menentukan aplikasi AngularJS |
| `ng-controller` | Menentukan controller |
| `ng-repeat` | Mengulang baris untuk setiap data |
| `$scope` | Menghubungkan controller dan tampilan |
| `$http` | Mengambil data dari server |

## Example

### code snipet 1

Menampilkan data dari server PHP dan MySQL.

```html
<div ng-app="myApp" ng-controller="customersCtrl">
  <table>
    <tr ng-repeat="x in names">
      <td>{{ x.Name }}</td>
      <td>{{ x.Country }}</td>
    </tr>
  </table>
</div>

<script>
var app = angular.module('myApp', []);
app.controller('customersCtrl', function($scope, $http) {
  $http.get("customers_mysql.php")
  .then(function (response) {$scope.names = response.data.records;});
});
</script>
```

### code snipet 2

Kode server PHP dan MySQL.

```php
<?php
header("Access-Control-Allow-Origin: *");
header("Content-Type: application/json; charset=UTF-8");

$conn = new mysqli("myServer", "myUser", "myPassword", "Northwind");
$result = $conn->query("SELECT CompanyName, City, Country FROM Customers");

$outp = "";
while($rs = $result->fetch_array(MYSQLI_ASSOC)) {
  if ($outp != "") {$outp .= ",";}
  $outp .= '{"Name":"'  . $rs["CompanyName"] . '",';
  $outp .= '"City":"'   . $rs["City"]        . '",';
  $outp .= '"Country":"'. $rs["Country"]     . '"}';
}
$outp ='{"records":['.$outp.']}';
$conn->close();

echo($outp);
?>
```

### code snipet 3

Kode server PHP dan MS Access.

```php
<?php
header("Access-Control-Allow-Origin: *");
header("Content-Type: application/json; charset=ISO-8859-1");

$conn = new COM("ADODB.Connection");
$conn->open("PROVIDER=Microsoft.Jet.OLEDB.4.0;Data Source=Northwind.mdb");
$rs = $conn->execute("SELECT CompanyName, City, Country FROM Customers");

$outp = "";
while (!$rs->EOF) {
  if ($outp != "") {$outp .= ",";}
  $outp .= '{"Name":"'  . $rs["CompanyName"] . '",';
  $outp .= '"City":"'   . $rs["City"]        . '",';
  $outp .= '"Country":"'. $rs["Country"]     . '"}';
  $rs->MoveNext();
}
$outp ='{"records":['.$outp.']}';
$conn->close();

echo ($outp);
?>
```

### code snipet 4

Kode server ASP.NET, VB, dan MS Access.

```vbnet
<%@ Import Namespace="System.IO"%>
<%@ Import Namespace="System.Data"%>
<%@ Import Namespace="System.Data.OleDb"%>
<%
Response.AppendHeader("Access-Control-Allow-Origin", "*")
Response.AppendHeader("Content-type", "application/json")
Dim conn As OleDbConnection
Dim objAdapter As OleDbDataAdapter
Dim objTable As DataTable
Dim objRow As DataRow
Dim objDataSet As New DataSet()
Dim outp
Dim c
conn = New OledbConnection("Provider=Microsoft.Jet.OLEDB.4.0;data source=Northwind.mdb")
objAdapter = New OledbDataAdapter("SELECT CompanyName, City, Country FROM Customers", conn)
objAdapter.Fill(objDataSet, "myTable")
objTable=objDataSet.Tables("myTable")

outp = ""
c = chr(34)
for each x in objTable.Rows
if outp <> "" then outp = outp & ","
outp = outp & "{" & c & "Name"    & c & ":" & c & x("CompanyName") & c & ","
outp = outp &       c & "City"    & c & ":" & c & x("City")        & c & ","
outp = outp &       c & "Country" & c & ":" & c & x("Country")     & c & "}"
next

outp ="{" & c & "records" & c & ":[" & outp & "]}"
response.write(outp)
conn.close
%>
```

### code snipet 5

Kode server ASP.NET, Razor C#, dan SQLite (sintaks sudah diperbaiki).

```cshtml
@{
    Response.AppendHeader("Access-Control-Allow-Origin", "*");
    Response.AppendHeader("Content-type", "application/json");
    var db = Database.Open("Northwind");
    var query = db.Query("SELECT CompanyName, City, Country FROM Customers");
    var outp = "";
    var c = (char)34;

    foreach (var row in query) {
        if (outp != "") { outp = outp + ","; }
        outp = outp + "{" + c + "Name"    + c + ":" + c + row.CompanyName + c + ",";
        outp = outp +       c + "City"    + c + ":" + c + row.City        + c + ",";
        outp = outp +       c + "Country" + c + ":" + c + row.Country     + c + "}";
    }
    outp = "{" + c + "records" + c + ":[" + outp + "]}";
}
@Html.Raw(outp)
```

## Security and Privacy

- `Access-Control-Allow-Origin: *` mengizinkan semua situs membaca data. Untuk data pribadi, batasi ke domain tertentu.
- Jangan menyimpan password database yang asli di dalam kode yang dibagikan.
- JSON yang dirangkai manual bisa rusak jika data berisi tanda kutip. Di PHP, lebih aman memakai `json_encode()`.
- AngularJS sudah tidak didukung sejak Januari 2022, sehingga kurang disarankan untuk proyek baru.

## Technical Summary

AngularJS mengambil data JSON melalui `$http`, menyimpannya di `$scope`, lalu menampilkannya dengan `ng-repeat`. Koneksi ke database dikerjakan oleh kode di server.

## Spesifications

- Format data: JSON dengan properti `records`
- Kolom yang diambil: `CompanyName`, `City`, `Country`
- Database contoh: Northwind

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| PHP | MySQL dan MS Access |
| ASP.NET (VB) | MS Access |
| ASP.NET (Razor C#) | SQLite |

## Reference

- W3Schools. (n.d.). *AngularJS SQL*. https://www.w3schools.com/angularjs/angularjs_sql.asp
