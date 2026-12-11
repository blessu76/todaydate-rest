---
title: "Memberi ruang di layar kecil"
date: 2026-12-11
time: "15:23"
description: "오늘 어때 berjalan dalam 12 bahasa di ponsel selebar 320 poin, juga dengan teks besar. Ini cara kami memeriksa layar dan apa yang dilakukan teks saat ruangnya kurang."
category: process
translation_of: en
lang: id
copy_review: iris
copy_review_date: 2026-12-04
---

Satu baris yang pas dalam bahasa Korea bisa sepertiga lebih panjang dalam bahasa Jerman atau Prancis, dan ponsel yang menyalakan teks besar punya ruang lebih sempit untuk bahasa apa pun. 오늘 어때 hadir dalam 12 bahasa, jadi setiap layar harus tetap rapi di ponsel terkecil dan dengan teks lebih besar, bukan hanya di perangkat tempat layar itu dirancang.

## Kisi layar yang diperiksa

Sebelum rilis, layar-layar utama diuji otomatis dalam sebuah kisi: ke-12 bahasa, dua lebar, 320 poin (lebar ponsel tersempit) dan 375 poin, serta dua ukuran teks, ukuran bawaan dan 1,3 kali lebih besar. Tes gagal kalau ada teks yang terpotong atau melebihi jumlah baris yang diizinkan.

Kisi ini sudah menangkap masalah nyata. Di ponsel kecil, kartu di layar beranda dulu menimpa chip mode. Judul **100 hari** di koleksi terpecah jadi dua baris. Banner bab terlalu dekat dengan wajah karakter. Semuanya sudah diperbaiki, dan sekarang tes ikut mengawasinya.

## Saat satu baris terlalu panjang

Dialog dimulai dari ukuran normal dan hanya bisa mengecil, tidak pernah membesar. Kalau satu kalimat tidak muat di kotak dialog, teks dikecilkan selangkah demi selangkah sampai 12 poin. Ukurannya diukur dari kalimat yang sudah lengkap, jadi tidak berubah selagi teks masih muncul, dan kalau teks tebal dinyalakan, pengukurannya memakai huruf tebal. Kalau di 12 poin pun masih tidak muat, seperti yang bisa terjadi pada ukuran aksesibilitas terbesar, kotak dialognya bisa digulir alih-alih memotong teks.

Judul ending juga diperlakukan dengan teliti. Judul dimulai besar dan bisa mengecil supaya muat dalam dua baris. Kami juga memastikan baris kedua tidak pernah hanya berisi satu atau dua karakter, dan dalam bahasa Korea kata tidak pernah dipotong di tengah. Aturan ini diuji dengan semua judul ending di 12 bahasa, di beberapa lebar, memakai font aslinya.

## Biarkan teks pindah baris

Kadang lebih baik teks pindah baris daripada dikecilkan. Dengan teks besar, judul catatan rilis dan tombol di layar ending kini memakai lebih banyak baris alih-alih terpotong. Di layar beranda, kalau tingginya tidak cukup untuk kartu, seluruh halaman bisa digulir supaya tombol mulai dan Pengaturan tetap terjangkau.

Semua ini tidak terlihat saat berjalan lancar. Memang itu intinya: layar seharusnya pas begitu saja, apa pun ponsel dan bahasanya.
