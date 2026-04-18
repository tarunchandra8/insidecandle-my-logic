# Custom Inside Bar Strategy — Complete Reference

> Dynamic zone breakout strategy with expanding wick boundaries.
> Author's custom logic — documented for self-reference.

---

## Core Concept (One Line)

C0 ki wick ke bahar jab body close ho (C1), uske baad ek **dynamic zone** banta hai jo naye candles ki wicks se expand hota rehta hai. Jab koi candle apni body zone ke absolute boundaries ke bahar close kare → entry (C2).

---

## Components

### 1. C0 — Reference Candle
- **Any size candle**. Badi hona zaruri nahi.
- Sirf iski **wick high** aur **wick low** levels matter karte hain.
- Yeh starting reference point hai.

### 2. C1 — First Break
- Wo candle jiski **body close** C0 ki wick ke bahar ho:
  - Body close < C0 wick low → potential SELL setup shuru
  - Body close > C0 wick high → potential BUY setup shuru
- **C1 ek single candle bhi ho sakti hai** — multiple candles zaruri nahi.
- C1 ke wick high aur wick low → initial zone boundaries.

### 3. C1 Zone (Dynamic — Yeh Sabse Important Hai)
- C1 ke baad aane wali har candle check karo:
  - Kya body close **current zone ke andar** hai?
  - Agar haan → woh inside candle hai, zone ka hissa ban gayi.
- **Zone har inside candle ki wick se expand hota hai:**
  - Agar naye inside candle ki wick high > current max → zone high update.
  - Agar naye inside candle ki wick low < current min → zone low update.
- **Active boundaries hamesha absolute max/min wick hoti hain** — purani boundaries irrelevant.

**Example:**
- C1 wick high = 100, wick low = 90.
- Inside A ki wick high = 105, low = 92 → zone ab 105–90.
- Inside B ki wick low = 85 → zone ab 105–85.
- Koi candle 100 ke upar wick tode but 103 pe body close de → abhi bhi inside (kyunki 105 abhi boundary hai).

### 4. C2 — Entry Signal
- Wo candle jiski **body close** absolute zone boundary ke bahar ho:
  - Body close > zone high → **BUY**
  - Body close < zone low → **SELL**

#### C2 Ke Baare Mein Confusion Clear:
| Kya check karte hain | Kya nahi check karte |
|---|---|
| **Body close** zone ke bahar | ❌ Wick kahan gayi |
| | ❌ Body open kahan tha |
| | ❌ Candle ka size |

- **C2 ki wick zone ke neeche/upar bhi ja sakti hai** → koi problem nahi.
- **C2 ka body open zone ke andar bhi ho sakta hai** → koi problem nahi.
- **Sirf final closing price** decide karta hai ki yeh C2 hai ya nahi.

### 5. Stop Loss (SL)
- **Formula:** `SL distance = (C1 + C2 combined wick-to-wick range) × 1.5`
- Combined wick-to-wick = absolute highest wick se absolute lowest wick, C1 zone ke sab candles + C2 ko milake.
- **Direction:** Entry se opposite side pe.
  - BUY hai → SL entry ke neeche.
  - SELL hai → SL entry ke upar.
- 1.5× multiplier breathing room ke liye hai (noise se bachne ke liye).

---

## Quick Rules Table

| Step | Rule | Trigger |
|------|------|---------|
| C0 identify | Any candle | Always present |
| C1 start | Body close beyond C0 wick | First break |
| Zone track | Max wick + min wick across all inside candles | Continuous |
| Inside test | Body close within current zone | Each new candle |
| C2 BUY | Body close > absolute max wick | Breakout up |
| C2 SELL | Body close < absolute min wick | Breakout down |
| SL | (C1+C2 wick-to-wick) × 1.5 | On entry |

---

## Edge Cases (Tricky Situations)

### EC-1: C1 Single Candle, Direct Breakout
C1 ban gaya. Next candle turant wick bahar body close de diya.
- ✅ Valid C2, entry le lo. Inside candles zaruri nahi.

### EC-2: Inside Candle Ki Wick Bahar, Body Andar
Inside candle ki wick C1 ke wick se bahar nikli, but body close zone ke andar.
- ✅ Inside candle hai. Zone expand ho gaya uski wick tak.

### EC-3: Pehli Wick Tood Di But Naya Zone Bada Hai
Koi candle ne earlier inside candle ki wick tod di, but body close latest (bigger) zone ke andar hai.
- ❌ Entry nahi. Still inside C1 zone.
- **Rule:** Hamesha current absolute max/min check karo.

### EC-4: C2 Ki Wick Zone Ke Neeche Gayi But Close Upar
BUY scenario mein C2 ki wick low zone low se bhi neeche gayi, but body close zone high ke upar.
- ✅ Valid BUY entry. Sirf close matter karta hai.

### EC-5: C2 Body Open Zone Ke Andar
C2 ka body open zone ke andar tha, but strong move ne body close ko zone ke bahar le gaya.
- ✅ Valid entry. Open irrelevant, sirf close.

### EC-6: Zone Kab Tak Expand Hota Hai?
Jab tak koi candle body close absolute boundary ke bahar na kare. Indefinite hai — 20 candles bhi ho sakti hain.

---

## Complete Trade Example (BUY Scenario)

```
Candle 1 (C0):    O=2350  H=2355  L=2345  C=2352   [reference]
Candle 2 (C1):    O=2348  H=2349  L=2340  C=2342   [body close 2342 < C0 low 2345 → C1 start]
                                                    [zone: high=2349, low=2340]

Candle 3 (Inside A): O=2343  H=2351  L=2341  C=2346  [body close 2346 inside zone]
                                                       [zone update: high=2351, low=2340]

Candle 4 (Inside B): O=2345  H=2350  L=2338  C=2343  [body close 2343 inside zone]
                                                       [zone update: high=2351, low=2338]

Candle 5 (C2):    O=2344  H=2358  L=2337  C=2356   [body close 2356 > zone high 2351 → BUY!]
                                                    [note: C2 wick low 2337 < zone low 2338 — OK, sirf close matter]

Entry:     2356
Zone range: 2351 - 2338 = 13
But combined with C2: max=2358, min=2337 → D = 21
SL distance: 21 × 1.5 = 31.5
SL:        2356 - 31.5 = 2324.5
```

---

## Pseudocode (For Later Implementation)

```python
def detect_signal(candles):
    """
    candles: list of OHLC dicts, newest last
    """
    # Step 1: Identify C0 (any candle before C1)
    c0 = candles[0]

    # Step 2: Find C1 — first body close beyond C0 wick
    c1_start_idx = None
    direction = None  # 'up' or 'down'
    for i in range(1, len(candles)):
        if candles[i]['close'] < c0['low']:
            c1_start_idx = i
            direction = 'down'  # setup for potential BUY later
            break
        if candles[i]['close'] > c0['high']:
            c1_start_idx = i
            direction = 'up'  # setup for potential SELL later
            break

    if c1_start_idx is None:
        return None

    # Step 3: Initialize zone with C1
    zone_high = candles[c1_start_idx]['high']
    zone_low = candles[c1_start_idx]['low']
    zone_candles = [candles[c1_start_idx]]

    # Step 4: Walk forward, expanding zone OR detecting breakout
    for i in range(c1_start_idx + 1, len(candles)):
        c = candles[i]

        # Check breakout first
        if c['close'] > zone_high:
            return {
                'signal': 'BUY',
                'entry': c['close'],
                'c1_c2_high': max(zone_high, c['high']),
                'c1_c2_low': min(zone_low, c['low']),
                'zone_candles': zone_candles,
                'c2': c,
            }
        if c['close'] < zone_low:
            return {
                'signal': 'SELL',
                'entry': c['close'],
                'c1_c2_high': max(zone_high, c['high']),
                'c1_c2_low': min(zone_low, c['low']),
                'zone_candles': zone_candles,
                'c2': c,
            }

        # Not breakout — must be inside (body close within zone)
        # Only check body close for "inside" determination
        if zone_low <= c['close'] <= zone_high:
            zone_high = max(zone_high, c['high'])
            zone_low = min(zone_low, c['low'])
            zone_candles.append(c)
        else:
            # Shouldn't reach here — breakout already handled above
            pass

    return None  # No signal yet


def calculate_sl(signal):
    d = signal['c1_c2_high'] - signal['c1_c2_low']
    sl_distance = d * 1.5
    if signal['signal'] == 'BUY':
        return signal['entry'] - sl_distance
    else:
        return signal['entry'] + sl_distance
```

---

## Key Mental Checklist (Before Taking Trade)

- [ ] C0 identify kiya?
- [ ] C1 ki body C0 ki wick ke bahar close hui?
- [ ] Zone boundaries track kar raha hoon (max wick + min wick)?
- [ ] Current candle ki **body close** absolute zone ke bahar hai?
- [ ] SL distance = (C1+C2 combined wick range) × 1.5 calculate kiya?
- [ ] Entry se opposite direction mein SL lagaya?

---

## Notes & Open Items

- [ ] Take Profit logic pending — will add when user specifies.
- [ ] Trailing stop logic pending.
- [ ] Timeframe-specific tuning (M1/M5/etc.) TBD.
- [ ] Max inside candles ka limit decide karna hai (performance ke liye)?
- [ ] Entry execution mode: candle close pe ya next candle open pe?
