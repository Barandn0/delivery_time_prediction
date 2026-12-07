# Delivery Time Prediction

Bir yemek siparişinin kurye, mesafe, hava durumu, trafik yoğunluğu gibi özelliklerine bakarak
teslimat süresini (dakika) tahmin eden uçtan uca bir regresyon projesi: keşifsel veri analizi,
ön işleme, altı modelin karşılaştırılması, ablasyon çalışması, öğrenme/doğrulama eğrileri ve
sistematik hata analizi içerir.

## İçerik

- `delivery_time_prediction.ipynb` — uçtan uca çalışan notebook (EDA, ön işleme, modelleme,
  ablasyon, öğrenme eğrileri, hata analizi).

Ham veri dosyası boyut ve lisans nedeniyle bu depoya dahil edilmemiştir (aşağıya bakınız).

## Veri Seti

[Food Delivery Dataset (Kaggle, gauravmalik26)](https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset)
— 45.593 satır, 20 ham sütun. Notebook'u çalıştırmadan önce veri dosyasını Kaggle'dan indirip
`data/food_delivery_raw.csv` olarak kaydetmeniz gerekir.

## Çalıştırma

Notebook, [Google Colab](https://colab.research.google.com/) üzerinde ek kurulum gerektirmeden
çalışacak şekilde hazırlanmıştır:

1. `delivery_time_prediction.ipynb` dosyasını Colab'a yükleyin.
2. `data/food_delivery_raw.csv` dosyasını Colab'daki `data/` klasörüne yükleyin.
3. Hücreleri sırayla çalıştırın (`random_state=42` ile sonuçlar tekrarlanabilirdir).

Yerelde çalıştırmak isterseniz: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`,
`jupyter` paketleri gereklidir.

## Sonuçlar (özet)

Altı modelin karşılaştırmasında **Random Forest** (n_estimators=150, max_depth=12) en iyi
performansı vermiştir: test kümesinde **RMSE ≈ 3,93 dk**, **R² ≈ 0,823**. Ablasyon çalışması,
en büyük katkının özellik mühendisliğinden (mesafe, hazırlık süresi gibi türetilmiş özellikler)
geldiğini; ölçekleme ve aykırı değer müdahalesinin ağaç tabanlı model için nispeten etkisiz
olduğunu göstermiştir. Detaylı analiz ve yorumlar notebook içindeki ilgili bölümlerdedir.

## Yapay Zeka Araçları Kullanımı

Bu projede Claude (Anthropic) yapay zekâ asistanından veri seti araştırması ve kod yazımında
yardım alınmıştır.
