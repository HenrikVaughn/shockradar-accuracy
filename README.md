# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-03 at 00:00 UTC.  **Catalog checked:** 2026-12-03 22:25 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 38 | 78.02 | 77.9% | 73.9% | 77.8% |
| 7 days | 32 | 313.91 | 69.8% | 69.2% | 80.4% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 53.8% | 16.0% | 76.1% | 0.00468 |
| 1d | M5+ | 99.7% | 15.9% | 13.3% | 57.9% | 0.00169 |
| 1d | M6+ | 100.0% | 5.6% | 50.0% | 52.8% | 0.00018 |
| 7d | M4.5+ | 94.3% | 79.0% | 28.6% | 86.9% | 0.01694 |
| 7d | M5+ | 97.3% | 55.0% | 20.5% | 76.4% | 0.00869 |
| 7d | M6+ | 99.9% | 15.5% | 39.5% | 57.7% | 0.00109 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
