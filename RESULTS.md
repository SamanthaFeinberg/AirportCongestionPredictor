# Part 4 Results

Both temporal transformers were trained locally on the full eligible 2023–2024 data. Each uses the preceding 24 completed hours; only the network variant includes Part 2's horizon-specific upstream features. Checkpoints and alert thresholds were selected on 2025 validation data and frozen before Jan–Aug 2026 test predictions.

Adding network features changed held-out test AP by +0.0005 at +1h, -0.0001 at +2h, -0.0008 at +3h. These are descriptive differences from one seed.

## Held-out transformer performance

| model_name | horizon_h | scored_rows | average_precision | brier_score | precision | recall | f1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| transformer_local | 1 | 124759 | 0.8479 | 0.1177 | 0.7082 | 0.8091 | 0.7553 |
| transformer_local | 2 | 124759 | 0.8317 | 0.1237 | 0.7141 | 0.7735 | 0.7426 |
| transformer_local | 3 | 124759 | 0.8194 | 0.1278 | 0.6991 | 0.7703 | 0.7330 |
| transformer_network | 1 | 124759 | 0.8485 | 0.1176 | 0.7135 | 0.8018 | 0.7551 |
| transformer_network | 2 | 124759 | 0.8316 | 0.1239 | 0.7115 | 0.7727 | 0.7408 |
| transformer_network | 3 | 124759 | 0.8186 | 0.1283 | 0.6970 | 0.7724 | 0.7327 |

Average precision measures the precision–recall ranking across thresholds; higher is better. Brier score measures squared probability error; lower is better. F1 uses each model's frozen validation-selected cutoff. The test positive-event rate is about 34.6%; compare AP against that prevalence rather than 0.5.

## XGBoost comparison on validation data

| model_name | horizon_h | scored_rows | average_precision | brier_score | f1 |
| --- | --- | --- | --- | --- | --- |
| transformer_local | 1 | 188166 | 0.8129 | 0.1077 | 0.7185 |
| transformer_local | 2 | 188166 | 0.7912 | 0.1139 | 0.7023 |
| transformer_local | 3 | 188166 | 0.7734 | 0.1185 | 0.6911 |
| transformer_network | 1 | 188166 | 0.8158 | 0.1069 | 0.7215 |
| transformer_network | 2 | 188166 | 0.7938 | 0.1132 | 0.7043 |
| transformer_network | 3 | 188166 | 0.7764 | 0.1177 | 0.6932 |
| xgboost_local | 1 | 188166 | 0.8080 | 0.1091 | 0.7157 |
| xgboost_local | 2 | 188166 | 0.7852 | 0.1155 | 0.6991 |
| xgboost_local | 3 | 188166 | 0.7676 | 0.1202 | 0.6876 |

All rows in this comparison are common eligible forecast keys, and the supplied baseline's validation labels and validity flags were verified against the canonical labels. Part 3's saved dataset version is `unknown`, so its training provenance remains limited. These validation-selected results are not a held-out XGBoost comparison. Part 3 test predictions and network XGBoost artifacts were not supplied.

## Network minus local transformer

| split | horizon_h | average_precision_network_minus_local | brier_score_network_minus_local | f1_network_minus_local |
| --- | --- | --- | --- | --- |
| test | 1 | 0.0005 | -0.0001 | -0.0002 |
| test | 2 | -0.0001 | 0.0001 | -0.0018 |
| test | 3 | -0.0008 | 0.0005 | -0.0003 |
| validation | 1 | 0.0029 | -0.0008 | 0.0031 |
| validation | 2 | 0.0026 | -0.0007 | 0.0021 |
| validation | 3 | 0.0030 | -0.0007 | 0.0021 |

Positive AP/F1 differences favor the network variant; negative Brier differences favor it. The same architecture and training procedure were used, with a wider future-feature projection for network inputs. Checkpoints and cutoffs were selected independently per variant using the same rules. One training seed was used; no confidence interval or significance claim is attached to these descriptive differences.

## Model selection and reproducibility

- **local:** saved epoch 6 of 9; 28,113 parameters; training and validation selection took 9.2 minutes.
- **network:** saved epoch 6 of 9; 28,817 parameters; training and validation selection took 9.4 minutes.

The checkpoint update requires a validation BCE improvement greater than 0.0001; small changes within that tolerance do not replace the saved checkpoint. Both models reproduce the packaged CPU smoke predictions within absolute and relative tolerance 1e-5, and smoke predictions also agree with their corresponding full validation rows. Complete coverage, frozen-hash, and input-integrity results are in `artifacts/handoff_validation.json`.

The congestion definition excludes cancellations and insufficient-volume target intervals. Predictions remain present for those intervals but their labels are not scored. No architecture or threshold changes were made in response to test performance. The operational availability assumptions and other limits are documented in `README.md`.
