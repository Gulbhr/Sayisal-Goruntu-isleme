# Sayısal-Goruntu-isleme
# Floresan Mikroskop Görüntülerinde Hücre Sayımı

Bu proje, Fluo-N2DH-GOWT1 floresan mikroskop görüntülerinde hücreleri klasik sayısal görüntü işleme yöntemleriyle saymayı amaçlar. Görüntüler eşikleme ve morfolojik işlemlerden geçirilir; bağlı bileşen analiziyle hücre sayısı tahmin edilir.

## Yöntem

Nihai işlem hattı şu adımlardan oluşur:

1. Gri düzeyli görüntüyü yükleme
2. Otsu eşiklemesiyle ikili maske oluşturma
3. 3×3 yapısal elemanla dilation uygulama
4. Bağlı bileşenleri belirleme
5. Alanı 50 pikselden küçük bileşenleri eleme
6. Kalan bileşenleri sayma

```text
Görüntü → Otsu eşikleme → İkili maske → Dilation 3×3
        → Bağlı bileşen analizi → Alan ≥ 50 → Hücre sayısı
    
