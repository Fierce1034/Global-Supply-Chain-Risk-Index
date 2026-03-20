---

## 🌍 Project 2 — Global Supply Chain Risk Index

> Built during active multi-crisis disruptions — Hormuz closure, 
> Red Sea attacks, US-China tariff war, Russia-Ukraine conflict

### What This Project Does
Tracks and scores 8 major global trade corridors using a composite 
risk index combining quantitative scoring and live news sentiment analysis.

### Risk Index Formula
```
Risk Score = 0.30 × Geopolitical
           + 0.25 × Disruption
           + 0.20 × Economic  
           + 0.15 × Military
           + 0.10 × (10 - Alternative Route Score)

Final Score = 80% Quant Model + 20% News Sentiment (NLP)
```

### Key Findings — March 2026
| Corridor | Risk Score | Status |
|---|---|---|
| Strait of Hormuz | 9.8 | 🔴 CRITICAL |
| Red Sea / Suez | 8.4 | 🔴 CRITICAL |
| Black Sea | 7.6 | 🟠 HIGH |
| Taiwan Strait | 7.1 | 🟠 HIGH |
| Panama Canal | 4.2 | 🟡 MODERATE |

### Data Sources
- FRED API — macro stress indicators (VIX, oil, inflation)
- NewsAPI — live headline sentiment scoring
- IEA — trade flow volumes
- World Bank — corridor trade values

### Tools Used
Python · Pandas · Matplotlib · FRED API · NewsAPI · NLP · Google Colab
