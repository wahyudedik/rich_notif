# 📘 Trading Automation – Supertrend Scanner & Alert System

## 🚀 Overview

Project ini adalah **Trading Automation / Decision Support System** yang dibuat untuk mengatasi keterbatasan manusia dalam memantau **ratusan saham & ribuan crypto** secara manual.

Sistem **TIDAK melakukan auto-buy/sell**, melainkan:

* Mengambil data market otomatis
* Menghitung indikator (Supertrend, ATR, dll)
* Menyaring aset terbaik
* Mengirim **alert sinyal** ke user (Telegram / Email)

👉 **Manusia tetap mengambil keputusan**, sistem hanya bekerja sebagai **scanner & asisten analisis**.

---

## 🎯 Problem Statement

* Indikator seperti **Supertrend itu powerful** 
* Tapi **manusia tidak mungkin**:

  * Membuka satu-satu chart
  * Memantau banyak timeframe
  * Konsisten tanpa emosi

Solusi:

> **Kurangi beban manusia, perbanyak kerja sistem**

---

## 🧠 Konsep Utama

### BUKAN:

❌ Robot auto cuan  
❌ Trading bot judi  
❌ Janji profit  

### INI ADALAH:

✅ Automation scanning  
✅ Filtering sinyal  
✅ Alert system  
✅ Decision support tool  

---

## 🔄 System Flow

```
1. Ambil data harga (OHLC)
   ↓
2. Hitung indikator (Supertrend, ATR, dll)
   ↓
3. Filter aset sesuai rule
   ↓
4. Simpan sinyal ke database
   ↓
5. Kirim notifikasi ke user
   ↓
6. User melakukan analisis & eksekusi
```

---

## 🧱 Tech Stack

### 1️⃣ Backend (Core System)

* **Laravel 12**
* **PHP 8.2+**
* Laravel Scheduler (cron)
* Laravel Queue (background job)

---

### 2️⃣ Market Data Source

#### Crypto (fase awal)

* **Binance API**

  * OHLC (klines)
  * Volume
  * Gratis & stabil

#### Saham (fase lanjutan)

* IDX vendor (RTI / pihak ketiga)
* Yahoo Finance (opsional)

> Disarankan mulai dari **crypto dulu**.

---

### 3️⃣ Indicator Engine

* Custom Indicator Service (PHP)

  * Supertrend
  * ATR (Average True Range)
  * EMA (Exponential Moving Average)
  * RSI (opsional)

Kenapa custom?

* Kontrol penuh
* Mudah backtesting
* Mudah dikembangkan

---

### 4️⃣ Automation & Background Task

* Laravel Scheduler
* Queue Driver:

  * Redis (recommended)
  * Database (awal)

#### Contoh Job:

* `FetchMarketDataJob`
* `CalculateIndicatorJob`
* `DetectSignalJob`
* `SendAlertJob`

---

### 5️⃣ Database

* **MySQL / MariaDB**

#### Tabel utama:

* `assets` - Daftar aset yang di-scan
* `timeframes` - Timeframe yang digunakan (1m, 5m, 1h, dll)
* `ohlc_data` - Cache data OHLC
* `indicators` - Hasil perhitungan indikator
* `signals` - Sinyal yang terdeteksi
* `alerts` - Log notifikasi yang dikirim

> Struktur siap dikembangkan ke **multi-user / SaaS**

---

### 6️⃣ Notification System

* **Telegram Bot** ⭐ (utama)
* Email (SMTP)
* WhatsApp (fase lanjutan)

---

### 7️⃣ Frontend / Dashboard

* **Vue 3** + **Inertia.js**
* **Tailwind CSS**
* Chart:

  * TradingView Lightweight Chart
  * ApexCharts (opsional)

#### Fitur Dashboard:

* Active signals
* Signal history
* Filter timeframe
* Status trend
* Real-time updates

---

### 8️⃣ Infrastructure

* VPS Linux (Ubuntu 22.04+)
* Nginx
* PHP-FPM
* Redis
* Supervisor

Spesifikasi awal:

* 2 GB RAM
* 1 vCPU (cukup untuk scanning)

---

## 📐 Strategy Logic (Contoh)

```text
IF
  Supertrend berubah RED → GREEN
  AND volume > MA volume
  AND harga di atas EMA 50
THEN
  generate BUY signal
```

Rule bisa dikembangkan:

* Multi timeframe
* Multi indikator
* Custom strategy

---

## 🔐 Security & Stability

* API rate limiting
* Retry job jika gagal
* Error logging
* Fail-safe jika API down
* Queue monitoring
* Health checks

---

## 📦 Installation

### Prerequisites

* PHP 8.2+
* Composer
* Node.js 18+
* MySQL/MariaDB
* Redis (optional, untuk queue)

### Setup

1. **Clone repository**

```bash
git clone <repository-url>
cd rich_notif
```

2. **Install dependencies**

```bash
composer install
npm install
```

3. **Environment setup**

```bash
cp .env.example .env
php artisan key:generate
```

4. **Configure `.env`**

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=rich_notif
DB_USERNAME=your_username
DB_PASSWORD=your_password

QUEUE_CONNECTION=redis  # atau database untuk awal

# Binance API (optional, untuk rate limiting)
BINANCE_API_KEY=
BINANCE_API_SECRET=

# Telegram Bot
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=
```

5. **Run migrations**

```bash
php artisan migrate
```

6. **Build assets**

```bash
npm run build
```

7. **Start development server**

```bash
php artisan serve
npm run dev
```

### Queue Setup

Untuk production, setup queue worker:

```bash
php artisan queue:work --tries=3
```

Atau gunakan Supervisor untuk auto-restart.

---

## 🚀 Usage

### Manual Scan

```bash
php artisan market:scan
```

### Setup Scheduler

Tambahkan ke crontab:

```bash
* * * * * cd /path-to-project && php artisan schedule:run >> /dev/null 2>&1
```

---

## 📈 Advanced Feature (Future Plan)

* Backtesting engine
* Strategy builder UI
* Multi exchange support
* Multi indicator confirmation
* Subscription (SaaS)
* Role:

  * Free (delay signal)
  * Premium (real-time)

---

## 🧩 Filosofi Project

> "Manusia tidak diciptakan untuk memantau chart 24 jam.  
> Sistemlah yang seharusnya bekerja tanpa lelah."

Automation ini dibuat agar:

* Tidak capek
* Tidak emosi
* Tidak FOMO
* Tetap rasional

---

## 🏗️ Project Structure

```
app/
├── Services/
│   ├── MarketData/          # Market data services
│   ├── Indicators/          # Indicator calculators
│   └── Notifications/       # Notification services
├── Jobs/                    # Queue jobs
├── Models/                  # Eloquent models
└── Console/Commands/        # Artisan commands

database/
├── migrations/              # Database migrations
└── seeders/                 # Database seeders

resources/
├── js/
│   ├── components/          # Vue components
│   ├── pages/               # Inertia pages
│   └── routes/              # Frontend routes
└── css/                     # Stylesheets
```

---

## 🧪 Testing

```bash
php artisan test
```

---

## 📝 Development Roadmap

### Phase 1: Foundation ✅
- [x] Project setup
- [x] Database structure
- [ ] Models & relationships
- [ ] Binance API service

### Phase 2: Core Engine ⏳
- [ ] Supertrend calculator
- [ ] ATR calculator
- [ ] EMA calculator
- [ ] Indicator service

### Phase 3: Automation ⏳
- [ ] Fetch market data job
- [ ] Calculate indicators job
- [ ] Detect signals job
- [ ] Scheduler setup

### Phase 4: Notifications ⏳
- [ ] Telegram bot integration
- [ ] Alert service
- [ ] Email notifications

### Phase 5: Dashboard ⏳
- [ ] Signal list page
- [ ] Chart visualization
- [ ] Filter & search
- [ ] Real-time updates

---

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open-sourced software licensed under the [MIT license](LICENSE.md).

---

## ⚠️ Disclaimer

**PENTING**: Sistem ini adalah **tool bantu analisis**, bukan jaminan profit. Trading memiliki risiko. Gunakan dengan bijak dan selalu lakukan analisis sendiri sebelum mengambil keputusan trading.

---

## 📞 Support

Untuk pertanyaan atau dukungan, silakan buat issue di repository ini.

---

## 🏁 Status Project

* ✅ Konsep matang
* ✅ Tech stack siap
* ⏳ Implementasi tahap demi tahap

---

**Happy Trading! 📈**

