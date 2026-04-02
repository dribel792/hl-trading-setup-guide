# Automated Trading Bot — Setup Guide

A practical reference for anyone wanting to build their own automated strategy
on the same infrastructure. No MetaTrader, no Windows, no broker fees.

---

## 1. The Exchange — Hyperliquid

**What it is:**
Hyperliquid is a decentralised perpetual futures exchange running on its own
L1 blockchain. You connect with an Ethereum wallet — no KYC, no account
approval, no broker relationship.

**Why we chose it:**
- Fully on-chain, non-custodial — your keys, your funds
- Python SDK available (`hyperliquid-python-sdk`) — easy to automate
- Supports a wide range of assets: crypto perps AND external assets (stocks,
  forex, commodities, indices) under the `xyz:` prefix
- Zero fees on maker orders, very tight spreads on liquid markets
- Fast execution — orders fill in under a second
- No Windows required — runs cleanly on Linux

**Asset naming convention:**

| Prefix | Examples | Notes |
|--------|----------|-------|
| (none) | `BTC`, `ETH`, `SOL`, `XRP` | Crypto perps |
| `xyz:` | `xyz:EUR`, `xyz:TSLA`, `xyz:GOLD`, `xyz:BRENTOIL` | External assets (stocks, forex, commodities) |
| `cash:` | `cash:TSLA` | Alternative — but broken on our account, avoid |

**Account setup:**
1. Create an Ethereum wallet (MetaMask or generate a raw keypair)
2. Bridge USDC to Hyperliquid via <https://app.hyperliquid.xyz>
3. The wallet address = your account address
4. Your private key = bot's signing key (keep secret, never commit)

> ⚠️ **xyz: assets live in a separate sub-account on HL.** The main perp
> account and the xyz sub-account have separate balances. Fund both if you
> trade both asset classes.

---

## 2. Data Source

All market data comes **directly from Hyperliquid** — no external data vendor
needed.

```
POST https://api.hyperliquid.xyz/info
```

**What we use:**
- **Candles** (`candleSnapshot`) — OHLCV at any timeframe (1m, 15m, 1h, 1d…)
- **Current prices** (`l2Book`) — live bid/ask
- **Account state** (`clearinghouseState`) — balance, open positions, PnL
- **Order fills** (`userFills`) — full trade history
- **Open orders** (`openOrders`) — resting limit/trigger orders

**Python SDK wrapper:**
```python
from hyperliquid.info import Info
from hyperliquid.exchange import Exchange

info     = Info("https://api.hyperliquid.xyz", skip_ws=True)
candles  = info.candles_snapshot("BTC", "15m", start_time_ms, end_time_ms)
state    = info.user_state(wallet_address)           # main account
xyz_state= info.user_state(wallet_address, dex="xyz") # xyz sub-account
```

**Important:** For `xyz:` assets, you must pass `dex="xyz"` when querying
positions and `perp_dexs=["", "cash", "xyz"]` when initialising the Exchange
object — otherwise orders and position queries silently go to the wrong place.

---

## 3. The Strategy — Session Volume Profile (SVP)

This is a **mean-reversion strategy** based on the previous day's Volume
Profile. The core idea: price tends to return to the area where most volume
was traded the previous day.

### Concepts

**Value Area (VA):**
The price range that contains 80% of the previous day's traded volume.
Defined by:
- **VAH** — Value Area High (upper boundary)
- **VAL** — Value Area Low (lower boundary)
- **POC** — Point of Control (price with the highest volume)

**Day Qualification:**
A trading day only qualifies for a signal if it **opens outside** the previous
day's value area. This filters for days where price has moved away from
"fair value" and is likely to revert.

### Entry Logic

Timeframe: **15-minute candles**

1. Check if today opened above VAH → qualify for SHORT
2. Check if today opened below VAL → qualify for LONG
3. Wait for price to re-enter the value area
4. Entry triggers when **2 consecutive 15m candles close inside the VA**
5. Only 1 trade per symbol per day
6. Maximum 4 open positions at any time

### Exit Logic

| Level | Action | Portion |
|-------|--------|---------|
| TP1 = POC | Take partial profit | 25% of position |
| TP2 = opposite VA boundary | Take partial profit, move SL to breakeven | 50% of position |
| TP3 = previous day extreme | Close remaining | 25% of position |
| SL = today's day high/low | Stop out (market order trigger) | 100% |

**SHORT example:**
- Price opens above VAH, re-enters VA, 2 closes inside → SHORT
- SL: today's high × 1.001
- TP1: POC (first profit target going down)
- TP2: VAL (50% close, SL moves to breakeven)
- TP3: previous day's low

**LONG example:** Mirror image.

### Why it works
Price that opens outside fair value (the VA) and then pulls back inside tends
to continue toward the POC. The VA boundaries act as natural support/resistance
because they represent where the market agreed on price for the bulk of the
previous session.

---

## 4. Tech Stack

```
Language:       Python 3.12
Exchange SDK:   hyperliquid-python-sdk
Data:           numpy, pandas
Signing:        eth-account (Ethereum wallet)
Runtime:        systemd user service (Linux)
Config:         JSON file
Notifications:  Telegram bot API / Discord webhook
```

**File structure:**
```
trading-bot/
├── hl_svp_bot.py              # Main bot loop + orchestration
├── config_hl.json             # All parameters (no secrets)
├── .env.secret                # Private key + wallet address (gitignored)
├── src/
│   ├── hl_connector.py        # Hyperliquid API wrapper
│   ├── svp_live_strategy.py   # Strategy logic (signal detection)
│   └── trade_manager.py       # Position management (partial TPs, BE)
└── requirements.txt
```

**Running as a service (`/etc/systemd/user/svp-bot.service`):**
```ini
[Service]
WorkingDirectory=/path/to/trading-bot
EnvironmentFile=/path/to/trading-bot/.env.secret
ExecStart=/path/to/venv/bin/python hl_svp_bot.py --config config_hl.json
Restart=on-failure
RestartSec=30
```

Start/stop:
```bash
systemctl --user start svp-bot
systemctl --user stop svp-bot
journalctl --user -u svp-bot -f   # live logs
```

---

## 5. Configuration Reference (`config_hl.json`)

```json
{
  "symbols": ["xyz:EUR", "xyz:TSLA", "BTC"],   // assets to trade

  "leverage_per_symbol": {                      // per-symbol leverage
    "xyz:EUR": 10,
    "BTC": 5
  },

  "order_size_per_symbol": {                    // notional size in USDC
    "xyz:EUR": 10000,
    "xyz:TSLA": 6000,
    "BTC": 3000
  },

  "max_trades_per_day": 1,                      // max entries per symbol/day
  "max_total_positions": 4,                     // max concurrent open trades

  "timeframe": "15m",                           // candle timeframe
  "value_area_percent": 0.80,                   // VA = 80% of volume
  "confirmation_candles": 2,                    // closes needed inside VA

  "check_interval_seconds": 60,                 // how often to scan
  "trading_hours_utc": { "start": 0, "end": 24 }
}
```

---

## 6. Swapping the Strategy

The architecture is **connector-agnostic**. The strategy receives candles from
whatever connector you plug in. To replace SVP with your own strategy:

1. Create `src/my_strategy.py` with a `check_entry_signal(symbol)` method
   that returns a `TradeSetup` (entry, SL, TP1/2/3) or `None`
2. In `hl_svp_bot.py`, replace `SVPLiveStrategy` with `MyStrategy`
3. Everything else (order placement, position management, SL/TP triggers,
   notifications) stays identical

The connector gives you:
```python
conn.get_candles(symbol, count=100)         # pd.DataFrame with OHLCV
conn.get_current_price(symbol)              # (bid, ask)
conn.get_symbol_info(symbol)                # min size, decimals, max leverage
conn.get_bot_positions()                    # open positions across all dexes
conn.place_market_order(symbol, "buy", sz, sl=..., tp=...)
conn.close_position(symbol, volume)
conn.modify_position(symbol, sl=new_sl)
```

---

## 7. Key Gotchas & Lessons Learned

**1. xyz: assets = separate sub-account**
Fund it separately. Query it with `dex="xyz"`. If you forget this your
position queries return nothing and the bot thinks it has no open trades.

**2. SL/TP must use float, not string for `triggerPx`**
The HL SDK calls `float_to_wire()` on this field internally. Passing a
formatted string crashes silently — the SL/TP appears to submit but
the error is swallowed. Always pass a Python `float`.

**3. Restart = reset of in-memory state**
On restart `trades_today` resets to 0. Without a fix, the bot will
re-enter a signal that's still active. Solution: on startup, query open
positions and call `record_trade(symbol)` for each one already open.
Same fix needed at midnight daily reset.

**4. Position size = notional / entry price**
HL sizes are in base asset (coins/shares), not USDC. To trade $6,000 of
TSLA at $400: `size = 6000 / 400 = 15 shares`. The connector handles this.

**5. IOC orders for market fills**
HL doesn't have a true market order type. Use a limit order with
`tif: "Ioc"` (Immediate-or-Cancel) at ask × 1.003 (buy) or bid × 0.997
(sell). This gives 0.3% slippage tolerance and fills immediately.

**6. Gold/Silver fees are wide**
`xyz:GOLD` and `xyz:SILVER` have noticeably wider spreads than forex or
equities. A $6,000 Gold trade costs ~$3–5 in fees alone. Factor this into
your expected edge.

**7. Max leverage varies by symbol**
EUR = 10x max, XYZ100 = 3x max, most others = 5x. The API returns
`max_leverage` in `get_symbol_info()` — respect it or orders fail.

---

## 8. Performance (live, real money)

| Metric | Value |
|--------|-------|
| Live since | Feb 21, 2026 |
| Total trades | 21 |
| Win rate | 62% |
| Avg winner | +$31 / +0.98% |
| Avg loser | -$6.74 / -0.32% |
| Profit factor | 7.49x |
| Net PnL | +$349 |

*Position sizes were scaled up over time (started at $1k, now $3–10k).*

---

## 9. Quickstart Checklist

- [ ] Create Ethereum wallet, note private key + address
- [ ] Bridge USDC to Hyperliquid mainnet
- [ ] Fund **both** main account and xyz sub-account if trading xyz: assets
- [ ] Clone repo, `pip install -r requirements.txt`
- [ ] Create `.env.secret` with `HL_PRIVATE_KEY` and `HL_ACCOUNT_ADDRESS`
- [ ] Edit `config_hl.json` — set symbols, sizes, leverage
- [ ] Run `python hl_svp_bot.py --dry-run` to verify signals without trading
- [ ] Set up systemd service for 24/7 operation
- [ ] Set up fill monitor for trade notifications
