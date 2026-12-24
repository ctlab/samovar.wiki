# Reprofiling

After regenerated reads have been annotated, SAMOVAR trains a supervised model on those annotations. The regenerated read headers provide the known `true` taxid. The fitted model is then applied to the initial annotation tables.

Results are written to `reprofiled_annotations/`, including:

- `taxid_SAMOVAR`
- `taxid_SAMOVAR_confidence`
- `taxid_SAMOVAR_abstain_reason` (becomes `taxID_SAMOVAR_abstain_reason` after column canonicalization; written by `rfc2`)
- `trained_model.joblib`
- `roc_comparison.png` when ROC comparison is available

## Built-in methods

```bash
# Default: rfc2, 80 trees, confidence 2/3; CUDA when supported
samovar prepare --output_dir RUN

samovar prepare --output_dir RUN --reprofiler random_forest
samovar prepare --output_dir RUN --reprofiler rfc2 --no-gpu
samovar prepare --output_dir RUN --reprofiler linear
```

`--ml` is an alias of `--reprofiler`. `--cores` sets the training threads. `--gpu` requests cuML for supported RandomForest and logistic-regression models; AdaBoost remains CPU-only. `rfc2` uses CUDA when its configured cuML installation and device support it, otherwise it trains on CPU and reports why. `--no-gpu` forces the CPU forest.

| Method | Behaviour |
|---|---|
| `ensemble` | Explicit option: trains random forest and AdaBoost, compares hold-out accuracy, and keeps the better model. It is not the default. |
| `random_forest` / `rf` | A 100-tree `RandomForestClassifier` over annotator votes and eligible auxiliary features. |
| `rfc2` / `random_forest_2` | **Default.** An 80-tree forest with minimum class support 1 and confidence threshold 2/3. It uses cuML/CUDA when supported, otherwise CPU; `--no-gpu` forces CPU. An abstention is written as taxid `0` with a reason (`rare_class`, `low_confidence`, or `unknown_class`); confidence retains the model probability. |
| `adaboost` | An `AdaBoostClassifier` with 100 estimators. |
| `linear` | Logistic regression. Aliases are `logistic` and `logreg`. |

Extra options can be supplied to the selected method:

```bash
samovar prepare --output_dir RUN \
  --reprofiler linear \
  --flags linear "--C 1 --max-iter 500 --use-priors"
```

For `rfc2`, configure the forest and abstention thresholds using ML flags:

```bash
samovar prepare --output_dir RUN --reprofiler rfc2 \
  --flags ml "--n-estimators 100 --min-confidence 0.8 --min-class-count 2"
```

Without these flags, the defaults shown above apply. The fitted model stores
the effective settings for prediction.

When `--use-priors` has abundance information for at least two taxa, the linear model uses balanced class weights.

## Inputs

| Input | Path | Role |
|---|---|---|
| Regenerated annotations | `regenerated_annotations/combined_annotation_table.csv` | Training features from annotator `taxID_*` and `feat_*` columns; target from `true`. |
| Regenerated abundance | `regenerated/.regenerated_abundance/*.csv` | Ground-truth community counts used to simulate the reads. Custom methods may use these for priors or calibration. |
| Initial annotations | `initial_annotations/*.annotation.csv` | Tables to which the trained model is applied. |

Numeric features (including read `length`) are used directly. Built-in reprofilers fit categorical dictionaries once on the regenerated training data and save a versioned schema in `trained_model.joblib` (`samovar_preprocessing_`). Prediction, CSV streaming, validation and permutation feature importance reuse that schema. A category keeps its code across samples, subsets, row order and chunks. CSV prediction reads categorical columns as strings, preserving values such as `"001"`.

`read_type` and assembly `MAG_ID` are always categorical. Other auxiliary features keep the numeric/categorical type selected at training time. Missing and previously unseen categories use `-1`; prediction does not extend or renumber the dictionaries. Missing numeric features use `0`. Built-in reprofilers apply unanimous non-zero taxonomic-vote precedence at prediction. Imported reprofilers follow their own contract.

Legacy models without a preprocessing schema remain usable when their only features are annotator taxids and `length`. Models with `read_type` or auxiliary features must be retrained from regenerated annotations. Even an all-numeric chunk cannot establish whether an old auxiliary feature was originally categorical, so these models fail explicitly rather than reconstructing a dictionary from prediction data. Unsupported saved schema versions also require retraining. Retrain at the `reprofile` checkpoint and recreate dependent predictions/reports. To preserve the original run, use `samovar branch --start-point reprofile RUN RUN-retrained`, then `prepare` and `exec` in that branch.

For assembly mapping, categorical encoding preserves an existing MAG identity; it does not establish biological equivalence. In `map-initial`, all initial samples share one stable MAG catalog per assembly annotator, and regenerated reads map back to that frozen reference. See [Assembly-based-annotation](Assembly-based-annotation).

If no usable training rows contain `true`, model training fails: evaluation
truth is never copied into SAMOVAR predictions.

## Resampling the training table

To match selected initial-sample distributions before fitting, supply a YAML
file to `samovar prepare --resampling-config resampling.yaml`:

```yaml
tool: builtin
mode: separate
columns: [taxID_kraken2_0, length]
groups:
  - name: cohort_a
    samples: [sample_a, sample_b]
    dataset: regenerated
    size: 1000
```

Each group lists its initial samples, regenerated dataset and explicit number
of training rows. `mode` can also be set per group; it is `separate` or
`finetune`, and the selected reprofiler must support that mode. Matching
columns must exist in both tables; initial truth and SAMOVAR predictions are
not allowed. Single-database indexed and unindexed taxID names are reconciled.
The resampler draws complete regenerated rows with replacement. Its output
`reprofiled_annotations/resampled_training_table.csv` retains truth and draw
provenance; `resampling.json` records the solver, seed, support gaps and
residual mismatch. Native profiler outputs are not resampled by this operation.

The `.predictions.json` manifest lists the current prediction CSVs, so older
aggregates or samples cannot replace a newly fitted result. Training and
prediction CSVs have `*.artifact.json` sidecars declaring their kind,
completed row count, columns and file identity. Keep these records with the CSVs:
resume checks prediction schema and file integrity before trusting a completed
reprofile checkpoint. A missing or changed prediction record requires rerunning
`reprofile`; training tables are never prediction/report inputs. Reporting keeps
completed prediction CATs unchanged, including combined-only runs.

## Feature importance

Feature importance runs when the reprofiler is trained. The hook examines the selected model by default. `--feature-importance-all` scores every fitted model when more than one was trained.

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

For class balancing and generated-sample strategies, see [Oversampling for ML](Overampling-for-ML).

## Run lifecycle and portable reproduction

`samovar branch --start-point STEP SOURCE DEST` copies completed artifacts
before STEP and prepares an independent input configuration under `.log`.
Its manifest refers to copied reads, including library and routing metadata.
Imported profile/truth files and resampling configuration travel with the
branch. Prepare the branch and continue with `samovar exec`; source sample IDs
remain biological identities. Branch destinations cannot contain their source
or be inside it. Changing completed regeneration settings requires a branch
before regeneration, not silent reuse of old FASTQ.

A normal `samovar apply` uses its saved model without training on the new
sample. It clears the source run's input truth and membership. For routed
inputs provide `reads_manifest.tsv` in the new input directory, with the new
samples and pools. When the input is a generated run's `initial/` directory,
apply also reads that run's root `reads_manifest.tsv`, preserving library
identities for subsequent merges. Grouped models currently need an explicit new-sample group
assignment and cannot be applied by merely copying model files.

`samovar merge` carries compatible typed profiles and their metadata, and
namespaces source pools so unrelated runs cannot silently share one pool.
Every source contributing reads or annotations to a stage must use a manifest
when that stage has manifest inputs. An apply run that only reused the source's
regenerated training data does not need a regenerated manifest of its own. Scoped fragment
IDs are updated with the renamed samples while original read IDs stay intact. Different units,
profile metadata, frozen MAG references, fitted feature models or regeneration
schemas/configurations produce explicit errors before replacing a destination.
Use an initial merge followed by new regeneration when completed regenerated
artifacts are incompatible. Fitted correction models, resampled training tables
and downstream reports are invalidated; they are not inherited from one input
as though they described the merged data. Merge with external profile truth is
currently unsupported; keep those source-specific benchmarks separate. Different
external read truth files cannot be inherited from just one merge input.

Model checkpoints record config identity and file size/mtime for training and
prediction tables, typed profile metadata and saved models. A changed model or
configuration reruns reprofiling and its report, retaining completed upstream
simulation. Old timestamp-only checkpoints keep their historical behavior;
use `--redo` when deliberately rebuilding those results.

Full `samovar export SOURCE -o run.tgz --config full` includes staged inputs,
manifest metadata, input truth, typed profiles, frozen MAG/feature models and
saved correction models. `samovar reproduce run.tgz --output_dir DEST` stores
bundled inputs under DEST so links survive removal of temporary extraction.
It replays a single repeat child as one run rather than creating another copy
of its parent repeat package. Slim bundles retain their original external
input requirements. Genome FASTA libraries and external databases continue to
use the shared install config and catalog/download mechanism; full export
does not silently pack those shared libraries.
