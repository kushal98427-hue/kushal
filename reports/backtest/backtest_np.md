# ब्याकटेस्ट रिपोर्ट (Walk-forward)

- परीक्षण गरिएका स्टक: 346 · अवधि: 2019-01-01 → 2026-12-09
- ✅ **Calibrated** — out-of-sample त्रुटि सीमाभित्र। रिपोर्टमा 'ऐतिहासिक T1 हिट दर' देखाइनेछ (सम्भाव्यता होइन)।
- कारण: passed

## नियम

```
identical to the live scanner, because both call ``analyze_at``):

* **Signal**: bar ``t`` where ``analyze_at`` returns a ``breakout`` or ``pullback``
  plan, using only data ``<= t`` (indicators are causal; pivots are used only
  after confirmation).
* **Entry**: next session's open, plus slippage. Skipped if the open gaps more
  than ``max_entry_gap_pct`` above the entry zone or opens at/below the stop.
* **Settlement lock**: NEPSE settles T+2, so no exit is possible for the first
  ``min_hold_sessions`` sessions. If the stop was breached while locked, the
  trade exits at the first allowed open if it is still below the stop.
* **Exit**: stop-loss or Target 1, whichever is touched first. If both are
  inside one bar's range, the *stop* is assumed first (conservative). Gaps
  through a level fill at the open. Time exit at the close after
  ``max_hold_sessions``.
* **Costs**: commission + SEBON fee per side, DP charge on sell, slippage on
  both fills, capital-gains tax on profitable trades.
* **One position per stock at a time** (no overlapping trades on one symbol).
```

## नतिजा

| समूह | ट्रेड | जित दर | T1 हिट दर (95% CI) | औसत नेट प्रतिफल | Expectancy (R) | Profit factor | Max drawdown (cumulative R) |
|---|---|---|---|---|---|---|---|
| सबै सेटअप | 12518 | 50.0% | 52.4% (51.5–53.3) | -0.984% | -0.167 | 0.7 | -2302.36R |
| मास्टर मापदण्ड (स्कोर≥60, R:R≥1.5, तरल) | 2172 | 42.8% | 34.9% (32.9–36.9) | -0.254% | -0.025 | 0.95 | -282.21R |
| breakout | 5444 | 46.3% | 47.5% (46.2–48.9) | -0.994% | -0.183 | 0.74 | -1096.04R |
| pullback | 7074 | 52.7% | 56.1% (55.0–57.3) | -0.975% | -0.154 | 0.67 | -1210.18R |

## स्कोर समूह अनुसार (पूरा नमूना)

| स्कोर | ट्रेड | T1 हिट दर | 95% CI | Expectancy (R) | पर्याप्त नमूना |
|---|---|---|---|---|---|
| 0-39 | 577 | 53.2% | 49.1–57.2 | -0.387 | हो |
| 40-49 | 1985 | 59.0% | 56.9–61.2 | -0.188 | हो |
| 50-59 | 3764 | 57.0% | 55.4–58.6 | -0.218 | हो |
| 60-69 | 3229 | 51.0% | 49.3–52.7 | -0.161 | हो |
| 70-100 | 2963 | 43.5% | 41.8–45.3 | -0.049 | हो |

## Walk-forward (हरेक वर्ष out-of-sample)

| परीक्षण वर्ष | train ट्रेड | test ट्रेड | स्कोर समूह: train% → test% |
|---|---|---|---|
| 2022 | 3244 | 999 | 0-39: 53.4→48.5 (n=66), 40-49: 62.7→42.4 (n=262), 50-59: 60.4→44.4 (n=369), 60-69: 53.5→45.6 (n=204), 70-100: 46.3→42.9 (n=98) |
| 2023 | 4243 | 1670 | 0-39: 52.0→57.8 (n=109), 40-49: 55.5→55.1 (n=345), 50-59: 55.2→49.8 (n=558), 60-69: 51.9→46.3 (n=404), 70-100: 46.0→46.1 (n=254) |
| 2024 | 5913 | 2685 | 0-39: 53.8→47.9 (n=73), 40-49: 55.4→64.8 (n=293), 50-59: 53.5→63.2 (n=688), 60-69: 50.3→53.8 (n=770), 70-100: 46.0→43.6 (n=861) |
| 2025 | 8598 | 1997 | 0-39: 52.8→53.8 (n=78), 40-49: 57.4→60.1 (n=306), 50-59: 56.3→60.1 (n=725), 60-69: 51.5→51.3 (n=501), 70-100: 45.1→41.1 (n=387) |
| 2026 | 10595 | 1923 | 0-39: 53.0→54.8 (n=73), 40-49: 57.9→65.6 (n=299), 50-59: 57.2→56.1 (n=649), 60-69: 51.5→48.4 (n=547), 70-100: 44.5→36.6 (n=355) |

## सीमाहरू

- स्रोत रिपोमा सबै डिलिस्टेड कम्पनी छैनन् → केही survivorship bias बाँकी रहन सक्छ।
- बोनस/हकप्रद समायोजन `per_change` बाट अनुमान गरिएको; केही घटना छुट्न सक्छन्।
- शुल्क दर (कमिसन, SEBON, CGT) `nepse_ta/config.py` मा छन् — हालको दर आफ्नो ब्रोकरसँग पुष्टि गर्नुहोस्।
- विगतको नतिजाले भविष्यको ग्यारेन्टी गर्दैन।
