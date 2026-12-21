# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-21 at 00:00 UTC.  **Catalog checked:** 2026-12-21 02:48 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 56 | 77.26 | 78.6% | 76.8% | 81.0% |
| 7 days | 50 | 321.80 | 69.1% | 71.4% | 84.9% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 53.1% | 16.7% | 75.8% | 0.00485 |
| 1d | M5+ | 99.7% | 17.2% | 12.8% | 58.5% | 0.00163 |
| 1d | M6+ | 100.0% | 4.8% | 50.0% | 52.4% | 0.00014 |
| 7d | M4.5+ | 94.4% | 79.0% | 29.6% | 86.9% | 0.01736 |
| 7d | M5+ | 97.3% | 55.0% | 20.1% | 76.4% | 0.00845 |
| 7d | M6+ | 99.9% | 11.9% | 25.4% | 55.9% | 0.00092 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
