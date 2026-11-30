# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-11-30 at 00:00 UTC.  **Catalog checked:** 2026-11-30 04:38 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 35 | 74.18 | 78.6% | 75.2% | 75.0% |
| 7 days | 29 | 306.35 | 71.3% | 70.4% | 79.3% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 53.8% | 15.8% | 76.2% | 0.00462 |
| 1d | M5+ | 99.7% | 15.9% | 12.9% | 57.9% | 0.00164 |
| 1d | M6+ | 100.0% | 6.2% | 50.0% | 53.1% | 0.00017 |
| 7d | M4.5+ | 94.4% | 79.8% | 29.0% | 87.3% | 0.01684 |
| 7d | M5+ | 97.3% | 55.6% | 19.9% | 76.6% | 0.00844 |
| 7d | M6+ | 99.9% | 17.2% | 42.9% | 58.6% | 0.00107 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
