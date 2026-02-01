
Desteklenen uzantılar: `.jpg`, `.png`, `.jpeg`

Bu klasörde görüntü bulunamazsa kod hata verir.

## Uygulanan Adımlar

### 1) RGB → Grayscale
- Tüm görüntüler RGB olarak okunur.
- RGB → Grayscale dönüşümü yapılır.
- Rastgele seçilen **en az 9 görüntü** için RGB ve Grayscale görüntüler yan yana görselleştirilir.

### 2) Pre-Processing
Segmentasyon öncesi lezyonu belirginleştirmek için:
- **Crop:** Kenarlardan yüzde bazlı kırpma
- **Kontrast:** CLAHE (varsayılan)
- **Blur:** Median Blur

Her adım için öncesi/sonrası görseller üretilir (en az 9 örnek).

### 3) Thresholding ile Segmentasyon
Lezyon bölgesini ayırmak için 3 farklı yöntem kullanılır:
- Global Thresholding
- Otsu Thresholding
- Try-all benzeri üçüncü yöntem (skimage varsa) / Adaptive Threshold (fallback)

- Eşik değerleri tablo halinde raporlanır.
- Binary maskeler karşılaştırmalı olarak görselleştirilir.
- En uygun yöntem olarak **Otsu** seçilmiştir.

### 4) Post-Processing
- Morfolojik işlemler: Opening + Closing + Hole Filling
- Connected Component Labeling (CCL) uygulanır.
- Birden fazla bileşen varsa **en büyük alanlı bileşen ROI** olarak seçilir.
- Bileşen sayısı istatistikleri ve görseller raporlanır.

### 5) Feature (Öznitelik) Çıkarımı
Nihai ROI maskesi üzerinden tüm görüntüler için öznitelikler çıkarılır:

#### 5.1 First-Order (İstatistiksel)
- mean, std, variance
- min, max, median
- skewness, kurtosis
- entropy, energy

#### 5.2 Shape (2D)
- area, perimeter
- circularity
- eccentricity
- solidity, extent
- major/minor axis, aspect ratio
- convex area, bounding box ölçüleri, equivalent diameter

#### 5.3 GLCM (Texture)
- contrast
- dissimilarity
- homogeneity
- energy
- correlation
- ASM

GLCM parametreleri:
- distances = [1, 2]
- angles = [0, π/4, π/2, 3π/4]
- quantization levels = 16

### 5.4 Feature Tablosu
- Satır: ROI (bir görüntüde birden fazla ROI olabilir)
- Sütun: tüm feature’lar + image_id, label, roi_index, path
- Çıktı dosyası: **isic_features.csv**

## Çıktılar
- Tüm ara adımlar için görselleştirmeler
- Segmentasyon ve CCL analizleri
- Feature tablosu (`isic_features.csv`)
