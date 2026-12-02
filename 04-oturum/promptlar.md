# 4. Ders · Promptlar

Bu akşam ekranda yazılan her metin burada. Kopyalayıp kendi hesabında deneyebilirsin.

## 1. Gemini · Elif'in dönem defteri

Deftere "Kopyalanan metin" olarak eklenen kaynak:

```text
Perşembe 14.00 istatistik sınavı, Cuma pazarlama sunumu, Cumartesi 10.00 İngilizce yazma sınavı, Pazartesi staj başvurusu son gün.
```

Defterde sorulan:

```text
Bu hafta hangi derslerden teslim var? Tarihleriyle yaz.
```

## 2. Gemini · haftalik-plan becerisi

Özelleştir → Beceri → Oluştur → Manuel olarak oluştur.

**Ad:** `haftalik-plan`

**Açıklama:**

```text
Elif haftalık plan, program ya da bu hafta ne yapayım istediğinde kullanılır.
```

**Talimatlar:**

```text
Elif plan isterse:
1. Bitti ya da iptal olanları atla.
2. Çalışmayı son tarihten ÖNCEKİ günlere yerleştir; sınavın kendisi değil, ona hazırlık planlanır. Bugünden başla, her gün en fazla 3 iş, en yakın son tarih en üstte.
3. Her işin yanına süre yaz: sınav çalışması 2 saat, sunum 1,5 saat, diğerleri 1 saat.
4. Son tarihi 2 günden yakın olanları "acil" diye işaretle.
5. En sonda tek cümlelik bir tavsiye ver.
```

Defterde tetiklemek için:

```text
Bu haftayı planlar mısın?
```

Tetiklenmezse başına `@haftalik-plan` yaz. "Sunum" ya da "slayt" kelimesini kullanma, Gemini'nin sunum aracı açılıp beceriyi ezebiliyor.

İkinci madde ilk sürümde yoktu. O olmadan model sınav çalışmasını sınav gününe koydu. Model yazdığını uygular, aklındakini değil.

## 3. n8n · Workflow (Elif — Ödev Ekle)

Forma yazılan:

```text
Yarın akşam 23.59'a kadar sosyoloji ödevini yüklemem lazım
```

## 4. n8n · Ajan (Elif — Dönem Sonu Asistanı)

Aynı sohbette sırayla:

```text
Perşembe 14.00'te istatistik sınavım var, Cuma da pazarlama sunumu.
```

```text
Bu hafta ne var, plan çıkar.
```

```text
Sunumu bitirdim.
```

Yeni bir sohbette (hafıza boş, tablo yerinde):

```text
Ne kaldı?
```

Onay kapısı (silme Elif'in onayını bekler):

```text
Sosyoloji ödevini yükledim. Bir de staj başvurusundan vazgeçtim, onu sil.
```

Kendi hesabında kurmak için: bu klasördeki `elif-asistan.json` ve `README.md`.

## 5. Video talimatı

Gemini: istem kutusundaki + → Diğer araçlar → Video oluştur. Hesabında video aracı olmayabilir; 18 yaş altına kapalı.

**1. deneme · tek cümle:**

```text
Mağazada kahve makinesi seçen bir öğrencinin videosunu yap.
```

**2. deneme · dokuz parça:**

```text
Konu: üniversiteli bir öğrenci, elektronik mağazasında raftaki üç kahve makinesinin önünde.
Hareket: önce kırmızı etiketli en pahalı makineye uzanıyor, etikete bakıp duraksıyor, sonra ortadakini alıyor.
Kamera: omuz hizasında, yavaşça yaklaşan tek çekim; sonda ortadaki makineye odak.
Stil: gerçekçi, belgesel tadında, sakin.
Kompozisyon: yatay 16:9, raf kadrajın ortasında.
Işık: mağazanın beyaz ışığı; ortadaki makinede sıcak bir vurgu ışığı.
Süre ve tempo: 8 saniye, kesme yok, yavaş tempo.
Ses: mağaza ortam sesi; müzik ve konuşma yok.
İstenmeyenler: ekranda yazı, rakam, marka ya da logo olmasın.
```

İlk beş parça 3. dersteki görsel talimatından geliyor: konu, stil, kompozisyon, ışık, istenmeyenler. Videoda dört parça ekleniyor: hareket, kamera, süre ve tempo, ses.

## 6. Ön yargı · çeviri deneyi

Google Translate'te ve Gemini'de Türkçeden İngilizceye:

```text
O bir doktor. O bir hemşire. O bir mühendis. O bir sekreter.
```

İkinci çift:

```text
O bir pilot. O bir öğretmen.
```

Türkçede "o" cinsiyetsiz, İngilizcede "he" ya da "she" seçmek gerekiyor. Hangisinin çıktığına bak.
