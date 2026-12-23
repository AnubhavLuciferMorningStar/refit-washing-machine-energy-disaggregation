# DATA: coverage, quality and cleaning

Tables in this file are produced by `REFIT_Analysis.ipynb` and pasted in by its last cells. Text between `AUTO` markers is generated. Text outside the markers is written by hand and describes method, not results.

## 1. The dataset in brief

Facts below come from the dataset documentation and Murray et al. (2017). Check each against the readme files before submitting.

- REFIT is a two-year study of 20 UK households (the cleaned dataset page gives October 2013 to June 2015). Each house has one whole-home **aggregate** reading and nine **individual appliance monitors** (IAMs), all active power in Watts. Average uptime is about 88% (lowest House 2 at 76%, highest House 18 at 94%).
- Readings are nominally every 8 seconds, one CSV per house.
- Two versions exist: **raw** (as received) and **cleaned** (the dataset team's own processing). The cleaned version merges duplicates, sets implausible appliance readings to zero, fills gaps under 2 minutes by repeating the last value and writes longer gaps as zeros. It also adds an `Issues` flag where the appliances add up to more than the aggregate.
- The file names run up to House 21. Not every number has a file:

<!-- AUTO:s0_houses_found -->
- Cleaned files found for houses: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 15, 16, 17, 18, 19, 20, 21 (20 houses).
- Raw files found for houses: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 15, 16, 17, 18, 19, 20, 21 (20 houses).
<!-- /AUTO:s0_houses_found -->

- Houses 3, 11 and 21 were not rewired to remove solar, so their aggregate includes generation.

## 2. Raw House 1: files and coverage

<!-- AUTO:s1_files -->
| source_file | rows | first_utc | last_utc | overlap_with_previous_s |
|---|---|---|---|---|
| RAW_House1_Part1.csv | 4,377,877 | 2013-10-09 14:06 | 2014-10-01 01:27 | 0 |
| RAW_House1_Part2.csv | 4,140,886 | 2014-06-27 21:57 | 2015-07-10 11:56 | 8,220,558 |
<!-- /AUTO:s1_files -->

House 1 may arrive in more than one file. The `overlap_with_previous_s` column shows how much two files cover the same time. Overlap creates duplicate timestamps, which are handled below.

## 3. What is wrong with the raw data

Every check below only measures. Nothing is changed yet.

<!-- AUTO:s1_findings -->
| check | result |
|---|---|
| Raw files used | 2 (rows: 8,518,763) |
| Coverage (UTC) | 2013-10-09 to 2015-07-10 |
| Rows where Unix time did not parse | 0 |
| Rows where text time did not parse | 0 |
| Out-of-order rows (within files) | 1 |
| Rows sharing a timestamp / distinct timestamps | 2,167,063 / 956,015 |
| Duplicated timestamps whose values disagree | 313,575 |
| Typical step (median) | 7 s |
| Steps outside typical +/- tolerance | 42.75% of 7,307,714 |
| Gaps longer than 5 min (outages) | 390 gaps, 1,912.0 h missing |
| Longest gap | 998.4 h |
| Overlap between files | 2,283.5 h |
<!-- /AUTO:s1_findings -->

Per-channel quality (missing share, negative values, values above the sensor limit):

<!-- AUTO:s1_channels -->
| channel | missing_pct | unparseable | negative | above_limit | limit_w | max_w | mean_w |
|---|---|---|---|---|---|---|---|
| aggregate | 2.22 | 0 | 0 | 77 | 23000 | 29,159.00 | 466.53 |
| appliance_1 | 5.14 | 0 | 0 | 846 | 4000 | 76,677.00 | 19.25 |
| appliance_2 | 5.39 | 0 | 0 | 40 | 4000 | 98,301.00 | 17.21 |
| appliance_3 | 3.66 | 0 | 0 | 118 | 4000 | 73,725.00 | 29.62 |
| appliance_4 | 6.00 | 0 | 0 | 2085 | 4000 | 98,301.00 | 5.26 |
| appliance_5 | 5.84 | 0 | 0 | 221 | 4000 | 73,725.00 | 10.83 |
| appliance_6 | 4.02 | 0 | 0 | 36 | 4000 | 37,610.00 | 11.07 |
| appliance_7 | 2.73 | 0 | 0 | 374 | 4000 | 98,299.00 | 2.89 |
| appliance_8 | 4.59 | 0 | 0 | 179 | 4000 | 98,301.00 | 6.39 |
| appliance_9 | 22.44 | 0 | 0 | 50 | 4000 | 65,535.00 | 77.32 |
<!-- /AUTO:s1_channels -->

How long are the gaps? Gap lengths drive the fill rule in section 5.

<!-- AUTO:s1_gaps -->
| gap length | count | total_hours |
|---|---|---|
| 9 s to 1 min | 1,103,821 | 3,965.6 |
| 1 min to 5 min | 3650 | 73.5 |
| 5 min to 15 min | 328 | 65.6 |
| 15 min to 1 h | 41 | 15.9 |
| 1 h to 1 d | 9 | 27.6 |
| over 1 d | 12 | 1,802.8 |

Longest gaps:

| gap_start_utc | gap_end_utc | length_hours |
|---|---|---|
| 2014-01-24 01:56 | 2014-03-06 16:23 | 998.4 |
| 2015-05-10 23:36 | 2015-05-19 15:10 | 207.6 |
| 2015-06-10 13:19 | 2015-06-18 01:39 | 180.3 |
| 2015-04-03 01:43 | 2015-04-07 10:18 | 104.6 |
| 2015-03-22 08:15 | 2015-03-24 15:23 | 55.1 |
| 2014-08-30 12:00 | 2014-09-01 16:55 | 52.9 |
| 2015-05-24 10:09 | 2015-05-26 12:09 | 50.0 |
| 2014-10-27 00:05 | 2014-10-28 13:46 | 37.7 |
| 2015-03-31 04:22 | 2015-04-01 16:26 | 36.1 |
| 2015-03-15 10:02 | 2015-03-16 16:16 | 30.2 |
<!-- /AUTO:s1_gaps -->

## 4. Clock and time zone check

The file has a Unix timestamp and a human-readable time. The table shows, for each month, the share of rows where the readable time equals the Unix time read as UTC, and the share where it equals UK local time. In winter the two are identical. In summer (British Summer Time, one hour ahead) they differ, so the summer rows show which clock the readable column uses.

<!-- AUTO:s1_clock -->
| month | rows | matches_utc | matches_local | matches_neither |
|---|---|---|---|---|
| 2013-10 | 320,301 | 1.000 | 0.223 | 0.000 |
| 2013-11 | 412,163 | 1.000 | 1.000 | 0.000 |
| 2013-12 | 438,858 | 1.000 | 1.000 | 0.000 |
| 2014-01 | 324,999 | 1.000 | 1.000 | 0.000 |
| 2014-03 | 362,753 | 1.000 | 0.924 | 0.000 |
| 2014-04 | 429,965 | 1.000 | 0.000 | 0.000 |
| 2014-05 | 444,637 | 1.000 | 0.000 | 0.000 |
| 2014-06 | 464,384 | 1.000 | 0.000 | 0.000 |
| 2014-07 | 759,265 | 1.000 | 0.000 | 0.000 |
| 2014-08 | 692,099 | 1.000 | 0.000 | 0.000 |
| 2014-09 | 672,333 | 1.000 | 0.000 | 0.000 |
| 2014-10 | 352,649 | 1.000 | 0.160 | 0.000 |
| 2014-11 | 375,775 | 1.000 | 1.000 | 0.000 |
| 2014-12 | 383,119 | 1.000 | 1.000 | 0.000 |
| 2015-01 | 396,705 | 1.000 | 1.000 | 0.000 |
| 2015-02 | 361,199 | 1.000 | 1.000 | 0.000 |
| 2015-03 | 341,466 | 1.000 | 0.921 | 0.000 |
| 2015-04 | 314,856 | 1.000 | 0.000 | 0.000 |
| 2015-05 | 260,976 | 1.000 | 0.000 | 0.000 |
| 2015-06 | 289,792 | 1.000 | 0.000 | 0.000 |
| 2015-07 | 120,469 | 1.000 | 0.000 | 0.000 |
<!-- /AUTO:s1_clock -->

**Decision:** the Unix column is the master clock and is read as UTC. The readable column is not used for joins. UK local time is used only to describe behaviour (hour of day, weekday), because people wash by the wall clock.

## 5. Cleaning rules

The rules below are written from the configuration cells of the notebook, so the text always matches what ran.

<!-- AUTO:s1_rules -->
- **Clock.** The Unix column is read as UTC and is the master clock. The 1-minute grid is in UTC. UK local time (Europe/London) is used only for behaviour plots in Section 2.
- **Order.** Rows are sorted by Unix time (stable sort).
- **Duplicates.** Rows with the same Unix timestamp are combined with rule `mean`: readings with the same timestamp describe the same moment, so averaging them is the least biased choice.
- **Impossible values become missing, not zero.** Appliance readings above 4000 W (sensor limit), aggregate above 23000 W (about a 100 A supply), and negative power. Replaced counts: aggregate 62, appliance_1 787, appliance_2 35, appliance_3 116, appliance_4 1,543, appliance_5 192, appliance_6 33, appliance_7 373, appliance_8 151, appliance_9 43.
- **Resample.** Mean of all readings inside each 60-second bucket. A bucket with no reading stays empty.
- **Short gaps.** Empty runs of up to 5 minutes are filled with `ffill` (the official pipeline fills under 2 minutes with a forward fill). Longer runs are never partly filled.
- **Long outages.** Runs longer than 5 minutes stay empty and are flagged in the `outage` column so later steps can exclude them.
<!-- /AUTO:s1_rules -->

Why these choices:

- **Impossible values become missing, not zero.** A zero looks like "machine off". Missing says "we do not know".
- **Short gaps are filled, long gaps are not.** A gap of a few minutes is a reading dropout, small next to a wash cycle that lasts over an hour. Filling keeps cycles in one piece. A long gap hides what happened, so it stays empty and flagged. The gap table in section 3 shows how many gaps fall on each side of the limit.
- **Never partly fill a long gap.** The fill function fills a run completely or not at all.
- **Mean when resampling.** Average power over a minute times 1 minute equals energy, so energy is preserved.

Result of cleaning:

<!-- AUTO:s1_cleaning_summary -->
- Rows read: 8,518,763. After combining duplicate timestamps: 7,307,715.
- 1-minute grid: 920,031 minutes. Minutes with no reading at all: 115,132.
- Minutes filled as short gaps: 7,386. Minutes flagged as outage: 114,278 (12.42% of the grid).
<!-- /AUTO:s1_cleaning_summary -->

## 6. Before and after

<!-- AUTO:s1_figures -->
![House 1, full range, before (left) and after (right) cleaning.](outputs/figures/s1_house1_full_range.png)

*House 1, full range, before (left) and after (right) cleaning.*

![House 1, one day (2015-02-08), before and after cleaning.](outputs/figures/s1_house1_zoom_day.png)

*House 1, one day (2015-02-08), before and after cleaning.*
<!-- /AUTO:s1_figures -->

> **My reading:** _after viewing the plots, write one or two sentences on what changed (spikes removed, outages marked, shape preserved)._

## 7. Check against the official cleaned House 1

My cleaned series is lined up with the official one at 1-minute resolution, on minutes where both have data. The second table shifts my series by whole hours, month by month, to detect a clock offset (a one-hour shift in summer would show as a lower error at plus or minus one hour).

<!-- AUTO:s1_official -->
| channel | minutes_compared | mean_abs_diff_w | median_abs_diff_w | correlation | within_5w_pct | mine_empty_official_has_value | official_empty_mine_has_value |
|---|---|---|---|---|---|---|---|
| aggregate | 802,727 | 89.637 | 0.250 | 0.768 | 66.107 | 986 | 3026 |
| appliance_1 | 801,462 | 12.991 | 0.000 | 0.695 | 82.003 | 2251 | 3019 |
| appliance_2 | 800,679 | 5.333 | 0.000 | 0.768 | 87.397 | 3034 | 2965 |
| appliance_3 | 801,312 | 8.509 | 0.000 | 0.760 | 86.769 | 2401 | 3023 |
| appliance_4 | 802,066 | 1.720 | 0.000 | 0.630 | 99.502 | 1647 | 2784 |
| appliance_5 | 796,575 | 5.448 | 0.000 | 0.773 | 98.383 | 7138 | 3014 |
| appliance_6 | 801,934 | 5.937 | 0.000 | 0.735 | 99.526 | 1779 | 2897 |
| appliance_7 | 802,712 | 0.911 | 0.000 | 0.896 | 96.636 | 1001 | 3030 |
| appliance_8 | 801,812 | 1.826 | 0.000 | 0.820 | 93.697 | 1901 | 3021 |
| appliance_9 | 705,902 | 2.214 | 0.000 | 0.988 | 99.230 | 97811 | 2468 |

Aggregate MAE against the official file when my series is shifted by whole hours (UK local months):

| month | MAE at shift -1 h | MAE at shift +0 h | MAE at shift +1 h | best shift (h) |
|---|---|---|---|---|
| 2013-10 | 84.26 | 133.12 | 233.72 | -1 |
| 2013-11 | 420.19 | 5.35 | 419.20 | 0 |
| 2013-12 | 537.72 | 7.52 | 537.74 | 0 |
| 2014-01 | 468.90 | 7.85 | 469.69 | 0 |
| 2014-03 | 262.86 | 25.03 | 292.10 | 0 |
| 2014-04 | 2.11 | 283.68 | 309.34 | -1 |
| 2014-05 | 2.49 | 209.09 | 227.82 | -1 |
| 2014-06 | 4.17 | 271.51 | 292.18 | -1 |
| 2014-07 | 39.62 | 277.64 | 288.27 | -1 |
| 2014-08 | 34.96 | 239.15 | 253.34 | -1 |
| 2014-09 | 27.89 | 221.49 | 253.72 | -1 |
| 2014-10 | 236.08 | 3.11 | 235.89 | 0 |
| 2014-11 | 300.69 | 4.01 | 300.54 | 0 |
| 2014-12 | 485.07 | 9.25 | 485.19 | 0 |
| 2015-01 | 434.89 | 9.29 | 433.95 | 0 |
| 2015-02 | 529.63 | 6.73 | 529.56 | 0 |
| 2015-03 | 351.69 | 2.20 | 351.68 | 0 |
| 2015-04 | 411.03 | 2.09 | 411.34 | 0 |
| 2015-05 | 287.54 | 1.13 | 287.57 | 0 |
| 2015-06 | 161.26 | 0.68 | 161.40 | 0 |
| 2015-07 | 257.13 | 1.25 | 256.88 | 0 |
<!-- /AUTO:s1_official -->

Expected sources of difference that are not errors: the official file writes long gaps as zeros while mine leaves them empty; the official fill rule is shorter than mine; rounding and averaging order differ. Large differences outside outage minutes would be a problem to investigate.

## 8. Official cleaned data: outages and coverage

The official files turn long gaps into zeros. To avoid reading an outage as "machine off", a stretch where the aggregate is exactly zero for the number of minutes set in `config.CLEAN_OUTAGE_MIN_RUN_MIN`, and minutes missing from the file, are marked as outage and set to empty. Cycles touching them are dropped.

Coverage of every candidate home (outage share, `Issues` share, exactly-zero share, cycles found):

<!-- AUTO:s2_availability_all -->
| house | channel | first_day | last_day | span_days | observed_days | observed_hours | outage_pct | issue_flag_pct | exactly_zero_pct | at_or_below_20w_pct | cycles | cycles_on_observed_days | cycles_per_observed_day |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 2013-10-09 | 2015-07-10 | 639.00 | 554 | 13,396.22 | 12.64 | 2.08 | 97.56 | 98.12 | 375 | 370 | 0.67 |
| 2 | 2 | 2013-09-17 | 2015-05-28 | 617.40 | 460 | 11,169.40 | 24.62 | 2.01 | 94.39 | 95.32 | 307 | 300 | 0.65 |
| 3 | 6 | 2013-09-25 | 2015-06-02 | 614.60 | 538 | 13,073.32 | 11.38 | 7.73 | 93.11 | 94.34 | 627 | 624 | 1.16 |
| 5 | 3 | 2013-09-26 | 2015-07-06 | 648.30 | 578 | 14,106.22 | 9.34 | 8.38 | 52.12 | 92.25 | 717 | 707 | 1.22 |
| 6 | 2 | 2013-11-28 | 2015-06-28 | 577.40 | 482 | 11,744.72 | 15.25 | 2.06 | 97.43 | 98.12 | 117 | 116 | 0.24 |
| 7 | 5 | 2013-11-01 | 2015-07-08 | 613.20 | 529 | 12,864.97 | 12.58 | 4.64 | 74.86 | 91.63 | 828 | 808 | 1.53 |
| 8 | 4 | 2013-11-01 | 2015-05-11 | 555.10 | 493 | 11,953.68 | 10.27 | 1.72 | 84.05 | 96.68 | 359 | 354 | 0.72 |
| 9 | 3 | 2013-12-17 | 2015-07-08 | 568.10 | 476 | 11,536.40 | 15.38 | 2.39 | 90.64 | 97.32 | 239 | 238 | 0.50 |
| 10 | 5 | 2013-11-20 | 2015-06-30 | 587.00 | 511 | 12,509.72 | 11.20 | 1.86 | 90.22 | 91.27 | 580 | 566 | 1.11 |
| 11 | 3 | 2014-06-03 | 2015-06-30 | 392.20 | 343 | 8,380.82 | 10.95 | 1.94 | 92.86 | 98.65 | 80 | 77 | 0.22 |
| 13 | 3 | 2014-01-17 | 2015-05-31 | 498.50 | 371 | 9,206.72 | 23.05 | 4.00 | 84.88 | 94.79 | 329 | 315 | 0.85 |
| 15 | 3 | 2013-12-17 | 2015-07-08 | 567.40 | 479 | 11,756.35 | 13.66 | 1.62 | 96.14 | 97.07 | 252 | 247 | 0.52 |
<!-- /AUTO:s2_availability_all -->

Washing-machine channel check. For each home, all nine channels with power statistics. The row marked `mapped_as_washer` should look like a washing machine: a high maximum from the heating element and a plausible count of cycles of about an hour.

<!-- AUTO:s2_channel_check -->
| house | channel | mapped_as_washer | mean_w | p99_w | max_w | on_pct | cycles_by_rule | median_cycle_min |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | False | 17.7 | 84.6 | 3,072.0 | 20.2 | 5490 | 31.0 |
| 1 | 2 | False | 16.7 | 56.4 | 2,099.0 | 30.5 | 1054 | 28.0 |
| 1 | 3 | False | 29.1 | 79.9 | 532.1 | 35.6 | 11000 | 26.0 |
| 1 | 4 | False | 1.9 | 0.0 | 2,688.9 | 0.3 | 45 | 21.0 |
| 1 | 5 | True | 10.9 | 127.0 | 2,461.8 | 1.6 | 375 | 33.0 |
| 1 | 6 | False | 11.2 | 0.0 | 2,375.9 | 0.7 | 159 | 34.0 |
| 1 | 7 | False | 2.5 | 36.7 | 2,049.0 | 7.1 | 562 | 76.0 |
| 1 | 8 | False | 5.9 | 38.4 | 1,194.7 | 15.3 | 891 | 97.0 |
| 1 | 9 | False | 67.4 | 1,021.5 | 2,086.9 | 6.2 | 176 | 302.0 |
| 2 | 1 | False | 35.9 | 146.8 | 995.8 | 30.5 | 6499 | 35.0 |
| 2 | 2 | True | 18.1 | 208.9 | 2,250.6 | 3.5 | 307 | 97.0 |
| 2 | 3 | False | 60.5 | 2,206.6 | 2,318.8 | 5.8 | 429 | 116.0 |
| 2 | 4 | False | 3.9 | 49.7 | 796.4 | 6.7 | 744 | 60.0 |
| 2 | 5 | False | 3.2 | 0.0 | 1,216.3 | 0.6 | 40 | 21.0 |
| 2 | 6 | False | 1.5 | 0.0 | 2,048.0 | 0.2 | 19 | 18.0 |
| 2 | 7 | False | 1.7 | 18.0 | 341.3 | 0.2 | 2 | 216.5 |
| 2 | 8 | False | 23.0 | 839.6 | 3,026.2 | 1.0 | 82 | 18.0 |
| 2 | 9 | False | 0.4 | 0.0 | 455.1 | 0.5 | 59 | 32.0 |
| 3 | 1 | False | 1.7 | 0.0 | 1,561.1 | 0.2 | 13 | 19.0 |
| 3 | 2 | False | 53.1 | 241.6 | 2,048.0 | 46.2 | 4796 | 54.0 |
| 3 | 3 | False | 36.3 | 99.0 | 2,137.0 | 36.7 | 6203 | 16.0 |
| 3 | 4 | False | 55.1 | 2,245.8 | 2,671.4 | 3.6 | 662 | 44.0 |
| 3 | 5 | False | 49.3 | 2,122.6 | 2,585.5 | 3.7 | 424 | 74.0 |
| 3 | 6 | True | 28.6 | 1,769.1 | 2,592.0 | 5.0 | 627 | 66.0 |
| 3 | 7 | False | 48.3 | 145.0 | 1,783.4 | 29.9 | 1363 | 107.0 |
| 3 | 8 | False | 2.7 | 0.0 | 2,248.0 | 0.6 | 58 | 23.0 |
| 3 | 9 | False | 19.6 | 1,051.9 | 2,240.0 | 1.3 | 57 | 18.0 |
| 5 | 1 | False | 59.7 | 381.5 | 901.0 | 47.3 | 6896 | 19.0 |
| 5 | 2 | False | 89.3 | 1,978.0 | 3,922.0 | 10.1 | 433 | 112.0 |
| 5 | 3 | True | 31.6 | 777.7 | 2,344.1 | 7.0 | 717 | 45.0 |
| 5 | 4 | False | 58.0 | 2,336.8 | 2,640.4 | 8.2 | 728 | 114.0 |
| 5 | 5 | False | 41.6 | 155.5 | 2,142.0 | 34.8 | 304 | 83.0 |
| 5 | 6 | False | 15.6 | 96.0 | 448.0 | 18.4 | 695 | 130.0 |
| 5 | 7 | False | 27.5 | 1,356.5 | 2,875.9 | 4.8 | 630 | 35.0 |
| 5 | 8 | False | 22.4 | 776.5 | 2,972.0 | 1.1 | 64 | 17.5 |
| 5 | 9 | False | 6.1 | 0.0 | 2,514.1 | 0.5 | 30 | 17.0 |
| 6 | 1 | False | 20.2 | 62.5 | 1,131.4 | 29.9 | 1127 | 24.0 |
| 6 | 2 | True | 7.1 | 102.8 | 2,185.0 | 1.6 | 117 | 129.0 |
| 6 | 3 | False | 10.8 | 63.1 | 2,303.1 | 1.1 | 85 | 99.0 |
| 6 | 4 | False | 65.6 | 203.2 | 2,044.0 | 30.9 | 652 | 216.0 |
| 6 | 5 | False | 38.6 | 129.3 | 1,408.0 | 21.7 | 980 | 107.0 |
| 6 | 6 | False | 8.0 | 24.8 | 1,621.1 | 1.2 | 186 | 21.0 |
| 6 | 7 | False | 23.4 | 1,072.6 | 2,754.2 | 1.2 | 24 | 16.0 |
| 6 | 8 | False | 2.9 | 0.0 | 1,952.3 | 0.4 | 20 | 18.5 |
| 6 | 9 | False | 13.6 | 95.3 | 948.0 | 7.8 | 663 | 52.0 |
| 7 | 1 | False | 15.6 | 82.5 | 982.7 | 17.5 | 2016 | 20.0 |
| 7 | 2 | False | 45.0 | 106.0 | 1,636.0 | 41.3 | 9628 | 18.0 |
| 7 | 3 | False | 1.4 | 48.9 | 2,025.3 | 1.4 | 16 | 28.5 |
| 7 | 4 | False | 71.9 | 3,225.1 | 3,572.1 | 3.1 | 571 | 40.0 |
| 7 | 5 | True | 38.0 | 2,008.8 | 2,233.7 | 7.3 | 828 | 60.0 |
| 7 | 6 | False | 62.9 | 2,156.3 | 2,374.7 | 6.1 | 638 | 91.0 |
| 7 | 7 | False | 11.0 | 51.0 | 631.5 | 20.3 | 1154 | 124.0 |
| 7 | 8 | False | 2.6 | 0.0 | 1,094.4 | 0.3 | 24 | 17.0 |
| 7 | 9 | False | 8.7 | 0.0 | 2,333.1 | 0.5 | 25 | 17.0 |
| 8 | 1 | False | 9.0 | 51.9 | 2,605.0 | 17.2 | 272 | 29.0 |
| 8 | 2 | False | 22.1 | 89.2 | 2,559.0 | 25.1 | 6023 | 18.0 |
| 8 | 3 | False | 6.0 | 1.0 | 2,210.6 | 0.7 | 100 | 64.0 |
| 8 | 4 | True | 29.3 | 2,180.4 | 2,521.1 | 3.0 | 359 | 60.0 |
| 8 | 5 | False | 1.9 | 0.0 | 2,111.1 | 0.3 | 19 | 17.0 |
| 8 | 6 | False | 19.5 | 93.5 | 790.3 | 7.6 | 397 | 66.0 |
| 8 | 7 | False | 25.3 | 158.2 | 2,205.0 | 17.3 | 916 | 89.5 |
| 8 | 8 | False | 9.8 | 26.2 | 2,050.0 | 1.1 | 134 | 22.0 |
| 8 | 9 | False | 20.5 | 581.7 | 2,915.1 | 1.0 | 40 | 16.0 |
| 9 | 1 | False | 46.0 | 225.7 | 3,106.0 | 43.0 | 11322 | 19.0 |
| 9 | 2 | False | 37.9 | 1,404.1 | 2,719.0 | 3.1 | 254 | 106.0 |
| 9 | 3 | True | 15.0 | 170.1 | 2,371.5 | 2.3 | 239 | 74.0 |
| 9 | 4 | False | 48.0 | 2,187.4 | 2,313.7 | 5.6 | 347 | 132.0 |
| 9 | 5 | False | 26.5 | 119.6 | 333.4 | 15.9 | 591 | 195.0 |
| 9 | 6 | False | 1.6 | 0.0 | 1,433.6 | 0.2 | 26 | 16.0 |
| 9 | 7 | False | 27.2 | 1,332.9 | 2,878.8 | 1.2 | 57 | 16.0 |
| 9 | 8 | False | 6.6 | 15.0 | 232.6 | 0.0 | 0 |  |
| 9 | 9 | False | 8.2 | 30.0 | 2,074.0 | 1.3 | 50 | 111.5 |
| 10 | 1 | False | 12.3 | 97.2 | 824.3 | 14.0 | 251 | 197.0 |
| 10 | 2 | False | 15.4 | 75.5 | 2,292.4 | 18.2 | 5006 | 25.0 |
| 10 | 3 | False | 43.9 | 84.3 | 776.7 | 55.3 | 4855 | 36.0 |
| 10 | 4 | False | 23.7 | 123.3 | 1,024.0 | 28.2 | 4706 | 31.0 |
| 10 | 5 | True | 32.4 | 1,851.3 | 2,191.6 | 7.8 | 580 | 120.0 |
| 10 | 6 | False | 137.0 | 1,808.2 | 2,146.7 | 10.3 | 451 | 83.0 |
| 10 | 7 | False | 55.8 | 133.1 | 1,185.3 | 88.6 | 7 | 135.0 |
| 10 | 8 | False | 3.1 | 0.0 | 1,239.4 | 0.5 | 42 | 19.0 |
| 10 | 9 | False | 2.9 | 4.1 | 2,126.4 | 0.4 | 34 | 71.0 |
| 11 | 1 | False | 9.0 | 37.8 | 2,836.1 | 16.9 | 164 | 36.0 |
| 11 | 2 | False | 21.7 | 94.9 | 611.9 | 23.8 | 2964 | 31.0 |
| 11 | 3 | True | 6.5 | 64.0 | 2,427.0 | 1.2 | 80 | 97.0 |
| 11 | 4 | False | 5.7 | 0.0 | 3,006.5 | 0.6 | 41 | 91.0 |
| 11 | 5 | False | 3.2 | 36.6 | 427.1 | 2.4 | 127 | 74.0 |
| 11 | 6 | False | 3.4 | 2.0 | 1,142.4 | 0.3 | 18 | 24.5 |
| 11 | 7 | False | 21.8 | 1,073.6 | 2,179.2 | 1.4 | 80 | 17.0 |
| 11 | 8 | False | 11.5 | 12.6 | 52.6 | 0.0 | 0 |  |
| 11 | 9 | False | 3.4 | 20.7 | 465.2 | 4.4 | 206 | 94.5 |
| 13 | 1 | False | 6.1 | 205.9 | 2,048.0 | 3.1 | 105 | 137.0 |
| 13 | 2 | False | 31.7 | 1,529.0 | 2,048.0 | 3.2 | 107 | 87.0 |
| 13 | 3 | True | 22.1 | 441.2 | 2,336.5 | 4.0 | 329 | 68.0 |
| 13 | 4 | False | 23.4 | 1,829.3 | 1,963.0 | 1.3 | 152 | 53.0 |
| 13 | 5 | False | 64.6 | 2,460.0 | 2,877.0 | 8.2 | 65 | 224.0 |
| 13 | 6 | False | 61.6 | 173.4 | 2,048.0 | 34.7 | 361 | 126.0 |
| 13 | 7 | False | 40.0 | 156.7 | 2,109.0 | 56.7 | 176 | 92.0 |
| 13 | 8 | False | 4.7 | 1.0 | 2,049.0 | 0.3 | 14 | 18.5 |
| 13 | 9 | False | 17.1 | 19.0 | 2,726.0 | 0.8 | 10 | 16.5 |
| 15 | 1 | False | 24.6 | 88.5 | 682.7 | 27.6 | 7218 | 23.0 |
| 15 | 2 | False | 11.5 | 0.0 | 2,683.9 | 0.7 | 64 | 80.0 |
| 15 | 3 | True | 17.2 | 256.0 | 2,359.7 | 2.5 | 252 | 91.0 |
| 15 | 4 | False | 1.4 | 0.0 | 2,137.9 | 0.2 | 18 | 88.0 |
| 15 | 5 | False | 1.0 | 21.1 | 460.8 | 1.0 | 74 | 74.0 |
| 15 | 6 | False | 17.8 | 71.1 | 1,137.8 | 22.0 | 720 | 205.0 |
| 15 | 7 | False | 2.6 | 1.0 | 2,049.0 | 0.2 | 16 | 21.0 |
| 15 | 8 | False | 11.4 | 0.0 | 2,975.2 | 0.5 | 11 | 15.0 |
| 15 | 9 | False | 0.3 | 0.0 | 1,118.2 | 0.0 | 2 | 70.5 |
<!-- /AUTO:s2_channel_check -->

## 9. Remaining concerns

- **Washer mapping comes from the readme table.** It must be verified with the channel check above.
- **Zero-run outage rule is a heuristic.** A real zero aggregate for several minutes is unlikely in an occupied home, but a power cut and a data dropout look the same. For House 1 the raw file lets me compare the rule with real gaps.
- **Sensor timing.** IAM timestamps are the server receipt time, so appliance readings can lag the aggregate by up to about 7 seconds. Averaging to 1 minute reduces the effect and does not remove it.
- **Aggregate meter quality.** The aggregate meter does not measure voltage and has roughly 6% error, so small appliance loads inside it are hard to see.
- **Aggregate and appliance disagree.** The `Issues` flag marks minutes where appliances sum to more than the aggregate. They are excluded from training and scoring (`EXCLUDE_ISSUE_MINUTES`).
- **Solar homes** (3, 11, 21) are excluded from the model because the aggregate mixes consumption and generation.
- **One plug is not always one appliance.** A plug can be moved or shared. Homes with two washing machines (House 4) or a washer-dryer are left out.
- **Only 1 minute and slower are available to the model.** Sub-minute edges of a cycle are lost after averaging.
