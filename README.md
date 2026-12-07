# Klasik Görüntü İşleme Yöntemleriyle Mikroskobik Görüntülerde Hücre Segmentasyonu, Sayımı ve Zamansal Analizi

Bu repository, **Sayısal Görüntü İşleme Yüksek Lisans Ara Sınav Projesi** kapsamında geliştirilen, derin öğrenme kullanılmaksızın yalnızca klasik görüntü işleme yöntemleriyle hücre sayımı ve zamansal analiz gerçekleştiren tekrarlanabilir deney hattını içermektedir.

## 1. Veri Seti ve İndirme Bağlantısı
Çalışmada **Cell Tracking Challenge – Fluo-N2DH-GOWT1** 2D floresan mikroskopi eğitim veri seti (`Sequence 01` ve `Sequence 02`) kullanılmıştır.
- **Veri Seti Sayfası:** https://celltrackingchallenge.net/2d-datasets/
- **Resmî İndirme Bağlantısı:** https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip

> **Not (Veri Gizliliği Kuralı):** Yarışma kuralları ve ödev yönergesi gereği orijinal `.tif` görüntüleri ve `TRA` referans maskeleri bu repository içerisinde paylaşılmamıştır. Arşivi indirip yerel dizininize çıkardıktan sonra notebook içerisindeki `DATA_DIR` yolunu göstermeniz yeterlidir.

## 2. Tekrarlanabilirlik ve Rastgele Seçim (Seed)
- **Random Seed:** `14067` (`12041 + 2026`)
- **Veri Bölünmesi (`selected_frames.csv`):**
  - **Geliştirme (`dev_set`):** `Sequence 01` içerisinden 10 kare
  - **Doğrulama (`val_set`):** `Sequence 01` içerisinden `dev_set` ile en az 5 kare boşluklu 5 kare
  - **Test (`test_block_1`, `test_block_2`, `test_block_3`):** `Sequence 02` içerisinden aralarında en az 5 kare boşluk bulunan 3 farklı başlangıç noktasından 5'er ardışık kare (toplam 15 kare)

## 3. Yazılım Gereksinimleri ve Kurulum
Gerekli kütüphaneleri yüklemek için:
```bash
pip install -r requirements.txt
```

## 4. Çalıştırma Talimatları
1. `Fluo-N2DH-GOWT1.zip` dosyasını indirip açın ve `main.ipynb` dosyasındaki `DATA_DIR` değişkenini veri klasörüne yönlendirin.
2. `main.ipynb` hücrelerini yukarıdan aşağıya sırayla çalıştırın:
   - **Adım 1:** Veri seçimi ve `selected_frames.csv` kaydı
   - **Adım 2:** Baseline ve `E01`–`E12` kontrollü deneylerinin (`experiments.csv`) çalıştırılması
   - **Adım 3:** Aday pipeline'ların doğrulanması (`validation_results.csv`) ve nihai yöntemin kilitlenmesi (`final_pipeline.json`)
   - **Adım 4:** Test referansları okunmadan tahminlerin kilitlenmesi (`test_predictions_locked.csv`)
   - **Adım 5:** Bağımsız test metriklerinin hesaplanması (`test_results.csv`) ve grafiklerin üretilmesi

## 5. Nihai Pipeline Özeti
Doğrulama kümesinde en düşük hatayı (`VAL MAE = 3.0000`, `VAL RMSE = 3.6606`) veren **`Pipeline_A_Stretch_Median5_Otsu_Open`** nihai yöntem olarak seçilmiştir:
1. **Yoğunluk Dönüşümü:** Yüzdelik dilim tabanlı kontrast germe (`Contrast Stretching`, `p_low=2.0`, `p_high=98.0`)
2. **Uzamsal Filtreleme:** Kenar koruyucu Medyan filtre (`ksize=5`)
3. **Segmentasyon:** Otsu otomatik eşikleme
4. **Morfolojik İşlem ve Sayım:** `3×3` eliptik yapılandırma elemanı ile `Opening` ve `min_area=30` piksel eşikli 8-komşuluklu bağlı bileşen analizi

## 6. Repository Dosya Yapısı
- `main.ipynb`: Tüm deney, doğrulama, kilitleme ve test analizlerini içeren Jupyter Notebook
- `requirements.txt`: Python kütüphane sürümleri
- `selected_frames.csv`: `SEED=14067` ile seçilen 30 kare ve veri grubu etiketleri
- `experiments.csv`: `DEV` kümesi üzerindeki kontrollü deney sonuçları
- `validation_results.csv`: Aday pipeline doğrulama sonuçları
- `final_pipeline.json`: Kilitlenen nihai pipeline parametreleri
- `test_predictions_locked.csv`: Test referansları okunmadan kaydedilen tahminler
- `test_results.csv`: Bağımsız test değerlendirme sonuçları
