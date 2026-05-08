# Quick Start - New Model (Hybrid Regime)

**Model Version**: H1 Enhanced with Hybrid Regime Detection  
**Date**: 2026-04-19

---

## 🚀 Quick Start (3 Steps)

### 1. Verify Model
```bash
cd BotTrade
python -c "from algo_trading.ml.h1_enhanced_model import H1EnhancedModel; m = H1EnhancedModel(); print('OK' if m.load('h1_enhanced') else 'FAIL')"
```
Expected output: `OK`

### 2. Run Dry Run
```bash
python telegram_bot_okx.py
```
Bot sẽ chạy dry run mode (không trade thật).

### 3. Monitor & Enable Live
- Monitor 24-48 hours
- Verify signals make sense
- Uncomment `dry_run=False` để enable live trading

---

## 📊 What's New?

### Hybrid Regime Detection
- **30% HMM**: Sophisticated pattern recognition
- **70% Simple**: Actionable decisions
- **Result**: 223 trades/year với 85% win rate!

### Performance (Backtest 1 Year)
```
Trades:        223
Win Rate:      85.20%
Total Return:  +291.43%
Max Drawdown:  0.97%
Trades/Month:  14.9
```

---

## ⚙️ Config

Model tự động load config mới:
```python
{
    'use_hybrid_regime': True,
    'hmm_weight': 0.30,
    'simple_weight': 0.70,
    'min_trend_prob': 0.50,
    'min_confidence': 0.40,
    'min_mtf_score': 0.50,
}
```

---

## 🔧 Tuning (Optional)

### More Conservative (Ít trades, WR cao hơn)
```python
# Edit algo_trading/ml/models/h1_enhanced_config.pkl
'hmm_weight': 0.40,
'simple_weight': 0.60,
'min_confidence': 0.45,
```

### More Aggressive (Nhiều trades, WR thấp hơn)
```python
'hmm_weight': 0.20,
'simple_weight': 0.80,
'min_confidence': 0.35,
```

---

## 📚 Full Documentation

- `RETRAIN_SUCCESS_SUMMARY.md` - Tổng quan retrain
- `HYBRID_REGIME_UPGRADE.md` - Chi tiết hybrid detection
- `README.md` - General documentation

---

## ✅ Checklist

- [ ] Model verified (loads successfully)
- [ ] Dry run started
- [ ] Monitoring 24-48 hours
- [ ] Signals look reasonable
- [ ] Win rate tracking
- [ ] Ready for live trading

---

**That's it! Model đã sẵn sàng.** 🎉
