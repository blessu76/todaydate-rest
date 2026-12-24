---
title: "Açık, Koyu ya da Sistem"
date: 2026-12-23
time: "16:37"
description: "오늘 어때 oyununda Ayarlar bölümünde üç seçenekli bir Tema seçimi var: Sistem, Açık ve Koyu. Her birinin neyi değiştirdiğini, neden varsayılanın Sistem olduğunu ve seçicinin küçük ekranlarda ve büyük yazıyla nasıl yeniden düzenlendiğini anlatıyoruz."
category: design
translation_of: en
lang: tr
copy_review: iris
copy_review_date: 2026-12-19
---

Kimi telefonuna aydınlık bir kafede bakar, kimi ışıklar kapalıyken yatakta. Bu yüzden 오늘 어때 oyununda Ayarlar bölümünde üç seçenekli bir **Tema** seçimi var: **Sistem**, **Açık** ve **Koyu**. Küçük bir kontrol, ama ona boyutunun düşündürdüğünden fazla zaman ayırdık.

## Önce Sistem

**Sistem** varsayılan seçenek ve bizim önerdiğimiz de bu. Telefonunda ne ayarlıysa onu izler; telefonun akşam koyu moda geçiyorsa menüler de koyu moda geçer. Telefonunun geri kalanından farklı bir şey istemiyorsan bunun için Ayarlar’ı açman gerekmez.

**Açık** ve **Koyu**, telefonun modu değişse bile menülerin görünümünü korur. Seçimin dokunduğun anda geçerli olur, yeniden başlatma gerekmez ve oyun bir sonraki açılışta onu hatırlar.

## İki sıcak palet

Açık ve koyu sürümlerin sonradan eklenmiş gibi durmasını istemedik; bu yüzden ikisi de aynı gül renginden yola çıkıyor.

**Açık**’ta Ayarlar sıcak bir krem zeminin üzerinde durur; vurgular ve seçili seçenek koyu gül rengindedir. **Koyu**’da ise yumuşak pembe vurgulu derin bir mürdüm rengine dönüşür. İkisi de aynı başlangıç renginden geldiği için aralarında geçiş yapmak başka bir uygulamaya geçmek gibi değil, aynı odada ışığı açıp kısmak gibi hissettirir.

Farkı en iyi Ayarlar bölümünde ve dil listesinde görebilirsin. Açık temadan Koyu temaya geçip listeyi açarak arka planı karşılaştır. Ana ekran mor ışıltısını, Son Koleksiyonu da koyu renk geçişini korur.

## Şekil değiştiren bir seçici

Çoğu ekranda seçim, yan yana üç düğme olarak görünür ve her birinin bir simgesi vardır: Sistem için üzerinde A olan bir güneş, Açık için bir güneş, Koyu için bir ay. Seçtiğin düğmenin simgesi bir onay işaretine dönüşür; böylece hangisinin etkin olduğunu renge bakmadan anlarsın.

Ama yan yana üç düğme yer ister. Dar bir telefonda ya da telefon ayarlarından yazıyı büyüttüysen etiketler sıkışır. Bu yüzden alan yazı boyutu için fazla daraldığında seçici, her seçenek için bir satır olmak üzere üç satırlık basit bir listeye dönüşür; her satırda simge ve yuvarlak bir seçim düğmesi bulunur. Bunu 320 mantıksal piksel genişliğinde, yazının iki kat büyük olduğu bir ekranda test ediyoruz; her seçeneğin görünür ve dokunulabilir kaldığını ve başlangıçta Sistem’in seçili olduğunu doğruluyoruz.

Her iki düzende de tema değiştirirken ses ve titreşim kendi ayarlarına göre çalışır.

## Hangisini seçmeli

Emin değilsen **Sistem**’de bırak. Çoğunlukla akşamları oynuyor ama telefonunu hep açık temada tutuyorsan **Koyu**’yu, tersi geçerliyse **Açık**’ı seç.
