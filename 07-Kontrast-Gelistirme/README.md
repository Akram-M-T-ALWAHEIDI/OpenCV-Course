# Kontrast Geliştirme

Bu uygulama, görüntülerde kontrastı ve yerel detayları iyileştirmek için farklı yöntemleri karşılaştırır.

## Kullanılan yöntemler

- **Germe (Normalization):** Görüntünün parlaklık aralığını 0-255 aralığına yayar.
- **Histogram Eşitleme:** Gri tonlu görüntünün histogram dağılımını düzenler.
- **CLAHE:** Görüntüyü küçük bölgelere ayırarak yerel kontrastı iyileştirir.
- **LAB + CLAHE:** Renkli görüntüde yalnızca parlaklık kanalını iyileştirerek renklerin bozulmasını azaltır.

Program ayrıca düzgün ışıkta düşük kontrast ve dengesiz ışık/yansıma içeren iki örnek üzerinde sonuçları karşılaştırır.

## Gerekli dosyalar

- `d07-kontrast-gelistirme.py`: Ana uygulama.
- `d03_01_histogram_analizi.py`: Histogram çizimi ve örnek görüntü üretimi için yardımcı modül.

## Çalıştırma

Bu klasörde terminal açıp şu komutu çalıştırın:

```bash
python d07-kontrast-gelistirme.py
```

Gerekli kütüphaneleri depo ana dizinindeki `requirements.txt` dosyasından yükleyebilirsiniz.
