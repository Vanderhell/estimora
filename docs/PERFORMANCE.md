# Performance

## ESP32-S3 observation (2026-12-08)

The current Arduino ESP32 core 3.3.10 test sketch ran on ESP32-S3 at 240 MHz and collected one averaged cycle reading per API over 1,000 repetitions. The harness does not use repeated samples or a matched baseline, so these numbers are indicative timings only. The reported values, in API order from `tests/esp32/estimora_esp32/estimora_esp32.ino`, were:

| API index | Measured cycles/call |
|---:|---:|
| 1–5 | 2607, 5471, 4935, 1361, 6538 |
| 6–10 | 48179, 1750, 4675, 2635, 34 |
| 11–15 | 213, 70, 223, 34, 59 |
| 16–19 | 63, 24, 318, 246 |

The API order is: histogram total; histogram CDF; clip/redistribute; dynamic range; entropy; equalize; low percentile; high percentile; valley count; image histogram bin; mean3; mean4; mean5; median5; median7; running median3; triple median; trimmed mean5; weighted fusion.

Optimization flags, timing-loop overhead, repeated-sample variation, isolated library flash/static RAM and stack use were not measured. These values are not isolated costs or worst-case bounds.
