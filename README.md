# IMDB Film Yorumlarında Duygu Analizi: TF-IDF ve Word2Vec

BLG454 Doğal Dil İşleme dersi dönem projesi (İstanbul Rumeli Üniversitesi, Aralık 2026). Hazırlayan: Cıvan Demir.

Bu projede IMDB 50K film yorumu veri setinden tabakalı örneklemeyle 20.000 yorum seçildi ve yorumlar pozitif/negatif olarak sınıflandırıldı. İki öznitelik çıkarım yöntemi (TF-IDF, Word2Vec) dört sınıflandırıcıyla (Karar Ağaçları, Rastgele Ormanlar, Naive Bayes, K-En Yakın Komşu) birleştirilerek karşılaştırıldı.

## Sonuçlar (test kümesi, 4.000 yorum)

| Model | TF-IDF M-F1 | TF-IDF Accuracy | Word2Vec M-F1 | Word2Vec Accuracy |
|---|---|---|---|---|
| Karar Ağaçları | 0,7308 | 0,7320 | 0,7513 | 0,7518 |
| Rastgele Ormanlar | 0,8490 | 0,8490 | **0,8302** | **0,8303** |
| Naive Bayes | **0,8662** | **0,8662** | 0,7624 | 0,7625 |
| K-En Yakın Komşu | 0,8505 | 0,8505 | 0,8182 | 0,8183 |

- TF-IDF, dört modelin üçünde Word2Vec'ten daha iyi sonuç verdi.
- En iyi model TF-IDF + Multinomial Naive Bayes oldu. Her iki temsilde de en istikrarlı model Rastgele Ormanlar.
- Sonuçların yorumu raporda yer alıyor.

## Dosyalar

| Dosya | İçerik |
|---|---|
| [`civan_demir_NLP_kod.ipynb`](civan_demir_NLP_kod.ipynb) | Bütün adımları içeren notebook (çıktıları kayıtlı) |
| [`civan_demir_NLP_rapor.pdf`](civan_demir_NLP_rapor.pdf) | Proje raporu (5 sayfa) |
| [`civan_demir_NLP_rapor.docx`](civan_demir_NLP_rapor.docx) | Raporun düzenlenebilir sürümü |
| [`ciktilar/`](ciktilar/) | Şekiller (karışıklık matrisleri vb.) ve sonuç tabloları (CSV) |

## Yöntem

1. **Veri:** Birebir tekrar eden 418 yorum çıkarıldı. Kalan yorumlardan tabakalı örneklemeyle 20.000 yorum seçildi ve bunlar yine tabakalı olarak %80 eğitim (16.000) ve %20 test (4.000) kümelerine ayrıldı.
2. **Ön işleme:**
   - HTML etiketleri ve tarihler (düzenli ifadelerle) silindi, kısaltmalar açıldı.
   - Rakamlar ve noktalama işaretleri silindi.
   - Durak kelimeler çıkarıldı (*not*, *no* gibi olumsuzluk kelimeleri korundu) ve WordNet ile lemmatizasyon yapıldı.
3. **TF-IDF:** Tekli ve ikili kelime grupları (1–2 gram), 20.000 terim, logaritmik terim frekansı (sublinear tf).
4. **Word2Vec:** Model yalnızca eğitim kümesi üzerinde sıfırdan eğitildi (CBOW, 200 boyut). Her yorumun belge vektörü, kelime vektörlerinin ortalamasıdır.
5. **Model seçimi:** Hiperparametreler eğitim kümesinde 3-katlı tabakalı çapraz doğrulamayla (ölçüt: Macro-F1) seçildi. Test kümesi yalnızca son değerlendirmede kullanıldı.

## Çalıştırma

```bash
pip install -r requirements.txt
```

Veri seti bu depoda yer almıyor. Kaggle'dan ([lakshmi25npathi/imdb-dataset-of-50k-movie-reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)) indirip `data/IMDB Dataset.csv` olarak kaydedin:

```bash
mkdir -p data
curl -L -o data/imdb.zip https://www.kaggle.com/api/v1/datasets/download/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
unzip data/imdb.zip -d data
```

Ardından notebook'u açıp bütün hücreleri çalıştırın. Baştan sona yaklaşık 10 dakika sürer. Bütün rastgele adımlar `random_state = 42` ile sabitlendiği için aynı sonuçlar elde edilir. Sonuçlar şu sürümlerle üretildi: Python 3.12.4, pandas 2.2.2, numpy 1.26.4, scikit-learn 1.4.2, gensim 4.4.0, nltk 3.8.1.

> gensim 4.3.x sürümleri SciPy 1.13 ve sonrasıyla çalışmaz (`scipy.linalg.triu` kaldırıldı). Bu yüzden gensim 4.4 veya daha yeni bir sürüm gerekir.
