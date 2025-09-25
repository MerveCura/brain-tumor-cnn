# brain-tumor-cnn
#Brain Tumor MRI Classification (CNN)

Beyin MR görüntülerinde tümör tespiti için **Convolutional Neural Network (CNN)** tabanlı bir sınıflandırma modeli. Bu çalışma; veri önişleme, veri artırma (augmentation), model eğitimi, değerlendirme (accuracy/loss grafikleri, karışıklık matrisi) ve **Grad-CAM** ile yorumlanabilirlik adımlarını içerir.

##Amaç
MR görüntülerinde beyin tümörü var/yok (ve/veya tümör tiplerine göre) ayrımı yapabilen bir derin öğrenme modeli geliştirmek; süreci şeffaf ve tekrarlanabilir şekilde belgelemek.

##Veri Seti
- **Kaynak:** Kaggle – *Brain Tumor MRI Dataset*  
- **İçerik:** MR görüntüleri, sınıf etiketleri (ör. glioma, meningioma, pituitary, no-tumor)  
- **Bölünme:** Train / Validation / Test (notebook içinde programatik olarak ayrılmıştır)

##Ortam ve Bağımlılıklar
- **Platform:** Kaggle Notebook
- **Dil / Kütüphaneler:** Python, TensorFlow/Keras (veya PyTorch), NumPy, Pandas, Matplotlib, scikit-learn
- **Çalıştırma:** Notebook içindeki hücreleri sırayla çalıştırmak yeterlidir; ek kurulum gerekmez.

##Veri Önişleme & Artırma (Augmentation)
- Yeniden boyutlandırma, normalize etme
- Eğitim setinde **ImageDataGenerator / torchvision.transforms** ile:
  - rotation, horizontal/vertical flip, zoom, gerekirse brightness/contrast
- Train/Val/Test ayrımı ve **seed** ile tekrarlanabilirlik

##Model Mimarisi (Örnek)
- Birden fazla **Conv2D + ReLU + MaxPooling** bloğu  
- **Dropout** katmanları (overfitting’i azaltmak için)  
- **Flatten + Dense** (sonda **Softmax** / **Sigmoid** aktivasyon)  
- **Kayıp:** categorical_crossentropy / binary_crossentropy  
- **Optimizer:** Adam (lr planlanabilir / ReduceLROnPlateau)  
- **Erken Durdurma:** EarlyStopping (val_loss izlenir)

##Değerlendirme
- **Accuracy / Loss** grafikleri (epoch bazında)
- **Confusion Matrix** ve **Classification Report** (precision, recall, f1-score)
- **ROC/PR** eğrileri (ikili sınıflandırma için)
- **Grad-CAM** ısı haritaları (modelin odaklandığı bölgeleri göstermek için)

> Overfitting/Underfitting yorumları; eğitim/validasyon eğrilerinin ayrışması, düzenlileştirme (Dropout, L2), veri artırma ve erken durdurma etkileri üzerinden tartışılmıştır.

##Hiperparametre Denemeleri
Aşağıdaki parametreler üzerinde taramalar/denemeler yapılmıştır (detaylar notebook içinde):
- Katman/filtre sayıları, kernel boyutu
- Dropout oranı ve Dense boyutları
- Learning rate, batch size
- Optimizer seçimi (Adam/SGD vs.)
- (Varsa) Keras Tuner / Grid-Search / Random-Search denemeleri

##Sonuçlar (Özet)
- En iyi model; doğrulama/test setinde tatmin edici doğruluk ve dengeli sınıf metrikleri üretmiştir.  
- Grad-CAM çıktıları, modelin tümör bölgelerine odaklanabildiğini göstermektedir.  
- **Test Accuracy:** ~0.85  
- **Test F1-Score:** ~0.84  

##Nasıl Çalıştırılır?
1. Kaggle notebook’unu aç.
2. (Varsa) “Add data” ile veri setini ekle.
3. Hücreleri sırasıyla çalıştır.
4. En iyi ağırlıklar (checkpoint) ve raporlar notebook tarafından üretilecektir.

##Proje Yapısı (Notebook içeriği)
1. Kurulum & Kütüphaneler
2. Veri Yükleme ve Keşif (EDA)
3. Önişleme & Augmentation
4. Model(ler)in Tanımı
5. Eğitim (callbacks: EarlyStopping, ReduceLROnPlateau)
6. Değerlendirme (grafikler, raporlar, confusion matrix)
7. Grad-CAM ile Görselleştirme
8. Hiperparametre Denemeleri & Karşılaştırma
9. Sonuç & Gelecek Çalışmalar

##Gelecek Çalışmalar
- Daha güçlü bir transfer learning tabanlı mimari ile karşılaştırma  
- Veri artırmayı sınıf özelinde zenginleştirme  
- Mixed precision ve frozen-layers stratejileri  
- Model izleme (Weights & Biases / TensorBoard) ve ML-ops entegrasyonu

##Bağlantılar
- **Kaggle Notebook:** https://www.kaggle.com/code/mervecura/brain-tumor-cnn
