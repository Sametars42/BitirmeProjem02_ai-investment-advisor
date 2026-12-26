### Yapay Zekâ Destekli Yatırım Analiz ve Tahmin Sistemi

AI Investment Advisor, farklı yatırım araçlarını gerçek piyasa verileri üzerinden analiz etmek, geçmiş fiyat hareketlerini incelemek ve makine öğrenmesi algoritmalarıyla geleceğe yönelik fiyat tahminleri oluşturmak amacıyla geliştirilmiş bir web uygulamasıdır.

Proje; altın, gümüş, döviz, Borsa İstanbul hisseleri, ABD borsaları, endeksler ve kripto para gibi farklı finansal varlıkları tek bir platform üzerinden takip etmeyi ve analiz etmeyi sağlar.

Sistem, teknik analiz göstergelerini ve farklı makine öğrenmesi modellerini bir araya getirerek kullanıcıların piyasa hareketlerini daha kapsamlı değerlendirmelerine yardımcı olmayı amaçlar.

## Projenin Amacı

Finansal piyasalardaki verileri tek bir merkezde toplamak, geçmiş fiyat hareketlerinden anlamlı bilgiler çıkarmak ve yapay zekâ destekli tahmin modelleriyle yatırım araçlarının olası gelecek hareketlerini değerlendirmek.

AI Investment Advisor, yatırım kararlarını destekleyen analitik bir araç olarak tasarlanmıştır. Kesin kazanç veya garantili tahmin sunmaz.

## Temel Özellikler

- **Çoklu Varlık Analizi:** Altın, gümüş, döviz, hisse senetleri, borsa endeksleri ve kripto para verilerini analiz etme.
- **Gerçek Piyasa Verileri:** Yahoo Finance üzerinden piyasa verilerini alma ve işleme.
- **Teknik Analiz:** SMA, EMA, RSI, MACD, Bollinger Bantları, Stochastic ve ATR gibi teknik göstergelerden yararlanma.
- **Yapay Zekâ Destekli Tahmin:** Farklı makine öğrenmesi algoritmalarıyla fiyat tahminleri oluşturma.
- **Model Karşılaştırma:** Farklı algoritmaların tahmin performanslarını karşılaştırma.
- **Walk-Forward Değerlendirme:** Modelleri geçmiş veriler üzerinde zamana dayalı testlerle değerlendirme.
- **Performans Ölçümü:** Tahmin sonuçlarını çeşitli hata metrikleri ve karşılaştırma yöntemleriyle inceleme.
- **Geçmiş Veri Analizi:** Finansal varlıkların geçmiş fiyat hareketlerini görüntüleme.
- **Otomatik Veri Güncelleme:** Sistem üzerinden piyasa verilerinin günlük olarak güncellenmesi.
- **Web Arayüzü:** Analiz ve tahmin sonuçlarını kullanıcı dostu bir arayüz üzerinden görüntüleme.

## Kullanılan Makine Öğrenmesi Modelleri

Projede farklı tahmin yaklaşımlarını karşılaştırmak amacıyla beş farklı model kullanılmıştır.

| Model | Açıklama |
|---|---|
| Linear Regression | Doğrusal ilişkiler üzerinden tahmin oluşturur. |
| Random Forest | Birden fazla karar ağacının sonuçlarını birleştirir. |
| XGBoost | Gradient boosting tabanlı tahmin algoritmasıdır. |
| LSTM | Zaman serilerindeki uzun ve kısa dönemli ilişkileri öğrenmeye çalışır. |
| Gradient Boosting | Hataları aşamalı olarak azaltmaya çalışan topluluk öğrenmesi yöntemidir. |

Modellerin performansı geçmiş veriler üzerinde değerlendirilir. En iyi modelin her varlık ve dönem için aynı olması beklenmez.

## Teknik Altyapı

### Backend
- Python
- FastAPI
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- PyTorch
- yfinance
- Joblib

### Frontend
- React
- Vite
- JavaScript
- CSS

### Veri ve Model Yönetimi
- SQLite
- CSV
- Makine öğrenmesi model dosyaları

## Sistem Nasıl Çalışır?

1. Yahoo Finance üzerinden finansal piyasa verileri alınır.
2. Veriler CSV dosyalarında saklanır.
3. Geçmiş fiyat verileri teknik göstergelerle işlenir.
4. Makine öğrenmesi modelleri veriler üzerinde tahmin oluşturur.
5. Tahmin sonuçları performans değerlendirmelerinden geçirilir.
6. Analiz ve tahmin sonuçları web arayüzünde kullanıcıya sunulur.

### Veri Güncelleme

Piyasa verileri otomatik güncelleme mekanizmasıyla günlük olarak yenilenir. Böylece sistemin analizlerinde kullanılacak verilerin güncel tutulması hedeflenir.

## Kurulum

### Gereksinimler

- Python 3.10 veya üzeri
- Node.js ve npm
- Git

### 1. Projeyi İndirin

```bash
git clone https://github.com/KULLANICI_ADINIZ/ai-investment-advisor.git
cd ai-investment-advisor
```

### 2. Python Sanal Ortamını Oluşturun

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux:

```bash
source venv/bin/activate
```

### 3. Backend Bağımlılıklarını Yükleyin

```bash
pip install -r backend/requirements.txt
```

### 4. Frontend Bağımlılıklarını Yükleyin

```bash
cd frontend
npm install
npm run build
```

### 5. Backend Sunucusunu Başlatın

Proje ana dizinine dönün:

```bash
cd ..
```

Backend klasörüne girin:

```bash
cd backend
```

FastAPI sunucusunu başlatın:

```bash
../venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000
```

Windows üzerinde:

```bash
..\venv\Scripts\python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Uygulama yapılandırmasına bağlı olarak web arayüzüne ve API uç noktalarına erişilebilir.

## Test ve Performans Değerlendirmesi

Projede backend işlevlerini ve makine öğrenmesi değerlendirme mekanizmasını kontrol etmek amacıyla test dosyaları bulunmaktadır.

Backend testleri:

```bash
cd backend
../venv/bin/python test.py
```

Walk-Forward değerlendirme testleri:

```bash
../venv/bin/python test_eval.py
```

Windows ortamında Python çalıştırma komutları sanal ortamın yoluna göre uyarlanmalıdır.

Walk-Forward değerlendirmesi, modellerin yalnızca eğitim verisindeki başarısına bakmak yerine geçmişten geleceğe doğru ilerleyen test dönemlerinde değerlendirilmesini sağlar.

## Veri Kaynağı

Projenin piyasa verileri Yahoo Finance altyapısı üzerinden `yfinance` kütüphanesi kullanılarak alınmaktadır.

Veriler; piyasa sembollerine göre indirilir, işlenir ve analiz aşamasında kullanılır.

Altın ve gümüş gibi bazı varlıkların farklı türleri, temel piyasa verilerinden hesaplanabilir.

Veri sağlayıcısının gecikmeleri, eksik verileri ve fiyat farklılıkları analiz sonuçlarını etkileyebilir.

## Proje Yapısı

```text
ai-investment-advisor/
│
├── backend/
│   ├── app.py
│   ├── core.py
│   ├── demo.py
│   ├── evaluate.py
│   ├── fetch.py
│   ├── test.py
│   ├── test_eval.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── data/
│   ├── demo/
│   └── real/
│
├── models/
│
├── README.md
└── TEST_RAPORU.md
```

## Güvenlik ve Kullanım

- Gerçek yatırım kararları vermeden önce verilerin doğruluğu kontrol edilmelidir.
- Makine öğrenmesi tahminleri kesin sonuç anlamına gelmez.
- Geçmiş performans gelecekteki getiriyi garanti etmez.
- API ve uygulama erişimi güvenli şekilde yapılandırılmalıdır.
- Kişisel erişim bilgileri ve gizli yapılandırma dosyaları GitHub üzerinde paylaşılmamalıdır.

## Önemli Uyarı

Bu proje eğitim, araştırma ve finansal veri analizi amacıyla geliştirilmiştir. Üretilen tahminler yatırım tavsiyesi değildir. Hiçbir makine öğrenmesi modeli piyasa hareketlerini kesin olarak öngöremez.

## Geliştirici

**Samet Arslan**

AI Investment Advisor, finansal piyasalar, veri analizi ve yapay zekâ teknolojilerini bir araya getirmek amacıyla geliştirilmiş bağımsız bir yazılım projesidir.

---

**AI Investment Advisor — Financial Data Meets Artificial Intelligence.**
