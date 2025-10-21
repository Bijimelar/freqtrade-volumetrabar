# 📦 Panduan Instalasi Freqtrade untuk Windows

## ⚠️ Python Belum Terinstall

Sistem Anda belum memiliki Python. Ikuti langkah-langkah di bawah ini:

---

## 🐍 Langkah 1: Install Python

### Opsi A: Download dari Python.org (RECOMMENDED)

1. **Download Python 3.11.x**
   - Buka: https://www.python.org/downloads/
   - Klik tombol **"Download Python 3.11.x"** (versi terbaru)
   - Pilih installer untuk Windows (64-bit)

2. **Install Python**
   - Jalankan file installer yang sudah didownload
   - ⚠️ **PENTING**: Centang **"Add Python to PATH"** di bagian bawah
   - Pilih **"Install Now"**
   - Tunggu sampai selesai

3. **Verifikasi Instalasi**
   - Buka PowerShell baru (tutup yang lama)
   - Ketik: `python --version`
   - Harus muncul: `Python 3.11.x`

### Opsi B: Microsoft Store (Alternatif)

1. Buka **Microsoft Store**
2. Search **"Python 3.11"**
3. Klik **"Get"** atau **"Install"**
4. Tunggu sampai selesai
5. Verifikasi dengan `python --version` di PowerShell baru

---

## 📥 Langkah 2: Install Git (untuk Clone Repository)

### Opsi A: Download Git untuk Windows

1. **Download Git**
   - Buka: https://git-scm.com/download/win
   - Download installer (64-bit Git for Windows Setup)

2. **Install Git**
   - Jalankan installer
   - Gunakan pengaturan default (Next, Next, Next...)
   - Finish

3. **Verifikasi**
   - Buka PowerShell baru
   - Ketik: `git --version`
   - Harus muncul: `git version x.xx.x`

### Opsi B: Install via Winget (Windows Package Manager)

```powershell
winget install --id Git.Git -e --source winget
```

---

## 🚀 Langkah 3: Install Freqtrade

Setelah Python dan Git terinstall, jalankan perintah berikut **satu per satu** di PowerShell:

### 3.1 Clone Repository Freqtrade

```powershell
# Pindah ke folder Desktop
cd $env:USERPROFILE\Desktop

# Clone Freqtrade
git clone https://github.com/freqtrade/freqtrade.git

# Masuk ke folder Freqtrade
cd freqtrade
```

### 3.2 Buat Virtual Environment

```powershell
# Buat virtual environment
python -m venv .venv

# Aktifkan virtual environment
.\.venv\Scripts\Activate.ps1
```

**Note**: Jika muncul error tentang execution policy, jalankan ini dulu:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 3.3 Install Freqtrade

```powershell
# Upgrade pip terlebih dahulu
python -m pip install --upgrade pip

# Install Freqtrade dengan semua dependencies
pip install -e .

# Install library tambahan untuk strategy Volume Trabar
pip install pandas-ta
```

**⏱️ Proses ini bisa memakan waktu 5-15 menit tergantung koneksi internet**

### 3.4 Verifikasi Instalasi

```powershell
# Cek versi Freqtrade
freqtrade --version
```

Jika muncul versi Freqtrade (misal: `freqtrade 2024.x`), berarti instalasi **BERHASIL**! ✅

---

## 📋 Langkah 4: Setup Strategy Volume Trabar

```powershell
# Copy strategy file
Copy-Item "$env:USERPROFILE\Desktop\Volume Freqtred\VolumeTrabar.py" -Destination "user_data\strategies\"

# Copy config file
Copy-Item "$env:USERPROFILE\Desktop\Volume Freqtred\config.json" -Destination "."

# Verifikasi strategy sudah ada
freqtrade list-strategies
```

Harus muncul **"VolumeTrabar"** di list strategy.

---

## 📊 Langkah 5: Download Data untuk Backtesting

```powershell
# Download data 30 hari terakhir
freqtrade download-data --exchange binance --pairs BTC/USDT ETH/USDT BNB/USDT SOL/USDT --timeframes 5m 1m 15m 30m --days 30
```

---

## 🧪 Langkah 6: Test Backtest

```powershell
# Jalankan backtest
freqtrade backtesting --strategy VolumeTrabar --timeframe 5m --timerange 20240901-20241021
```

---

## 🎯 Langkah 7: Jalankan Dry Run (Mode Simulasi)

```powershell
# Jalankan bot dalam mode simulasi
freqtrade trade --strategy VolumeTrabar --config config.json
```

**Tekan Ctrl+C untuk menghentikan bot**

---

## 🔧 Troubleshooting

### Error: "execution policy"
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Error: "pip not found"
```powershell
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```

### Error: "TA-Lib not found"
TA-Lib biasanya sudah terinstall otomatis. Jika ada error:
```powershell
pip install TA-Lib
```

Jika masih error, download wheel file dari:
https://www.lfd.uci.edu/~gohlke/pythonlibs/#ta-lib

### Error: "module not found"
```powershell
# Pastikan virtual environment sudah aktif (ada (.venv) di prompt)
.\.venv\Scripts\Activate.ps1

# Install ulang dependencies
pip install -e .
pip install pandas-ta
```

---

## 📝 Command Quick Reference

```powershell
# Aktifkan virtual environment (setiap kali buka PowerShell baru)
cd $env:USERPROFILE\Desktop\freqtrade
.\.venv\Scripts\Activate.ps1

# List strategies
freqtrade list-strategies

# Download data
freqtrade download-data --config config.json --timeframes 5m 1m 15m 30m --days 30

# Backtest
freqtrade backtesting --strategy VolumeTrabar --timeframe 5m

# Dry run
freqtrade trade --strategy VolumeTrabar --config config.json

# Plot hasil backtest
freqtrade plot-dataframe --strategy VolumeTrabar -p BTC/USDT
```

---

## ✅ Checklist Instalasi

- [ ] Python 3.9+ terinstall
- [ ] Git terinstall
- [ ] Freqtrade repository di-clone
- [ ] Virtual environment dibuat dan diaktifkan
- [ ] Freqtrade terinstall (`freqtrade --version` berjalan)
- [ ] pandas-ta terinstall
- [ ] Strategy VolumeTrabar di-copy
- [ ] Config file di-copy
- [ ] Data historis di-download
- [ ] Backtest berhasil dijalankan

---

## 🆘 Butuh Bantuan?

Jika ada error atau masalah:
1. Screenshot error message
2. Catat command yang dijalankan
3. Cek log file di `logs/freqtrade.log`

---

## 🎉 Selamat!

Jika semua langkah di atas berhasil, Freqtrade sudah siap digunakan!

**Next Steps:**
1. ✅ Backtest dengan data lebih banyak (3-6 bulan)
2. ✅ Optimasi parameter dengan Hyperopt
3. ✅ Dry run minimal 1-2 minggu
4. ✅ Baru live trading dengan modal kecil

**Happy Trading! 🚀**
