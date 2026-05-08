# 🔢 KIẾN TRÚC TOÁN HỌC TRONG BOT TRADING

## 📋 TỔNG QUAN

Bot sử dụng nhiều kiến trúc toán học tiên tiến:

1. **Hidden Markov Model (HMM)** - Regime Detection
2. **Gradient Boosting (XGBoost)** - Classification
3. **Exponential Moving Average (EMA)** - Trend Smoothing
4. **Bollinger Bands** - Volatility Measurement
5. **Kelly Criterion** - Position Sizing
6. **HMAC-SHA256** - API Authentication
7. **Forward-Backward Algorithm** - HMM Inference
8. **Softmax** - Probability Normalization

---

## 1️⃣ HIDDEN MARKOV MODEL (HMM)

### 🎯 Mục Đích
Phát hiện "hidden states" (regimes) của thị trường từ observations (indicators).

### 📐 Kiến Trúc Toán Học

**Model Definition:**
```
States (Hidden): S = {s₁, s₂, s₃, s₄}
    s₁ = TRENDING
    s₂ = RANGING
    s₃ = VOLATILE
    s₄ = CALM

Observations: O = {o₁, o₂, ..., oₜ}
    oₜ = [RSI, MACD, BB_width, ATR, Volume]ₜ

Parameters:
    π = Initial state distribution
    A = Transition matrix (4×4)
    B = Emission probabilities (Gaussian)
```

**Transition Matrix A:**
```
A[i,j] = P(sₜ₊₁ = j | sₜ = i)

Example:
        TREND  RANGE  VOLAT  CALM
TREND  [ 0.70   0.15   0.10   0.05 ]
RANGE  [ 0.20   0.60   0.15   0.05 ]
VOLAT  [ 0.25   0.20   0.50   0.05 ]
CALM   [ 0.15   0.20   0.10   0.55 ]

Constraints:
- Σⱼ A[i,j] = 1 (row sums to 1)
- A[i,j] ≥ 0 (non-negative)
```

**Emission Probabilities B:**
```
B(oₜ | sᵢ) = N(oₜ; μᵢ, Σᵢ)

Gaussian distribution:
    N(x; μ, Σ) = (2π)^(-k/2) |Σ|^(-1/2) exp(-½(x-μ)ᵀΣ⁻¹(x-μ))

Where:
    μᵢ = Mean vector of indicators in state i
    Σᵢ = Covariance matrix (diagonal)
    k = Number of features (5)
```

**Example:**
```
State: TRENDING
μ_TRENDING = [65, 0.05, 0.02, 0.015, 1.2]
             [RSI, MACD, BB_w, ATR, Vol]

Σ_TRENDING = diag([100, 0.01, 0.001, 0.0001, 0.5])
             (diagonal covariance)

If observation = [65, 0.05, 0.02, 0.015, 1.2]:
    → High probability for TRENDING state
```

---

### 🔄 Forward-Backward Algorithm

**Forward Algorithm (α):**
```
Purpose: P(o₁, o₂, ..., oₜ, sₜ = i)

Initialization:
    α₁(i) = πᵢ · B(o₁ | sᵢ)

Recursion:
    αₜ(j) = B(oₜ | sⱼ) · Σᵢ αₜ₋₁(i) · A[i,j]

Interpretation:
    α₃(TRENDING) = P(observations 1-3, state₃ = TRENDING)
```

**Backward Algorithm (β):**
```
Purpose: P(oₜ₊₁, ..., oₜ | sₜ = i)

Initialization:
    βₜ(i) = 1

Recursion:
    βₜ(i) = Σⱼ A[i,j] · B(oₜ₊₁ | sⱼ) · βₜ₊₁(j)

Interpretation:
    β₃(TRENDING) = P(future observations | state₃ = TRENDING)
```

**Posterior Probability (γ):**
```
γₜ(i) = P(sₜ = i | o₁, ..., oₜ)
      = αₜ(i) · βₜ(i) / P(o₁, ..., oₜ)

Where:
    P(o₁, ..., oₜ) = Σᵢ αₜ(i) · βₜ(i)

Example:
    γ₃(TRENDING) = 0.75
    γ₃(RANGING) = 0.15
    γ₃(VOLATILE) = 0.05
    γ₃(CALM) = 0.05
    
    → Current state is TRENDING with 75% probability
```

---

### 📊 Baum-Welch Algorithm (Training)

**Expectation Step:**
```
ξₜ(i,j) = P(sₜ = i, sₜ₊₁ = j | O)
        = αₜ(i) · A[i,j] · B(oₜ₊₁ | sⱼ) · βₜ₊₁(j) / P(O)

γₜ(i) = Σⱼ ξₜ(i,j)
```

**Maximization Step:**
```
Update π:
    πᵢ = γ₁(i)

Update A:
    A[i,j] = Σₜ ξₜ(i,j) / Σₜ γₜ(i)

Update μ:
    μᵢ = Σₜ γₜ(i) · oₜ / Σₜ γₜ(i)

Update Σ:
    Σᵢ = Σₜ γₜ(i) · (oₜ - μᵢ)(oₜ - μᵢ)ᵀ / Σₜ γₜ(i)
```

---

## 2️⃣ GRADIENT BOOSTING (XGBOOST)

### 🎯 Mục Đích
Classification: Predict LONG/SHORT/HOLD từ features.

### 📐 Kiến Trúc Toán Học

**Objective Function:**
```
L(θ) = Σᵢ l(yᵢ, ŷᵢ) + Σₖ Ω(fₖ)

Where:
    l = Loss function (cross-entropy for classification)
    Ω = Regularization term
    fₖ = k-th tree
    θ = All tree parameters
```

**Loss Function (Multi-class):**
```
l(y, ŷ) = -Σⱼ yⱼ · log(pⱼ)

Where:
    yⱼ = 1 if class j, 0 otherwise
    pⱼ = Softmax probability for class j
    
Softmax:
    pⱼ = exp(ŷⱼ) / Σₖ exp(ŷₖ)
```

**Regularization:**
```
Ω(f) = γT + ½λ Σⱼ wⱼ²

Where:
    T = Number of leaves
    wⱼ = Weight of leaf j
    γ = Complexity penalty
    λ = L2 regularization
```

**Gradient Boosting:**
```
Additive Model:
    ŷᵢ⁽ᵗ⁾ = ŷᵢ⁽ᵗ⁻¹⁾ + ε · fₜ(xᵢ)

Where:
    ŷᵢ⁽ᵗ⁾ = Prediction at iteration t
    fₜ = New tree at iteration t
    ε = Learning rate (0.05)

Gradient:
    gᵢ = ∂l(yᵢ, ŷᵢ⁽ᵗ⁻¹⁾) / ∂ŷᵢ⁽ᵗ⁻¹⁾
    
Hessian:
    hᵢ = ∂²l(yᵢ, ŷᵢ⁽ᵗ⁻¹⁾) / ∂ŷᵢ⁽ᵗ⁻¹⁾²
```

**Tree Split:**
```
Gain = ½ [ (Σᵢ∈Iₗ gᵢ)² / (Σᵢ∈Iₗ hᵢ + λ) + 
            (Σᵢ∈Iᵣ gᵢ)² / (Σᵢ∈Iᵣ hᵢ + λ) - 
            (Σᵢ∈I gᵢ)² / (Σᵢ∈I hᵢ + λ) ] - γ

Where:
    Iₗ = Left child samples
    Iᵣ = Right child samples
    I = Parent samples
    
Choose split that maximizes Gain
```

**Leaf Weight:**
```
wⱼ = -Σᵢ∈Iⱼ gᵢ / (Σᵢ∈Iⱼ hᵢ + λ)

Where:
    Iⱼ = Samples in leaf j
```

---

### 📊 Example Calculation

**Input:**
```
Features: x = [adx=28, mom_24=0.025, rsi_norm=0.3, ...]
True label: y = LONG (1)
```

**Tree 1:**
```
if adx > 25:
    if mom_24 > 0.02:
        leaf_weight = 0.8  → LONG
    else:
        leaf_weight = -0.3 → SHORT
else:
    leaf_weight = 0.0  → HOLD
```

**Prediction:**
```
ŷ⁽¹⁾ = 0 + 0.05 × 0.8 = 0.04

After 200 trees:
ŷ⁽²⁰⁰⁾ = [0.2, 1.5, -0.3]  (logits for HOLD, LONG, SHORT)

Softmax:
    p_HOLD = exp(0.2) / (exp(0.2) + exp(1.5) + exp(-0.3)) = 0.20
    p_LONG = exp(1.5) / (...) = 0.75
    p_SHORT = exp(-0.3) / (...) = 0.05
    
Prediction: LONG (75% confidence)
```

---

## 3️⃣ EXPONENTIAL MOVING AVERAGE (EMA)

### 📐 Công Thức

**Recursive Formula:**
```
EMAₜ = α · Pₜ + (1 - α) · EMAₜ₋₁

Where:
    α = 2 / (N + 1)  (smoothing factor)
    N = Period (e.g., 9, 21, 50)
    Pₜ = Current price
```

**Expanded Form:**
```
EMAₜ = α · Σᵢ₌₀^∞ (1-α)ⁱ · Pₜ₋ᵢ

Weights decay exponentially:
    t=0: α = 0.182 (for N=9)
    t=1: α(1-α) = 0.149
    t=2: α(1-α)² = 0.122
    ...
```

**Example (EMA 9):**
```
α = 2/(9+1) = 0.2

Prices: [100, 102, 101, 103, 105]

EMA₁ = 100 (initialization)
EMA₂ = 0.2×102 + 0.8×100 = 100.4
EMA₃ = 0.2×101 + 0.8×100.4 = 100.52
EMA₄ = 0.2×103 + 0.8×100.52 = 101.02
EMA₅ = 0.2×105 + 0.8×101.02 = 101.82
```

---

## 4️⃣ BOLLINGER BANDS

### 📐 Công Thức

**Middle Band:**
```
BB_mid = SMA(P, N)
       = (Σᵢ₌₀^(N-1) Pₜ₋ᵢ) / N
```

**Standard Deviation:**
```
σ = √[ Σᵢ₌₀^(N-1) (Pₜ₋ᵢ - BB_mid)² / N ]
```

**Upper/Lower Bands:**
```
BB_upper = BB_mid + k·σ
BB_lower = BB_mid - k·σ

Where:
    k = 2 (standard)
```

**BB Position:**
```
BB_pos = (P - BB_mid) / (2·σ)

Range: [-1, +1]
    +1 = At upper band (overbought)
    0 = At middle band (neutral)
    -1 = At lower band (oversold)
```

**BB Width (Volatility):**
```
BB_width = (BB_upper - BB_lower) / BB_mid
         = 4·σ / BB_mid

High BB_width → High volatility
Low BB_width → Low volatility (squeeze)
```

---

## 5️⃣ KELLY CRITERION (Position Sizing)

### 📐 Công Thức

**Original Kelly:**
```
f* = (p·b - q) / b

Where:
    f* = Optimal fraction of capital
    p = Win probability
    q = 1 - p (loss probability)
    b = Win/loss ratio
```

**Modified Kelly (Fractional):**
```
f = k · f*

Where:
    k = 0.25 to 0.5 (conservative)
```

**Bot Implementation:**
```
Position Size = (Balance × Risk%) / SL_distance

Example:
    Balance = 100,000 USDT
    Risk% = 2% (conservative Kelly)
    SL_distance = 1.5% = $1,050
    
    Position = (100,000 × 0.02) / 1,050
             = 2,000 / 1,050
             = 1.90 BTC
             = 190 contracts
             
    Apply max limit: min(190, 10) = 10 contracts
```

**Why 2% Risk?**
```
Kelly with:
    Win rate = 71.4%
    Win/Loss = 2.0 (TP=3%, SL=1.5%)
    
    f* = (0.714×2 - 0.286) / 2
       = 0.571 (57% of capital!)
       
    Fractional Kelly (k=0.25):
    f = 0.25 × 0.571 = 0.143 (14%)
    
    Conservative (k=0.14):
    f = 0.14 × 0.571 = 0.08 (8%)
    
    Very Conservative (k=0.035):
    f = 0.035 × 0.571 = 0.02 (2%) ← Bot uses this
```

---

## 6️⃣ HMAC-SHA256 (API Authentication)

### 📐 Công Thức

**HMAC (Hash-based Message Authentication Code):**
```
HMAC(K, m) = H((K' ⊕ opad) || H((K' ⊕ ipad) || m))

Where:
    K = Secret key
    m = Message
    H = Hash function (SHA-256)
    K' = K padded to block size
    opad = 0x5c repeated (outer padding)
    ipad = 0x36 repeated (inner padding)
    || = Concatenation
    ⊕ = XOR
```

**SHA-256:**
```
Input: Arbitrary length message
Output: 256-bit (32-byte) hash

Process:
1. Padding: Add bits to make length ≡ 448 (mod 512)
2. Append length: Add 64-bit message length
3. Initialize: 8 hash values (h₀...h₇)
4. Process: 64 rounds of bitwise operations
5. Output: Concatenate h₀...h₇
```

**Bot Usage:**
```
timestamp = "2026-04-12T10:30:00.000Z"
method = "POST"
path = "/api/v5/trade/order"
body = '{"instId":"BTC-USDT-SWAP","side":"buy","sz":"10"}'

message = timestamp + method + path + body

signature = HMAC-SHA256(secret_key, message)
          = base64(hmac_sha256(secret_key, message))

Headers:
    OK-ACCESS-KEY: api_key
    OK-ACCESS-SIGN: signature
    OK-ACCESS-TIMESTAMP: timestamp
    OK-ACCESS-PASSPHRASE: passphrase
```

---

## 7️⃣ SOFTMAX (Probability Normalization)

### 📐 Công Thức

**Softmax Function:**
```
σ(z)ⱼ = exp(zⱼ) / Σₖ exp(zₖ)

Where:
    z = [z₁, z₂, ..., zₖ] (logits)
    σ(z)ⱼ = Probability for class j
```

**Properties:**
```
1. Σⱼ σ(z)ⱼ = 1 (probabilities sum to 1)
2. 0 ≤ σ(z)ⱼ ≤ 1 (valid probabilities)
3. Monotonic: zᵢ > zⱼ → σ(z)ᵢ > σ(z)ⱼ
```

**Example:**
```
Logits: z = [0.2, 1.5, -0.3]  (HOLD, LONG, SHORT)

exp(z) = [exp(0.2), exp(1.5), exp(-0.3)]
       = [1.22, 4.48, 0.74]

Sum = 1.22 + 4.48 + 0.74 = 6.44

Probabilities:
    p_HOLD = 1.22 / 6.44 = 0.19 (19%)
    p_LONG = 4.48 / 6.44 = 0.70 (70%)
    p_SHORT = 0.74 / 6.44 = 0.11 (11%)
    
Prediction: LONG (70% confidence)
```

**Temperature Scaling:**
```
σ(z/T)ⱼ = exp(zⱼ/T) / Σₖ exp(zₖ/T)

Where:
    T = Temperature
    T > 1: Softer probabilities (more uniform)
    T < 1: Sharper probabilities (more confident)
    T = 1: Standard softmax
```

---

## 8️⃣ ATR (Average True Range)

### 📐 Công Thức

**True Range:**
```
TR = max(H - L, |H - Cₚ|, |L - Cₚ|)

Where:
    H = Current high
    L = Current low
    Cₚ = Previous close
```

**ATR (Exponential Moving Average of TR):**
```
ATR₁ = TR₁ (initialization)

ATRₜ = ((N-1) × ATRₜ₋₁ + TRₜ) / N

Or using EMA:
    ATRₜ = α × TRₜ + (1-α) × ATRₜ₋₁
    Where α = 1/N
```

**Example (N=14):**
```
Candle 1: H=100, L=98, Cₚ=99
    TR₁ = max(100-98, |100-99|, |98-99|)
        = max(2, 1, 1) = 2
    ATR₁ = 2

Candle 2: H=102, L=99, Cₚ=100
    TR₂ = max(102-99, |102-100|, |99-100|)
        = max(3, 2, 1) = 3
    ATR₂ = (13×2 + 3) / 14 = 1.93

Candle 3: H=101, L=98, Cₚ=102
    TR₃ = max(101-98, |101-102|, |98-102|)
        = max(3, 1, 4) = 4
    ATR₃ = (13×1.93 + 4) / 14 = 2.08
```

**Normalized ATR:**
```
ATR% = ATR / Price × 100

Example:
    ATR = 1,000
    Price = 70,000
    ATR% = 1,000 / 70,000 × 100 = 1.43%
    
Interpretation:
    ATR% > 3%: High volatility
    ATR% < 1%: Low volatility
```

---

## 9️⃣ RSI (Relative Strength Index)

### 📐 Công Thức

**Price Changes:**
```
Δₜ = Pₜ - Pₜ₋₁

Gains: Gₜ = max(Δₜ, 0)
Losses: Lₜ = max(-Δₜ, 0)
```

**Average Gain/Loss (EMA):**
```
AG₁ = (Σᵢ₌₁ᴺ Gᵢ) / N
AL₁ = (Σᵢ₌₁ᴺ Lᵢ) / N

AGₜ = (AGₜ₋₁ × (N-1) + Gₜ) / N
ALₜ = (ALₜ₋₁ × (N-1) + Lₜ) / N
```

**Relative Strength:**
```
RS = AG / AL
```

**RSI:**
```
RSI = 100 - (100 / (1 + RS))
    = 100 × AG / (AG + AL)

Range: [0, 100]
    RSI > 70: Overbought
    RSI < 30: Oversold
    RSI = 50: Neutral
```

**Example (N=14):**
```
Gains: [2, 0, 1, 3, 0, 2, 1, 0, 0, 1, 2, 0, 1, 0]
Losses: [0, 1, 0, 0, 2, 0, 0, 1, 1, 0, 0, 1, 0, 2]

AG₁ = (2+0+1+3+0+2+1+0+0+1+2+0+1+0) / 14 = 0.93
AL₁ = (0+1+0+0+2+0+0+1+1+0+0+1+0+2) / 14 = 0.57

RS = 0.93 / 0.57 = 1.63

RSI = 100 - (100 / (1 + 1.63))
    = 100 - 38.0
    = 62.0

Interpretation: Bullish (above 50)
```

---

## 🔟 ADX (Average Directional Index)

### 📐 Công Thức

**Directional Movement:**
```
+DM = max(Hₜ - Hₜ₋₁, 0)  if Hₜ - Hₜ₋₁ > Lₜ₋₁ - Lₜ
-DM = max(Lₜ₋₁ - Lₜ, 0)  if Lₜ₋₁ - Lₜ > Hₜ - Hₜ₋₁
```

**Directional Indicators:**
```
+DI = 100 × EMA(+DM, N) / ATR
-DI = 100 × EMA(-DM, N) / ATR
```

**Directional Index:**
```
DX = 100 × |+DI - -DI| / (+DI + -DI)
```

**ADX:**
```
ADX = EMA(DX, N)

Range: [0, 100]
    ADX > 25: Strong trend
    ADX < 20: Weak trend / ranging
```

**Example:**
```
+DI = 30
-DI = 15

DX = 100 × |30 - 15| / (30 + 15)
   = 100 × 15 / 45
   = 33.3

After EMA smoothing:
    ADX = 28

Interpretation: Strong uptrend (+DI > -DI, ADX > 25)
```

---

## 📊 TỔNG HỢP CÁC CÔNG THỨC

### Pipeline Toán Học

```
1. Raw Data (OHLCV)
    ↓
2. Technical Indicators
    - EMA: αPₜ + (1-α)EMAₜ₋₁
    - RSI: 100 - 100/(1 + AG/AL)
    - ATR: EMA(TR, 14)
    - BB: SMA ± 2σ
    - ADX: EMA(DX, 14)
    ↓
3. HMM Regime Detection
    - Forward: αₜ(j) = B(oₜ|sⱼ) Σᵢ αₜ₋₁(i)A[i,j]
    - Backward: βₜ(i) = Σⱼ A[i,j]B(oₜ₊₁|sⱼ)βₜ₊₁(j)
    - Posterior: γₜ(i) = αₜ(i)βₜ(i) / P(O)
    ↓
4. XGBoost Classification
    - Gradient: gᵢ = ∂l/∂ŷᵢ
    - Hessian: hᵢ = ∂²l/∂ŷᵢ²
    - Split: Gain = f(g, h, λ, γ)
    - Leaf: wⱼ = -Σgᵢ / (Σhᵢ + λ)
    ↓
5. Softmax Probabilities
    - pⱼ = exp(ŷⱼ) / Σₖ exp(ŷₖ)
    ↓
6. Kelly Position Sizing
    - f* = (p×b - q) / b
    - Size = Balance × f* / SL_distance
    ↓
7. HMAC-SHA256 Authentication
    - Signature = HMAC(K, timestamp+method+path+body)
    ↓
8. Order Execution
```

---

## 🎯 ĐIỂM NỔI BẬT

### 1. Probabilistic Framework
```
- HMM: Bayesian inference (Forward-Backward)
- XGBoost: Gradient-based optimization
- Softmax: Probability normalization
- Kelly: Expected value maximization
```

### 2. Time Series Analysis
```
- EMA: Exponential weighting
- ATR: Volatility measurement
- RSI: Momentum oscillator
- ADX: Trend strength
```

### 3. Statistical Learning
```
- HMM: Unsupervised learning (EM algorithm)
- XGBoost: Supervised learning (gradient boosting)
- Regularization: L1, L2, complexity penalty
```

### 4. Cryptography
```
- HMAC-SHA256: Message authentication
- Base64: Encoding
- Timestamp: Replay attack prevention
```

---

## 💡 TẠI SAO NHỮNG CÔNG THỨC NÀY?

### HMM
```
✅ Capture hidden market states
✅ Probabilistic framework
✅ Handle uncertainty
✅ Proven in speech recognition, finance
```

### XGBoost
```
✅ State-of-the-art for tabular data
✅ Gradient-based optimization
✅ Regularization prevents overfitting
✅ Fast inference
```

### EMA
```
✅ Recent data more important
✅ Smooth noise
✅ Computationally efficient
✅ Industry standard
```

### Kelly Criterion
```
✅ Optimal position sizing
✅ Maximize long-term growth
✅ Risk management
✅ Mathematically proven
```

---

## 🎉 KẾT LUẬN

Bot sử dụng nhiều kiến trúc toán học tiên tiến:

1. **Probabilistic Models**: HMM, Softmax
2. **Optimization**: Gradient Boosting, EM Algorithm
3. **Time Series**: EMA, ATR, RSI, ADX
4. **Risk Management**: Kelly Criterion
5. **Cryptography**: HMAC-SHA256

**Tất cả đều có nền tảng toán học vững chắc và được chứng minh hiệu quả!** 🚀
