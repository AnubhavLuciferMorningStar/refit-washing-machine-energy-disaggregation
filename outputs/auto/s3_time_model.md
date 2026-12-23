- Features per minute: **79** (aggregate window, rolling statistics, jumps, clock). Training rows after off-minute sampling: 585,573.
- Chosen on validation (RMSE): `{'learning_rate': 0.1, 'max_leaf_nodes': 31}`. Predictions below **50 W** are set to 0 (also chosen on validation).

Validation results for each setting tried:

| learning_rate | max_leaf_nodes | val_rmse_w | val_mae_w | val_f1 |
|---|---|---|---|---|
| 0.050 | 15 | 141.692 | 29.505 | 0.380 |
| 0.050 | 31 | 139.020 | 28.379 | 0.395 |
| 0.100 | 15 | 140.371 | 28.676 | 0.392 |
| 0.100 | 31 | 138.123 | 27.842 | 0.405 |
