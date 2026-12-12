# Shockradar — public earthquake forecast accuracy

**Live forecasts:** https://shockradar.pages.dev/  
**Method:** Completed 1-day and 7-day worldwide gridded earthquake forecast windows, scored only after an extra 24-hour USGS reporting buffer.  
**Caution:** Experimental research forecasts, not earthquake warnings or public safety advice. Daily forecast issues overlap and should not be treated as independent tests.

<!-- SHOCKRADAR_ACCURACY_START -->
## Live forecast accuracy (automatically updated)
**Latest generated forecast:** 2026-12-12 at 00:00 UTC.  **Catalog checked:** 2026-12-12 12:34 UTC.

**Only finished windows are scored.** Each forecast is archived unchanged before evaluation; scores use the current USGS M4.5+ catalog after an extra 24-hour reporting buffer.

| Horizon | Scored issues | Poisson NLL / issue ↓ | Top 5% M4.5+ hit rate | Top 5% M5+ hit rate | Top 5% M6+ hit rate |
| :-- | --: | --: | --: | --: | --: |
| 1 day | 47 | 77.40 | 78.0% | 75.1% | 80.0% |
| 7 days | 41 | 327.49 | 68.7% | 69.0% | 84.6% |

**Probability-based accuracy at a fixed 10% threshold** (cumulative across all scored cells):

| Horizon | Magnitude | Accuracy* | Recall | Precision | Balanced accuracy | Brier ↓ |
| :-- | :-- | --: | --: | --: | --: | --: |
| 1d | M4.5+ | 98.3% | 52.9% | 16.2% | 75.7% | 0.00477 |
| 1d | M5+ | 99.7% | 16.6% | 13.1% | 58.2% | 0.00169 |
| 1d | M6+ | 100.0% | 5.0% | 50.0% | 52.5% | 0.00016 |
| 7d | M4.5+ | 94.3% | 78.5% | 29.0% | 86.6% | 0.01743 |
| 7d | M5+ | 97.3% | 53.2% | 20.2% | 75.5% | 0.00890 |
| 7d | M6+ | 99.9% | 12.2% | 29.4% | 56.1% | 0.00109 |

Event counts before publication are shown in DAILY.md. Publication can lag the nominal 00:00 issue cutoff. This is not an earthquake warning service.

Detailed per-issue results: [`accuracy/DAILY.md`](accuracy/DAILY.md) · Machine-readable: [`accuracy/history.csv`](accuracy/history.csv)
<!-- SHOCKRADAR_ACCURACY_END -->
