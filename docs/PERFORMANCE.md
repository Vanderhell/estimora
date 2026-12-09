# Performance

## ESP32-S3 observation (2026-12-08)

The Arduino ESP32 core 3.3.10 sketch ran on ESP32-S3 at 240 MHz and reported one average cycle reading per API over 1,000 repetitions. The harness did not collect repeated samples or subtract timing-loop overhead; values are indicative total harness timings, not isolated function costs. Optimization flags were not recorded.

| API | Observed cycles/call |
|---|---:|
| `estimora_histogram_total_u32` | 2607 |
| `estimora_hist_cdf_u32` | 5471 |
| `estimora_hist_clip_redistribute_u32` | 4935 |
| `estimora_hist_dynamic_range_u32` | 1361 |
| `estimora_hist_entropy_norm_q` | 6538 |
| `estimora_hist_equalize_u8` | 48179 |
| `estimora_hist_low_percentile_u32` | 1750 |
| `estimora_hist_high_percentile_u32` | 4675 |
| `estimora_hist_valley_count_u32` | 2635 |
| `estimora_image_hist_bin_u32` | 34 |
| `estimora_mean3_i32` | 213 |
| `estimora_mean4_i32` | 70 |
| `estimora_mean5_i32` | 223 |
| `estimora_median_network5_i32` | 34 |
| `estimora_median_network7_i32` | 59 |
| `estimora_running_median3_i32` | 63 |
| `estimora_sensor_triple_median_i32` | 24 |
| `estimora_trimmed_mean5_i32` | 318 |
| `estimora_weighted_sensor_fuse_i32` | 246 |

The measurements use the fixed representative inputs in `tests/esp32/estimora_esp32/estimora_esp32.ino`. They are not worst-case bounds. The Arduino map combines sketch and library code, so isolated library flash/static RAM were not measured. Stack usage was not measured.
