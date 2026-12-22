---
title: "Aynı şekilde açılan beş pencere"
date: 2026-12-22
time: "14:22"
description: "오늘 어때 oyununda beş menünün nasıl açılıp kapandığını ve koleksiyona bakarken karakter seslerine ne olduğunu öğren."
category: design
translation_of: en
lang: tr
copy_review: iris
copy_review_date: 2026-12-19
---

오늘 어때 oyununda **Son Koleksiyonu** penceresini kapatıp **Ayarlar** bölümündeki **Dil** listesini aç. İçerik değişse de pencereyi nasıl kapatacağını biliyorsun. **Puan** ve **Sürüm notları** da aynı tasarımı kullanıyor.

## Pencere nasıl gelir

Pencere ekranın altından yaklaşık 320 milisaniyede yükselir ve 220 milisaniyede kapanır. Arka plan kararınca gözün pencereye yönelir.

Pencerenin üst köşeleri yuvarlaktır ve en üstte kısa bir tutamaç vardır; bir şeyin aşağı çekilebileceğini gösteren bilindik işaret. Tablet ya da yan çevrilmiş bir telefon gibi geniş ekranlarda kenardan kenara uzanmak yerine rahat okunan bir genişlikte durur.

## Çıkmanın beş yolu

Çıkışı aramak zorunda kalmazsın. Bir pencere şu durumlarda kapanır:

- arkadaki kararmış oyuna dokunduğunda,
- tutamaçtan tutup aşağı çektiğinde,
- Android’de geri hareketini ya da düğmesini kullandığında,
- pencerede varsa **Kapat**’a dokunduğunda,
- ya da listedeki bir dil gibi bir şey seçtiğinde.

Kapanış sesini ve titreşimi ayrı ayrı ayarlayabilirsin. Örneğin **Ses efektleri** seçeneğini kapatıp titreşimi açık bırakabilirsin. İki pencere 120 milisaniyeden kısa aralıkla kapanırsa oyun ikinci sesi ve titreşimi atlar.

## Koleksiyon ve puan sırayla açılır

Son Koleksiyonu ve Puan oyunun ana ekranlarından açılır ve aynı anda yalnızca biri açık olabilir. Hızlı bir çift dokunuş iki pencereyi üst üste yığmaz.

Bunlardan biri açıkken karakterler konuşmayı bırakır. Pencereyi sonlarını okumak ya da puanına bakmak için açtın; o yüzden randevudaki sesin araya girmesine izin vermiyoruz.

## Neden tek tür pencere

Beş menü de aynı açılış kodunu kullanır. Bir denetim, başka iletişim kutularını doğrudan açan belirli çağrıları saptar. Konumu, süreyi, tutamacı ve arka planı test ederiz. Ayrıca seçilen değerin döndüğünü ve dışarı dokununca pencerenin seçim yapılmadan kapandığını doğrularız.

Sessiz bir ayrıntı. Hiç fark etmediysen, işini iyi yapıyor demektir.
