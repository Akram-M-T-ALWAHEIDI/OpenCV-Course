# Histogram Analizi

Bu uygulama, gri tonlamalı görüntülerin histogramını hesaplar ve görselleştirir. Dört farklı örnek görüntü (karanlık, düşük kontrastlı, normal ve parlak) oluşturur.

Program her görüntü için:
- Piksel parlaklık ortalamasını hesaplar.
- Standart sapmayı kullanarak kontrast hakkında bilgi verir.
- Histogramı çizerek piksel yoğunluklarının dağılımını gösterir.
- Görüntüleri ve histogramları karşılaştırmalı tek bir pencerede sunar.

## Çalıştırma

Ana klasördeki bağımlılıkları yükleyin:

```bash
pip install -r requirements.txt
```

Ardından bu klasörde terminal açıp çalıştırın:

```bash
python d06-histogram.py
```

## Not

Bu uygulama örnek görüntüleri kendi içinde üretir; harici resim dosyası gerekmez. Pencereyi kapatmak için herhangi bir tuşa basın.
