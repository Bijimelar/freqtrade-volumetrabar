# Panduan Singkat - Volume Trabar Freqtrade

## 🎯 Quick Start (Panduan Cepat)

### 1. Install Freqtrade
```powershell
git clone https://github.com/freqtrade/freqtrade.git
cd freqtrade
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e .
pip install pandas-ta
```

### 2. Copy Files
```powershell
# Dari folder Volume Freqtred
Copy-Item "VolumeTrabar.py" -Destination "freqtrade\user_data\strategies\"
Copy-Item "config.json" -Destination "freqtrade\"
```

### 3. Download Data
```powershell
cd freqtrade
freqtrade download-data --exchange binance --pairs BTC/USDT ETH/USDT --timeframes 5m 1m 15m 30m --days 30
```

### 4. Backtesting
```powershell
freqtrade backtesting --strategy VolumeTrabar --timeframe 5m --timerange 20240901-20241021
```

### 5. Dry Run (Simulasi)
```powershell
freqtrade trade --strategy VolumeTrabar --config config.json
```

## 📌 Command Cheat Sheet

```powershell
# Download data untuk semua pair di whitelist
freqtrade download-data --config config.json --timeframes 5m 1m 15m 30m --days 60

# Backtest dengan plot
freqtrade backtesting --strategy VolumeTrabar --timeframe 5m --timerange 20240901-

# Hyperopt - optimasi parameter (100 epochs)
freqtrade hyperopt --strategy VolumeTrabar --hyperopt-loss SharpeHyperOptLoss --epochs 100

# Plot hasil backtest
freqtrade plot-dataframe --strategy VolumeTrabar -p BTC/USDT

# Jalankan bot (dry run)
freqtrade trade --strategy VolumeTrabar --config config.json

# Lihat status bot
freqtrade trade --strategy VolumeTrabar --config config.json --db-url sqlite:///tradesv3.dryrun.sqlite
```

## ⚙️ Edit Config Penting

### config.json - Sebelum Live Trading:
1. Set `"dry_run": false`
2. Isi API key & secret exchange
3. Set `"stake_amount"` sesuai modal
4. Aktifkan telegram notifications

### Parameter Strategy yang Bisa Diubah:
- `buy_rank_threshold`: Threshold untuk BUY (-10 hingga -3)
- `sell_rank_threshold`: Threshold untuk SELL (3 hingga 10)
- `std_mult`: Multiplier standard deviation (1.5 hingga 3.0)

## 🔥 Tips

1. **Backtest dulu minimal 3-6 bulan** sebelum live
2. **Dry run minimal 1-2 minggu** untuk validasi
3. **Start dengan modal kecil** saat live pertama kali
4. **Monitor terus** di awal-awal live trading
5. **Gunakan stoploss** untuk manajemen risiko

## 📊 Interpretasi Rank

| Rank | Kondisi | Action |
|------|---------|--------|
| -8 hingga -10 | Extreme Oversold | Strong BUY |
| -4 hingga -7 | Oversold | BUY |
| -1 hingga -3 | Weak Oversold | Wait |
| 0 | Neutral | Hold |
| +1 hingga +3 | Weak Overbought | Wait |
| +4 hingga +7 | Overbought | SELL |
| +8 hingga +10 | Extreme Overbought | Strong SELL |

## ⚠️ PENTING!

- ✅ Selalu backtest dulu
- ✅ Gunakan dry run sebelum live
- ✅ Jangan invest lebih dari yang siap hilang
- ✅ Set stoploss untuk proteksi
- ⛔ Jangan langsung live trading dengan modal besar
