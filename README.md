# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-05 at 00:00 UTC.  **Catalog checked:** 2026-12-05 04:50 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 40 | 79.04 | 77.3% | 74.5% | 77.8% |
| 7 days | 34 | 321.53 | 69.5% | 68.8% | 81.6% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 53.2% | 16.2% | 75.8% | 0.00476 |
| 1d | M5+ | 99.7% | 16.7% | 14.3% | 58.2% | 0.00174 |
| 1d | M6+ | 100.0% | 5.6% | 50.0% | 52.8% | 0.00017 |
| 7d | M4.5+ | 94.3% | 79.0% | 28.7% | 86.9% | 0.01705 |
| 7d | M5+ | 97.3% | 54.3% | 20.4% | 76.0% | 0.00879 |
| 7d | M6+ | 99.9% | 14.6% | 37.5% | 57.3% | 0.00109 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
