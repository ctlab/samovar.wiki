# Reprofiling

After regenerated reads have been annotated, SAMOVAR trains a supervised model on those annotations. The regenerated read headers provide the known `true` taxid. The fitted model is then applied to the initial annotation tables.

Results are written to `reprofiled_annotations/`, including:

- `taxid_SAMOVAR`
- `taxid_SAMOVAR_confidence`
- `trained_model.joblib`
- `roc_comparison.png` when ROC comparison is available

## Built-in methods

```bash
# Default: train RF and AdaBoost, then keep the better hold-out model
samovar prepare --output_dir RUN --reprofiler ensemble

samovar prepare --output_dir RUN --reprofiler random_forest
samovar prepare --output_dir RUN --reprofiler adaboost
samovar prepare --output_dir RUN --reprofiler linear
```

`--ml` is an alias of `--reprofiler`. `--cores` sets the training threads. `--gpu` fits RandomForest and logistic regression with cuML when CUDA is available; AdaBoost stays on CPU.

| Method | Behaviour |
|---|---|
| `ensemble` | Trains random forest and AdaBoost, compares hold-out accuracy, and keeps the better model. |
| `random_forest` / `rf` | A 100-tree `RandomForestClassifier` over annotator votes and other features. |
| `adaboost` | An `AdaBoostClassifier` with 100 estimators. |
| `linear` | Logistic regression. Aliases are `logistic` and `logreg`. |

Extra options can be supplied to the selected method:

```bash
samovar prepare --output_dir RUN \
  --reprofiler linear \
  --flags linear "--C 1 --max-iter 500 --use-priors"
```

When `--use-priors` has abundance information for at least two taxa, the linear model uses balanced class weights.

## Inputs

| Input | Path | Role |
|---|---|---|
| Regenerated annotations | `regenerated_annotations/combined_annotation_table.csv` | Training features from annotator `taxID_*` and `feat_*` columns; target from `true`. |
| Regenerated abundance | `regenerated/.regenerated_abundance/*.csv` | Ground-truth community counts used to simulate the reads. Custom methods may use these for priors or calibration. |
| Initial annotations | `initial_annotations/*.annotation.csv` | Tables to which the trained model is applied. |

Numeric features (including read `length`) are used directly. Built-in reprofilers fit categorical dictionaries once on the regenerated training data and save a versioned schema in `trained_model.joblib` (`samovar_preprocessing_`). Prediction, CSV streaming, validation and permutation feature importance reuse that schema. A category keeps its code across samples, subsets, row order and chunks. CSV prediction reads categorical columns as strings, preserving values such as `"001"`.

`read_type` and assembly `MAG_ID` are always categorical. Other auxiliary features keep the numeric/categorical type selected at training time. Missing and previously unseen categories use `-1`; prediction does not extend or renumber the dictionaries. Missing numeric features use `0`. At prediction time, unanimous non-zero taxonomic votes override the fitted model.

Legacy models without a preprocessing schema remain usable when their only features are annotator taxids and `length`. Models with `read_type` or auxiliary features must be retrained from regenerated annotations. Even an all-numeric chunk cannot establish whether an old auxiliary feature was originally categorical, so these models fail explicitly rather than reconstructing a dictionary from prediction data. Unsupported saved schema versions also require retraining. Retrain at the `reprofile` checkpoint and recreate dependent predictions/reports. To preserve the original run, use `samovar branch --start-point reprofile RUN RUN-retrained`, then `prepare` and `exec` in that branch.

For assembly mapping, categorical encoding preserves an existing MAG identity; it does not establish biological equivalence. In `map-initial`, all initial samples share one stable MAG catalog per assembly annotator, and regenerated reads map back to that frozen reference. See [Assembly-based-annotation](Assembly-based-annotation).

If no usable training rows contain `true`, SAMOVAR can only pass through an existing truth column; it cannot learn a biological correction from unlabeled reads.

## Feature importance

Feature importance runs when the reprofiler is trained. The default hook examines the selected model; with an ensemble, `--feature-importance-all` examines every fitted model.

Outputs go to `feature_importance_plots/` and are included in MultiQC before the Reprofiled section. Disable the hook with:

```bash
samovar prepare --output_dir RUN --no-feature-importance
```

The scoring contract and output details are in [How-we-score](How-we-score).

## Custom reprofilers

Import a Python module or CLI with `--type ml`:

```bash
samovar tools import \
  -n my_reprofiler \
  --exec-path /path/to/my_reprofiler.py \
  --type ml \
  --pytest

samovar prepare --output_dir RUN --reprofiler my_reprofiler
```

The Python entry point is:

```python
def reprofile(regenerated, ground_truth, initial, config):
    ...
```

It returns a `ReprofileResult` containing the output tables and, when available, the fitted model. See [Custom-tools-import](Custom-tools-import) for the complete contract.

## Export after reprofiling

The default export stage processes the `taxid_SAMOVAR` columns and writes profiles under `exports/reprofiled/`. The default corrector is `logistic`, just as for per-annotator output. See [Annotation-export](Annotation-export).

For class balancing and generated-sample strategies, see [Oversampling-for-ML](Oversampling-for-ML).
