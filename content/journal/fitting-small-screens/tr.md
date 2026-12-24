---
title: "Küçük ekranda yer açmak"
date: 2026-12-11
time: "15:23"
description: "오늘 어때, 12 dilde ve yalnızca 320 nokta genişliğindeki telefonlarda, büyük yazıyla da çalışır. Ekranları nasıl kontrol ettiğimizi ve yer kalmadığında metnin ne yaptığını anlatıyoruz."
category: process
translation_of: en
lang: tr
copy_review: iris
copy_review_date: 2026-12-04
---

Korecede tam sığan bir satır, Almanca ya da Fransızcada üçte bir daha uzun olabilir; büyük yazıyı açmış bir telefonda ise hangi dilde olursa olsun daha az yer kalır. 오늘 어때 12 dilde sunuluyor, bu yüzden her ekranın yalnızca tasarlandığı cihazda değil, en küçük telefonlarda ve büyük yazıyla da düzgün durması gerekiyor.

## Kontrol edilecek bir ekran ızgarası

Her sürümden önce ana ekranlar bir ızgara üzerinde otomatik olarak test edilir: 12 dilin hepsi, iki genişlik, yani en dar telefon genişliği olan 320 nokta ve 375 nokta, ve iki yazı boyutu, varsayılan boyut ve 1,3 kat büyüğü. Bir metin kesilirse ya da izin verilen satır sayısını aşarsa test başarısız olur.

Bu ızgara gerçek sorunlar yakaladı. Küçük telefonlarda ana ekrandaki kartlar mod çipinin üstüne biniyordu. Son Koleksiyonu’ndaki **100 gün** başlığı ikinci satıra kayıyordu. Bölüm afişleri karakterin yüzüne fazla yakın duruyordu. Hepsi düzeltildi ve artık testler bunları gözetliyor.

## Bir satır çok uzun olduğunda

Diyaloglar normal boyutta başlar ve yalnızca küçülebilir, asla büyümez. Bir satır diyalog kutusuna sığmazsa yazı adım adım, en fazla 12 noktaya kadar küçülür. Boyut, satırın tamamına göre ölçülür; böylece metin ekrana gelirken boyut zıplamaz. Kalın yazı açıksa ölçüm de kalın yazıyla yapılır. Satır 12 noktada bile sığmazsa, ki en büyük erişilebilirlik yazı boyutlarında bu olabilir, kutu metni kesmek yerine kaydırılabilir hâle gelir.

Son başlıkları da aynı özeni görür. Bir başlık büyük başlar ve iki satıra sığmak için küçülebilir. Ayrıca ikinci satırda asla yalnızca bir ya da iki karakter kalmadığını kontrol ederiz; Korecede de kelimeler hiçbir zaman ortasından bölünmez. Bu kurallar, her son başlığıyla, 12 dilin hepsinde, birkaç farklı genişlikte ve gerçek yazı tipiyle test edilir.

## Metnin alt satıra geçmesine izin vermek

Bazı metinler küçültülmek yerine alt satıra geçince daha iyi durur. Büyük yazıyla, sürüm notlarının başlıkları ve son ekranındaki düğmeler artık kesilmek yerine birden fazla satıra yayılıyor. Ana ekranda kartlar için yeterli yükseklik kalmazsa sayfanın tamamı kaydırılır; böylece başlat düğmesi ve Ayarlar hep elinin altında kalır.

Her şey yolunda gittiğinde bunların hiçbiri görünmez. Amaç da bu: hangi telefonu ve hangi dili kullanırsan kullan, ekran sadece sığmalı.
