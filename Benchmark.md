# Benchmark mode

`--mode benchmark` on `samovar prepare` stops the run at **`viz_initial`**: initial annotations, sample profiles, uncorrected exports, scores, and the report. It does not regenerate reads, train a model, or reprofile. A corrector that needs regenerated labels is not run; the run records that and exports the initial tables uncorrected.

This mode is not the MultiQC section named `benchmark`, and it is not `regeneration_mode`.

An explicit endpoint at or before `viz_initial` is kept. A later endpoint, or a startpoint such as `reprofile`, is rejected before exec. The choice is written to `.log/window.env` as `SAMOVAR_MODE=benchmark` and `SAMOVAR_END=viz_initial`.

## Repeats

`--repeat 3` on `samovar generate` writes a package: `.log/repeats.json` and `out_0001`…`out_0003`. Each child is its own run and receives its own community seed, derived from the base seed. Omit `--repeat` and the output stays one directory.

`samovar prepare` on that root, with `--mode benchmark` and without a different `--repeat`, prepares every child and does not prepare a pipeline in the package root. `samovar exec` on the root runs the children one after another with the prepared core and memory budget. One failure does not stop the others; the package command then exits non-zero.

`samovar multiqc` on the package root reads `summary/statistics.csv`, `summary/results_long.csv`, and `summary/profiles_long.csv` and writes `summary/multiqc`. It does not rebuild the children and does not change checkpoints or the statistics table.

`--repeat N` also works on an existing FASTQ directory (`samovar prepare --input_dir READS --output_dir PKG --repeat 3`): each repeat draws the same number of single reads or paired fragments with replacement (`fastq-bootstrap`), keeping mate pairing and header or `--initial-ground-truth-table` taxids intact while leaving the source files untouched.

Repeat bootstrap also accepts a `reads_manifest` through prepare YAML. Each
library is drawn independently while paired ends share one draw. Interleaved
libraries are normalized to PE. Child manifests preserve biological sample,
library, technology, pool and hybrid roles and point at their own files.
Bootstrap read identifiers include the library to keep overlapping source names
unambiguous. The original FASTQ remain untouched. Changing a recorded bootstrap
source requires a fresh package rather than reusing completed checkpoints.

An explicit `--repeat 1` uses the same `out_0001` package layout and still runs
the selected `full` or `benchmark` mode; it is not a nested repeat series.
Completed repeat checkpoints are reused. A changed fitted model or its config
reruns its reprofiling stage and report, while retaining read generation.

The summary charts are:

- repeat status, including a failed or empty repeat
- one point per repeat, so the same sample name in two repeats stays two points
- the mean and a 95% percentile bootstrap CI of that mean (10000 resamples of whole repeats)
- mean taxonomic composition, with the variability of taxon shares drawn separately and not stacked into the bars
- each repeat’s own beta matrix; PCoA axes are not averaged across repeats

Three successful repeats are below five, so `limitation` names `n_valid<5`. The interval describes variability of the generator, not a population. One successful repeat keeps the mean and leaves the SD and CI empty.

Each child report is `out_XXXX/multiqc/SAMOVAR_multiqc_report.html`. The package report is `summary/multiqc/SAMOVAR_multiqc_report.html`.

## Phage example

```bash
bash examples/benchmark/pipeline.sh
```

The script builds four de novo indexes and runs one benchmark package. It does not print scientific scores; those come only from the run you execute.

**Metagenome.** Four phages, one sample, no host:

`GCF_000819615.1`, `GCF_000840245.1`, `GCF_000836945.1`, `GCF_000844825.1`

```bash
samovar generate \
  --accessions GCF_000819615.1 GCF_000840245.1 GCF_000836945.1 GCF_000844825.1 \
  --reindex 1 \
  --host_genome "" \
  --host_fraction 0 \
  --n_samples 1 \
  --total_reads 2000 \
  --repeat 3 \
  --output_dir examples_outdir/benchmark
```

**Databases.** The same four genomes plus `GCF_000867865.1`. The fifth genome is in every index and absent from the reads. `samovar build` then `samovar import --type database` register the catalog name `phage_bench` for:

| Tool | Build |
|------|--------|
| Kraken2 | `--type kraken2` |
| Kaiju | `--type kaiju` |
| Centrifuge | `--type centrifuge` |
| Kraken2+Bracken | `--type bracken` builds the Kraken2 index and then the read-length distributions in that directory |

```bash
samovar prepare \
  --output_dir examples_outdir/benchmark \
  --mode benchmark \
  --kraken2 "kraken2 phage_bench" \
  --kaiju "kaiju phage_bench" \
  --centrifuge "centrifuge phage_bench" \
  --bracken "bracken phage_bench"
samovar exec --output_dir examples_outdir/benchmark
samovar multiqc --output_dir examples_outdir/benchmark
```

**MetaX.** A fifth annotator would be `--metax "metax phage_bench"`. `samovar build` has no `metax` type, so this example does not build or select a MetaX index. A MetaX run needs an imported `metax_db.json` and `nodes.dmp`.
