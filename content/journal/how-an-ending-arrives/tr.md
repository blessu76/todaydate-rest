---
title: "Buluşmanın son karesi"
date: 2026-12-14
time: "15:54"
description: "오늘 어때’de bir buluşma bittiğinde son sahne, karşındaki kişinin yüz ifadesi ve birkaç uçuşan kalp aynı ekranda buluşabilir. Kartın nasıl hareket ettiğini ve vedada nelerin değiştiğini anlatıyoruz."
category: design
translation_of: en
lang: tr
copy_review: iris
copy_review_date: 2026-12-12
---

오늘 어때’de son ekranın başlığı, son replik ve düğmeler, resimli bir kartın altında yer alır. Oyun sırasındaki sahneleri de çizen Flame, bu kartı canlandırır. Kartta buluşmanın son sahnesini ve karşındaki kişinin yüz ifadesini görürsün.

## Resimleri beklemek

Kart, son sahnenin arka planını ve kişinin portresini ayrı ayrı yükler. Arka planın görseli hazır olunca yavaşça belirmeye başlayabilir. Portre ve kalpler ise iki yükleme girişiminin de bitmesini bekler. Bir görsel yüklenemese bile animasyon ilerleyebilir.

## Arka plan, portre ve kalpler

Son sahnenin arka planı 0,7 saniyede yavaşça belirir. Kartın köşeleri yuvarlaktır ve ince, açık renkli bir kenarı vardır. Görüntü aşağıya doğru biraz koyulaşır. Geniş ekranlarda hem kart hem de altındaki son replik kutusu en fazla 340 mantıksal piksel genişliğindedir.

Karşındaki kişi kartın alt kısmında 0,6 saniyede belirir. Portre yarı boyuttan başlayıp hafifçe sekerek büyür. Bu sırada arka plan hâlâ beliriyor olabilir. Sevgili ve arkadaş sonlarında kişi gülümser. Vedada ise her zamanki sakin ifadesini korur. Yüzünün sessiz bir vedaya yakışmasını istedik.

Sevgili ve arkadaş sonlarında portre belirirken kalpler yükselmeye başlar. Sevgili sonunda pembe ve altın tonlarında aynı anda en fazla 22 kalp görünür. Arkadaş sonunda ise nane yeşili ve pembe tonlarında en fazla 9 kalp görünür. Her kalp hafifçe salınır ve yaklaşık iki ila üç saniyede kaybolur. Görselleri yükleme işlemleri bittikten sonraki ilk beş saniyede yeni kalpler belirebilir. Ardından yalnızca havadaki kalpler yükselmeye devam eder.

## Sakin bir veda

Veda sonunda hiç kalp yoktur. Yalnızca arka planın belirmesini ve ifadeyi korur, her şey yaklaşık bir buçuk saniyede yerine oturur. Bir vedadan sonra uçuşan bir kalp yağmuru, sahnenin söylemediği bir şeyi söylemiş olurdu.

Ses de aynı fikri izler. Veda sonu daha sakin bir ses alır, diğer iki son ise daha parlak bir ses ve daha güçlü bir titreşim alır.

## Sonra durur

Kalpler kaybolunca motor duraklar ve sen son repliği okurken son kare ekranda kalır. Animasyon, iki yükleme girişimi tamamlandıktan sonra en fazla on saniye sürer.

Sonra kart durulur. Resme bakmak ve son repliği okumak için vaktin vardır.
