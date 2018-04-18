# Welcome to the SSOClient wiki!

## Overview

Portal web yang tidak ingin membangun atau mengelola login system sendiri dapat menggunakan SSO Client ini untuk memanfaatkan platform SSO Node dari platform Gov 2.0 Indonesia

## Requirements

* Min PHP 5 
* Internet Domain Name / Subdomain
* SSL

## Installation

https://github.com/wibisastro/SSOClient.git

## Manifest

* gov2login.php
* gov2model.php
* gov2view.php
* guest.php
* index.php
* js
* * iframeResizer.min.js
* login.php
* member.php
* xml
* * gov2member.xml

## Authentication

1. email sebagai login
1. password
1. otentikasi oleh sso server
1. jika benar diberi session
1. jika salah diberi alert

##  Authorization

Otorisasi dilakukan dengan menambahkan record pada file XML:

> /xml/gov2member.xml

Terdapat tiga 4 level access-control

* `public`: tidak dibutuhkan otentikasi (login)
* `guest`: butuh otentikasi
* `member`: butuh otentikasi dan terdaftar pada file XML gov2member.xml
* `webmaster`: bypass semua privilege

Cara menggunakan sisipkan baris di bawah ini pada awal script:

> 1. require("gov2model.php");
> 1. $gov2=new gov2model;
> 1. #--- ganti "member" dengan level yang diinginkan
> 1. $gov2->authorize("`member`");