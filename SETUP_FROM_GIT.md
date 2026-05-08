# 🚀 Hướng Dẫn Setup Từ Git

## 📥 Clone Repository

```bash
git clone https://github.com/tad0910/BotTrade.git
cd BotTrade
```

## 🔧 Cài Đặt Dependencies

```bash
# Tạo virtual environment (khuyến nghị)
python -m venv .venv

# Activate
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# Cài đặt packages
pip install -r requirements.txt
```

## ⚙️ Cấu Hình

### 1. Tạo File .env

```bash
# Copy file mẫu
cp .env.example .env

# Chỉnh sửa (Windows)
notepad .env

# Hoặc (Linux/Mac)
nano .env
```

### 2. Điền Thông Tin

```bash
# OKX API (Tạo mới tại https://www.okx.com)
OKX_API_KEY=your_new_api_key
OKX_API_SECRET=your_new_secret
OKX_PASSPHRASE=your_new_passphrase

# Telegram Bot (Tạo với @BotFather)
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

# Trading Config
SYMBOL=BTC-USDT
INTERVAL=1H
USE_SIMULATED_TRADING=true
AUTO_TRADING=false

# Risk Management
RISK_PER_TRADE=0.02
SL_PCT=0.015
TP_PCT=0.03
```

## 🧪 Test

```bash
# Test OKX connection và trading logic
python test_trading_complete.py
```

Kết quả mong đợi:
```
✅ OKX Client: OK
✅ Trading Bot: OK
✅ Risk Management: OK
🎉 BOT ĐÃ SẴN SÀNG!
```

## 🤖 Chạy Bot

### Option 1: Telegram Bot (Khuyến nghị)

```bash
python telegram_bot_okx.py
```

Sau đó:
1. Mở Telegram
2. Tìm bot của bạn
3. Gửi `/start`

### Option 2: Standalone Bot

```bash
python trading_bot_complete.py
```

## 📊 Telegram Commands

```
/start    - Khởi động bot
/status   - Xem trạng thái (có SL/TP)
/balance  - Xem số dư
/position - Xem vị thế (có SL/TP distance)
/signals  - Xem signals
/trade    - Bật/tắt auto trading
/help     - Hướng dẫn
```

## 🔒 Bảo Mật

### ⚠️ QUAN TRỌNG:

1. **KHÔNG BAO GIỜ** commit file `.env` vào Git
2. **LUÔN LUÔN** dùng Demo mode khi test: `USE_SIMULATED_TRADING=true`
3. **TẠO MỚI** API keys (không dùng keys cũ)
4. **KHÔNG BẬT** quyền Withdraw cho API key
5. **TEST KỸ** với Paper/Demo ít nhất 2 tuần trước khi Live

### Tạo OKX API Key:

1. Đăng nhập https://www.okx.com
2. Chuyển sang **Demo Trading**
3. Vào **API Management**
4. **Create API Key**
5. Quyền: ✅ Read, ✅ Trade, ❌ Withdraw
6. Lưu lại: API Key, Secret, Passphrase

### Tạo Telegram Bot:

1. Mở Telegram, tìm **@BotFather**
2. Gửi `/newbot`
3. Làm theo hướng dẫn
4. Lưu Bot Token
5. Lấy Chat ID:
   - Gửi tin nhắn cho bot
   - Truy cập: `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
   - Tìm `"chat":{"id":123456789}`

## 📁 Cấu Trúc Project

```
BotTrade/
├── algo_trading/              # Core trading modules
│   ├── ml/                    # ML models (H1 Enhanced)
│   ├── live/                  # Live trading modules
│   ├── indicators/            # Technical indicators
│   └── ...
├── okx_client_simple.py       # OKX API client
├── telegram_bot_okx.py        # Telegram bot với trading
├── trading_bot_complete.py    # Standalone bot
├── test_trading_complete.py   # Test script
├── .env.example               # Config template
├── .gitignore                 # Git ignore rules
├── requirements.txt           # Python dependencies
├── README_COMPLETE.md         # Hướng dẫn đầy đủ
└── INTEGRATION_COMPLETE.md    # Tổng kết tích hợp
```

## 🎯 Workflow

### 1. Test Paper Mode (1-2 ngày)

```bash
# .env
AUTO_TRADING=false
USE_SIMULATED_TRADING=true

# Chạy bot
python telegram_bot_okx.py

# Quan sát signals, không vào lệnh thật
```

### 2. Test Demo Mode (1-2 tuần)

```bash
# .env
AUTO_TRADING=true
USE_SIMULATED_TRADING=true

# Chạy bot
python telegram_bot_okx.py

# Bot sẽ tự động trade với tiền ảo
# Theo dõi performance
```

### 3. Live Mode (Sau khi OK)

```bash
# .env
AUTO_TRADING=true
USE_SIMULATED_TRADING=false

# ⚠️ CHỈ SAU KHI:
# - Test kỹ ít nhất 2 tuần
# - Win rate > 50%
# - Hiểu rõ cách bot hoạt động
# - Bắt đầu với số tiền nhỏ
```

## 🆘 Troubleshooting

### Lỗi: "Module not found"
```bash
pip install -r requirements.txt
```

### Lỗi: "API key invalid"
```bash
# Kiểm tra .env file
# Tạo API key mới
# Đảm bảo không có khoảng trắng thừa
```

### Lỗi: "Position size <= 0"
```bash
# Tăng RISK_PER_TRADE
# Hoặc giảm SL_PCT
# Hoặc tăng balance
```

### Bot không vào lệnh
```bash
# Kiểm tra AUTO_TRADING=true
# Kiểm tra signals có khác 0 không
# Kiểm tra cooldown
# Xem log file: telegram_bot_okx.log
```

## 📚 Tài Liệu

- `README_COMPLETE.md` - Hướng dẫn đầy đủ
- `INTEGRATION_COMPLETE.md` - Chi tiết tích hợp
- `RISK_MANAGEMENT.md` - Quản lý rủi ro
- `TELEGRAM_SETUP.md` - Setup Telegram

## 📞 Hỗ Trợ

Nếu gặp vấn đề:
1. Đọc lại tài liệu
2. Kiểm tra log files
3. Test lại từ đầu
4. Đảm bảo .env đúng format

## ⚖️ Disclaimer

- Bot trading có rủi ro cao
- Có thể mất toàn bộ vốn
- Không đảm bảo lợi nhuận
- Tự chịu trách nhiệm về quyết định
- Đây không phải lời khuyên tài chính

---

**Repository:** https://github.com/tad0910/BotTrade.git
**Version:** 1.0.0 (2026-04-10)
**Status:** ✅ Production Ready
