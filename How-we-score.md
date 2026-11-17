# How we score

SAMOVAR scores four different parts of the pipeline. These use separate tool contracts.

| Stage | Tool type and prepare flag | What is scored |
|---|---|---|
| Per-read annotation | `--type scoring` | `taxID_*` against `true`; `feat_*` columns are ignored. |
| Regenerated tables | `--type table-scoring`, selected with `--table-score` | Observed and generated `taxid` + `N_*` abundance tables. |
| Generated samples | `--type sample-scoring`, selected with `--sample-score` | Per-sample quality before optional `--sample-filter`. |
| Feature importance | `--type feature-importance` | The selected reprofiler and its regenerated annotation and abundance inputs. |

## Per-read annotation scores

SAMOVAR compares every annotator with a known true taxid per read. Truth usually comes from simulator headers, or from a `true` column in the combined annotation table.

Results are written under `regenerated_annotations_plots/` for individual tools and the consensus, and under `reprofiled_annotations_plots/` for the same set plus SAMOVAR. The annotator name in `quality_scores.csv` is the run name from prepare (`k2full`, `k2part`), so two databases of one tool stay distinct. The combined table still uses `taxID_<tool>_<index>`.

A repeat package reads numeric rows from `{name}_scores/scores.csv` (`metric`, `value`, optional `sample_id`) into `summary/results_long.csv` and `summary/statistics.csv`. Other files that wrapper writes stay in the child directory. A failed repeat is left out.

Spearman heatmaps (`spearman_correlation*`) compare tax columns, the top feature columns, and `true` when it is present. The default draws 10 000 reads from each sample and correlates them in parallel in C++ (Fisher z-mean across samples). `samovar score annotators --spearman-full`, or `SAMOVAR_SPEARMAN_FULL=1`, uses the concatenated table instead. Initial-annotation plots skip this matrix.

Rescore a finished run with the same commands the visualization checkpoints use:

```bash
samovar score annotators \
  --annotation-dir RUN/regenerated_annotations \
  --output-dir RUN/regenerated_annotations_plots \
  --csv RUN/regenerated_annotations/combined_annotation_table.csv \
  --config RUN/.log/configs/config_scoring.yaml

samovar score profiles \
  --output-dir RUN \
  --stage regenerated \
  --config RUN/.log/configs/config_scoring.yaml
```

`annotators` writes per-read `quality_scores.csv` for that annotation directory. A missing directory is skipped; a path that exists and is not a directory is an error. `--rank` applies only to these per-read scores (default `genus`).

`profiles` writes `profile_quality_scores.csv` under `RUN/{stage}_annotations_plots`. `--stage` is `initial`, `regenerated`, or `reprofiled`. The table includes annotations converted to profiles and native profilers. Each profile keeps its own rank. An empty stage is skipped. Both commands take the visualization `--config` written by prepare. Prepare runs `score annotators` only when the run has read-level tools, and always runs `score profiles`.

By default, plots remap taxids to genus with `--rank genus`. Use `--rank none` to compare exact taxids. This remapping affects plots and scores, not the combined CSV files. Predictions outside the true taxon set are collapsed to `other`, except for the purity calculation described below. Unclassified values, `0`, and `other` are never treated as true source taxa.

### Pipeline visualization modes

`samovar prepare` records visualization settings in `.log/configs/config_scoring.yaml`. All three visualization checkpoints (`viz_initial`, `viz_regenerated`, `viz_reprofiled`) consume the same settings, and `samovar apply` inherits them. The resolved `viz` mapping is also recorded in the Hydra snapshot.

```yaml
viz:
  full: false
  opal: false
  metrics_sample: 0
  metrics: null
```

| Setting | Prepare flag | Meaning |
|---|---|---|
| `full` | `--viz-full` / `--no-viz-full` | Add F1 heatmaps, R² and correlation plots; default is scores only. Initial annotations skip correlations. |
| `opal` | `--viz-opal` / `--no-viz-opal` | Compute OPAL-style profile and confusion-rate columns and write OPAL plots; also permit the optional external OPAL report. Independent of `full`. |
| `metrics_sample` | `--viz-metrics-sample N` | Seeded subset for score metrics. `0` scores every row. `n_sampled` records the number used. |
| `metrics` | `--viz-metrics accuracy,f1_macro` | Limit score columns. Repeat the flag or use a YAML list; `all`/null keeps the available metric set, `none` keeps counts only. |

CLI values override YAML, including explicit `--no-viz-opal`, `--no-viz-full` and `--viz-metrics-sample 0`. Unknown settings/metric names and negative sample sizes are rejected. Regenerate prepared scripts with `prepare` to use these settings; completed checkpoints retain the normal resume/redo behavior.

```bash
samovar prepare --input_dir reads --output_dir RUN \
  --viz-full --viz-opal --viz-metrics-sample 50000
```

Disabled score columns remain **NaN**, not zero. With OPAL off, this includes completeness, OPAL purity/F1, Jaccard, L1, Bray–Curtis, TP/FP/FN counts and TPR/TNR/FPR/FNR. An explicit metric list also leaves excluded columns NaN. `n_reads`, `n_taxa` and `n_sampled` remain available. Missing usable ground truth leaves quality metrics NaN in every mode.

Sampling changes the score table, not training data, combined annotation CSVs or the data used for the detailed full-mode diagnostic plots. It uses the pipeline `seed` and core count from `samovar prepare`. Re-run visualization on an existing stage with `samovar exec --output_dir RUN --startpoint viz_initial --endpoint viz_initial --redo`. Scalar metrics use vectorized counts.

The defaults keep exact core scores over all reads while avoiding extra plots and OPAL work. A 50k subset can be useful for exploration, but can miss rare taxa and change macro metrics, so it is not the default. Full-mode plots and feature-importance reports have their own cost; `--viz-full` does not disable or enable the independently configured ML/feature-importance stage.

### Output files

| File | Contents |
|---|---|
| `scores.png` | Per-read bars for accuracy, macro precision/recall/F1, current F1 and R², TN and FN rates, accuracy purity, and F1 purity. |
| `opal_scores.png` (OPAL enabled) | Profile bars for completeness, OPAL purity and F1, Jaccard, L1, and Bray-Curtis. |
| `quality_scores.csv` | One row per annotator, including micro and weighted F1, TPR/FPR, and OPAL TP/FP/FN counts. |
| `F1_<annotator>.png` (full mode) | Confusion heatmap with current and sklearn-derived metrics. |
| `R2_<annotator>.png` (full mode) | Predicted versus true abundance with current R². |
| `opal/` | Optional CAMI profiles and HTML when `opal.py` is available. |

### Current F1

Let *n*<sub>t,c</sub> be the number of reads with true taxid *t* and predicted taxid *c*. Let *N* = Σ *n*<sub>t,c</sub>, and TP = Σ<sub>t</sub> *n*<sub>t,t</sub>.

The F1 value historically used by `viz_annotation` is:

<p align="center"><b>P = R = TP / N</b> &nbsp;&nbsp; and &nbsp;&nbsp; <b>F1<sub>current</sub> = 2PR / (P + R) = TP / N</b></p>

In other words, current F1 is per-read accuracy. If every *Escherichia* read is consistently called *Shigella*, this value is 0 for those reads.

### Current R²

Current R² is calculated from taxon abundances, rather than from integer taxid labels:

<p align="center"><b>R<sup>2</sup> = 1 − Σ<sub>t</sub> (n̂<sub>t</sub> − n<sub>t</sub>)<sup>2</sup> / Σ<sub>t</sub> (n<sub>t</sub> − n̄)<sup>2</sup></b></p>

Here, *n*<sub>t</sub> is the true read count for taxid *t*, and n̂<sub>t</sub> is its predicted count.

- 1 means the counts match.
- 0 means the result is no better than assigning every taxon the mean abundance.
- A negative value is worse than that baseline.

### sklearn metrics

SAMOVAR also calculates standard sklearn metrics over the same collapsed labels used in the heatmap.

| Name | Meaning |
|---|---|
| Accuracy | Fraction of reads with prediction equal to truth. This is also current F1 and micro-F1. |
| P-macro, R-macro, F1-macro | Unweighted mean of per-taxon precision, recall, and F1. |
| F1-weighted | Mean per-taxon F1 weighted by true support. |
| F1-micro | Global TP / *N*. |

Macro-F1 is sensitive to rare taxa: missing one can lower macro-F1 even when overall accuracy remains high.

TN rate, FN rate, TPR, and FPR are calculated one-vs-rest and macro-averaged over the true taxa. For each true class *t*:

<p align="center"><b>TNR = TN / (TN + FP)</b> &nbsp;&nbsp; and &nbsp;&nbsp; <b>FNR = FN / (TP + FN)</b></p>

`quality_scores.csv` stores `tnr`, `fnr`, `tpr`, and `fpr` on a 0–1 scale, plus percentage forms such as `tn_pct` and `fn_pct`.

### Purity metrics

For each true taxid *t*, let *m*(*t*) be the most common classified prediction among its reads. Unclassified reads cannot become the majority label.

Accuracy purity is the read-weighted majority fraction:

<p align="center"><b>Σ n<sub>t,m(t)</sub> / N</b></p>

It can be high even when the predicted taxon name is wrong, provided the calls are consistent. F1 purity combines this recall with the precision of *m*(*t*) over every read receiving that prediction. The two purity values diverge when several true taxa collapse onto the same predicted name.

### Tiny example

Take six reads:

```text
true: A A A B B B
pred: A A A A B B
```

- Current F1, accuracy, and micro-F1 are 5/6 ≈ 0.833.
- For A, precision is 3/4 and recall is 1.
- For B, precision is 1 and recall is 2/3.
- Macro-F1 is about 0.829.
- Accuracy purity is 5/6 because the majority prediction for each true class is correct.

If every read were called A, accuracy would be 0.5, accuracy purity would be 1, and F1 purity would be 2/3 because both true taxa share one majority prediction.

## OPAL-style profile scores

[OPAL](https://github.com/CAMI-challenge/OPAL) scores taxonomic profiles rather than individual read labels. With `viz.opal: true`, SAMOVAR calculates the main OPAL-style values in Python independently of the external OPAL CLI.

The OPAL CLI is optional:

```bash
./install.sh OPAL
# or
SAMOVAR_INSTALL_OPAL=1 ./install.sh
```

When OPAL is enabled with `--viz-opal` and the optional executable is configured/available, visualization also writes CAMI `.profile` files and OPAL HTML under `<plots>/opal/`. `SAMOVAR_OPAL=0` disables this external CLI only; built-in OPAL-style numeric metrics remain enabled by `--viz-opal`. With `viz.opal: false`, the external program is not invoked.

Presence in these metrics refers to taxa, not reads. Unclassified labels are ignored. L1 and Bray-Curtis use relative abundances over classified reads.

- **Weighted UniFrac error** requires the OPAL CLI and a taxonomy tree. It is not calculated by the Python fallback.
- **L1 norm error**, from 0 to 2, is Σ |â<sub>t</sub> − a<sub>t</sub>|.
- **TP, FP, and FN of taxa** count presence in the gold and predicted profiles.
- **Completeness** is TP / (TP + FN).
- **Purity** is TP / (TP + FP).
- **OPAL F1** is the harmonic mean of completeness and purity.
- **Jaccard** is TP / (TP + FP + FN).
- **Shannon diversity and equitability** are available in OPAL HTML, but not in SAMOVAR's Python table.
- **Bray-Curtis distance** is Σ |â<sub>t</sub> − a<sub>t</sub>| / Σ (â<sub>t</sub> + a<sub>t</sub>).

`opal_scores.png` contains completeness, purity, OPAL F1, Jaccard, L1, and Bray-Curtis. Their CSV columns are `completeness`, `opal_purity`, `opal_f1`, `jaccard`, `l1_norm`, and `bray_curtis`, with `opal_tp`, `opal_fp`, and `opal_fn` for the counts.

## Spearman heatmaps and MultiQC

For Regenerated and Reprofiled results, SAMOVAR writes a Spearman heatmap containing:

- taxonomic annotator columns;
- the top 20 `feat_*` columns;
- the `true` taxid.

Features are sorted by importance from the selected reprofiler. If importance is not available yet, the fallback ranking is absolute Spearman correlation with `true`. The heatmaps are rewritten after training. Constant or incomparable pairs receive ρ = 0.

Outputs include `spearman_correlation_mqc.json`, plus Altair HTML and cnsplots PNG when those optional libraries are installed.

```bash
samovar multiqc --output_dir RUN
```

MultiQC orders the relevant sections as:

```text
Raw -> Regenerated -> Feature importance -> Reprofiled
```

## Regenerated table scoring

Table scorers compare observed abundance tables with the candidate tables produced by one or more table generators.

```bash
samovar prepare --output_dir RUN \
  --table_reads_generator direct \
  --table_reads_generator bootstrap \
  --table_reads_generator glm \
  --table-score shannon_ks
```

Built-in scorers are:

| Scorer | Use |
|---|---|
| `shannon_ks` | Default comparison of Shannon-distribution agreement. |
| `bray_ks` | Distribution comparison based on Bray-Curtis values. |
| `sparsedossa2_cv` | Optional SparseDOSSA2 cross-validation score. |

The scoring stage writes winner tables, plots, and `table_selection.json`. Additional implementations use `--type table-scoring`.

SparseDOSSA2 CV needs at least four taxa each observed in at least two samples, and at least four nonempty samples after that filtering. This is a minimum applicability check for its three-parameter density and training folds, not a guarantee that EM will converge. Tiny classified-only tables (including toy communities after removing taxid 0) can be unsuitable even when every generated sample is nonempty. SAMOVAR does not add unclassified taxa or artificial counts to make CV run.

When any candidate for an annotator is outside these limits, SAMOVAR warns and compares **all candidates for that annotator with `shannon_ks`**. SparseDOSSA2-generated candidates remain eligible when generation itself is supported. `sparsedossa2-fit` candidates excluded by the generation guard are recorded separately in top-level `unsupported`; they are not scored or restored from stale candidate CSVs. It never compares Shannon scores with CV likelihoods within the same ranking. `table_selection.json` records `requested_scorer`, the effective `scorer`, and per-annotator `fallback_reason`; the original CV candidates and grid remain under `by_annotator.<name>.sparsedossa2_cv`. The MultiQC table description also includes the requested/effective scorer and fallback reason. Suitable tables continue to use CV; unexpected R errors remain failed fits with their error messages.


## Generated sample scoring

`--sample-score` scores individual generated samples. These scores are consumed by `--sample-filter`, if filtering is enabled. This happens once on the full candidate set and again after table-method selection, which is why the pipeline has full and final sample-QC checkpoints.

Custom sample scorers and filters use `--type sample-scoring` and `--type sample-filtering`.

## Feature importance

Feature importance runs during the `reprofile` checkpoint, after the model has been fitted. It is not a separate exec stage.

By default, only the selected model is scored. For the built-in ensemble this means the better of random forest and AdaBoost. Use `--feature-importance-all` to score every fitted model.

### Inputs

| Argument | Source |
|---|---|
| `model` | Selected estimator or compatible model object. |
| `annotation` | Regenerated annotation table with simulator-derived `true` taxids. |
| `initial_abundance` | `initial_abundance/*.csv`. |
| `regenerated_abundance` | `regenerated/.regenerated_abundance/*.csv`. |
| `config` | Prepare configuration and `--flags feature-importance "..."`. |

The built-in hook tries, in order:

1. Native attributes such as `feature_importances_`, `coef_`, `get_feature_importance()`, HMM `emissionprob_` variance, or GMM `means_`.
2. Permutation importance on regenerated annotations.
3. Profile agreement between each taxonomic feature and the initial and regenerated abundance tables.

Outputs include:

- `feature_importance_plots/*_mqc.json`;
- TSV and JSON files next to the plots;
- a copy under `reprofiled_annotations/feature_importance/`;
- optional Altair HTML;
- optional cnsplots PNG and SVG.

Disable the hook with `--no-feature-importance` or `--feature-importance none`.

```bash
samovar prepare --output_dir RUN \
  --kraken2-test "kraken2 /path/to/db" \
  --feature-importance builtin

samovar tools import \
  -n myfi \
  --exec-path /path/to/my_fi.py \
  --type feature-importance

samovar prepare --output_dir RUN \
  --feature-importance myfi \
  --flags fi "--n-repeats 10"
```

A Python implementation provides:

```python
def score_feature_importance(
    model,
    annotation,
    initial_abundance,
    regenerated_abundance,
    config,
):
    # Write MultiQC JSON under config["plot_dir"] or config["output_dir"].
    # Return a mapping of feature names to scores.
    ...
```

See [Built-in-annotators](Built-in-annotators) for taxonomic and feature columns, and [Custom-tools-import](Custom-tools-import) for all scoring contracts.


### Local taxonomy and OPAL diagnostics

Visualization resolves taxonomy from the configured NCBI dump (`genomes.taxdump` / `SAMOVAR_TAXDUMP`) without creating or downloading an ETE database inside workers. An existing local ETE SQLite database can be opened with updates disabled; missing ETE data falls back to SAMOVAR's local taxonomy readers. Install or refresh taxonomy explicitly through the installer rather than expecting visualization to download it.

The optional OPAL script runs in its own process through `samovar.opal`, which supplies the legacy matplotlib `get_cmap` compatibility API there only. This does not alter matplotlib in the SAMOVAR visualization process or require downgrading its plotting dependencies. A species-only request uses the adjacent genus–species range to avoid OPAL's single-rank failure.

OPAL writes complete `stdout.log` and `stderr.log` under the stage's `opal/` directory. On failure SAMOVAR reports the last 30 stderr lines and the full log path. OPAL remains optional: its failure does not replace SAMOVAR's built-in score tables or make a failed OPAL report appear successful. The OPAL subprocess has a 180-second default timeout.

## Sample-level profile scores

Independent profilers and profile/presence GT use a separate sample-level path. See [Sample profiles](Sample-profiles) for units, species-rank matching, L1/Bray–Curtis, closed-world presence metrics, undefined ratios, OPAL and MultiQC. Outputs are `profile_quality_scores.csv` and `profile_quality_scores_mqc.json`; per-read scores still require read assignments.

## Beta-diversity concordance

`concordance` is an interchangeable scorer group. Built-in `mantel` is the default; another implementation may return a different finite statistic, not necessarily a correlation or a value of 1 for identical inputs.

```bash
samovar tools import --name my_concordance --type concordance --exec-path /path/to/scorer.py --pytest
```

Select it with `concordance: my_concordance` in the prepare input YAML. The report reads the choice and seed from the generated run configuration, including its shared `config_annotation2iss.yaml` snapshot. The internal `score_concordance(left, right, config)` dispatch aligns and validates sample-indexed distance matrices before calling `score(left, right, config)` on the imported Python module. Config includes stage, metric, taxonomy, rank, basis, normalization and both profile identities/metadata.

The returned dict contains `method`, `version`, `statistic`, `pvalue`, `n_samples`, `seed`, `permutations`, `status`, `reason`. A defined statistic must be finite; pvalue may be absent as a value (`None`) or within [0,1]. An undefined comparison supplies status/reason instead of a fake zero. The sample count must match the aligned matrices; additional fields are retained in the numeric JSON output. Contract import validates this schema without imposing Mantel-specific results.

Mantel requires at least three shared samples, nonconstant distances and a positive integer permutation count. Other scorers may work with two samples. Technical errors or invalid scorer output remain explicit errors. Composition, matrices, coordinates and scorer provenance can be rebuilt from final artifacts without ground truth.
