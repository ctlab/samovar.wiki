# Annotation export

`samovar prepare` enables annotation export with the `logistic` corrector by default. Exported profiles are written under:

```text
exports/
  initial/
  regenerated/
  reprofiled/
```

The internal tables in `initial_abundance/` are not corrected. They remain the raw abundance input used by regeneration.

Each checkpoint exports its own result: `combine_initial` writes `exports/initial`, `combine_regenerated` writes `exports/regenerated`, and `reprofile` writes `exports/reprofiled`. Regenerated combination does not reread or overwrite the initial export. The corrector uses the reference available when that export runs; if regenerated truth is not available yet, initial counts remain uncorrected. Creating regenerated annotations later does not retroactively refresh the initial export. To refresh the initial profile with regenerated truth, invoke the export corrector explicitly with that reference. Existing prepared scripts must be prepared again to pick up this scheduling change.

## Correction methods

| `--export` value | Behaviour |
|---|---|
| `logistic` | Default. Estimates per-taxon recall from a reference annotation containing `true` or `taxID_true`, then divides predicted counts by that efficiency. The default minimum efficiency is 0.05. |
| `none`, `identity`, `raw` | Exports uncorrected counts. |
| `off` | Skips export, like `--no-export`. |

The logistic corrector leaves taxid `0` unscaled and writes `taxon_efficiency.json` next to the exported tables.

```bash
# Default
samovar prepare --output_dir RUN --export logistic

# Export raw counts
samovar prepare --output_dir RUN --export none

# Do not export
samovar prepare --output_dir RUN --no-export
```

`--export`, `--abundance-corrector`, and `--corrector` select the same method. Method options can be supplied with `--flags export "..."`.

## Output formats

The default format is `abundance`. You can request one or more formats:

```bash
samovar prepare --output_dir RUN \
  --to abundance \
  --to kraken2 \
  --to cami \
  --taxdump /path/to/taxdump
```

| Format | Output |
|---|---|
| `abundance` | Taxon count or abundance tables. |
| `kraken2` | Kraken2 report format. |
| `cami` | CAMI bioboxes profiles. |

Initial and regenerated exports are produced at the combine stages. After reprofiling, the same export path processes the `taxid_SAMOVAR` columns.

## Custom correctors

An export implementation is imported with `--type export`:

```bash
samovar tools import \
  -n logistic_correction \
  --exec-path examples/logistic-correction/logistic_corrector.py \
  --type export \
  --pytest \
  --flags "--min-efficiency 0.05"
```

A Python implementation provides:

```python
def export(annotation, dest, config):
    ...
```

`config["reference"]` contains the reference annotation with ground-truth taxids. The repository example under `examples/logistic-correction/` compares L1 error with and without correction.

See [Custom-tools-import](Custom-tools-import) for the full import contract.
