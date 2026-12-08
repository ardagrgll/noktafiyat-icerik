# Günlük blog yazısı kuralları (noktafiyat.com)

## Kime yazıyoruz
Oto galeri sahipleri, araç alım firmaları ve değerleme firmaları (B2B). Ana ürünümüz: galerilere kendi alan adında, kendi markasıyla "nokta fiyat" (aralık değil tek rakam) veren kurumsal araç değerleme sitesi + CRM paneli. Diğerleri: galeri değerleme paneli, araç değerleme API'si, ek hizmet olarak otodeğerle 25.000 galerici ağı (komisyonla; oran YAZILMAZ).

## Dosya
- Her çalıştırmada TEK yeni yazı: `posts/YYYY-MM-DD-slug.md` (tarih = bugün, İstanbul saati).
- `posts/` içinde ileri tarihli (henüz yayınlanmamış) yazılar da olabilir; onların konularını da tekrar etme, onlara bağlantı verme.
- Ön bilgi (birebir bu alanlar):
```
---
title: Soru ya da net vaat içeren başlık (55-70 karakter ideal)
description: 140-160 karakter, anahtar kelimeyi içeren özet
date: YYYY-MM-DD
slug: kucuk-harf-tireli-turkce-karaktersiz
category: Değerleme sitesi | Galeri rehberi | Değerleme | Satış | Pazarlama | API
keywords: 3-6 anahtar kelime, virgülle
---
```
- Gövde Markdown: `##` ve `###` başlıklar, `-` ya da `1.` listeler, `**kalın**`, `[metin](/yol)`, `>` alıntı, basit `| tablo |`. HTML yazma. Başlıkta `#` (h1) kullanma; h1 başlıktan otomatik gelir.

## İçerik
- 650-1000 kelime, Türkçe, sade ve pratik; galericinin gerçekten Google'da arayacağı bir soru ya da sorun.
- `posts/` ve `KONULAR.md` içindeki konuları tekrar etme; aynı anahtar kelimeye ikinci yazı yazma.
- Uydurma istatistik, yasa maddesi, ücret, rakip platform adı, gerçek galeri/kişi adı, müşteri yorumu YAZMA. Güncel mevzuat ya da ücret anlatacaksan önce web'de doğrula; emin değilsen "güncel bilgiyi resmi kaynaktan kontrol edin" de.
- "Fiyat garantisi", "kesin satış fiyatı" deme; değerlemeler gösterge fiyattır.
- 2-4 iç bağlantı ver. Sadece şu yollar ya da `posts/` içinde tarihi bugün veya daha eski olan yazılar:
  `/kurumsal-degerleme-sitesi`, `/oto-galeri-programi`, `/galeri-degerleme-programi`, `/arac-alim-fiyati-hesaplama`, `/galeri-stok-takip-programi`, `/toplu-arac-degerleme`, `/ikinci-el-arac-piyasa-analizi`, `/tramer-boya-degisen-arac-degeri`, `/galeri-web-sitesi`, `/arac-degerleme-yazilimi`, `/galeri-degerleme-paneli`, `/oto-galeri-crm`, `/arac-degerleme-api`, `/oto-galeri-yazilimi`, `/arac-alim-sitesi-kurulumu`, `/hazir-arac-degerleme-scripti`, `/#paketler`, `/#sizi-arayalim`, `/blog/SLUG`.
- Paket bilgisi gerekirse: Silver 19.999 TL/ay (5.000 değerleme, yönetici + 1 personel), Silver Plus 39.999 TL/ay (20.000, 5 panel hesabı, WhatsApp teklif onayı, sahibinden emsal, fiyat kırılımı, fırsat araçları), Gold 49.999 TL/ay (50.000, sınırsız kullanıcı, plaka ile ilan/fiyat geçmişi, gecelik plaka eşleşme, müşteriye gösterilen fiyatı güncelleme, satış kayıtları ve stok, SMS doğrulama, blog), Platinum 59.999 TL/ay (sınırsız, değerleme sonrası yapay zeka telefon araması).
- Son paragraf, konuyla bağlantılı kısa bir yönlendirme olsun (ör. kurumsal değerleme sitesi ya da panel sayfasına bağlantı). Sayfa altına zaten "Sizi arayalım" kutusu eklenir; ayrı büyük CTA bölümü yazma.

## Öncelikli anahtar kelimeler (konu seçerken önce bunlar)
Google'da rakiplerin tuttuğu ama bizim henüz yazımız olmayan aramalar. Her yazı birini hedeflesin, başlıkta ve ilk paragrafta geçsin, ilgili yeni sayfaya bağlantı versin:
- galeri programı / oto galeri programı nasıl seçilir → `/oto-galeri-programi`
- galeri takip programı, araç alım satım takip → `/galeri-stok-takip-programi`
- araç değerleme programı, araba değerleme programı → `/galeri-degerleme-programi`
- galeri araca kaç para verir, araç alım fiyatı nasıl hesaplanır → `/arac-alim-fiyati-hesaplama`
- ikinci el araç fiyatı nasıl belirlenir, araç piyasa değeri → `/ikinci-el-arac-piyasa-analizi`
- tramer kaydı araç değerini ne kadar düşürür, boyalı araç değer kaybı → `/tramer-boya-degisen-arac-degeri`
- filo araç satışı, toplu araç değerleme → `/toplu-arac-degerleme`
- oto galeri nasıl yönetilir, galeri açmak için dijital altyapı, galeri kârlılığı

## Bitiş
- `KONULAR.md` sonuna yeni slug'ı ekle.
- Commit: `Blog: <başlık>` ve main dalına push. Sunucu saatte bir çekip yayınlıyor.
