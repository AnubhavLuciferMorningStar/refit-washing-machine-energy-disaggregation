# REFIT washing-machine disaggregation

Take-home for Flock Energy (junior data scientist). Clean raw REFIT smart-meter data, study washing-machine use, and estimate washing-machine power from the whole-home signal.

## What I built

- A pipeline that cleans raw House 1 to 1-minute data, flags outages, and checks itself against the official cleaned file.
- An exploratory analysis of washing-machine use in the best-covered homes, with a stated cycle rule and a sensitivity check.
- A gradient boosting model that estimates washing-machine power at 1-minute resolution from the **aggregate signal and the clock only**, scored against two baselines on homes it has never seen and on later months.
- Four documents (this file, `DATA.md`, `RESULTS.md`, `Recommendation.md`) whose tables, numbers and figure links are filled in by the code, so they cannot drift from the results.

Every threshold, house list and path is set once, in the configuration cells near the top of [`REFIT_Analysis.ipynb`](REFIT_Analysis.ipynb). Nothing numeric is typed inside the analysis code.

## Repo map

```
Flock-REFIT-Assignment/
  REFIT_Analysis.ipynb      the whole project, run top to bottom
  README.md                 this file
  DATA.md                   raw-data coverage, quality findings, cleaning rules
  RESULTS.md                EDA, model results, failure cases
  Recommendation.md         practical use, limits, 15 and 30 minute question
  requirements.txt
  .gitignore
  data/                     not committed
    raw/                    REFIT_RAW_081116.7z and the extracted raw CSV files
    cleaned/                CLEAN_REFIT_081116.7z, the extracted CSV files, the official README
    processed/              1-minute caches written by the notebook
  outputs/                  written by the notebook
    figures/  tables/  auto/
```

How the notebook is organised:

| Part of the notebook | What it does |
|---|---|
| Configuration | Paths, thresholds, washer channel per house, split design, model grid |
| Download and README | Fetches and extracts the two archives and prints the official cleaned-data README |
| Shared helpers | Gap filling, file reading, plotting, table and text helpers, 1-minute cache for the official files |
| Section 1 | Inspect and clean raw House 1, before and after plots, comparison with the official file |
| Section 2 | Cycle rule, availability, cycle statistics, usage patterns, plots |
| Section 3 | Model inputs, splits, baselines, tuning, metrics, actual-vs-predicted plot, failure cases |
| Section 4 | Pilot sizing numbers behind `Recommendation.md` |
| Documents | Pastes the generated tables, sentences and figure links into the four `.md` files |

## Setup and run

```bash
python -m venv .venv && source .venv/bin/activate      # Python 3.10 or newer
pip install -r requirements.txt
jupyter lab REFIT_Analysis.ipynb                       # then Run All
```

The notebook downloads the two REFIT archives and the cleaned-data README into `data/raw` and `data/cleaned` on its first run (the files are large and are never committed). If your network blocks the host, download them by hand from the links in the `DOWNLOADS` cell and save them in those two folders. The notebook extracts the archives itself.

The last cells rewrite the generated parts of `README.md`, `DATA.md`, `RESULTS.md` and `Recommendation.md` in place, so commit those files after a full run.

**Before trusting any result:** check the washing-machine channel of each home. Compare `WASHER_CHANNEL` in the configuration with the official README printed in the notebook, and open `outputs/tables/s2_channel_check.csv`, which shows power statistics for all nine channels of every candidate home. A wrong mapping would silently give wrong results.

## Assumptions

- The Unix column is UTC and is the master clock. Behaviour analysis uses UK local time.
- One washing-machine channel per home. Washer-dryers, tumble dryers and the two-machine House 4 are left out (reasons are written beside `WASHER_CHANNEL` in the configuration).
- Cleaned-file zeros that sit inside a run of zero aggregate are outages, not "machine off" (rule and threshold in the configuration).
- Houses 3, 11 and 21 include solar in their aggregate, so they are kept out of the model.
- Minutes flagged `Issues` in the cleaned files (appliances sum to more than the aggregate) are excluded from training and scoring.

## Preprocessing decisions

Short version here, full reasoning and numbers in [`DATA.md`](DATA.md).

- Duplicate timestamps are averaged. Impossible values become missing, never zero. Resampling uses the mean.
- Gaps up to a set length are forward-filled. Longer gaps stay empty and carry an `outage` flag.
- A cycle that touches missing data is dropped, because its start or end is unknown.

## Validation design

Short version here, full detail in [`RESULTS.md`](RESULTS.md).

- **Primary:** split by home. Train, validation and test homes are different homes, chosen by a seeded shuffle. Test homes are scored once, after all tuning.
- **Secondary:** split by time inside each home (earlier months train, then validation, then test), with a gap of one window on each side of each boundary.
- No random shuffling of minutes. Averages, baseline profiles and the model are fitted on training data only. The model never sees any appliance channel. A unit test checks that changing every appliance channel leaves the features unchanged.

## Trade-offs

- Gradient boosting on window features is simple enough to explain line by line. A sequence-to-point neural network might score higher but would be harder to justify and validate in the time available.
- Using few homes keeps the study readable but makes per-home results noisy. Both split designs are shown so the reader can see how much that matters.
- Off-minutes are down-sampled in training for speed and weighted back up, which keeps totals unbiased.

## Research used

These are the sources the documents draw on for ideas. The code was written for this task and was not copied from public repositories. [Keep only the papers you have actually read, and adjust the right-hand column to what you really took from each.]

| Source | What I took from it |
|---|---|
| Murray, Stankovic, Stankovic (2017), *An electrical load measurements dataset of United Kingdom households from a two-year longitudinal study*, Scientific Data 4 | Dataset facts and known limitations listed in `DATA.md` |
| Zhang, Zhong, Wang, Goddard, Sutton (2018), *Sequence-to-point learning with neural networks for non-intrusive load monitoring* | The framing: a window of aggregate readings predicts the appliance power at the middle of the window. I used that window with gradient boosting instead of a neural network |
| Klemenjak, Makonin, Elmenreich (2020), *Towards comparability in NILM: on data and performance evaluation* | Report several metrics, per home, and test on homes the model has not seen |
| Huang, Knox, Bradbury, Collins, Newell (2017), *NILM system performance over a range of low frequency sampling rates* | Background for the 15 and 30 minute discussion in `Recommendation.md` |
| Batra et al. (2013), *The iAWE dataset* | Reference for what Indian household data looks like, used in the UK to India discussion |

## AI tools used

I used Claude (Anthropic) to draft the notebook code and the first version of the documents, working from the assignment brief and guide. I then ran everything myself.

[Edit this paragraph before submitting: say what you reviewed and changed, which results you checked by hand, and which parts you can explain line by line.]

Checks that guard against AI mistakes: the leakage check cell in Section 3 (it changes every appliance channel and confirms the model inputs do not move); the Section 1 comparison with the official cleaned file; and the channel check table.

## Possible improvements

- **Leave-one-home-out cross-validation.** With few homes, one train/test split is noisy. This would give a spread instead of a single number.
- **Fine-tune on each new home.** If the unseen-home scores are much lower than the later-months scores, a short calibration period per home is the likeliest fix.
- **Sequence-to-point neural network** as a comparison, once the simple model is validated.
- **Two-stage model** (detect "on", then estimate power) for the overlapping-load failure cases.
- **Real tariff windows** instead of the illustrative peak window (`PEAK_PERIOD_HOURS` in the configuration).
- **Test on 15 and 30 minute averages** of the same data to measure the loss from slower meters, instead of arguing it in words.
