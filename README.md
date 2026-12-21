# OpenCV ile Bilgisayarlı Görü Uygulamaları

Bu depo, OpenCV derslerinde kullanılan uygulamaları konu başlıklarına göre düzenler. Her uygulamanın bulunduğu klasörde, programın amacını ve çalıştırma komutunu açıklayan ayrı bir README dosyası vardır.

## İçerik

| Klasör | Konu |
|---|---|
| [00-Kurulum](00-Kurulum/README.md) | Python ve kütüphane sürümlerini kontrol etme |
| [01-Dijital-Goruntu](01-Dijital-Goruntu/README.md) | Dijital görüntünün yapısı ve renk kanalları |
| [02-Resim-ve-Kamera](02-Resim-ve-Kamera/README.md) | Resim okuma ve kameradan görüntü alma |
| [03-ROI-Rotation-Zoom](03-ROI-Rotation-Zoom/README.md) | ROI, bulanıklaştırma, döndürme ve zoom |
| [04-Canli-Filigran](04-Canli-Filigran/README.md) | Canlı görüntüye filigran ve parlaklık ayarı |
| [05-Video-Processing](05-Video-Processing/README.md) | Kenar algılama ve video kaydetme |
| [06-Histogram-Analizi](06-Histogram-Analizi/README.md) | Histogram, parlaklık ve kontrast analizi |
| [07-Kontrast-Gelistirme](07-Kontrast-Gelistirme/README.md) | Kontrast geliştirme, histogram eşitleme ve CLAHE |
| [08-Canli-Histogram](08-Canli-Histogram/README.md) | Kamerada canlı histogram ve görüntü iyileştirme |
| [09-Gurultu-ve-Filtreleme](09-Gurultu-ve-Filtreleme/README.md) | Gaussian ve tuz-biber gürültüsü, filtre karşılaştırması ve PSNR |
| [10-Canli-Gurultu-Temizleme](10-Canli-Gurultu-Temizleme/README.md) | Canlı görüntüde gürültü filtreleri, keskinlik ve FPS ölçümü |
| [11-Kenar-Algilama](11-Kenar-Algilama/README.md) | Gaussian Blur, Sobel ve Canny ile kenar algılama |
| [12-Adaptif-Esikleme](12-Adaptif-Esikleme/README.md) | Sabit, Otsu ve adaptif eşikleme yöntemlerinin karşılaştırılması |
| [13-Morfolojik-Islemler](13-Morfolojik-Islemler/README.md) | Aşınma, genişleme, açma ve kapama işlemleriyle maske temizleme |
| [14-Renk-Maskesi-Morfoloji](14-Renk-Maskesi-Morfoloji/README.md) | HSV ile renk maskesi oluşturma ve morfolojik işlemlerle maske temizleme |
| [15-Kontur-Bounding-Box-Centroid](15-Kontur-Bounding-Box-Centroid/README.md) | Kontur bulma, alan filtresi, Bounding Box ve Centroid hesaplama |
| [16-Nesne-Takibi-Cizgi-Sayimi](16-Nesne-Takibi-Cizgi-Sayimi/README.md) | Nesneleri ID ile takip etme, hareket izi ve çizgi geçiş sayımı |
| [17-Goruntu-Isleme-Atolye-Arayuzu](17-Goruntu-Isleme-Atolye-Arayuzu/README.md) | Video/kamera arayüzü, ROI bölgeleri, görüntü ayarları ve kayıt |
| [18-KVKK-Maskeleme](18-KVKK-Maskeleme/README.md) | Yüz ve plaka adayı tespiti, blur/mozaik/kapama ile maskeleme |
| [19-Su-Ustu-Hedef-Tespiti](19-Su-Ustu-Hedef-Tespiti/README.md) | Su yüzeyinde renk ve hareket analiziyle hedef adayı tespiti |
| [20-Otonom-Karar-Destek-Sistemi](20-Otonom-Karar-Destek-Sistemi/README.md) | Hedef takibi, karar önerisi, hız/mesafe tahmini, yasak bölge alarmı ve telemetri |
| [21-YOLOv8-Canli-Tespit](21-YOLOv8-Canli-Tespit/README.md) | YOLOv8 ile canlı nesne tespiti, güven eşiği ve model hızı karşılaştırması |
| [22-Gercek-Zamanli-Yol-Guvenligi-Analizi](22-Gercek-Zamanli-Yol-Guvenligi-Analizi/README.md) | YOLOv8 ve ByteTrack ile araç takibi, şerit yoğunluğu ve JSON raporu |

## Çıktılar

Uygulamaların oluşturduğu JSON raporları ve diğer çıktı dosyaları, ders klasörlerinin dışında bulunan [ciktilar](ciktilar/README.md) klasöründe saklanır.

## Kurulum

Python 3 kurulu olmalıdır. Gerekli kütüphaneleri yüklemek için:

```bash
pip install -r requirements.txt
```

## Çalıştırma

İlgili klasöre girip Python dosyasını çalıştırın. Örneğin:

```bash
cd 01-Dijital-Goruntu
python d01.py
```

Kamera kullanan uygulamalar için bilgisayarda çalışan ve erişim izni verilmiş bir kamera gerekir. Görüntü/video dosyası isteyen uygulamalarda dosya yolu kodda belirtilmiştir; dosya yoksa bazı programlar örnek görüntü oluşturur.

## Kaynak

Uygulama kodları ders kapsamında kullanılan kaynak depodan alınmıştır. Kaynak bağlantısı ve dosya bilgileri için [KAYNAK.md](KAYNAK.md) dosyasına bakabilirsiniz.
