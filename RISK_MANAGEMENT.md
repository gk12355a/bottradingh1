# Risk Management & Quản Lý Vốn

## 📊 Tổng Quan Chiến Lược

Bot sử dụng chiến lược **Conservative Risk Management** với nhiều lớp bảo vệ:

### 1. Position Sizing (Quản Lý Kích Thước Lệnh)

**Default: 2% vốn mỗi lệnh**

```
Ví dụ với tài khoản 1000 USDT:
- Mỗi lệnh: 20 USDT (2%)
- Nếu thua 5 lệnh liên tiếp: -100 USDT (-10%)
- Nếu thắng 5 lệnh liên tiếp (avg +2%): +102 USDT (+10.2%)
```

**Dynamic Sizing theo Regime:**
- TRENDING regime: 100% size (2% vốn)
- VOLATILE regime: 50% size (1% vốn)
- RANGING regime: KHÔNG trade
- CALM regime: KHÔNG trade

### 2. Entry Filters (Bộ Lọc Vào Lệnh)

Bot CHỈ vào lệnh khi:

✅ **Regime Check**
- Regime = TRENDING (probability > 55%)
- Bỏ qua hoàn toàn RANGING/SIDEWAYS

✅ **Trend Strength**
- ADX > 22 (trend đủ mạnh)
- Không trade khi ADX thấp (thị trường không rõ hướng)

✅ **Multi-Timeframe Confirmation**
- H1 + H4 + D1 phải align cùng hướng
- MTF Score > 60%
- Ví dụ LONG: Cả 3 timeframes đều bullish

✅ **Model Confidence**
- Confidence > 45%
- Model phải "tự tin" về signal

✅ **Momentum Confirmation**
- LONG: 60%+ momentum indicators bullish
- SHORT: 60%+ momentum indicators bearish

**Kết quả:** Chỉ ~8-12 trades/tháng (rất selective!)

### 3. Exit Strategy (Chiến Lược Thoát Lệnh)

**Time-Based Exit:**
- Holding period: 8 giờ
- Tự động close sau 8h bất kể PnL
- Lý do: Tránh hold quá lâu, giảm risk

**Regime Change Exit:**
- Nếu regime chuyển từ TRENDING → RANGING/VOLATILE
- Bot có thể close sớm (optional)

**No Stop Loss:**
- Model không dùng SL cố định
- Dựa vào time-based exit
- Backtest cho thấy SL làm giảm performance

### 4. Risk Metrics (Chỉ Số Rủi Ro)

**Từ Backtest:**
```
Win Rate: 71.4%
Profit Factor: 8.24
Max Drawdown: 1.2%
Avg Win: +2.5%
Avg Loss: -0.8%
Risk/Reward: ~3:1
```

**Trong Thực Tế (Dự Kiến):**
```
Win Rate: 65-70% (thấp hơn backtest)
Profit Factor: 3-5 (thấp hơn backtest)
Max Drawdown: 3-5% (cao hơn backtest)
Avg Win: +2%
Avg Loss: -1%
```

## 💰 Quản Lý Vốn Theo Mức Độ

### Level 1: Conservative (Khuyến Nghị)

**Vốn Bot: 10-20% tổng vốn**
```
Tổng vốn: 10,000 USDT
Vốn cho bot: 2,000 USDT (20%)
Mỗi lệnh: 40 USDT (2% của 2,000)
Max risk: 200 USDT (10% của 2,000)
```

**Ưu điểm:**
- An toàn nhất
- Có thể test bot lâu dài
- Không ảnh hưởng nhiều nếu bot fail

**Nhược điểm:**
- Lợi nhuận tuyệt đối thấp
- Cần thời gian để thấy kết quả

### Level 2: Moderate

**Vốn Bot: 30-50% tổng vốn**
```
Tổng vốn: 10,000 USDT
Vốn cho bot: 5,000 USDT (50%)
Mỗi lệnh: 100 USDT (2% của 5,000)
Max risk: 500 USDT (10% của 5,000)
```

**Ưu điểm:**
- Cân bằng risk/reward
- Lợi nhuận đáng kể nếu bot tốt

**Nhược điểm:**
- Risk cao hơn
- Cần theo dõi sát

### Level 3: Aggressive (KHÔNG Khuyến Nghị)

**Vốn Bot: 70-100% tổng vốn**
```
Tổng vốn: 10,000 USDT
Vốn cho bot: 10,000 USDT (100%)
Mỗi lệnh: 200 USDT (2% của 10,000)
Max risk: 1,000 USDT (10% của 10,000)
```

**Ưu điểm:**
- Lợi nhuận tối đa nếu bot tốt

**Nhược điểm:**
- ⚠️ RỦI RO CỰC CAO
- Có thể mất nhiều nếu bot fail
- Không có backup plan

## 📈 Kịch Bản Thực Tế

### Scenario 1: Tháng Tốt (Win Rate 70%)

```
Vốn: 1,000 USDT
Position size: 2% = 20 USDT
Số trades: 10

Kết quả:
- 7 wins × 2% = +14%
- 3 losses × -1% = -3%
- Net: +11%
- Vốn cuối: 1,110 USDT
```

### Scenario 2: Tháng Xấu (Win Rate 40%)

```
Vốn: 1,000 USDT
Position size: 2% = 20 USDT
Số trades: 10

Kết quả:
- 4 wins × 2% = +8%
- 6 losses × -1% = -6%
- Net: +2%
- Vốn cuối: 1,020 USDT
```

Nhờ Profit Factor cao (3-5), ngay cả tháng xấu vẫn có thể profitable!

### Scenario 3: Losing Streak (5 Lệnh Thua Liên Tiếp)

```
Vốn ban đầu: 1,000 USDT
Position size: 2%

Lệnh 1: -1% → 990 USDT
Lệnh 2: -1% → 980 USDT
Lệnh 3: -1% → 970 USDT
Lệnh 4: -1% → 960 USDT
Lệnh 5: -1% → 950 USDT

Drawdown: -5%
```

**Cách Xử Lý:**
- KHÔNG tăng position size để "gỡ"
- KHÔNG panic và tắt bot
- Kiểm tra logs xem có vấn đề gì
- Nếu > 10 lệnh thua liên tiếp → Dừng bot, review

## 🛡️ Circuit Breakers (Bảo Vệ Tự Động)

Bot có thể thêm các circuit breakers:

### 1. Daily Loss Limit
```python
MAX_DAILY_LOSS = 5%  # Dừng bot nếu loss > 5%/ngày
```

### 2. Max Drawdown Limit
```python
MAX_DRAWDOWN = 10%  # Dừng bot nếu drawdown > 10%
```

### 3. Consecutive Losses
```python
MAX_CONSECUTIVE_LOSSES = 5  # Dừng bot nếu 5 lệnh thua liên tiếp
```

### 4. Win Rate Monitor
```python
MIN_WIN_RATE = 50%  # Cảnh báo nếu WR < 50% sau 20 trades
```

## 📊 Monitoring Checklist

### Hàng Ngày
- [ ] Kiểm tra balance
- [ ] Xem có lệnh đang mở không
- [ ] Đọc Telegram notifications
- [ ] Check logs có lỗi không

### Hàng Tuần
- [ ] Tính Win Rate tuần
- [ ] Tính Profit Factor tuần
- [ ] So sánh với backtest
- [ ] Review các lệnh thua

### Hàng Tháng
- [ ] Tính performance tháng
- [ ] So sánh với kỳ vọng (10%)
- [ ] Quyết định tiếp tục hay dừng
- [ ] Backup logs và data

## 🚨 Khi Nào Dừng Bot?

**Dừng NGAY nếu:**
- ❌ Drawdown > 15%
- ❌ Win Rate < 40% sau 30+ trades
- ❌ Profit Factor < 1.0 (thua nhiều hơn thắng)
- ❌ Có lỗi kỹ thuật lặp lại
- ❌ Thị trường thay đổi cấu trúc (crash, pump mạnh)

**Cân nhắc dừng nếu:**
- ⚠️ Drawdown 10-15%
- ⚠️ Win Rate 40-50% sau 20+ trades
- ⚠️ 3 tuần liên tiếp âm
- ⚠️ Performance kém hơn backtest nhiều

**Tiếp tục nếu:**
- ✅ Win Rate > 60%
- ✅ Profit Factor > 2.0
- ✅ Drawdown < 5%
- ✅ Performance gần với backtest

## 💡 Best Practices

### 1. Start Small
```
Tuần 1-2: Position size 0.5% (test)
Tuần 3-4: Position size 1% (nếu tốt)
Tháng 2+: Position size 2% (nếu rất tốt)
```

### 2. Diversify
```
Không all-in vào 1 bot
Không all-in vào 1 coin
Không all-in vào crypto
```

### 3. Compound Carefully
```
Rút lợi nhuận định kỳ
Không để 100% lợi nhuận trong bot
Ví dụ: Rút 50% lợi nhuận mỗi tháng
```

### 4. Keep Records
```
Lưu logs
Lưu screenshots
Lưu performance metrics
Để review và học hỏi
```

### 5. Stay Disciplined
```
Không can thiệp thủ công
Không tắt bot vì 1-2 lệnh thua
Không tăng size khi thắng liên tiếp
Không giảm size khi thua liên tiếp
```

## 📞 Emergency Plan

**Nếu Bot Có Vấn Đề:**

1. **Dừng bot ngay** (Ctrl+C hoặc /trade để tắt)
2. **Close tất cả positions thủ công** trên OKX
3. **Backup logs** (`telegram_bot.log`)
4. **Review logs** để tìm nguyên nhân
5. **Không restart** cho đến khi fix xong

**Nếu Mất Kết Nối:**

1. Bot sẽ tự động retry
2. Nếu > 5 phút không reconnect → Check internet
3. Nếu > 30 phút → Restart bot
4. Nếu vẫn lỗi → Check OKX API status

**Nếu Telegram Không Hoạt Động:**

1. Bot vẫn trade bình thường
2. Check logs file thay vì Telegram
3. Fix Telegram sau, không ảnh hưởng trading

---

## 🎯 Tóm Tắt

**Khuyến Nghị Cho Người Mới:**
- Vốn bot: 10-20% tổng vốn
- Position size: 2%
- Start với dry run 1-2 tuần
- Sau đó live với vốn nhỏ
- Tăng dần nếu kết quả tốt

**Expected Performance:**
- Monthly return: 8-12%
- Max drawdown: 3-5%
- Win rate: 65-70%
- Trades/month: 8-12

**Remember:**
> "Risk management is more important than strategy"
> "Protect your capital first, profit second"
> "The best trade is the one you don't take"

---

**Bạn đã sẵn sàng? Hãy bắt đầu với dry run!** 🚀
