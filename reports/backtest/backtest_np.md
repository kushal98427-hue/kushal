# ब्याकटेस्ट रिपोर्ट (Walk-forward)

- परीक्षण गरिएका स्टक: 346 · अवधि: 2019-01-01 → 2026-12-03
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
| सबै सेटअप | 12481 | 50.0% | 52.4% (51.6–53.3) | -0.98% | -0.165 | 0.7 | -2279.49R |
| मास्टर मापदण्ड (स्कोर≥60, R:R≥1.5, तरल) | 2168 | 42.9% | 34.9% (32.9–36.9) | -0.242% | -0.023 | 0.95 | -282.21R |
| breakout | 5434 | 46.4% | 47.6% (46.3–48.9) | -0.991% | -0.181 | 0.74 | -1087.6R |
| pullback | 7047 | 52.8% | 56.2% (55.0–57.3) | -0.971% | -0.153 | 0.67 | -1197.39R |

## स्कोर समूह अनुसार (पूरा नमूना)

| स्कोर | ट्रेड | T1 हिट दर | 95% CI | Expectancy (R) | पर्याप्त नमूना |
|---|---|---|---|---|---|
| 0-39 | 575 | 53.0% | 49.0–57.1 | -0.389 | हो |
| 40-49 | 1976 | 59.2% | 57.0–61.3 | -0.186 | हो |
| 50-59 | 3753 | 57.0% | 55.4–58.6 | -0.218 | हो |
| 60-69 | 3219 | 51.0% | 49.3–52.7 | -0.16 | हो |
| 70-100 | 2958 | 43.6% | 41.8–45.4 | -0.047 | हो |

## Walk-forward (हरेक वर्ष out-of-sample)

| परीक्षण वर्ष | train ट्रेड | test ट्रेड | स्कोर समूह: train% → test% |
|---|---|---|---|
| 2022 | 3243 | 998 | 0-39: 53.1→48.5 (n=66), 40-49: 62.7→42.4 (n=262), 50-59: 60.3→44.2 (n=369), 60-69: 53.5→45.8 (n=203), 70-100: 46.3→42.9 (n=98) |
| 2023 | 4241 | 1670 | 0-39: 51.9→57.8 (n=109), 40-49: 55.5→55.1 (n=345), 50-59: 55.1→49.8 (n=558), 60-69: 51.9→46.3 (n=404), 70-100: 46.0→46.1 (n=254) |
| 2024 | 5911 | 2685 | 0-39: 53.7→47.9 (n=73), 40-49: 55.4→64.8 (n=293), 50-59: 53.4→63.2 (n=688), 60-69: 50.3→53.8 (n=770), 70-100: 46.0→43.6 (n=861) |
| 2025 | 8596 | 1997 | 0-39: 52.7→53.8 (n=78), 40-49: 57.4→60.1 (n=306), 50-59: 56.2→60.1 (n=725), 60-69: 51.5→51.3 (n=501), 70-100: 45.1→41.1 (n=387) |
| 2026 | 10593 | 1888 | 0-39: 52.9→54.2 (n=72), 40-49: 57.9→66.6 (n=290), 50-59: 57.1→56.4 (n=637), 60-69: 51.5→48.6 (n=539), 70-100: 44.5→37.1 (n=350) |

## सीमाहरू

- स्रोत रिपोमा सबै डिलिस्टेड कम्पनी छैनन् → केही survivorship bias बाँकी रहन सक्छ।
- बोनस/हकप्रद समायोजन `per_change` बाट अनुमान गरिएको; केही घटना छुट्न सक्छन्।
- शुल्क दर (कमिसन, SEBON, CGT) `nepse_ta/config.py` मा छन् — हालको दर आफ्नो ब्रोकरसँग पुष्टि गर्नुहोस्।
- विगतको नतिजाले भविष्यको ग्यारेन्टी गर्दैन।
