# Kontur, Bounding Box ve Centroid

Bu uygulama, görüntüdeki nesneleri konturlar yardımıyla bulur ve temel geometrik bilgilerini hesaplar.

## Programın yaptığı işlemler

- Görüntüyü gri tona dönüştürür ve Gaussian Blur uygular.
- Sabit eşikleme ile ikili maske oluşturur.
- Opening ve Closing işlemleriyle maskeyi temizler.
- `findContours` ile dış konturları bulur.
- Alan filtresiyle küçük gürültü parçalarını eler.
- Her nesne için Bounding Box, alan, merkez (Centroid) ve en/boy oranını hesaplar.
- Nesneleri alanlarına göre büyükten küçüğe sıralar.
- Farklı minimum alan değerlerini karşılaştırarak alan filtresinin etkisini gösterir.

## Önemli kavramlar

- **Contour:** Nesnenin dış sınırını temsil eder.
- **Bounding Box:** Nesneyi çevreleyen dikdörtgendir.
- **Centroid:** Nesnenin geometrik merkezidir.
- **Alan filtresi:** Belirlenen alandan küçük konturları eler.

## Çalıştırma

```bash
pip install opencv-python numpy
python d15-kontur-bounding-box-centroid.py
```

Program önce `veri/resim/ornek.jpg` dosyasını kullanmayı dener. Dosya bulunamazsa örnek bir sahne oluşturur.

Minimum alan değeri `ASGARI_ALAN` değişkeniyle ayarlanabilir. Uygun değer, görüntüdeki nesnelerin ve gürültünün boyutuna bağlıdır.
