# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-23 at 00:00 UTC.  **Catalog checked:** 2026-12-23 03:45 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 58 | 77.42 | 78.1% | 76.3% | 81.0% |
| 7 days | 52 | 321.60 | 69.1% | 71.5% | 85.2% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.9% | 16.6% | 75.7% | 0.00487 |
| 1d | M5+ | 99.7% | 16.7% | 12.4% | 58.3% | 0.00162 |
| 1d | M6+ | 100.0% | 4.8% | 50.0% | 52.4% | 0.00014 |
| 7d | M4.5+ | 94.4% | 79.3% | 29.8% | 87.1% | 0.01730 |
| 7d | M5+ | 97.3% | 54.9% | 20.0% | 76.3% | 0.00843 |
| 7d | M6+ | 99.9% | 11.7% | 25.0% | 55.8% | 0.00090 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
