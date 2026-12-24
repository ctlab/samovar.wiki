# How we score

SAMOVAR evaluates read/fragment assignments and sample-level taxonomic profiles separately. Other contracts compare regenerated abundance tables (`--type table-scoring`), generated samples (`--type sample-scoring`) and feature importance (`--type feature-importance`). Features are not taxonomic predictions.

## Annotation and profile results

Each `initial_annotations_plots/`, `regenerated_annotations_plots/` and `reprofiled_annotations_plots/` directory can contain:

- `binning_scores.csv`: rank-aware read/fragment counts and metrics, generated from annotation `true` and each `taxID_*` prediction. It records `rank`, taxonomy and its version, sample, tool, unit, truth source and schema `kraken2-rank-v1`. SAMOVAR uses the configured taxonomy; the default rank is genus.
- `profile_quality_scores.csv`: independent sample-level profile results for read-derived profiles and native profilers. `profile-v2` contains presence TP/FP/FN, precision, recall, F1, Jaccard and, for compatible abundance truth, R², L1 and Bray–Curtis. It records the profile's units, basis, rank, normalization and ground-truth source.
- `quality_scores.csv`: generic read-quality scores using `read-quality-v2`; its closed-set and purity diagnostics are distinct from rank-aware binning and profile presence scores.

Rescore a finished stage using the same public commands as the checkpoints:

```bash
samovar score annotators --annotation-dir RUN/regenerated_annotations \
  --output-dir RUN/regenerated_annotations_plots \
  --config RUN/.log/configs/config_scoring.yaml
samovar score profiles --output-dir RUN --stage regenerated \
  --config RUN/.log/configs/config_scoring.yaml
```

A missing initial or reprofiled gold standard is not a zero-valued community: accuracy metrics are unavailable. A simulated regenerated sample with lost read-level truth fails. External read-to-taxid tables are supported; a partial mapping cannot serve as a complete profile gold standard. Presence-only gold supports presence metrics, not quantitative metrics. Undefined values remain empty/NaN with a reason.

For regenerated profiles, truth from the actual reads sent to the annotators is evaluated independently from the requested pre-simulation abundance, which may change through simulation and QC. The realized read truth is the primary reference for read-derived counts and profile correction. Requested profiles are matched to regenerated samples through the existing generation names; a missing or ambiguous match is not assigned a numeric score.

For rank-aware binning, TP is a correct target-rank assignment or descendant, VP an ancestor above that rank, FN unclassified, and FP a wrong lineage. Sensitivity = TP/(TP+VP+FN+FP), PPV = TP/(TP+FP), and F1 is their harmonic mean. Unknown lineages/truth are unscorable and counted separately. Mates are counted as one fragment only where their identities and assignments can be reconciled; uncertain pairs are unscorable.

`binning_scores.csv` records `rank`, `schema`, `taxonomy`, `taxonomy_version`,
`sample`, `tool`, `unit`, `truth_source`, `tp`, `vp`, `fn`, `fp`,
`unscorable`, `total`, `ppv`, `sensitivity`, `f1`, `coverage`,
`classified_at_rank` and `reason`. The reason column describes unavailable
metrics and unscorable cases such as missing mates, duplicate read IDs or
disagreement between mates. A combined PE row represents one fragment;
unreconciled mates do not count as two independent successful assignments.

Profile R² uses aligned relative abundance vectors at the same rank and compatible basis/normalization: `1 − sum((prediction − truth)²) / sum((truth − mean(truth))²)`. It is undefined for zero truth variance. False predicted taxa are retained. For `normalization: all`, the unclassified mass participates in quantitative comparison, while taxid 0 is excluded from taxon presence counts. Presence-only ground truth never produces R². The optional external OPAL integration is requested explicitly and is not needed for built-in profile metrics.

Existing `read-quality-v1` and legacy files retain their historical meanings; their former `f1` is not relabelled as rank-aware F1. Rebuilding MultiQC reads saved results without recomputing scores. Repeat summaries keep sample, rank, basis and truth source separate.

## Read-level consensus

When no fitted SAMOVAR prediction is present, read-quality reports include a
consensus of the annotators' classified votes. A unique majority is retained.
Ties between different maximum-count taxids, and reads with no classified
votes, return taxid `0`. Column order, truth, features and confidence fields
do not supply extra votes. This decision does not replace ML predictions.

The prepare input YAML records the policy for execution, apply and reproduction:

```yaml
consensus:
  strategy: abstain
```

The report stage writes `consensus_assignments.csv` with read/sample identities,
`taxID_consensus`, `strategy`, `source`, `reason` and `fallback`. Selection uses
the original taxids before display-rank mapping and metric subsampling. Scoring
and per-taxon plots consume that same selected result. Rebuilding MultiQC alone
does not recompute it; use `samovar score annotators` to rescore annotations.

To resolve ties by mean internal confidence, declare the comparable output
scales and calibration context explicitly:

```yaml
consensus:
  strategy: mean
  confidence:
    taxID_classifier_A:
      scale: probability
      calibration: validated-protocol-v1
    taxID_classifier_B:
      scale: percent
      calibration: validated-protocol-v1
```

Names refer to the annotation outputs; each reads its exact
`<output>_confidence` column. `probability` accepts finite values in `[0, 1]`;
`percent` accepts `[0, 100]` and divides by 100. Declaring the same calibration
label asserts that these normalized values are comparable under that protocol;
SAMOVAR does not learn calibration or infer it from raw scores. Undeclared,
missing, nonnumeric, infinite and out-of-range values are unavailable. Zero is
a valid observation.

Means use all valid confidence observations in each original sample, including
unclassified calls, before truth filtering and metric sampling. Each output has
one mean for that sample. Among the maximum-vote candidates, the output with the
highest usable comparable mean supplies the taxid; confidence is not summed by
taxon. Equal best outputs supporting different taxa remain unclassified; equal
best outputs supporting the same taxon can resolve it. Missing outputs are not
assigned a zero mean; incompatible calibration contexts cannot choose a winner.

`consensus_confidence.csv` records the sample, output, original scale,
calibration, context, mean, observation count, context size and coverage.
Assignments also record `selected_output` and the selected normalized
`confidence`; abstentions do not acquire a numeric confidence. Changing the
consensus configuration at prepare clears report checkpoints so the policy is
applied on resume. Annotations are reused; the existing model lineage check
distinguishes consensus/visualization options from training dependencies.
Changing these report options reuses a fitted model when its data and training
settings are unchanged. Older checkpoints keep their strict checks until the
next real fit upgrades them, so they may refit once after such a change.
Consensus does not become an ML feature or change the training algorithm.

For per-read selection, set `strategy: local` and `fallback: mean` with the same
explicit `confidence` declarations. Among outputs supporting maximum-vote
candidates, local selection needs a complete set of usable comparable
confidence values. The most confident output supplies the taxid. A missing,
invalid or incomparable local set uses the sample-mean baseline instead;
`source` and `fallback` record that choice and its cause. Equal valid best local
values supporting different taxa return `0` without falling back to mean.
Unique vote-count majorities remain unchanged. Raw scores from incompatible
calibration contexts are never compared by either path.

`consensus.min_confidence` is optional (`null` or omitted means no threshold).
Use only a cutoff validated for the declared calibration protocol. It applies
to mean/local tie decisions in normalized `[0, 1]` units, including when the
original confidence scale is percent. Values below the cutoff abstain;
equality is accepted. Unique vote-count majorities are unaffected. This setting
is separate from RFC2/model thresholds and cannot be applied to `abstain`.

Assignments record `abstained`, the applicable `min_confidence`, and reasons
such as `low_confidence`, `missing_confidence`, `incompatible_calibration`,
`unresolved_tie` or `no_votes`. A rejected assignment has no numeric selected
confidence. `consensus_summary.csv` records per-sample read, assigned and
abstained counts, assignment coverage, abstention rate and reason counts on
all original rows, before truth filtering or metric subsampling. This
assignment coverage is distinct from confidence-observation coverage in
`consensus_confidence.csv`.

## Visualization options

`samovar prepare` records `viz.full`, `viz.opal`, `viz.metrics_sample` and `viz.metrics` in the scoring config. `--viz-full` adds detailed heatmaps and correlation plots; profile metrics are computed independently of this option. `--viz-opal` requests external OPAL when installed. `--viz-metrics-sample N` selects a reproducible subset while reading CSV chunks for read-quality scores and detailed read plots. Paired mates stay together, so the limit can be exceeded to retain a complete fragment. Consensus mean confidence is accumulated over the full sample before selecting rows. `annotation_sampling.json` records the full input size, selected size and seed. Rank-aware binning still uses every input fragment, with temporary disk-backed deduplication; profile scores and MultiQC profiles also count the full input in chunks. With `N=0`, read-quality scores use all rows; if their materialized data exceeds the scoring memory budget, the command fails with a request to choose a finite subset or increase `--mem`. `samovar multiqc --output_dir RUN` rebuilds the report from completed artifacts.

Scoring never rewrites an input CAT. Old commands with `--csv` inside the annotation directory keep that input unchanged. A separate `--csv` destination exports a complete table only when scoring has not sampled it. Training draws are excluded from annotation discovery.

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

By default, feature importance examines the selected model. `--feature-importance-all` examines every fitted model when the selected configuration trained more than one; the default `rfc2` trains one forest.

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

## Compare raw and corrected abundances

```bash
samovar score correction --output-dir RUN --dest figures
```

This reuses completed annotations and an existing read-level model, fits the
standard per-taxon logistic recall correction on regenerated read annotations, and
compares raw/corrected initial profiles against initial per-read truth. It writes
`comparison.csv`, `comparison_L1.png` and `comparison_R2.png`. Metrics use the same
canonical profile scorer as other abundance comparisons, on classified relative
abundances averaged over shared samples. Undefined R² remains NaN. Missing initial
truth is an error; regenerated training truth never replaces evaluation truth.

Independent organism-abundance profiles are not included in this read-recall
comparison; use the profile correction and profile scoring stages for them.
