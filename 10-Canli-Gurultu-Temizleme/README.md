# Canlı Gürültü Temizleme

Bu uygulama, kameradan veya yedek videodan alınan görüntüye gerçek zamanlı filtreler uygular. Orijinal görüntü, filtrelenmiş görüntü ve filtreleme sırasında ortaya çıkan fark yan yana gösterilir.

## Kullanılan filtreler

- **Ortalama (Blur):** Komşu piksellerin ortalamasını alarak görüntüyü yumuşatır.
- **Gauss:** Gauss ağırlıklarıyla bulanıklaştırma yapar.
- **Medyan:** Özellikle tuz-biber gürültüsünü azaltmaya yardımcı olur.
- **Bilateral:** Gürültüyü azaltırken kenarları korumaya çalışır.

## Ölçümler

- **Keskinlik:** Laplacian varyansı ile görüntü keskinliği hakkında yaklaşık bir ölçüm verir.
- **FPS:** Uygulamanın saniyedeki kare hızını gösterir.
- **Fark görüntüsü:** Filtrenin orijinal görüntüden değiştirdiği bölgeleri görünür hâle getirir.

## Kontroller

- `1`: Filtre yok
- `2`: Ortalama
- `3`: Gauss
- `4`: Medyan
- `5`: Bilateral
- `+` veya `=`: Çekirdek boyutunu artırma
- `-`: Çekirdek boyutunu azaltma
- `q`: Programdan çıkış

## Çalıştırma

Bu klasörde terminal açıp şu komutu çalıştırın:

```bash
python d10-canli-gurultu-temizleme.py
```

Program varsayılan olarak bilgisayarın kamerasını kullanır. Kamera açılamazsa `veri/video/ornek.mp4` konumundaki yedek videoyu açmayı dener. Gerekli kütüphaneleri depo ana dizinindeki `requirements.txt` dosyasından yükleyebilirsiniz.
