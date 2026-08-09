# Müşteri İade Tahmini — Makine Öğrenmesi Final Projesi

Türkiye Yapay Zeka Akademisi — Makine Öğrenmesi Final Ödevi

## Projenin Amacı

Bu proje, bir e-ticaret şirketinin sipariş verilerini kullanarak bir siparişin **iade edilip edilmeyeceğini** (`iade_durumu`: Evet / Hayır) tahmin eden uçtan uca bir makine öğrenmesi akışını uygular:

veri inceleme → veri ön işleme → öznitelik mühendisliği → öznitelik seçimi → train/validation/test ayrımı → model eğitimi ve karşılaştırma → hiperparametre ayarlama → test değerlendirmesi → sonuç yorumu → açıklanabilirlik (bonus)

## Veri Seti

- **Dosya:** `e_ticaret_veri_seti_veri_tipleri_duzenlendi.csv`
- **İçerik:** 1428 e-ticaret siparişi, 22 sütun (şehir, kategori, fiyat, indirim oranı, ödeme türü, müşteri tipi, teslimat süresi, müşteri puanı, iade durumu vb.)
- **Hedef değişken:** `iade_durumu` (Evet / Hayır) — ikili sınıflandırma problemi
- **Sınıf dağılımı:** ~%8 "Evet" (iade edildi), ~%92 "Hayır" — dengesiz (imbalanced) bir problem

## Nasıl Çalıştırılır

1. Bu repository'yi klonlayın veya indirin.
2. Gerekli paketleri kurun:
   ```bash
   pip install -r requirements.txt
   ```
3. `main.ipynb` dosyasını Jupyter Notebook, JupyterLab veya Google Colab üzerinde açın.
4. Veri dosyasının (`e_ticaret_veri_seti_veri_tipleri_duzenlendi.csv`) notebook ile aynı klasörde olduğundan emin olun.
5. Notebook'u baştan sona çalıştırın (Run All).

## Uygulanan Adımlar

- Eksik değerlerin medyan/mod ile doldurulması
- Duplicate kayıtların temizlenmesi
- Şehir, kategori, ödeme türü ve müşteri tipi sütunlarındaki yazım tutarsızlıklarının standartlaştırılması
- Mantıksal olarak hatalı kayıtların (negatif fiyat/tutar vb.) çıkarılması
- IQR yöntemiyle aykırı değer incelemesi
- 3 yeni öznitelik üretimi: `indirim_tutari`, `birim_basina_kargo`, `hafta_sonu_mu`
- Korelasyon analizi ile öznitelik seçimi
- `StandardScaler` + `OneHotEncoder` içeren bir ön işleme pipeline'ı (veri sızıntısını önlemek için train verisine fit edilir)
- 3 model karşılaştırması: **Logistic Regression**, **KNN**, **Random Forest**
- `GridSearchCV` ile hiperparametre ayarlama (Logistic Regression, `C` parametresi)
- Test seti üzerinde accuracy, precision, recall, F1-score ve confusion matrix
- Bonus: Random Forest feature importance ile açıklanabilirlik analizi

## Kısa Sonuç Yorumu

Üç model arasında **Logistic Regression** (`class_weight='balanced'` ile), azınlık sınıfı olan iade edilen siparişleri yakalamada en dengeli performansı gösterdi. KNN ve Random Forest, güçlü sınıf dengesizliği nedeniyle neredeyse tüm siparişleri "iade değil" olarak tahmin etme eğilimindeydi.

Korelasyon ve feature importance analizleri, elimizdeki değişkenlerin (fiyat, kategori, şehir, ödeme türü vb.) `iade_durumu` ile güçlü bir istatistiksel ilişkisi olmadığını gösterdi — bu da modelin tahmin gücünü doğal olarak sınırladı. Bu durum, gerçek bir üretim modeli için ürün kalitesi, geçmiş iade geçmişi veya kargo performansı gibi ek veri kaynaklarına ihtiyaç duyulabileceğine işaret ediyor.

## Proje Yapısı

```
.
├── main.ipynb                                       # Ana notebook (tüm analiz ve model kodu)
├── e_ticaret_veri_seti_veri_tipleri_duzenlendi.csv   # Veri seti
├── requirements.txt                                  # Gerekli Python paketleri
└── README.md                                          # Bu dosya
```
