# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-20 at 00:00 UTC.  **Catalog checked:** 2026-12-20 02:30 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 55 | 77.46 | 78.5% | 76.9% | 81.0% |
| 7 days | 49 | 322.15 | 69.1% | 71.1% | 84.8% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.7% | 16.5% | 75.6% | 0.00485 |
| 1d | M5+ | 99.7% | 17.0% | 12.7% | 58.4% | 0.00164 |
| 1d | M6+ | 100.0% | 4.8% | 50.0% | 52.4% | 0.00014 |
| 7d | M4.5+ | 94.4% | 79.0% | 29.6% | 86.9% | 0.01741 |
| 7d | M5+ | 97.3% | 54.5% | 19.9% | 76.1% | 0.00848 |
| 7d | M6+ | 99.9% | 12.0% | 25.9% | 56.0% | 0.00093 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
