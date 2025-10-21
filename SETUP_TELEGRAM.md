# 🤖 Setup Telegram Notification untuk Freqtrade

## 📋 Langkah-Langkah Setup

### **Step 1: Buat Bot Telegram**

1. **Buka Telegram** di HP atau Desktop
2. **Cari @BotFather** di search
3. **Mulai chat** dengan BotFather
4. **Ketik**: `/newbot`
5. **Berikan nama bot**: Contoh `VolumeTrabar Trading Bot`
6. **Berikan username**: Contoh `volumetrabar_bot` (harus diakhiri dengan "bot")
7. **BotFather akan berikan TOKEN** seperti:
   ```
   123456789:ABCdefGHIjklMNOpqrsTUVwxyz
   ```
8. **SIMPAN TOKEN INI!** ⚠️ (kita butuh nanti)

---

### **Step 2: Dapatkan Chat ID**

1. **Buka bot Anda** yang baru dibuat (klik link dari BotFather)
2. **Ketik apa saja** ke bot, contoh: `/start` atau `Hello`
3. **Buka browser**, paste URL ini (ganti TOKEN dengan token Anda):
   ```
   https://api.telegram.org/bot<TOKEN>/getUpdates
   ```
   Contoh:
   ```
   https://api.telegram.org/bot123456789:ABCdefGHIjklMNOpqrsTUVwxyz/getUpdates
   ```
4. **Cari "chat":{"id":** di hasil JSON
   ```json
   "chat": {
     "id": 987654321,
     "first_name": "Your Name",
     ...
   }
   ```
5. **SIMPAN CHAT ID INI!** (contoh: `987654321`)

---

### **Step 3: Update config.json**

Buka file `C:\Users\waone\Desktop\freqtrade\config.json`

Cari bagian `"telegram"` dan ubah menjadi:

```json
"telegram": {
    "enabled": true,
    "token": "PASTE_TOKEN_BOT_ANDA_DISINI",
    "chat_id": "PASTE_CHAT_ID_ANDA_DISINI",
    "notification_settings": {
        "status": "on",
        "warning": "on",
        "startup": "on",
        "entry": "on",
        "entry_fill": "on",
        "entry_cancel": "on",
        "exit": {
            "roi": "on",
            "emergency_exit": "on",
            "force_exit": "on",
            "exit_signal": "on",
            "trailing_stop_loss": "on",
            "stop_loss": "on",
            "stoploss_on_exchange": "on",
            "custom_exit": "on"
        },
        "exit_cancel": "on",
        "exit_fill": "on",
        "protection_trigger": "on",
        "protection_trigger_global": "on"
    },
    "reload": true,
    "balance_dust_level": 0.01
}
```

**PENTING**: Ganti:
- `"PASTE_TOKEN_BOT_ANDA_DISINI"` → Token dari BotFather
- `"PASTE_CHAT_ID_ANDA_DISINI"` → Chat ID Anda

---

### **Step 4: Test Telegram Bot**

Setelah update config.json, restart bot:

```powershell
# Stop bot (Ctrl+C di terminal yang running)
# Lalu jalankan ulang:
cd C:\Users\waone\Desktop\freqtrade
.\.venv\Scripts\Activate.ps1
freqtrade trade --strategy VolumeTrabar_v3 --config config.json
```

Anda akan terima message di Telegram:

```
🤖 VolumeTrabar_v3
Dry run is enabled. All trades are simulated.

Exchange: binance
Stake per trade: unlimited USDT
Minimum ROI: 6%/5%/3%/1%
Trailing Stoploss: -0.04
Strategy: VolumeTrabar_v3
```

---

## 📱 **Notifikasi Yang Akan Anda Terima:**

### ✅ **Startup Notification**
- Bot started/stopped
- Configuration summary

### 📊 **Entry Signals**
```
🔔 ENTRY SIGNAL
BTC/USDT @ $63,500
Rank: -7 (Oversold)
Amount: 330 USDT
Stop Loss: $61,000 (-4%)
```

### 💰 **Trade Fills**
```
✅ BUY ORDER FILLED
BTC/USDT
Entry: $63,500
Amount: 0.0052 BTC
Total: 330 USDT
```

### 📈 **Exit Signals**
```
📤 EXIT SIGNAL
BTC/USDT @ $67,400
Reason: Sell Signal (Rank +6)
Profit: +6.14% (+20.26 USDT)
```

### 🛑 **Stop Loss Hits**
```
⛔ STOP LOSS
BTC/USDT @ $61,000
Loss: -4.0% (-13.20 USDT)
```

### ⚠️ **Warnings**
- Rate limit issues
- Connection problems
- Balance too low

---

## 🎯 **Telegram Commands**

Setelah bot running, Anda bisa control dari Telegram:

```
/start       - Mulai bot
/stop        - Stop bot
/status      - Cek status trades
/profit      - Lihat total profit
/balance     - Cek balance
/stats       - Trading statistics
/daily       - Daily profit report
/count       - Jumlah trades
/locks       - Show locked pairs
/whitelist   - Show pair whitelist
/help        - List semua commands
```

---

## ⚙️ **Customisasi Notifikasi**

Jika ingin **matikan notifikasi tertentu**, edit `notification_settings`:

```json
"entry": "off",           // Matikan notifikasi entry
"exit_fill": "off",       // Matikan notifikasi exit fill
"status": "silent",       // Silent mode (no sound)
```

Opsi: `"on"`, `"off"`, `"silent"`

---

## 🔒 **Keamanan Token**

⚠️ **PENTING:**
- **JANGAN SHARE** Token bot ke siapapun
- Token = full control atas bot Anda
- Jika bocor, gunakan `/revoke` di BotFather untuk dapat token baru
- **JANGAN COMMIT** config.json ke GitHub (ada token sensitif)

---

## 📊 **Contoh Conversation dengan Bot**

```
You: /status
Bot: 
📊 Status: Running
💼 Open Trades: 2
BTC/USDT: +3.2% (+10.56 USDT)
ETH/USDT: -1.5% (-4.95 USDT)

You: /profit
Bot:
💰 Total Profit
Today: +5.61 USDT (+0.56%)
This Week: +23.45 USDT (+2.35%)
This Month: +78.90 USDT (+7.89%)

You: /daily
Bot:
📅 Daily Profit Summary
21 Oct: +5.61 USDT (3 trades)
20 Oct: +12.34 USDT (5 trades)
19 Oct: -3.21 USDT (2 trades)
```

---

## 🚀 **Next Steps**

1. ✅ Buat bot di BotFather
2. ✅ Dapatkan Token & Chat ID
3. ✅ Update config.json
4. ✅ Restart Freqtrade bot
5. ✅ Test dengan `/status` di Telegram
6. 🎉 Enjoy real-time notifications!

---

**Created**: 21 Oktober 2025  
**Purpose**: Setup Telegram untuk VolumeTrabar_v3  
**Status**: Ready to implement! 📱
