# 4. ders: kendi dönem sonu asistanını kur

Derste ekranda kurduğumuz agent'ın aynısını kendi hesabında çalıştırmak için bu sayfayı adım adım izle. Toplam süre 15-20 dakika; dersi izlerken yapmak zorunda değilsin, n8n deneme hesabın 14 gün açık kalıyor.

Kurduğun şey, Elif'in sınavlarını, sunumlarını ve başvurularını bir tabloda tutan, istediğinde de haftayı planlayan küçük bir agent:

| Parça | n8n'de | Gemini'deki karşılığı |
|-------|--------|-----------------------|
| Model | Gemini node'u | Gemini'nin kendisi |
| Talimat + beceri | Agent'ın "System Message" alanı | Kişisel talimat + beceri |
| Hafıza | Hafıza node'u (son 10 mesaj) | Hafıza |
| Kalıcı bilgi | `odevler` veri tablosu | Not defteri |
| Araçlar | `odev_ekle` · `odevleri_listele` · `odev_guncelle` | — |

## Başlamadan önce

- Kişisel Google hesabın açık olsun. Okul hesapları AI Studio'da çalışmayabilir.
- Kart bağlama, Google Cloud Console'a girme. Bu kurulumun hiçbir adımı ödeme istemiyor.
- Tabloya kendi kişisel bilgini yazma: AI Studio'nun ücretsiz katmanında gönderdiğin içerik Google'ın ürünlerini geliştirmek için kullanılabiliyor (2. derste konuştuğumuz kural).

## 1. n8n deneme hesabını aç

[n8n.io](https://n8n.io) → **Get started for free**. E-posta ile kayıt ol; kurulum sihirbazındaki soruları istediğin gibi geçebilirsin. Deneme 14 gün sürüyor ve kart istemiyor.

## 2. Gemini API anahtarını al

[aistudio.google.com](https://aistudio.google.com) → **Get API key** → **Create API key**. Çıkan anahtarı kopyala, bir yere not et. Bu anahtar şifre gibidir: kimseyle paylaşma, chat'e yapıştırma.

## 3. `odevler` tablosunu aç

n8n'in ana sayfasında **Data tables** sekmesi → **Create data table**.

- Adı tam olarak `odevler` olsun (küçük harf, Türkçe karakter yok). Agent tabloyu bu adla buluyor.
- Dört sütun ekle, hepsi **String** tipinde: `ders` · `is` · `son_tarih` · `durum`

## 4. Akışı içe aktar

1. Bu klasördeki [`elif-asistan.json`](elif-asistan.json) dosyasını aç, sağ üstteki **Raw** düğmesine bas, sayfanın tamamını kopyala (Ctrl+A, Ctrl+C).
2. n8n'de **Create workflow** ile boş bir akış aç.
3. Boş tuvale tıkla ve yapıştır (Ctrl+V). Yedi node ekrana gelir.

## 5. Anahtarını bağla

**Gemini** node'una çift tıkla → **Credential** → **Create new credential** → 2. adımda aldığın anahtarı **API Key** alanına yapıştır → **Save**.

Kırmızı uyarı kalan başka node varsa üzerine gel: çoğu zaman tablo adı yanlış yazılmıştır (3. adım).

## 6. Dene

Ekranın altındaki **Open chat** düğmesine bas ve sırayla şunları yaz:

1. `Perşembe 14.00'te istatistik sınavım var, Cuma da pazarlama sunumu.`
2. `Bu hafta ne var, plan çıkar.`
3. `Sunumu bitirdim.`
4. Sohbeti sıfırla (çöp kutusu simgesi) ve yeni sohbette sor: `Ne kaldı?`

Her adımdan sonra `odevler` tablosuna bak. 4. adımda agent önceki konuşmayı hatırlamaz, ama tabloda yazanı bilir: derste konuştuğumuz **hafıza ile kalıcı bilgi** farkı tam olarak bu.

Bir şeyi de kontrol et: agent tabloya senin söylemediğin bir ayrıntı yazdı mı? Bizim provamızda "sınav" dedik, tabloya "vize sınavı" yazdı. Agent'ın yaptığı işi de 1. derste konuştuğumuz gibi doğrulaman gerekiyor.

## 7. Kendi becerini yaz

**Dönem Sonu Asistanı** node'unu aç → **Options** → **System Message**. En alttaki `## Beceri: haftalık plan` bölümü, Gemini'de yazdığımız becerinin karşılığı. Onu kendi işine göre değiştir, örneğin:

- staj ilanlarını takip eden bir beceri (şirket, pozisyon, son başvuru günü, durumu),
- kulüp etkinliklerini planlayan bir beceri,
- okuma listesini tutan bir beceri.

Tablodaki sütunları da işine göre değiştirirsen aynı değişikliği üç araç node'unda da yapman gerekiyor. İlk denemede sütunlara dokunmadan yalnız beceri metnini değiştirmek daha kolay.

## Takılırsan

| Ne oldu | Büyük olasılıkla |
|---------|------------------|
| "Could not find data table" | Tablo adı `odevler` değil ya da tablo başka projede |
| Gemini node'u kırmızı | Anahtar bağlanmadı ya da yanlış kopyalandı |
| "quota" / "429" hatası | Ücretsiz katmanın dakikalık sınırı; bir dakika bekle, tekrar dene |
| Agent tabloya yazmıyor, yalnız cevap veriyor | Mesajında tarih ya da iş yok; daha açık yaz |

14 gün dolunca n8n hesabın kapanır. Akışı saklamak istersen sağ üstteki **⋯** → **Download** ile JSON olarak indir.
