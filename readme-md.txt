# Temizlik Şirketi Yönetim Paneli / ERP

Temizlik şirketlerinin stok, personel, müşteri, finans, fatura, iş emri ve bakım süreçlerini yöneten tek sayfalık web tabanlı ERP sistemidir.

## Kullanılan Teknolojiler

- HTML5 / CSS3
- Vanilla JavaScript
- LocalStorage (veri saklama)
- Chart.js (grafikler)
- Google Fonts (Playfair Display + Outfit)

## Ana Modüller

- Dashboard (8 KPI kartı + 5 grafik)
- Stok yönetimi (kart ve liste görünümü, fotoğraf yükleme)
- Stok hareketleri (giriş / çıkış / sayım)
- Tedarikçi yönetimi
- Müşteri yönetimi ve sipariş geçmişi
- Sipariş oluşturma (stok otomatik düşer)
- Otomatik fatura üretimi (KDV dahil)
- İş emirleri (öncelik ve durum takibi)
- Kalite kontrol denetimleri (0-100 puanlama)
- Ekipman bakım kayıtları
- Personel yönetimi
- Şirket araç envanteri
- Vardiya takibi
- Maaş ödemeleri (%15 kesinti otomatik hesaplanır)
- Gelir & gider takibi, net kâr hesaplama
- Aylık %5 zam projeksiyonu
- Şema diyagramı (PK / FK / NN / UQ)
- SQL editörü (JOIN, GROUP BY, WHERE, ORDER BY, LIMIT)
- MySQL simülatörü + Query Log

## Roller

- **Admin:** Tüm modüllere erişim sağlar, stok, personel, finans ve sistem ayarlarını yönetir.

## Öne Çıkan İş Akışları

1. Sipariş oluşturulur, ilgili malzemenin stoğu otomatik düşer ve stok hareketi kaydedilir.
2. Faturalar sipariş verilerinden otomatik üretilir, KDV ayrı gösterilir.
3. Stok kritik seviyenin altına düştüğünde bildirim panelinde uyarı oluşur.
4. Maaş ödemesi girildiğinde brüt tutardan %15 kesinti otomatik hesaplanır, net maaş gösterilir.
5. Kalite denetiminde girilen puan (0-100) otomatik olarak Mükemmel / Geçti / Orta / Başarısız sonucuna dönüştürülür.
6. SQL editöründe yazılan sorgular (JOIN dahil) gerçek veriler üzerinde çalıştırılır ve sonuçlar tablo formatında gösterilir.
7. Zam projeksiyonu seçilen malzeme için aylık %5 bileşik artışla 12 aylık alış ve satış fiyatı tahmini üretir.

## Veritabanı

14 tablo — PK, FK, NN, UQ kısıtları ile tam ilişkisel yapı

```
malzemeler        stok_hareketleri
musteriler        faturalar
tedarikciler      is_emirleri
siparisler        kalite_kontrol
personel          bakim_kayitlari
araclar           maas_odemeler
vardiyalar        finans_hareketleri
```

## Kurulum

1. Repoyu indirin veya klonlayın.
2. `index.html` dosyasını herhangi bir tarayıcıda açın.
3. Kurulum gerektirmez — tüm veriler tarayıcının LocalStorage alanında saklanır.

## Demo Girişi

| Alan | Değer |
|---|---|
| Kullanıcı Adı | `Projem` |
| Şifre | `6363` |

## MySQL Versiyonu (PHP Backend)

XAMPP ile gerçek veritabanı bağlantısı için:

1. XAMPP'ı başlatın (Apache + MySQL çalışır durumda olmalı).
2. Dosyaları `C:/xampp/htdocs/temizlik-erp/` klasörüne kopyalayın.
3. MySQL Workbench'te `temizlik_erp` veritabanını oluşturun.
4. `temizlik_erp.sql` dosyasını çalıştırarak tabloları ve örnek verileri yükleyin.
5. Tarayıcıda `http://localhost/temizlik-erp` adresine gidin.

## Önemli Not

Bu sistem eğitim ve proje amaçlı geliştirilmiş bir ERP uygulamasıdır. Resmi e-Fatura / e-Arşiv veya GİB entegrasyonu içermez.
