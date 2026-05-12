# Pair Correlation Divergence Strategy (Z-Score + Trend + Momentum)

## Overview

This strategy explores divergence-style setups between two assets by analyzing a normalized return spread (Z-Score) and applying filters for trend direction, momentum conditions, and correlation strength. It includes ATR-based risk parameters and optional exits based on spread normalization.

## Key components

### 1) Return spread & Z-Score

Computes returns for two symbols over a selected lookback

Calculates the spread between returns

Normalizes the spread using a moving average and standard deviation to produce a Z-Score

Z-Score extremes can indicate relative divergence conditions

### 2) Trend alignment (primary symbol)

Uses a fast EMA vs slow EMA filter on the primary symbol

Long bias when fast EMA > slow EMA

Short bias when fast EMA < slow EMA

### 3) Momentum confirmation

RSI and MACD are used as additional filters to reduce signals during weak momentum conditions

Example confirmations: RSI above/below a midpoint and MACD alignment (configurable)

### 4) Correlation filter

Measures recent correlation between the two symbols

Trades are considered only when correlation meets a minimum threshold, helping avoid low-relationship periods

### 5) Risk & exits

Stop-loss and take-profit levels are defined using ATR multipliers

Optional exit when the Z-Score returns toward a normalization zone

Positions can also exit via ATR-based SL/TP

## Plots (if enabled)

Z-Score line representing spread divergence

Threshold levels and optional normalization zone

EMA trend lines for the primary symbol

Correlation metric overlay (optional)

## Usage notes

Results vary by symbol pair, timeframe, liquidity, and market regime

Users can experiment with: Z-Score thresholds, correlation window/threshold, EMA lengths, and ATR multipliers

Always validate on multiple pairs and timeframes before relying on any configuration in live trading

## Automate It with PineGen AI

Take this strategy to the next level with PineGen AI automation:

Website: https://www.pinegen.ai/

Twitter: https://x.com/PineGenAI

Telegram Channel: https://t.me/PineGenAI

YouTube Channel: https://www.youtube.com/@pinegenai

## Use

```pine
//@version=6
strategy("Profitable Pair Correlation Divergence Scanner v6", 
     overlay=false,
     initial_capital=10000,
     default_qty_type=strategy.percent_of_equity,
     default_qty_value=10,
     commission_type=strategy.commission.percent,
     commission_value=0.02)

// INPUTS
sym1     = input.symbol("OANDA:EURUSD", "Primary Asset")
sym2     = input.symbol("OANDA:GBPUSD", "Secondary Asset")
corrLen  = input.int(50, "Correlation Length")       
zLen     = input.int(30, "Z-Score Length")          
entryZ   = input.float(1.0, "Z Entry Threshold")
exitZ    = input.float(0.1, "Z Exit Threshold")
atrLen   = input.int(14, "ATR Length")
atrMult  = input.float(1.5, "ATR Multiplier for SL/TP")
fastEMA  = input.int(20, "Fast EMA")
slowEMA  = input.int(50, "Slow EMA")
rsiLen   = input.int(14, "RSI Length")
macdFast = input.int(12, "MACD Fast Length")
macdSlow = input.int(26, "MACD Slow Length")
macdSig  = input.int(9,  "MACD Signal Length")

// DATA
s1 = request.security(sym1, timeframe.period, close)
s2 = request.security(sym2, timeframe.period, close)

// RETURNS
ret1 = ta.roc(s1, 1)
ret2 = ta.roc(s2, 1)

// NORMALIZED SPREAD
spread = ret1 - ret2
spreadMA = ta.sma(spread, zLen)
spreadSD = ta.stdev(spread, zLen)
zScore   = (spread - spreadMA) / spreadSD

// TREND FILTER
emaFast = ta.ema(s1, fastEMA)
emaSlow = ta.ema(s1, slowEMA)
trendLong  = emaFast > emaSlow
trendShort = emaFast < emaSlow

// RSI CONFIRMATION
rsiVal = ta.rsi(s1, rsiLen)
rsiLong  = rsiVal > 50
rsiShort = rsiVal < 50

// MACD CONFIRMATION
[macdLine, signalLine, _] = ta.macd(s1, macdFast, macdSlow, macdSig)
macdLong  = macdLine > signalLine
macdShort = macdLine < signalLine

// CORRELATION FILTER
corrVal = ta.correlation(ret1, ret2, corrLen)
corrFilter = corrVal > 0.5

// ATR FOR SL/TP
atrVal = ta.atr(atrLen)
sl = atrVal * atrMult
tp = atrVal * atrMult * 2  // reward > risk

// ENTRY CONDITIONS
longCond  = zScore < -entryZ and trendLong and rsiLong and macdLong and corrFilter
shortCond = zScore >  entryZ and trendShort and rsiShort and macdShort and corrFilter

exitLong  = math.abs(zScore) < exitZ
exitShort = math.abs(zScore) < exitZ

// EXECUTION
if (longCond)
    strategy.entry("LongSpread", strategy.long)
if (shortCond)
    strategy.entry("ShortSpread", strategy.short)
if (exitLong)
    strategy.close("LongSpread")
if (exitShort)
    strategy.close("ShortSpread")

// ATR-BASED EXIT
strategy.exit("Exit Long",  "LongSpread", stop=close - sl, limit=close + tp)
strategy.exit("Exit Short", "ShortSpread", stop=close + sl, limit=close - tp)

// PLOTTING
plot(zScore, "Z-Score", color=color.new(color.blue, 0))
hline( entryZ,  "Upper Entry", color=color.red)
hline(-entryZ, "Lower Entry", color=color.green)
hline( exitZ,  "Exit Zone",   color=color.gray)
hline(-exitZ,  "Exit Zone",   color=color.gray)
plot(emaFast, "Fast EMA", color=color.new(color.purple, 0))
plot(emaSlow, "Slow EMA", color=color.new(color.orange, 0))
plot(corrVal, "Correlation", color=color.new(color.teal, 40))
```
