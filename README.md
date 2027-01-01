# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2027-01-01 at 00:00 UTC.  **Catalog checked:** 2027-01-01 04:12 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 67 | 75.89 | 78.3% | 77.3% | 81.8% |
| 7 days | 61 | 317.72 | 69.5% | 72.3% | 85.6% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.5% | 16.3% | 75.5% | 0.00484 |
| 1d | M5+ | 99.7% | 17.8% | 13.7% | 58.8% | 0.00165 |
| 1d | M6+ | 100.0% | 4.5% | 50.0% | 52.3% | 0.00012 |
| 7d | M4.5+ | 94.4% | 79.3% | 29.5% | 87.1% | 0.01725 |
| 7d | M5+ | 97.3% | 55.4% | 20.4% | 76.6% | 0.00854 |
| 7d | M6+ | 99.9% | 11.4% | 23.1% | 55.7% | 0.00080 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
