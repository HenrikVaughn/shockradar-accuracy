# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-13 at 00:00 UTC.  **Catalog checked:** 2026-12-13 10:24 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 48 | 76.83 | 78.0% | 75.1% | 80.0% |
| 7 days | 42 | 325.09 | 68.8% | 69.1% | 84.7% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 53.1% | 16.2% | 75.8% | 0.00474 |
| 1d | M5+ | 99.7% | 16.7% | 13.1% | 58.3% | 0.00168 |
| 1d | M6+ | 100.0% | 5.0% | 50.0% | 52.5% | 0.00016 |
| 7d | M4.5+ | 94.3% | 78.6% | 29.0% | 86.7% | 0.01737 |
| 7d | M5+ | 97.3% | 53.3% | 20.1% | 75.5% | 0.00885 |
| 7d | M6+ | 99.9% | 12.1% | 28.8% | 56.0% | 0.00107 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
