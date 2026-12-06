# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-06 at 00:00 UTC.  **Catalog checked:** 2026-12-06 04:25 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 41 | 78.50 | 77.3% | 74.6% | 78.9% |
| 7 days | 35 | 324.50 | 69.4% | 68.8% | 82.2% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.9% | 15.9% | 75.7% | 0.00473 |
| 1d | M5+ | 99.7% | 16.2% | 13.9% | 58.0% | 0.00175 |
| 1d | M6+ | 100.0% | 5.3% | 50.0% | 52.6% | 0.00017 |
| 7d | M4.5+ | 94.3% | 78.9% | 28.7% | 86.8% | 0.01712 |
| 7d | M5+ | 97.3% | 53.9% | 20.6% | 75.8% | 0.00890 |
| 7d | M6+ | 99.9% | 14.0% | 36.6% | 57.0% | 0.00110 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
