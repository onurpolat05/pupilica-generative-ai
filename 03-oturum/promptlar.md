# 3. ders · promptlar

Ders sırasında kullanılan bütün mesajlar. Her kutunun sağ üstündeki düğmeyle kopyalayabilirsin.

Elif, ders notu ve grafik kurgusal; kendi bilginle değiştirip dene. Ders notu `02-oturum/tuketici-davranisi-7-hafta.pdf`, grafiğin fotoğrafı ve lejant kırpması bu klasörde.

## 0. Elif'in kişisel talimatı ve not defteri

### Kişisel talimat

Gemini'de sol alttaki Ayarlar → Kişisel Zeka → Gemini için talimatlar → Ekle. İkinci dersteki sistem talimatının Gemini'ye uyarlanmış hâli; her sohbette geçerli:

```text
KİM
Ben Elif, İşletme 3. sınıf öğrencisiyim. Pazarlamada staj arıyorum.

NASIL ANLAT
Bir kavramı anlatırken önce tek cümlelik tanım ver, sonra pazarlamadan bir örnek. Bilmediğim terimi açıkla. Türkçe yaz.

NE YAPMA
Kaynak, sayı ya da tarih uydurma; emin değilsen "emin değilim" de. Ödevimi benim yerime yazma; taslak istersem iskelet ver.
```

Kimlik numarası, telefon, adres yazma. Tek bir derse ya da işe özel bilgi de buraya değil, o işin not defterine.

### Not defteri

Gemini'de kenar çubuğu → Not defterleri → Yeni not defteri. Kaynak olarak ders notunu yükle. Sağ üst ⋮ → Not defteri ayarları → Talimatlar:

```text
BU NOT DEFTERİ
Tüketici Davranışı dersindeki 10 dakikalık sunumum için. Konum 7. hafta: fiyat algısı ve tüketici kararları (çapa etkisi, kayıp kaçınma, tuzak seçenek).

KAYNAK
Önce yüklediğim ders notunu kullan. Ders notunda olmayan bir bilgi eklersen yanına "ders notunda yok" yaz.

ÇIKTI
Sunumla ilgili işlerde slayt başına en fazla 3 madde. Sayıları ders notundaki şekil ve tablodan al, yuvarlama.
```

Kim olduğun burada yok; o kişisel talimatta durur. Defterin talimatında yalnız bu işe özel olan var.

## 1. Grafiği okut, kırp, kaynakla karşılaştır

### Okut

Not defterinin dışında, yeni bir sohbette. `sekil1-telefon.jpg` dosyasını yükle:

```text
Bu, hocanın derste gösterdiği grafiğin telefonla çektiğim fotoğrafı. Grafikteki bütün sayıları ürün ve grup bazında bir tablo olarak yaz.
```

### Kırp

Aynı sohbette `sekil1-lejant.png` dosyasını yükle:

```text
Grafiğin altındaki açıklama kısmını yakından çektim. Soru işaretli yerleri buna göre düzelt.
```

### Kaynakla karşılaştır

Elif'in not defterinde, yeni bir sohbet. Köşeli parantezin yerine önceki sohbette çıkan tabloyu yapıştır:

```text
Derste gösterilen grafiğin fotoğrafından şu tabloyu çıkardım.
[tablo]
Ders notundaki Şekil 1 ile karşılaştır, farklı olan bir sayı var mı? Sonra bu grafikten sunumuma girecek tek bir slaytlık bulgu yaz.
```

### Hangi ölçüyle?

Aynı sohbette:

```text
Her ürün için çapa yok ile 3.000 TL çapa arasındaki artışı yüzde olarak hesapla. Bu slayttaki bulgular yine geçerli mi? Ders notunun kesin söylediği ile "olabilir" dediği yeri de ayır.
```

### grafik-kontrol becerisi

Gemini'de kenar çubuğu → Özelleştir → Beceri → Oluştur → Manuel olarak oluştur. Üç alanı doldur:

Ad:

```text
grafik-kontrol
```

Açıklama:

```text
Bir grafik, tablo ya da grafik fotoğrafı verdiğimde sayıları okuyup kontrol eder. "Grafiği kontrol et", "bu tabloyu oku" ya da "bu veriden ne çıkar" dediğimde çalışır.
```

Talimatlar:

```text
1. OKU: Grafikteki bütün sayıları tablo olarak yaz. Net okuyamadığın her sayının yanına "?" koy ve hangi bölgeyi yakından çekmem gerektiğini söyle.
2. KARŞILAŞTIR: Konuşmada ya da not defterinde kaynak belge varsa, okuduğun sayıları onunla tek tek karşılaştır ve farkları listele.
3. ORANLA: Gruplar arasındaki farkı hem miktar hem yüzde olarak hesapla. İkisi farklı sıralama veriyorsa bunu açıkça söyle.
4. AYIR: Sonuç yazarken veriden doğrudan çıkanı ve yalnız yorum olanı iki ayrı başlıkta ver. Kaynağın "olabilir" dediğini kesin sonuç gibi yazma.
Türkçe yaz.
```

Denemek için yeni bir sohbette fotoğrafı yükle ve yalnız şunu yaz:

```text
Bu grafiği kontrol et.
```

## 2. Sunum: önce iskelet, sonra içerik, en son biçim

Elif'in not defterinde, yeni bir sohbet.

### İskelet

```text
10 dakikalık sunumumun önce yalnız iskeletini çıkar: slayt başlıkları ve her slaytın tek cümlelik amacı. İçerik yazma. Şekil 1 için önceki sohbette düzelttiğimiz bulguyu kullan.
```

```text
10 dakikaya 8 slayt fazla. 6 slayta indir: kayıp kaçınma ve varsayılan seçeneği çıkar, odak çapa etkisi ve tuzak seçenek olsun. Sona hocanın beğeneceği bir tartışma sorusu koy. Hâlâ yalnız iskelet.
```

### İçerik

```text
İskelet tamam. Şimdi her slaytın içeriğini yaz. Her slaytın altına sunumda söyleyeceğim iki cümlelik konuşmacı notu ekle.
```

Konuşmacı notlarını da oku: provada slayttaki madde "olabilir"i korudu, nottaki cümle korumadı.

Kaynağı da eleştirel oku: ders notu Şekil 1 yorumunda önce "bir açıklama şu olabilir" diyor, hemen arkasından aynı fikri kesin bir cümleyle yazıyor. Veri, öğrencilerin fiyatı bilip bilmediğini ölçmedi.

### Kapak görseli

Görsel talimatının beş parçası: konu, stil, kompozisyon, ışık ve renk, istenmeyenler.

```text
Şimdi kapak slaytı için bir görsel üret.
Konu: bir mağaza rafında yan yana duran üç kahve makinesi; en soldakinin fiyat etiketi çok yüksek.
Stil: sade, düz renkli dijital illüstrasyon.
Kompozisyon: yatay 16:9, raf ortada, sağ tarafta başlık için boş alan.
Işık ve renk: yumuşak ışık, lacivert ve açık mavi tonlar.
İstenmeyenler: görselde yazı, rakam, logo ya da insan olmasın.
```

Düzeltme, aynı sohbette:

```text
Güzel, ama en soldaki etiketin pahalı olduğu anlaşılmıyor, sadece büyük duruyor. Rakam koymadan pahalılığı göster: o etiket kırmızı olsun ve üstü çizili gibi dursun. Geri kalan her şey aynı kalsın.
```

Provada "üstü çizili" büyük bir X'e dönüştü. Kastını tarif et: "üstte çizgiyle geçilmiş eski fiyat satırı, altında yeni fiyat satırı, rakamsız".

## 3. Kod bilmeden bir çalışma uygulaması

### Önce sorular

Elif'in not defterinde:

```text
Sınava çalışmak için ders notundan 5 çoktan seçmeli soru yaz. Her soruda 4 şık, doğru cevap ve bir cümlelik açıklama olsun. Biri Şekil 1'i, biri Tablo 1'i yorumlatsın. Bunları bir çalışma uygulamasına koyacağım.
```

Soruları ders notuyla karşılaştırmadan uygulamaya koyma. Aşağıdaki tarifte sorular kısaltılmış hâlde.

### Tarif et

AI Studio (aistudio.google.com) → sol menüde Build. Kutuya yapıştır, sağ alttaki gönder düğmesine bas (Enter göndermiyor):

```text
Türkçe bir sınav çalışma uygulaması yap. Ders: Tüketici Davranışı, 7. hafta.
Nasıl çalışsın: soruları tek tek göster. Öğrenci bir şık seçince doğru mu yanlış mı hemen yazsın ve açıklamayı göstersin. Sonda puanı göstersin ve "Yanlışlarımı tekrar et" düğmesiyle yalnız yanlış yapılan soruları yeniden sorsun.
Görünüş: sade, telefon ekranında da rahat okunsun.
Sorular (doğru cevap ve açıklama yanında):

1) Market rafının önünde birkaç saniye geçiren tüketicinin fiyat etiketlerini değerlendirirken bağlamdan etkilenmesinin temel nedeni nedir?
A) Her ürünü Sistem 2 ile detaylı değerlendirmesi B) Kararların büyük çoğunluğunun hızlı ve otomatik çalışan Sistem 1'e bırakılması C) Tüm seçenekleri rasyonel biçimde tartması D) Sistem 1'in yalnız dikkat isteyen işlerde devreye girmesi
Doğru: B. Açıklama: Alışveriş kararlarının çoğu Sistem 1'e bırakılır; kısayollar onun yan ürünüdür.

2) Şekil 1'deki fiyat etiketi deneyine göre hangisi doğrudan veriden çıkan kesin bir sonuçtur?
A) Öğrenciler sırt çantasının fiyatını bildikleri için çapa etkisi zayıf kaldı B) Kahve makinesinin fiyatının bilinmemesi tek nedendir C) Çapa yükseldikçe üç üründe de medyan fiyat yükseldi; en yüksek TL artışı kahve makinesinde (1.180 TL'den 1.790 TL'ye) D) Çapa 500 TL grubunda sırt çantasının medyanı, çapasız kulaklığın medyanından yüksektir
Doğru: C. Açıklama: Fiyat bilgisiyle ilgili açıklama veride ölçülmedi; ders notu onu "olabilir" diye verir.

3) Beklenti Kuramı ile ilgili hangisi doğrudur?
A) Aynı büyüklükteki kazanç, kayıptan iki kat ağır hissedilir B) "30 gün koşulsuz iade" geri göndermeyi kolaylaştırmak için tasarlanır C) Sonuçlar bir referans noktasına göre kazanç ya da kayıp olarak değerlendirilir D) Sahiplik etkisi elimizdekine daha düşük değer biçtirir
Doğru: C. Açıklama: İnsanlar mutlak servete değil referans noktasına bakar; kayıplar kabaca iki kat ağır basar.

4) Tablo 1'deki dergi aboneliği deneyine göre hangisi doğrudur?
A) 299 TL'lik yalnız basılı tuzak seçenek eklenince basılı + dijital paketin payı %38'den %73'e çıktı B) Yalnız dijitalin payı %24'ten %62'ye yükseldi C) Grup B'nin %73'ü tuzak seçeneği seçti D) Grup A'nın %62'si basılı + dijitali seçti
Doğru: A. Açıklama: Tuzak seçeneği yalnız %3 seçildi ama yanındaki paketi cazip gösterdi.

5) Bir tasarımın dürtme değil karanlık desen olduğuna hangi cevaplar işaret eder?
A) Tüketici öğrense razı olurdu; tüketicinin hedefine hizmet ediyor B) Tüketici öğrense razı olmazdı; yalnız firmanın hedefine hizmet ediyor C) Razı olurdu; yalnız firmanın hedefine hizmet ediyor D) Razı olmazdı; tüketicinin hedefine hizmet ediyor
Doğru: B. Açıklama: İki soru: tüketici razı olur muydu, tasarım kimin hedefine hizmet ediyor?
```

### Dene

Bir kullanıcı gibi tıkla: bir soruda bilerek yanlış şık seç, sona kadar git, "Yanlışlarımı tekrar et"e bas. Tarif etmediğin bir şey eklendi mi, ona da bak.

### Düzelttir

Aynı Build sohbetinde:

```text
Şıkların sırası her denemede karışık gelsin ki ezberlemeyeyim. Soruların sırası da karışsın.
```

Model "doğru cevap da güncellendi" diyecek. Söze değil denemeye bak: bilerek yanlış şık seç, "Doğru cevap" harfinin gerçekten doğru şıkkı gösterdiğini kontrol et.

## Ders arası uygulama

Çarşamba'ya kadar, yaklaşık 30 dakika. Üçünden birini seç ve bitir. Teslim edilmez, puanlanmaz.

- **A.** Yaklaşan bir sunumunun iskeletini çıkar, sonra beş parçalı talimatla bir kapak görseli üret.
- **B.** CV'ni ya da LinkedIn özetini iyileştirt. Kural: tek bir yalan bilgi eklenmeyecek. Yüklemeden önce telefonu, adresi, kimlik numarasını ve fotoğrafı sil.
- **C.** Bir ders slaytının ya da grafiğin fotoğrafını yükle; grafik-kontrol becerisini kur ve dene. Beceri bölümü sende yoksa metni not defterinin talimatına yapıştır.

Düşün: ürettiğin şeyin hangi kısmı olduğu gibi kullanılabilir, hangi kısmı mutlaka elden geçmeli?
