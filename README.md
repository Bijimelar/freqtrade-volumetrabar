# Volume Trabar.id - Freqtrade Strategy

Strategy Freqtrade yang mengimplementasikan indikator **Volume Trabar.id** dari TradingView dengan multi-timeframe analysis.

## 📋 Deskripsi

Strategy ini menggunakan multiple Bollinger Bands dengan periode yang berbeda untuk mendeteksi kondisi oversold/overbought pada market. Strategy menghitung "rank" yang menunjukkan kekuatan signal:

- **Rank Negatif** (-1 hingga -8): Kondisi oversold → Signal BUY
- **Rank Positif** (+1 hingga +8): Kondisi overbought → Signal SELL
- **Multi-Timeframe Ready Signal**: Konfirmasi dari multiple timeframes (1m, 15m, 30m)

## 🚀 Instalasi

### 1. Install Freqtrade

```powershell
# Clone repository Freqtrade
git clone https://github.com/freqtrade/freqtrade.git
cd freqtrade

# Setup virtual environment (Windows)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install Freqtrade
pip install -e .
```

### 2. Setup Strategy

```powershell
# Copy file strategy ke folder user_data/strategies
Copy-Item "VolumeTrabar.py" -Destination "user_data\strategies\"

# Copy config file
Copy-Item "config.json" -Destination "."
```

### 3. Install Dependencies Tambahan

```powershell
pip install pandas-ta
```

## ⚙️ Konfigurasi

Edit file `config.json` untuk menyesuaikan dengan kebutuhan Anda:

### Exchange Setup

```json
"exchange": {
    "name": "binance",
    "key": "YOUR_API_KEY",
    "secret": "YOUR_API_SECRET",
    ...
}
```

### Pair Whitelist

Edit daftar pair yang ingin ditrade:

```json
"pair_whitelist": [
    "BTC/USDT",
    "ETH/USDT",
    "BNB/USDT",
    "SOL/USDT",
    "XRP/USDT"
]
```

### Telegram Notifications (Opsional)

```json
"telegram": {
    "enabled": true,
    "token": "YOUR_BOT_TOKEN",
    "chat_id": "YOUR_CHAT_ID"
}
```

## 🎯 Parameter Strategy

Strategy memiliki beberapa parameter yang bisa dioptimasi:

| Parameter | Default | Keterangan |
|-----------|---------|------------|
| `len1` | 14 | Periode Bollinger Band #1 (paling pendek) |
| `len2` | 42 | Periode Bollinger Band #2 |
| `len3` | 168 | Periode Bollinger Band #3 |
| `len4` | 336 | Periode Bollinger Band #4 |
| `std_mult` | 2.0 | Multiplier untuk standard deviation |
| `ma_type` | "SMA" | Tipe Moving Average (SMA/EMA) |
| `buy_rank_threshold` | -4 | Threshold rank untuk BUY signal |
| `sell_rank_threshold` | 4 | Threshold rank untuk SELL signal |
| `ready_threshold` | 5 | Threshold untuk MTF Ready signal |

## 📊 Cara Menggunakan

### 1. Backtesting

Test strategy dengan data historis:

```powershell
freqtrade backtesting --strategy VolumeTrabar --timeframe 5m --timerange 20240101-20241021
```

### 2. Hyperopt (Optimasi Parameter)

Optimasi parameter strategy:

```powershell
freqtrade hyperopt --strategy VolumeTrabar --hyperopt-loss SharpeHyperOptLoss --timeframe 5m --timerange 20240101-20241021 --epochs 100
```

### 3. Dry Run

Jalankan bot dalam mode simulasi (tidak melakukan transaksi real):

```powershell
freqtrade trade --strategy VolumeTrabar --config config.json
```

**Note**: Pastikan `"dry_run": true` di config.json

### 4. Live Trading

⚠️ **PERINGATAN**: Hanya gunakan setelah yakin dengan hasil backtesting dan dry run!

```powershell
# Set dry_run ke false di config.json
# Pastikan API key dan secret sudah diisi

freqtrade trade --strategy VolumeTrabar --config config.json
```

## 📈 Download Data

Sebelum backtesting, download data historis:

```powershell
# Download data untuk 30 hari terakhir
freqtrade download-data --exchange binance --pairs BTC/USDT ETH/USDT BNB/USDT --timeframes 5m 1m 15m 30m --days 30

# Atau download semua pair dari whitelist
freqtrade download-data --config config.json --timeframes 5m 1m 15m 30m --days 30
```

## 🔍 Plot Results

Visualisasi hasil backtesting:

```powershell
freqtrade plot-dataframe --strategy VolumeTrabar --timeframe 5m --timerange 20240101-20241021 -p BTC/USDT
```

## 📊 Logika Trading

### Entry (BUY) Signal

Bot akan melakukan BUY ketika:
1. Rank ≤ threshold buy (default: -4) → Market oversold
2. Volume > 0
3. (Opsional) MTF Ready Buy = True ATAU Rank sangat rendah

### Exit (SELL) Signal

Bot akan melakukan SELL ketika:
1. Rank ≥ threshold sell (default: 4) → Market overbought
2. (Opsional) MTF Ready Sell = True ATAU Rank sangat tinggi

### Risk Management

- **Stoploss**: -10% (default)
- **Trailing Stop**: Aktif dengan offset 2.5%
- **ROI**: Target profit bertahap (10% → 5% → 3% → 1%)

## 🛠️ Troubleshooting

### Error: "Module not found: pandas_ta"

```powershell
pip install pandas-ta
```

### Error: "Not enough data"

Pastikan Anda sudah download data historis yang cukup:

```powershell
freqtrade download-data --config config.json --timeframes 5m 1m 15m 30m --days 60
```

### Bot tidak melakukan trade

1. Cek apakah `"dry_run": true` di config
2. Pastikan pair ada di whitelist
3. Cek log untuk melihat mengapa signal tidak terpicu

## 📝 Notes

- Strategy ini menggunakan **startup_candle_count: 5000**, artinya membutuhkan minimal 5000 candle sebelum menghasilkan signal yang valid
- Timeframe default adalah **5 menit**
- Multi-timeframe analysis menggunakan **1m, 15m, dan 30m** untuk konfirmasi
- Disarankan untuk melakukan backtesting minimal 3-6 bulan sebelum live trading

## ⚠️ Disclaimer

Trading cryptocurrency memiliki risiko tinggi. Strategy ini disediakan untuk tujuan edukasi. Selalu lakukan backtesting dan dry run terlebih dahulu sebelum menggunakan uang real. Penulis tidak bertanggung jawab atas kerugian yang mungkin terjadi.

## 📚 Referensi

- [Freqtrade Documentation](https://www.freqtrade.io/)
- [Freqtrade Strategy Customization](https://www.freqtrade.io/en/stable/strategy-customization/)
- [TradingView - Volume Trabar.id](https://www.tradingview.com/)

## 📧 Support

Jika ada pertanyaan atau issue, silakan buka issue di repository ini atau hubungi developer.

---

**Happy Trading! 🚀📈**
