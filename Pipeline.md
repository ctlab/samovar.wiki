# Generate, prepare, exec

SAMOVAR uses three commands around one run directory:

| Command | What it does |
|---|---|
| `samovar generate` | Prepares and runs the initial read generator. Generated FASTQ files go to `initial/`. |
| `samovar prepare` | Writes the run configuration, command script, and checkpoint window under `.log/`. |
| `samovar exec` | Runs the prepared checkpoint window. |
| `samovar checkup` | Checks that the artifacts required at the selected start point exist. It does not run anything. |

`generate` is not a checkpoint. The default exec window is `setup_reads` through `viz_reprofiled` (`--mode full`). `--mode benchmark` (or YAML `mode: benchmark`) stops at **`viz_initial`**: initial annotations, sample profiles, uncorrected exports, scores, and the report. It does not regenerate reads, train a model, or reprofile. See [Benchmark](Benchmark) for `--mode benchmark` and `--repeat N` packages.

The memory ceiling is the minimum of 85% of available RAM, a Slurm memory allocation, and a finite cgroup limit. When a Kaiju `.fmi` or Kraken2 `hash.k2d` is present, that job reserves 1.1× the file and no more than this ceiling; a reservation with no room for a second copy uses every core, while a smaller index keeps its thread cap and can run beside other jobs. The core count is the minimum of the host, CPU affinity, Slurm, and cgroup. `exec` lowers `--cores` to the CPUs visible on the execution node.

`samovar prepare` and `samovar generate` check their selected tools and offer import or supported installation in a terminal, using the same [install ask](How-to-install#ask-mode) dialogue. Prepare also checks YAML and resolved generator settings. `--autoimport 1` records what it can find; `--autoimport 0` skips that. Illumina single-end FASTQ is accepted: a sample with no R2, or a hybrid library that includes single-end reads, is annotated with the single-end command of each tool.

```mermaid
flowchart TD
    subgraph generate["samovar generate"]
        G0["genomes, host, optional abundance table"] --> G1["read or metagenome generator"]
        G1 --> G2["initial/ FASTQ"]
    end

    subgraph exec["samovar exec"]
        S0["setup_reads"] --> Q0["qc_initial"] --> A0["annotate + combine + visualize initial"]
        A0 --> T0["abundance_tables + regenerate_tables"]
        T0 --> SQ0["full sample QC: score + filter"]
        SQ0 --> T1["score_regenerated_tables"]
        T1 --> SQ1["final sample QC: score + filter"]
        SQ1 --> R0["seed_genomes + regenerate_reads"]
        R0 --> SR["sort_reads"] --> Q1["qc_generated"]
        Q1 --> A1["annotate + combine + visualize regenerated"]
        A1 --> ML["reprofile + visualize reprofiled"]
        ML --> F["stage report + MultiQC"]
    end

    G2 -.-> S0
```

Read QC runs immediately after reads are set up and again after regenerated reads are sorted. If no QC tool is selected, the identity implementation copies reads into `initial_trimmed/` and `regenerated_trimmed/`. Annotators read those trimmed directories.

Annotation export runs while initial and regenerated reports are combined, and once more after reprofiling. See [Annotation-export](Annotation-export).

MultiQC is a footer produced after the selected window. It is not a valid start or end point.

## Input sample names and collisions

Input reads use a flat directory with one R1 and at most one R2 file per sample. Both `_R1`/`_R2` and `_1`/`_2`, `.fastq`/`.fq`, and gzip are supported. Single-end files can also omit the mate suffix: `sample.fastq`, `sample.fq`, and their gzip variants are recognized as sample `sample`, without renaming. Explicit `_R2`/`_2` files are never discovered as separate SE samples. R1 and R2 are two mates of one sample; multiple files for the same sample and mate are ambiguous. For example, `sample.fastq` and `sample_R1.fastq` collide, as do `sample_R1.fastq` and `sample_1.fq`, as do compressed and uncompressed R1 copies with the same sample stem.

SE files keep their bare names through staging, QC, annotation, sorting, and cache checks. Newly generated single-end and ONT libraries also use `{sample}.fastq` (or `.fq`/gzip), without a mate suffix. Regenerated community identity depends on the selected table mode: `direct` preserves source profiles, while `concat` and `concat_weighted` combine selected tools and samples into one community. `_R1`/`_R2` are only needed for pairs. Legacy unpaired `_R1` inputs remain accepted. Hybrid assembly keeps its paired short-read library alongside the bare single-end merged and ONT libraries.

`samovar prepare` rejects such collisions with the sample name and conflicting paths. It also checks the destination `initial/`: a different source must not replace an existing sample. Staging validates all transfers before writing files. Reusing the same links or unchanged copied files for a resumed run is allowed. Give distinct sample stems to distinct inputs; changing only the extension does not create a new sample.

## Interleaved paired reads

For paired reads interleaved in a single FASTQ, mark the technology group at
prepare time, for example `--interleaved illumina,bgi` (or repeat the option).
The YAML `interleaved` setting accepts the same comma-separated names or a list.
Files need a technology suffix such as `sample_illumina.fastq`; if no input
matches the requested groups, setup fails with an error. A symlink with such a
name can be used without modifying the original file.

During `setup_reads`, consecutive records must have matching read IDs in R1/R2
order. `/1` and `/2` and CASAVA mate fields are checked when present. Valid
input is split into paired FASTQ files in the run directory before QC and
annotation; the original input files are preserved. Odd, empty, malformed or
mismatched input fails before paired files are published.

## Checkpoint steps

These are the canonical checkpoint names, in execution order:

| Step | Main input or result |
|---|---|
| `setup_reads` | Finds, links, copies, or generates FASTQ under `initial/`. |
| `qc_initial` | Writes initial reads to `initial_trimmed/`; identity is the default. |
| `annotate_initial` | Runs the selected annotators on initial reads. |
| `combine_initial` | Combines `initial_reports/**/*.out` and exports initial profiles. |
| `viz_initial` | Plots and scores the initial annotations. |
| `abundance_tables` | Materializes `taxid` + `N_*` abundance tables in `initial_abundance/`. |
| `regenerate_tables` | Runs one or more abundance-table generators. |
| `score_sample_qc_full` | Scores the full set of generated samples. |
| `filter_sample_qc_full` | Optionally filters that full sample set. |
| `score_regenerated_tables` | Compares table-generation methods and selects winners. |
| `score_sample_qc_final` | Scores samples from the selected tables. |
| `filter_sample_qc_final` | Optionally filters the final sample set. |
| `seed_genomes` | Resolves genomes needed for read generation. |
| `regenerate_reads` | Generates FASTQ from the regenerated abundance tables. |
| `sort_reads` | Sorts regenerated read IDs. |
| `qc_generated` | Writes regenerated reads to `regenerated_trimmed/`; identity is the default. |
| `annotate_regenerated` | Runs the annotators on regenerated reads. |
| `combine_regenerated` | Combines regenerated reports and exports initial and regenerated profiles. |
| `viz_regenerated` | Plots and scores regenerated annotations. |
| `reprofile` | Trains and applies the selected reprofiler, then exports SAMOVAR columns. |
| `viz_reprofiled` | Plots and scores the reprofiled annotations. |

Useful aliases include:

| Alias | Canonical step |
|---|---|
| `start`, `setup`, `reads` | `setup_reads` |
| `qc` | `qc_initial` |
| `annotate` | `annotate_initial` |
| `tables` | `combine_initial` |
| `otu` | `abundance_tables` |
| `table_score` | `score_regenerated_tables` |
| `regenerate`, `iss` | `regenerate_reads` |
| `reannotate` | `annotate_regenerated` |
| `ml` | `reprofile` |
| `end` | `viz_reprofiled` |

`--startpoint` and `--start-point` are equivalent, as are `--endpoint` and `--end-point`. A window selected during `prepare` is saved in `.log/window.env`; flags passed to `exec` override it.

## Running part of a prepared pipeline

For example, this window starts from existing abundance input and stops after regenerated-table scoring:

```bash
samovar checkup \
  --start-point abundance_tables \
  --end-point score_regenerated_tables \
  --outdir RUN

samovar prepare \
  --startpoint abundance_tables \
  --endpoint score_regenerated_tables \
  --output_dir RUN

samovar exec --output_dir RUN
```

An empty run directory containing only the files written by `prepare` is not a legal `setup_reads` start. Provide FASTQ with `--input_dir`, place FASTQ under `initial/`, or prepare `samovar generate` first.

## What resume checks actually check

Start-point checks are deliberately lightweight. In particular:

- Ground truth for initial reads comes from `taxid:<digits>` (or `kraken:taxid|<digits>`) in FASTQ headers, or from `--initial-ground-truth-table` (a `seq→taxid` TSV) and `profile_truth` in `--input_config`. Without any of those sources, combined initial tables have no `true` column.
- By default, each annotator output is ingested incrementally into `{sample}.annotation.csv`, leaving a `{sample}_{run}.ingested` marker and streaming into `combined_annotation_table.csv` at `combine_initial` / `combine_regenerated`. Pass `--no-incremental-annotations` on `samovar prepare` to keep every raw `*.out` file for one-shot directory combining.
- Successful per-sample classifier output is retained if incremental ingestion fails. Completion records under the reports directory’s `.tmp/classified/` allow resume to retry ingestion without repeating classification when the command, inputs and outputs are unchanged. `--redo` forces classification again.
- A later `exec` verifies expected profile and annotator artifacts, not only `.done` files: a missing `*.profile.csv`, `*.ingested` marker, `combined_annotation_table.csv`, or `quality_scores.csv` reruns the corresponding stage.
- `combine_initial` and `combine_regenerated` only check that at least one `*.out` or `*.ingested` file exists. The selected parser may still reject an unsupported report format.
- `seed_genomes` has a weak start check, so a successful checkup does not prove that every required genome can be resolved.

The directory names and filename patterns are part of the pipeline contract: `initial/`, `*_trimmed/`, `*_reports/`, `*_annotations/`, `*.annotation.csv`, `.regenerated_abundance/`, and `combined_annotation_table.csv`.

For the surrounding stages, see [Built-in-annotators](Built-in-annotators), [Metagenome-(re‐)generation](Metagenome-(re‐)generation), [How-we-score](How-we-score), and [Reprofiling](Reprofiling). Imported stage implementations are covered in [Custom-tools-import](Custom-tools-import).

## Merging, branching, applying, and archiving runs

`samovar merge --mode initial --output_dir MERGED RUN_A RUN_B` combines initial artifacts and resumes at `viz_initial`; `--mode regenerated` includes regenerated artifacts and abundance and resumes at `viz_regenerated`.

Samples with distinct names retain them. If any source samples collide, all source sample names receive stable prefixes in command-line order (`run1__`, `run2__`, …). Use `--prefix-runs` to request prefixes even without collisions. The same mapping is applied to FASTQ/report/annotation filenames, annotation `sample` values, and abundance `N_<sample>` columns. Read IDs are retained within each sample. Source runs are unchanged.

`.log/merge.yaml` records source paths, exact sample mappings, and each source's prepare arguments loaded from Hydra. Actual artifacts determine which samples are present; Hydra alone does not enumerate files produced after prepare. Non-sample reports and logs are preserved under `.log/merge_sources/runN/` instead of colliding in sample directories. Sources must use the same annotator definitions (names, commands, databases and flags); worker counts may differ.

When branching, copied stage artifacts are materialized even if the source files
are symbolic links; the new run therefore needs disk space for those copies.
For a run prepared with `--input_dir`, a subsequent `samovar prepare` uses the
branch's own `initial/` reads unless a new input directory or configuration is
explicitly supplied. Runs prepared from an input configuration still need that
configuration available when preparing a branch.

Other run-level commands:

```bash
# Copy a run up to a checkpoint and continue with new settings
samovar branch --start-point regenerate_tables RUN RUN_BRANCH

# Apply a trained pipeline to new FASTQ samples (--full refits)
samovar apply --input_dir NEW_FASTQ --pipeline RUN --output_dir APPLY_OUT --cores 8 --mem 16G

# Pack and reproduce a run snapshot
samovar export RUN -o run.tgz --config full
samovar reproduce run.tgz --output_dir RERUN

# Convert annotation/abundance/report formats or regenerate methods.md
samovar convert -i RUN/initial_annotations -o counts --to abundance
samovar methods --output_dir RUN
```

For explicit sample and library metadata, set `reads_manifest: reads_manifest.tsv`
in the YAML passed to `samovar prepare --input_config`. The required columns
of the tab-separated version-1 manifest are, in order, `sample_id`, `path`, `library_id`, `technology`,
`layout`, `mate`, `generation_id` and `repeat_id`; optional columns are `pool`,
`hybrid` and `settings`, in that order. Each row describes one input file;
paired libraries have separate R1 and R2 rows. Relative paths are resolved
against the manifest's directory. The run records a copy and checksum under
`.log/`; the manifest must agree with files supplied to the run.
Annotation uses the manifest's sample/library rows instead of discovering
additional samples from other FASTQ files in the input directory. Original
generated FASTQ and their staged library links do not become separate samples.

## Temporary files

Pipeline scratch files live in `.tmp/` under the relevant stage output directory. This includes annotation locks, combiner sort/merge workspaces and staging CSVs, pooled ISS reads and references, ISS worker fragments, samovaR staging, external table-regenerator input staging, and in-place FASTQ tagging files. Short-lived helper files that already use an automatically cleaned system temporary directory remain there. ISS publishes only its final R1/R2 files after a successful simulator invocation.

Annotation lock files stay under `.tmp/locks/` while a stage can have concurrent writers. They must not be individually unlinked while another process may be waiting on the lock. Use `samovar exec --output_dir RUN --cleanup-tmp` to clean scratch after a successful run; do not run cleanup concurrently with another writer to the same run. Existing cleanup also recognizes legacy `.iss_full/`, `.combine_tmp/` and ISS temporary fragments.

Logs, provenance, checkpoints, abundance selections, and `.annotation.csv.tools` sidecars are retained: they support resume and are not disposable scratch. Existing run files are not deleted by name and are not migrated automatically.
