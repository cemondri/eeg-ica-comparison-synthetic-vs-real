# EEG Artefakt Temizliği: Sentetik ve Gerçek Veride ICA

Bu repo, EEG (elektroensefalografi) sinyallerindeki artefaktların 
ICA (Independent Component Analysis) yöntemiyle nasıl temizlendiğini 
gösteren iki notebook içerir. Hesaplamalı nörobilim alanına başlangıç 
çalışmalarımdan biridir.

## İçerik

| 
Notebook 
| 
Açıklama 
|
|
----------
|
----------
|
| `01_synthetic_ica.ipynb` 
|
 Kontrollü ortamda ICA: 3 kanallı sentetik sinyal, bilinen göz kırpması artefaktı, ICA ile tespit ve temizlik.
|
|
`02_real_data_ica_validation.ipynb` 
| 
PhysioNet EEGBCI veri setinde ICA temizliği ve sayısal doğrulama 
|

## Anahtar Bulgu

Gerçek veride uygulanan ICA temizliğinin **görsel olarak fark edilmediği**, 
ancak sayısal analizde Fp1 kanalında **varyansın %79 azaldığı** ortaya çıktı. 
Bu deneyim, EEG analizinde **görsel inceleme + sayısal doğrulama** 
disiplininin gerekliliğini gösterdi. MNE'nin otomatik ölçeklendirmesi 
görsel aldatmasına neden olabilmektedir; karşılaştırma yapılırken 
**ortak ölçek** kullanılmalıdır.

## Yöntem

- **Araç:** Python 3, MNE-Python kütüphanesi
- **Veri:** Sentetik (kendi üretilen) ve PhysioNet EEGBCI Motor Movement Dataset
- **İşlem:** Bandpass filtreleme → ICA fit → bileşen tespiti (görsel + EOG proxy) → temizlik → sayısal doğrulama
- **Doğrulama metrikleri:** Standart sapma, maksimum mutlak değer, varyans

## Gereksinimler

mne >= 1.0
numpy
matplotlib
scipy

## Çalıştırma

Her iki notebook bağımsız çalışır. Google Colab veya yerel Jupyter 
ortamında açılabilir. Gerçek veri notebook'u ilk çalıştırmada veriyi 
otomatik indirir (~50 MB).

## Yazar

Melda Rana Alaşahin — Tıp öğrencisi, hesaplamalı nörobilim alanına 
ilgi duyan.

## Notlar

Bu repo bir öğrenme sürecinin parçasıdır. Profesyonel araştırma 
çıktısı olarak değil, kavramları uygulayarak öğrenme deneyiminin 
belgelenmesi olarak değerlendirilmelidir.

Yorum, öneri ve düzeltmeler için iletişime geçilebilir.
