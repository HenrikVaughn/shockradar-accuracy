# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-11-29 at 00:00 UTC.  **Catalog checked:** 2026-11-29 04:04 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 34 | 73.85 | 78.6% | 76.2% | 73.3% |
| 7 days | 28 | 308.46 | 71.3% | 71.0% | 79.8% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 53.5% | 15.7% | 76.0% | 0.00462 |
| 1d | M5+ | 99.7% | 15.2% | 12.2% | 57.5% | 0.00162 |
| 1d | M6+ | 100.0% | 6.7% | 50.0% | 53.3% | 0.00016 |
| 7d | M4.5+ | 94.4% | 79.8% | 29.3% | 87.3% | 0.01690 |
| 7d | M5+ | 97.3% | 56.1% | 20.3% | 76.9% | 0.00846 |
| 7d | M6+ | 99.9% | 17.9% | 44.1% | 58.9% | 0.00107 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
