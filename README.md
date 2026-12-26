# AI Investment Advisor
### Yapay Zekâ Destekli Yatırım Analiz Sistemi

AI Investment Advisor, finansal piyasaları analiz etmek ve geleceğe yönelik fiyat tahminleri oluşturmak amacıyla geliştirilmiş yapay zekâ destekli bir web uygulamasıdır.

Sistem; altın, gümüş, döviz, Borsa İstanbul ve ABD hisse senetleri, borsa endeksleri ve kripto para gibi farklı yatırım araçlarını tek bir platform üzerinden takip etmeyi sağlar.

Gerçek piyasa verilerini teknik analiz göstergeleriyle birleştirerek farklı makine öğrenmesi modelleri üzerinden fiyat tahminleri üretir ve modellerin performanslarını karşılaştırır.

## Özellikler

- Farklı finansal varlıkları tek platformda analiz etme.
- Yahoo Finance üzerinden gerçek piyasa verilerini alma.
- Teknik analiz göstergelerini kullanma.
- Yapay zekâ ve makine öğrenmesi ile fiyat tahminleri oluşturma.
- Farklı tahmin modellerinin performanslarını karşılaştırma.
- Walk-Forward yöntemiyle model değerlendirmesi.
- Geçmiş fiyat verilerini inceleme.
- Günlük otomatik piyasa verisi güncelleme.

## Kullanılan Teknolojiler

**Backend:** Python, FastAPI

**Frontend:** React, Vite, JavaScript, CSS

**Veri Analizi:** Pandas, NumPy

**Makine Öğrenmesi:** Scikit-learn, XGBoost, PyTorch

**Veri Kaynağı:** Yahoo Finance (yfinance)

**Veritabanı:** SQLite

## Makine Öğrenmesi Modelleri

Projede beş farklı tahmin modeli kullanılmaktadır:

- Linear Regression
- Random Forest
- XGBoost
- LSTM
- Gradient Boosting

Modellerin tahmin performansları geçmiş piyasa verileri üzerinden değerlendirilir ve karşılaştırılır.

## Veri Kaynağı

Piyasa verileri Yahoo Finance üzerinden alınır. Veriler işlenerek analiz ve tahmin süreçlerinde kullanılır. Bazı altın ve gümüş türleri temel piyasa verilerinden hesaplanır.

## Kurulum

Projeyi indirin:

```bash
git clone https://github.com/KULLANICI_ADINIZ/ai-investment-advisor.git
cd ai-investment-advisor
```

Python sanal ortamını oluşturun ve bağımlılıkları yükleyin:

```bash
python -m venv venv
pip install -r backend/requirements.txt
```

Frontend bağımlılıklarını yükleyin:

```bash
cd frontend
npm install
npm run build
```

Backend'i başlatmak için:

```bash
cd ../backend
../venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000
```

Windows ortamında Python komutu:

```bash
..\venv\Scripts\python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

## Uyarı
Bu proje eğitim, araştırma ve finansal analiz amacıyla geliştirilmiştir. Üretilen tahminler yatırım tavsiyesi değildir ve gelecekteki piyasa hareketlerini garanti etmez.

## Geliştirici
Samet Arslan
AI Investment Advisor — Financial Data Meets Artificial Intelligence.
**AI Investment Advisor — Financial Data Meets Artificial Intelligence.**
