# 🍽️ Eat Healthy AI - Türk Yemekleri Tanıma ve Besin Değerleri Sistemi

Yemek fotoğraflarından Türk yemeklerini tanıyan ve besin değerlerini gösteren bir derin öğrenme projesidir.

## 📋 Proje Özeti

Bu proje, **MobileNetV2** transfer learning modeli kullanarak 79 farklı Türk yemeğini sınıflandırır ve her yemek için kalori, protein, karbonhidrat ve yağ değerlerini gösterir.

## 🎯 Özellikler

- ✅ 79 farklı Türk yemeği tanıma
- ✅ Gerçek zamanlı fotoğraf analizi
- ✅ Besin değerleri gösterimi (100g başına)
- ✅ MobileNetV2 ile yüksek doğruluk
- ✅ Google Colab desteği

## 📊 Tanınan Yemekler

<details>
<summary>79 Yemek Listesi (Görmek için tıklayın)</summary>

| Yemek | Kalori | Protein | Karbonhidrat | Yağ |
|-------|--------|---------|--------------|-----|
| Adana Kebap | 234 | 18.0g | 2.5g | 17.0g |
| Baklava | 428 | 6.0g | 48.0g | 24.0g |
| Döner | 215 | 19.0g | 4.5g | 14.0g |
| İskender | 280 | 18.0g | 15.0g | 17.0g |
| Lahmacun | 210 | 9.0g | 28.0g | 7.5g |
| Mantı | 175 | 8.0g | 22.0g | 6.5g |
| Mercimek Çorbası | 95 | 6.0g | 15.0g | 1.5g |
| *...ve 72 yemek daha* |

</details>

## 🛠️ Teknolojiler

- **Python 3.x**
- **TensorFlow / Keras**
- **MobileNetV2** (Transfer Learning)
- **Pandas** (Veri İşleme)
- **Matplotlib** (Görselleştirme)
- **Google Colab** (GPU Desteği)

## 📁 Proje Yapısı

```
food_project/
├── main.ipynb          # Ana Jupyter Notebook (model eğitimi ve tahmin)
├── nutrition.csv       # 79 yemek için besin değerleri
├── dataset/            # Yemek fotoğrafları
│   ├── adana-kebap/
│   ├── baklava/
│   ├── doner/
│   └── ... (79 kategori)
└── README.md
```

## 🚀 Kurulum ve Kullanım

### Google Colab'da Çalıştırma (Önerilen)

1. `main.ipynb` dosyasını Google Colab'a yükleyin
2. `dataset/` klasörünü ve `nutrition.csv` dosyasını Google Drive'a yükleyin
3. Notebook'u çalıştırın

### Yerel Kurulum

```bash
# Gerekli kütüphaneleri yükleyin
pip install tensorflow pandas matplotlib numpy pillow

# Jupyter Notebook'u başlatın
jupyter notebook main.ipynb
```

## 📈 Model Mimarisi

- **Base Model**: MobileNetV2 (ImageNet ağırlıkları)
- **Input Size**: 224x224 piksel
- **Transfer Learning**: Son katmanlar özelleştirilmiş
- **Output**: 79 sınıf (softmax)

## 🎓 Akademik Bilgi

Bu proje, **Yönetim Bilişim Sistemleri** bölümü **Yapay Zeka** dersi kapsamında geliştirilmiştir.

## 📝 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

---

⭐ Projeyi beğendiyseniz yıldız vermeyi unutmayın!
