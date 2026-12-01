<div align="center">

# 🌬️ Nefes Haritası

**Hava kirliliği ve hassas nüfus, tek haritada.**

[![EU Climate Ideathon 2026](https://img.shields.io/badge/EU%20Climate%20Ideathon-2026%20Bursa%20Yerel%20Final-10b981?style=for-the-badge)](#-hikâye)
[![Durum](https://img.shields.io/badge/durum-pilot%20prototip-f59e0b?style=for-the-badge)](#-sınırlılıklar)
[![Teknoloji](https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20JS-s%C4%B1f%C4%B1r%20ba%C4%9F%C4%B1ml%C4%B1l%C4%B1k-3b82f6?style=for-the-badge)](#-teknik-yapı)
[![Lisans](https://img.shields.io/badge/lisans-MIT-0f172a?style=for-the-badge)](LICENSE)

<img src="docs/harita-turkiye.png" alt="Türkiye haritası ve Marmara pilot bölgesi" width="220">
<img src="docs/harita-marmara.png" alt="Marmara bölgesi istasyon işaretleri" width="220">
<img src="docs/harita-kocaeli.png" alt="Kocaeli istasyonları: Gebze, Dilovası, Çayırova" width="220">

<img src="docs/ekran-dilovasi.png" alt="Dilovası ilçe kartı" width="165">
<img src="docs/ekran-bursa.png" alt="Bursa ilçe kartı" width="165">
<img src="docs/ekran-canakkale.png" alt="Çanakkale ilçe kartı" width="165">
<img src="docs/ekran-istanbul.png" alt="İstanbul ilçe kartı" width="165">

*Türkiye'den Marmara'ya, oradan Kocaeli'ndeki istasyonlara yakınlaşırsın. İstasyona dokununca ilçe kartı açılır.*

### 👉 [Canlı demoyu dene](https://strong-haupia-8a2b09.netlify.app/)
*(Telefondan aç, dokunmatik harita için tasarlandı.)*

</div>

---

## 🌍 Hikâye

Bu proje, **EU Climate Ideathon 2026 – Bursa Yerel Finali**'nde geliştirdiğimiz fikrin çalışan bir prototipidir.

Yaklaşık üç ay boyunca iklim ve sürdürülebilirlik odağında fikir geliştirdik. Çıkış noktamız basitti:

> Bazen yeni bir veri üretmekten çok, **mevcut veriler arasındaki bağı görünür kılmak** daha önemlidir.

Hava kalitesi verileri bir yerde, nüfus ve yaş grupları başka bir yerde duruyor. Yerel yönetimler, araştırmacılar ve ilgili paydaşlar bunları ayrı ayrı görüyor ama **aynı mekânsal zeminde** göremiyor. Nefes Haritası bu iki veriyi tek bir haritada buluşturur ve "hangi ilçede, kimler en çok risk altında?" sorusuna hızlı bir ilk cevap verir.

Fikir ekip çalışmasıyla şekillendi. Bu repo, o fikrin tıklanabilir bir prototipe dönüştürülmüş halidir. Ekipte bir bilgisayar mühendisi olarak bu dönüşümü hızlıca üstlendim.

## ✨ Ne yapar?

| | |
|---|---|
| 🗺️ **Dokunmatik harita** | Türkiye haritasından pilot bölgeye, oradan ilçelere inersin. |
| 🌫️ **Hava kalitesi** | İlçenin PM10 değeri, **WHO** (15 µg/m³) ve **AB** (40 µg/m³) sınırlarıyla yan yana gösterilir. |
| 👶👵 **Kırılgan nüfus** | 0-14 yaş ve 65+ yaş oranları ve toplam nüfus tek bakışta görünür. |
| 🚦 **Renkli işaretler** | Kırmızı, sarı ve mavi işaretler ilçenin öncelik düzeyini gösterir. |
| 💡 **Birleştirici mesaj** | Her ilçe için "hava kirli **ve** hassas nüfus büyük" gibi anlaşılır bir yorum üretilir. |
| 📱 **Mobil öncelikli** | Alttan açılan kart (bottom sheet) arayüzüyle telefonda rahat kullanılır. |

## 🧭 Nasıl çalışır?

1. Haritada pilot bölgeye dokun.
2. Açılan ilçelerden birini seç.
3. Alttan açılan kartta hava kalitesini, kırılgan nüfusu ve özet yorumu gör.

## 📚 Veri kaynakları

- **Hava kalitesi:** T.C. Çevre, Şehircilik ve İklim Değişikliği Bakanlığı (ÇŞİDB), Ulusal Hava Kalitesi İzleme Ağı
- **Nüfus:** TÜİK, Adrese Dayalı Nüfus Kayıt Sistemi (ADNKS)
- **Referans değerler:** Dünya Sağlık Örgütü (WHO) kılavuz değerleri ve AB sınır değerleri

## ⚠️ Sınırlılıklar

Bu repo bir **pilot prototiptir**, bir karar destek ürünü değildir.

- Bazı bölgelerin değerleri **örnek (yer tutucu) veridir** ve gerçek ölçümle değiştirilmelidir.
- İstasyon ölçümü bireysel maruziyeti temsil etmez. Yöntem yalnızca **ön tarama** amaçlıdır.
- Sağlık ya da politika kararları için resmî kaynaklara başvurulmalıdır.

## 🛠️ Teknik yapı

- Uygulamanın tamamı tek dosyada: [`index.html`](index.html)
- Saf **HTML + CSS + JavaScript**, derleme adımı ve bağımlılık yok
- Harita **SVG** ile çizilir, grafikler (çubuk ve halka) CSS ile üretilir
- Tek dış istek: Google Fonts (Inter yazı tipi)
- **PWA desteği:** `manifest.webmanifest`, `sw.js` ve `icon-*.png` dosyaları sayesinde telefonda "Ana ekrana ekle" ile uygulama gibi kurulur, bir kez açıldıktan sonra internet olmasa da açılır.

### Yerelde çalıştırma

```bash
git clone https://github.com/anilaglarin/NefesHaritas-.git
cd NefesHaritas-
# index.html dosyasını tarayıcıda aç. Başka bir şey gerekmez.
```

Mobil görünümü masaüstünde denemek için tarayıcı geliştirici araçlarında (F12) cihaz modunu aç.

## 🗺️ Yol haritası

- [ ] Yer tutucu verilerin gerçek ölçümlerle değiştirilmesi
- [ ] Pilot bölgenin diğer il ve ilçelere genişletilmesi
- [ ] PM2.5, NO₂ ve O₃ gibi ek kirleticiler
- [ ] Veri güncelleme akışı (otomatik çekme)
- [ ] Okul ve sağlık kuruluşu gibi hassas noktaların eklenmesi
- [ ] İngilizce dil desteği

## 👥 Ekip ve roller

Nefes Haritası bir ekip çalışmasının ürünüdür.

| Alan | Kim / Nasıl |
|---|---|
| 💡 **Fikir ve çözümün şekillenmesi** | EU Climate Ideathon 2026 Bursa Yerel Finali ekibi, yaklaşık üç aylık ortak çalışma |
| 🖥️ **Prototip tasarımı ve yazılım geliştirme** | Bilgisayar mühendisi olarak ekibe katkı: arayüz, harita ve veri görselleştirme (Anıl Ağların) |
| 🧭 **Yönlendirme** | Süreç boyunca yol gösteren mentörler ve jüri üyeleri |

## 🙏 Teşekkür

Programı hayata geçiren **Avrupa Birliği Türkiye Delegasyonu**'na ve Bursa Yerel Finali'ne ev sahipliği yapan **Bursa Ticaret ve Sanayi Odası**'na, süreç boyunca yol gösteren mentörlerimize, jüri üyelerimize ve tüm ekip arkadaşlarıma teşekkürler.

`#EUClimateIdeathon` `#EUatCOP31` `#COP31` `#ClimateAction` `#BTSO`

## 📄 Lisans

[MIT](LICENSE) © 2026 Anıl Ağların
