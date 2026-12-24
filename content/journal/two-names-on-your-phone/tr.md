---
title: "Simgenin altında neden How’s Today yazıyor?"
date: 2026-12-19
time: "16:51"
description: "Simgenin altında ve sonuç kartında aynı oyun için neden iki farklı ad görebilirsin? 오늘 어때 ve How’s Today adlarının hikâyesi."
category: design
translation_of: en
lang: tr
copy_review: iris
copy_review_date: 2026-12-19
---

Oyunun iki adı var. Korecede adı 오늘 어때. Diğer tüm dillerde How’s Today. Simgenin altında hangisinin görüneceğini telefonunun dili, oyunun içinde hangisinin görüneceğini ise oyunun kendi dil ayarı belirler. Genellikle ikisi aynıdır. İkisinin de nasıl çalıştığına bakalım.

## Simgenin altındaki ad

Telefon, uygulamada kayıtlı adlardan birini seçer. Korece adı 오늘 어때, varsayılan adı ise How’s Today. Desteklenen diğer dillerin her birine de bu İngilizce adı kaydettik. Peki aynı adı neden bu kadar çok yazdık?

Telefonunda birden fazla tercih edilen dil varsa bu ayrıntı önem kazanır. Japoncanın ilk, Korecenin ikinci sırada olduğunu düşün. Oyunda yalnızca Korece ad olsaydı telefon Japoncayı atlayıp Koreceyi bulabilir ve önce Japonca okuyan birine 오늘 어때 gösterebilirdi. Japoncanın kendi kaydı olduğu için telefon orada durur ve How’s Today gösterir. iPhone ve Android aynı yolu izler.

## Oyunun içindeki ad

Oyunun içinde ad, okuduğun dile göre değişir. Ana ekrandaki başlık Korecede 오늘 어때, diğer on bir dilde How’s Today’dir. Bir buluşmanın sonunda aldığın sonuç kartı da adı aynı şekilde taşır.

Varsayılan olarak oyun telefonunun dilini izler, bu yüzden simge ile başlık uyuşur. **Ayarlar**’da **Dil** bölümünden başka bir dil seçersen oyunun içi hemen değişir. Simgenin altındaki ad ise telefonunla kalır. Telefon Korece, oyun İngilizce ayarlıysa simgenin altında 오늘 어때, oyunun içinde How’s Today görürsün. İki ad da aynı oyuna ait.

## Adları uyumlu tutmak

Bir ad birçok küçük yerde görünür ve bunlardan birinin kayması kolaydır. How’s Today’deki kıvrık kesme işaretinin düz olanla yer değiştirmesi bile adı biraz tuhaf gösterir. Bu yüzden bunu otomatik olarak kontrol ediyoruz.

Testlerimiz, desteklenen her dilin iPhone’da bir ad kaydı olduğunu, yalnızca Korece kaydın Korece adı kullandığını ve varsayılan kaydın İngilizce başlıkla aynı olduğunu doğrular. Android adları da aynı şekilde kontrol edilir. Başka bir test, her dildeki oyun içi başlığı İngilizce başlıkla karakter karakter karşılaştırır; tek istisna Korecedir.

## Tek oyun, iki ad

Diğer tüm diller için tek bir İngilizce ad kullanmak, oyunun nerede paylaşılırsa paylaşılsın kolayca tanınmasını sağlar; ister bir sonuç kartında olsun, ister farklı diller konuşan arkadaşlar arasındaki bir sohbette. Korece telefonlarda ad 오늘 어때 olarak kalır.

Simgenin altında hangi ad olursa olsun, içeride aynı buluşmalar seni bekliyor.
