# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-11 at 00:00 UTC.  **Catalog checked:** 2026-12-11 12:25 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 46 | 78.03 | 77.8% | 74.9% | 80.0% |
| 7 days | 40 | 329.26 | 68.5% | 68.9% | 84.3% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.7% | 16.2% | 75.6% | 0.00479 |
| 1d | M5+ | 99.7% | 16.3% | 13.2% | 58.0% | 0.00170 |
| 1d | M6+ | 100.0% | 5.0% | 50.0% | 52.5% | 0.00016 |
| 7d | M4.5+ | 94.3% | 78.4% | 29.1% | 86.6% | 0.01749 |
| 7d | M5+ | 97.3% | 53.1% | 20.3% | 75.4% | 0.00895 |
| 7d | M6+ | 99.9% | 12.4% | 30.6% | 56.2% | 0.00110 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
