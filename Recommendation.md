# Recommendation: washing-machine disaggregation for Flock Energy

Numbers are pasted in from the notebook by its last cells. Check each claim against them. If a number disagrees with a sentence, change the sentence.

## What the model is for

On homes the model never saw:

<!-- AUTO:s3_household_headline -->
- **Pooled over test homes:** gradient boosting MAE 21.8 W, RMSE 145.1 W, F1 for 'machine on' 0.39, energy error -36.3%. Hour-of-day profile: MAE 35.8 W, RMSE 183.9 W, F1 0.12, energy error -18.1%. Always-off: MAE 20.9 W.
- **Per home (gradient boosting):** F1 ranges from 0.39 to 0.39; energy error from -76.2% to -22.0%.
- **Cycles:** the model's predicted signal finds 68% of real cycles with 6% of its predicted cycles being real; median cycle-energy error 70%.
<!-- /AUTO:s3_household_headline -->

<!-- AUTO:s3_household_pooled -->
| method | mae_w | rmse_w | energy_error_pct | precision | recall | f1 | daily_energy_mae_wh |
|---|---|---|---|---|---|---|---|
| always off | 20.94 | 185.26 | -100.00 |  | 0.00 | 0.00 | 473.81 |
| hour-of-day profile | 35.78 | 183.91 | -18.12 | 0.07 | 0.58 | 0.12 | 417.02 |
| gradient boosting | 21.81 | 145.10 | -36.30 | 0.45 | 0.34 | 0.39 | 251.54 |
<!-- /AUTO:s3_household_pooled -->

**Suitable**

- Population-level insight: when washes start, energy per wash, share of washes in the peak window. Errors partly cancel across many homes.
- Choosing which customers to target for a time-shifting offer.
- Tracking a group-level shift in wash timing before and after an offer.

**Not suitable**

- Billing-grade per-home numbers. Per-home errors vary (per-home table in `RESULTS.md`).
- Single-cycle claims in a new home without testing there first.
- Real-time control. The model window uses future readings, so it works on past data only.
- Homes with solar in the aggregate (Houses 3, 11, 21), which were not modelled.

## Section 4 answers

### Opportunity: move washes out of the evening peak

Washing machines are schedulable and often started out of habit, so a time-of-use nudge is realistic. Size of the prize:

<!-- AUTO:s4_opportunity -->
- Peak window used (illustrative): 16:00 to 20:00 UK time. Share of washes that start in it: 17% on average (range 1% to 38% across 6 homes).
- Typical home: 1.07 washes per observed day, median 546 Wh per wash. Energy that could move out of the window: about **0.77 kWh per home per week** if every peak wash moved.
- Sample size sketch: a home's measured peak share has noise from two sources, differences between homes (SD 14.0 points, from only 6 homes) and chance with few washes in a 56-day pilot (SD 4.8 points). Combined SD 14.8 points. To detect a 10 point drop with 80% power at alpha 0.05 (two-sided test on home-level shares), a two-arm pilot needs roughly **35 homes per arm**. Treat this as a floor, because 6 homes give a weak estimate of the between-home spread.
<!-- /AUTO:s4_opportunity -->

The peak window is illustrative. Replace `PEAK_PERIOD_HOURS` in the configuration cells of the notebook with the real tariff window.

### How I would measure whether it worked

- **Metric:** each home's share of washes starting in the peak window, estimated by the model.
- **Design:** randomised pilot. Treated homes get the offer, control homes do not, over the same weeks. Several baseline weeks per home first, so each home is its own reference.
- **Controls:** season and holidays (both arms measured in the same weeks); household size (record it and randomise within size groups); tariff changes (hold the tariff fixed or exclude affected homes).
- **Success threshold:** set before the pilot, for example the smallest drop that pays for the offer. The sample-size sketch above uses `MIN_DETECTABLE_SHIFT_PP`. A plug meter on the washer in a small sample of pilot homes would measure the model's timing error directly.

### Limitations

- **Overlapping signatures:** several heavy loads at once hide the washer (failure cases in `RESULTS.md`, B8).
- **Missing data:** outages and flagged minutes are excluded, so results describe observed time only.
- **Household differences:** machine type, habits and home size change the cycle shape. Only a few homes were used.
- **Measurement quality:** the aggregate meter has about 6% error and appliance timestamps can lag by about 7 seconds.
- **UK to India (to check against local data, for example iAWE):** top-loading and semi-automatic machines and cold-water washing change the signature; air conditioners and water heaters are big competing loads; hand washing and domestic help change timing; power cuts and voltage swings add outages; tariffs, slabs and smart-meter coverage differ. Plan: collect a small labelled set in a few Indian homes, fine-tune, and repeat the same tests before any rollout.

### If only 15 or 30 minute data were available

A wash lasts an hour or two, so at 15 or 30 minutes it covers only a few readings. Start and stop edges, the heating spike and the pauses are averaged away, and overlapping loads are harder to separate. Finding individual cycles becomes much harder, while estimating a day's or week's washing energy stays easier. Research (Huang et al., 2017) reports that accuracy falls as sampling slows, not smoothly and not equally for every appliance. Population patterns, such as the share of load in the peak window across many homes, would survive. Per-cycle claims and per-home timing would not. A direct test is to average the 1-minute data to 15 and 30 minutes and re-run the pipeline (listed under improvements in `README.md`).
