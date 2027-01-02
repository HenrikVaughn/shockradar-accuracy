# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2027-01-02 at 00:00 UTC.  **Catalog checked:** 2027-01-02 03:47 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 68 | 75.52 | 78.3% | 77.5% | 82.6% |
| 7 days | 62 | 316.68 | 69.6% | 72.5% | 85.8% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.4% | 16.2% | 75.5% | 0.00482 |
| 1d | M5+ | 99.7% | 17.6% | 13.6% | 58.7% | 0.00164 |
| 1d | M6+ | 100.0% | 4.3% | 50.0% | 52.2% | 0.00013 |
| 7d | M4.5+ | 94.4% | 79.4% | 29.5% | 87.1% | 0.01723 |
| 7d | M5+ | 97.3% | 55.6% | 20.5% | 76.7% | 0.00853 |
| 7d | M6+ | 99.9% | 11.2% | 23.1% | 55.6% | 0.00080 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
