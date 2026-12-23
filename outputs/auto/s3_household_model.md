- Features per minute: **79** (aggregate window, rolling statistics, jumps, clock). Training rows after off-minute sampling: 526,613.
- Chosen on validation (RMSE): `{'learning_rate': 0.05, 'max_leaf_nodes': 15}`. Predictions below **50 W** are set to 0 (also chosen on validation).

Validation results for each setting tried:

| learning_rate | max_leaf_nodes | val_rmse_w | val_mae_w | val_f1 |
|---|---|---|---|---|
| 0.050 | 15 | 199.481 | 39.969 | 0.229 |
| 0.050 | 31 | 202.082 | 40.666 | 0.239 |
| 0.100 | 15 | 200.626 | 39.294 | 0.240 |
| 0.100 | 31 | 204.494 | 41.228 | 0.247 |
