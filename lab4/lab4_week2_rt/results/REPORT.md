# Lab 4 results: stock vs PREEMPT_RT

Generated from: `/home/pi/lab4_git/lab4/lab4_week2_rt/results`, `/home/pi/lab4_git/lab4/lab4_week1_stock/results`. Quick (`--quick`) runs are excluded.

- `uname_week2_rt.txt`: `Linux cl2939-bmr98 6.18.57-rt7-v8+ #1 SMP PREEMPT_RT Mon Oct 19 19:15:53 EDT 2026 aarch64 GNU/Linux`

## 1. perf: sort_v1 unsorted vs sorted

| kernel | program | elapsed (s) | instructions | cycles | IPC | branches | branch-misses | miss rate |
|---|---|---|---|---|---|---|---|---|
| rt | sort_v1 | 9.49977 | 10,172,610,100 | 14,042,424,781 | 0.72 | – | 327,669,237 | – |
| rt | sort_v1_sorted | 4.10772 | 10,190,553,317 | 6,072,644,738 | 1.68 | – | 372,403 | – |

- rt: sorting first makes the loop **2.31× faster**; branch-misses drop 880×.

## 2. cyclictest wake-up latency (µs)

| kernel | condition | min | avg (mean of threads) | max (worst thread) | max per thread | overflows >499 µs |
|---|---|---|---|---|---|---|
| rt | check_unloaded | 4 | 7.0 | **200** | 200 / 133 / 107 / 142 | 0 |
| rt | hist_unloaded | 4 | 12.5 | **288** | 218 / 210 / 230 / 288 | 0 |
| rt | hist_loaded | 6 | 12.0 | **262** | 256 / 262 / 215 / 247 | 0 |

The max column matters most: averages are similar on both kernels, the worst case is not. Overflows are samples beyond the 500-bin histogram, so the true max is in the max column, not the chart.

Histogram data for Excel: `hist_compare.csv` (rt_unloaded, rt_loaded; counts summed over 4 threads).
(Install matplotlib for an automatic PNG, or chart the CSV in Excel.)

## 3. Square waves on GPIO 13 (oscilloscope)

_No oscilloscope readings yet._

## 4. Scheduling (chrt) for the final square-wave tests

| kernel | program | load | policy | priority |
|---|---|---|---|---|
| (any) | sort_v1 load | loaded | SCHED_OTHER | 0 |  ← see `sched_snapshots.txt` / `chrt_snapshots.txt` |

## 5. Checklist: what is still missing

- [ ] perf sort_v1 [stock]
- [ ] perf sort_v1_sorted [stock]
- [ ] cyclictest check_unloaded [stock]
- [ ] cyclictest hist_unloaded [stock]
- [ ] cyclictest hist_loaded [stock]
- [x] perf sort_v1 [rt]
- [x] perf sort_v1_sorted [rt]
- [x] cyclictest check_unloaded [rt]
- [x] cyclictest hist_unloaded [rt]
- [x] cyclictest hist_loaded [rt]
- [ ] scope blink_v3.py unloaded [stock]
- [ ] scope blink_v3.py loaded [stock]
- [ ] scope blink_v7 unloaded [stock]
- [ ] scope blink_v7 loaded [stock]
- [ ] scope blink_v7 unloaded [rt]
- [ ] scope blink_v7 loaded [rt]
- [ ] scope test_rt_v16 unloaded [rt]
- [ ] scope test_rt_v16 loaded [rt]

Also for the TA: SD-card backups (compiled + installed RT), scope screenshots, htop screenshot under load.
