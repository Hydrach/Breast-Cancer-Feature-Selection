# Meme Kanseri Sınıflandırmasında Özellik Seçimi Yöntemlerinin Karşılaştırılması

Bu projede, **Breast Cancer Wisconsin (Diagnostic)** veri seti üzerinde farklı özellik seçimi yöntemlerinin meme kanseri sınıflandırma performansına etkisi karşılaştırılmıştır. Çalışma, özellik sayısını azaltırken sınıflandırma başarımının ne ölçüde korunabildiğini incelemektedir.

> **Not:** Bu çalışma, makine öğrenmesi yöntemlerinin karşılaştırılmasına yönelik akademik bir araştırmadır; klinik tanı amacıyla kullanılmamalıdır.

## Kullanılan Teknolojiler

- **Python**
- **Scikit-learn**
- Makine öğrenmesi ve örüntü tanıma
- Tabakalı çapraz doğrulama ve performans değerlendirme

## Veri Seti

| Özellik | Değer |
|---|---:|
| Veri seti | Breast Cancer Wisconsin (Diagnostic) |
| Toplam gözlem | 569 |
| Sayısal giriş özelliği | 30 |
| İyi huylu (benign) | 357 |
| Kötü huylu (malignant) | 212 |
| Eğitim / test ayrımı | %80 / %20 |
| Çapraz doğrulama | 5 katlı tabakalı |

Veriler sınıf dağılımları korunarak **455 eğitim** ve **114 test** örneğine ayrılmıştır. Standartlaştırma ve özellik seçimi işlemleri, veri sızıntısını önlemek için çapraz doğrulamanın her eğitim katı içinde gerçekleştirilmiştir.

## Karşılaştırılan Yöntemler

### Özellik seçimi

- **ANOVA F-Test:** Sınıflar arasındaki ayırt ediciliği istatistiksel olarak değerlendirir.
- **Mutual Information:** Özellikler ile hedef sınıf arasındaki bilgi ilişkisini ölçer.
- **Recursive Feature Elimination (RFE):** Daha az etkili özellikleri yinelemeli olarak eler.

Her yöntemde 30 özellik arasından **10 özellik** seçilmiştir. Ayrıca özellik seçimi yapılmayan 30 özellikli modeller de karşılaştırmaya dahil edilmiştir.

### Sınıflandırıcılar

- **k-En Yakın Komşu (k-NN)** (`k=5`)
- **Gaussian Naive Bayes**
- **Lojistik Regresyon** (`liblinear`, `max_iter=5000`)

Böylece **12 model kombinasyonu** değerlendirilmiştir.

## Değerlendirme Ölçütleri

Doğruluk (accuracy), duyarlılık (sensitivity), özgüllük (specificity), hassasiyet (precision), F1-skoru ve ROC-AUC kullanılmıştır. Pozitif sınıf, kötü huylu (malignant) olarak tanımlanmıştır.

## Öne Çıkan Sonuçlar

| Model | Test doğruluğu | ROC-AUC |
|---|---:|---:|
| Özellik seçimi olmadan Lojistik Regresyon | **%98,25** | — |
| RFE + Lojistik Regresyon | **%97,37** | **0,9967** |

**Sonuç:** Özellik seçimi her zaman doğruluğu artırmamıştır; ancak giriş özelliklerinin sayısını 30'dan 10'a indirirken yüksek sınıflandırma performansının korunabildiği görülmüştür.

## Proje Kapsamı

1. Veri setinin yüklenmesi ve eğitim/test olarak ayrılması
2. Eğitim verisi üzerinde standartlaştırma ve özellik seçimi
3. Üç farklı sınıflandırıcı ile model eğitimi
4. Beş katlı tabakalı çapraz doğrulama
5. Bağımsız test kümesinde performans karşılaştırması

## Final Çalışması: Model Doğrulama Yöntemlerinin Karşılaştırılması

Yüksek lisans final çalışması (EEM731, Aralık 2026), RFE ile seçilen 10 özelliği sabit tutarak dört Hold-Out oranını, LOOCV'yi ve 10-katlı çapraz doğrulamayı karşılaştırır.

| Doğrulama | Doğruluk aralığı | Bölmeye bağlı ss | Süre (sn) |
|---|---:|---:|---:|
| Hold-Out %80-%20 | 0,9561-0,9737 | 0,0143-0,0204 | 0,044 |
| LOOCV | 0,9473-0,9772 | tek bölme | 35,06 |
| 10-katlı ÇD | 0,9455-0,9701 | 0,0029-0,0043 | 0,498 |

Bu ölçekteki veri setlerinde 10-katlı tabakalı çapraz doğrulama, güvenilirlik ve süre arasında en uygun dengeyi vermiştir.

![Doğruluğun 100 bölmedeki dağılımı](final/figures/sekil_5_guvenilirlik.png)

Dosyalar: [final makalesi](final/docs/EEM731_Final_Makalesi.pdf) · [notebook](final/notebooks/EEM731_Oruntu_Tanima_Final.ipynb) · [sonuç tabloları](final/tables/final_sonuclari.xlsx) · [veri](final/data/breast_cancer_wisconsin_diagnostic.csv) · [şekiller](final/figures)

## Araştırmacı

**Muhammed Kılıç**  
Zonguldak Bülent Ecevit Üniversitesi — Elektrik-Elektronik Mühendisliği

---

*Bu README, “Farklı Özellik Seçimi Yöntemlerinin Meme Kanseri Sınıflandırma Performansına Etkisinin Karşılaştırmalı Analizi” başlıklı araştırma raporuna dayanılarak hazırlanmıştır.*
