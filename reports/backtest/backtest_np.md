# ब्याकटेस्ट रिपोर्ट (Walk-forward)

- परीक्षण गरिएका स्टक: 346 · अवधि: 2019-01-01 → 2026-12-22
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
| सबै सेटअप | 12605 | 49.9% | 52.4% (51.5–53.3) | -0.989% | -0.168 | 0.7 | -2340.55R |
| मास्टर मापदण्ड (स्कोर≥60, R:R≥1.5, तरल) | 2179 | 42.7% | 34.7% (32.8–36.8) | -0.275% | -0.028 | 0.94 | -283.14R |
| breakout | 5457 | 46.3% | 47.5% (46.2–48.8) | -0.999% | -0.183 | 0.73 | -1104.62R |
| pullback | 7148 | 52.6% | 56.1% (54.9–57.2) | -0.982% | -0.157 | 0.67 | -1239.92R |

## स्कोर समूह अनुसार (पूरा नमूना)

| स्कोर | ट्रेड | T1 हिट दर | 95% CI | Expectancy (R) | पर्याप्त नमूना |
|---|---|---|---|---|---|
| 0-39 | 580 | 53.4% | 49.4–57.5 | -0.384 | हो |
| 40-49 | 1996 | 59.0% | 56.8–61.2 | -0.19 | हो |
| 50-59 | 3804 | 57.0% | 55.4–58.6 | -0.219 | हो |
| 60-69 | 3251 | 50.9% | 49.2–52.6 | -0.163 | हो |
| 70-100 | 2974 | 43.5% | 41.7–45.3 | -0.052 | हो |

## Walk-forward (हरेक वर्ष out-of-sample)

| परीक्षण वर्ष | train ट्रेड | test ट्रेड | स्कोर समूह: train% → test% |
|---|---|---|---|
| 2022 | 3244 | 999 | 0-39: 53.6→48.5 (n=66), 40-49: 62.6→42.4 (n=262), 50-59: 60.4→44.4 (n=369), 60-69: 53.5→45.6 (n=204), 70-100: 46.4→42.9 (n=98) |
| 2023 | 4243 | 1670 | 0-39: 52.2→57.8 (n=109), 40-49: 55.5→55.1 (n=345), 50-59: 55.2→49.9 (n=559), 60-69: 51.9→46.2 (n=403), 70-100: 46.1→46.1 (n=254) |
| 2024 | 5913 | 2686 | 0-39: 54.0→47.9 (n=73), 40-49: 55.3→64.8 (n=293), 50-59: 53.5→63.2 (n=688), 60-69: 50.2→53.8 (n=771), 70-100: 46.1→43.4 (n=861) |
| 2025 | 8599 | 1998 | 0-39: 52.9→53.8 (n=78), 40-49: 57.4→60.0 (n=305), 50-59: 56.3→60.2 (n=727), 60-69: 51.5→51.1 (n=501), 70-100: 45.0→41.1 (n=387) |
| 2026 | 10597 | 2008 | 0-39: 53.1→56.0 (n=75), 40-49: 57.8→65.4 (n=312), 50-59: 57.2→56.0 (n=686), 60-69: 51.4→48.2 (n=568), 70-100: 44.5→36.5 (n=367) |

## सीमाहरू

- स्रोत रिपोमा सबै डिलिस्टेड कम्पनी छैनन् → केही survivorship bias बाँकी रहन सक्छ।
- बोनस/हकप्रद समायोजन `per_change` बाट अनुमान गरिएको; केही घटना छुट्न सक्छन्।
- शुल्क दर (कमिसन, SEBON, CGT) `nepse_ta/config.py` मा छन् — हालको दर आफ्नो ब्रोकरसँग पुष्टि गर्नुहोस्।
- विगतको नतिजाले भविष्यको ग्यारेन्टी गर्दैन।
