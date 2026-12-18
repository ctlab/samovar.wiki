# Metagenome (re-)generation

SAMOVAR uses the word "regenerate" for two connected operations:

1. Build abundance tables from observed annotation results.
2. Generate reads from those tables so that annotators and reprofilers can be evaluated against a known community.

`samovar generate` is different: it creates the initial community from genome input. The `regenerate_reads` checkpoint inside `samovar exec` creates a second community from annotation-derived abundance tables.

## Supplied abundance profiles and sample identities

ISS `samovar generate --abundance profile.csv` preserves the literal sample IDs from `taxid,N_<sample>...` columns. `N_0,N_1` generates `0_full_R1/R2.fastq` and `1_full_R1/R2.fastq`; `N_patient_A,N_batch-02` keeps those names too. The Snakemake targets use the same IDs. Samples are never silently renumbered.

If `--n_samples` is omitted, ISS derives the count from the abundance columns. An explicitly supplied count must match. Without an abundance profile, the default remains ten samples named `1` through `10`.

IDs must start with an ASCII letter/digit and contain only ASCII letters/digits, underscores or hyphens. Empty/duplicate/unsafe IDs and count mismatches fail before simulation. The generated YAML records `sample_names`; an unfinished or rerun workflow checks that the supplied profile still has that name set before generating files. Changing the sample set requires recreating the generate config. Normal completed-checkpoint resume preserves the existing reads; changing a source CSV does not invalidate completed checkpoints automatically.

`--total_reads` distributes the requested fragment budget
before rounding, using the common profile allocator. A plain CSV contains
nonnegative read weights: counts, fractions such as `0.2,0.8`, and percentages
such as `20,80` give the same allocation. No organism-abundance semantics are
inferred from the values. Largest-remainder rounding preserves the requested
total and rare taxa when the budget permits. Each paired-end fragment produces
one R1 and one R2 record. Zero samples fail explicitly; negative, non-finite or
nonnumeric values are rejected rather than silently dropped.

For explicitly typed abundance, put the existing metadata sidecar beside the
CSV, for example `profile.csv.profile.json` containing
`{"unit":"percent","basis":"organisms"}`. ISS uses the shared profile loader
and weights organism abundance by the lengths of the actual selected genomes
exactly once. Equal organism abundance on 12 kb and 24 kb references yields
20 and 40 fragments at a budget of 60. Missing reference lengths, presence-only
input or incompatible taxonomy fail explicitly. The output's
`.profile_conversion.json` records the original metadata and conversion,
including selected lengths when applicable. The CAMISIM conversion path is
unchanged. Lower-level calls without a fragment budget accept only integer
read counts.

## ISS CPU allocation

Use `samovar generate --cores N` (or `--threads N`) for initial generation and `samovar prepare --cores N` for regenerated reads. Both Snakemake generation rules reserve these threads and pass the actual scheduler allocation to ISS as `--cpus`; a lower Snakemake core limit also lowers the ISS worker count. Very small read budgets can use fewer workers to avoid the ISS chunk/stitch failure. Samples are processed by the existing pooled generation path; CPU allocation does not promise linear speedup.

## Main directories

| Path | Contents |
|---|---|
| `initial_annotations/*.annotation.csv` | Combined calls used to make observed abundance tables. |
| `initial_abundance/*.csv` | Observed `taxid` + `N_*` abundance tables. |
| `regenerated/.regenerated_abundance/` | Regenerated abundance tables selected for read generation. |
| `regenerated/{sample}_{annotator}_R1/R2.fastq` | Simulated reads. |
| `genomes/` | Run-local copies or links of genomes used by the simulator. |
| `$SAMOVAR_DATABASE/processed/{accession}.fa.gz` | Shared processed genome library. |
| `$SAMOVAR_DATABASE/proteomes/{taxid}.faa.gz` | Shared Kaiju proteome and GFF cache. |
| `initial_trimmed/` | Initial reads after QC, or identity copies when QC is not configured. |
| `regenerated_trimmed/` | Regenerated reads after QC, before re-annotation. |

Optional read QC is imported with `samovar tools import --type QC`. It runs at `qc_initial` and `qc_generated`. `--qc` selects one tool for both stages; `--qc-initial` and `--qc-generated` can select different tools. For hybrid files such as `{sample}_{postfix}_R*`, use `--qc-postfix illumina:NAME`. Annotators consume the `*_trimmed` directories. See [Custom-tools-import](Custom-tools-import#qc).

Kaiju and Kraken indexes live under `databases` and are separate from the processed genome library. Genome fetching also populates the shared proteome cache when Kaiju data are needed, so each annotator database does not download the same proteome again.

## Choosing the read simulator

Use `--reads_generator` to select the simulator for regeneration, including when the initial reads already exist:

```bash
samovar prepare --input_dir ONT_READS --output_dir NEW_RUN \
  --reads_generator nanosim
```

For an input FASTQ explicitly tagged with both short-read and ONT `read_type` values, `prepare` selects `hybrid` unless a generator was selected on the CLI or through an input YAML. When `prepare` uses a generated `initial/` directory, it inherits the generator recorded by `generate` in Hydra, including NanoSim, ART, wgsim, hybrid, and imported generators. This works before FASTQs exist and when preparing a new output directory from another run's `initial/`. Explicit CLI or input-YAML generator settings override inheritance. Older CAMISIM runs without a recorded generator use their saved mode (for example, `ont` selects NanoSim). Untagged inputs without generation metadata keep the `iss` default. `nanosim` (alias `ont`) uses CAMISIM/NanoSim and produces single-end long reads; `art`, `wgsim`, and `hybrid` use their corresponding CAMISIM simulators. They receive the selected regenerated abundance tables and resolved genomes, rather than designing another random community. Imported and prepare-time generator flags are passed to the simulator. A simulator failure stops regeneration instead of substituting ISS reads. CAMISIM and the selected simulator must be installed; the default NanoSim profile controls the long-read length distribution.

Regenerated single-end files use `{sample}_{annotator}.fastq` (or `.fastq.gz`); paired files retain `{sample}_{annotator}_R1/R2.fastq`. Headers preserve taxid and read-type tags. ONT has no R2. A hybrid retains a flattened single-end file for classifiers and separate `{sample}_{annotator}_illumina_R1/R2` and `_ont.fastq` libraries for assembly; generated inputs use `{n}_illumina_R1/R2` and `{n}_ont.fastq` beside `{n}_full.fastq`. These companion libraries survive prepare and QC without becoming separate samples. See [hybrid assembly](Assembly-based-annotation#hybrid-illumina--ont-assembly). Per-sample simulator configuration and logs are kept under `regenerated/.camisim/`.

Hybrid regeneration checks that both short-read and ONT tags are present in the merged output. Existing short-only FASTQs are not reused as a completed hybrid simulation. A hybrid simulation missing either technology fails before re-annotation or training.

Existing regenerated FASTQs are reused. Runs affected by the earlier ISS substitution must be repeated in a new output directory with the intended generator, including re-annotation and reprofiler training; changing a filename or reusing an old model does not correct them.

## Ground truth for ONT and hybrid reads

NanoSim normalizes sequence IDs. SAMOVAR uses the same normalization when staging genomes and recovering each read's source taxid, including duplicated genome names with suffixes. Pooled filenames such as `sample_0.fq` never supply a taxid. Each recovered source must have a positive numeric NCBI taxid; unknown read IDs and ambiguous normalized genome IDs stop generation instead of producing empty or incorrect ground truth. An explicit resolved taxid replaces an invalid existing tag such as `taxid:sample_0`.

Illumina and wgsim read tags precede the `/1` or `/2` mate suffix, for example `read|taxid:562|read_type:illumina/1`. Kaiju truncates identifiers at the first slash; placing tags after the mate suffix loses both ground truth and read type in its reports. Re-harvesting simulator reads repairs the older tag order. Existing affected annotation reports must be regenerated, followed by scoring and any model training that used them.

Genome filenames and catalog entries must resolve to a numeric taxid, or the FASTA must carry a numeric `taxid:` header tag. Arbitrary filenames are not silently assigned to taxid `1`. See [SAMOVAR database](Samovar-database#taxonomy-lookup-and-incomplete-cache-entries) for recovery after a temporary taxonomy-lookup failure. Existing affected FASTQs and downstream results must be generated again; cache repair does not rewrite old runs.

## Hybrid libraries and regeneration

For full runs, generate short and long reads as separate named libraries in the same output directory:

```bash
samovar generate --genome_dir GENOMES --n_samples 2 --generation illumina --reads_generator iss --output_dir RUN
samovar generate --genome_dir GENOMES --n_samples 2 --generation ont --reads_generator nanosim --output_dir RUN
samovar prepare --output_dir RUN
samovar exec --output_dir RUN
```

The legacy `--reads_generator hybrid` output mixes technologies in a single library. It remains usable for initial-only analysis with `samovar prepare --mode benchmark`. A run whose stage window includes read regeneration rejects this mixed library during preparation, before annotation. SAMOVAR does not silently replace ONT reads with ISS reads.

To deliberately regenerate a concrete library from an existing mixed input, set `regeneration.template.libraries` in the pipeline YAML, for example:

```yaml
regeneration:
  template:
    libraries:
      - library_id: short
        technology: illumina
        layout: se
        reads_generator: iss
```

This explicit template requests short reads only; it does not reconstruct the original hybrid. Each template library needs a concrete technology and a matching generator. Declaring `technology: hybrid` or `reads_generator: hybrid` is not a supported single-library template.

## Empty generated samples

`--total_reads` is a per-sample budget: for ISS it counts paired fragments, so `--n_samples 2 --total_reads 20` requests 20 pairs for each sample. When no host genome is supplied, all of that budget goes to the metagenome; the default `host_fraction=RANDOM` does not reserve reads for an absent host. An explicitly named missing host genome is an error.

For ISS, `--host_genome` may use an arbitrary FASTA filename. SAMOVAR resolves a numeric host taxid from the genome catalog or the first FASTA header's `taxid:` tag. If neither provides a taxid, generation preserves unknown ground truth instead of using the filename as a taxid. This applies both to generation from genomes and to host spike-in for abundance-table generation.

ISS and CAMISIM check every requested sample's final R1 file for at least one complete FASTQ record. A zero exit status from the simulator is insufficient if any sample is empty or missing. Generation then fails and names the affected samples; increase read depth or inspect the simulator output before continuing. This applies to table-based generation as well. An R2 file is not required for single-end ONT reads.

Previously skipped inputs or empty samples are not reconstructed automatically. Resolve the conflicting names or generation settings and repeat the affected run in a new output directory.

## Abundance-table regeneration

Select a table generator with `--table_reads_generator`. Every generator receives observed annotations or abundance tables and writes `taxid` + `N_*` tables.

| Mode | Behaviour |
|---|---|
| `direct` | Default. Preserves observed taxid counts and sample names. Aliases are `preserve` and `exact`. |
| `bootstrap` | Dirichlet-multinomial resampling. |
| `vae` | FactorAnalysis over log abundances. |
| `glm` | Correlation-aware synthetic communities in Python. |
| `camisim-table` | CAMISIM log-normal community design over observed taxids. Aliases are `camisim` and `cami`. |
| `samovar` | Optional samovaR implementation (`annotation_regenerate.R`). |
| Imported name | A custom `--type table` implementation. |

`--N` controls the number of synthetic samples for generative methods. `--N_reads` controls read depth during simulation; it does not select a table-generation mode.

### CAMISIM table mode

```bash
samovar prepare --output_dir RUN \
  --table_reads_generator camisim-table \
  --flags table_reads_generator \
    "--log-mu 1 --log-sigma 2 --distribution differential"
```

This uses CAMISIM's community-design logic to make tables. Read simulation still follows the configured read or metagenome generator.

The optional `samovar` generator calls the separate **samovaR R package**. It requires a fresh, nonempty result for every input annotator and the requested number of valid synthetic samples. An R failure, a missing table, or an incomplete generated sample fails the generator; old CSV files cannot satisfy this check. With `samovar` as the only generator, `exec` stops and does not mark `regenerate_tables` complete.

Use samovaR **1.0.1 or newer** for sparse Kaiju tables: 1.0.1 fixes clustering and sampling failures, including `subscript out of bounds`. Updating the Python package alone does not update samovaR. `./install.sh R-package` installs or upgrades samovaR when the installed version is below 1.0.1, keeps versions 1.0.1 or newer, and verifies the minimum version after installation. This also applies when the R package is selected through the full or interactive installer. Offline installation fails if the required version is unavailable. Check `packageVersion("samovaR")` and `find.package("samovaR")` in the configured R environment.

Previously completed runs with missing tables must rerun regeneration after fixing/updating the R package; an old checkpoint does not validate their results. Use `samovar exec --output_dir RUN --redo --startpoint regenerate_tables --endpoint regenerate_tables`, then rerun the affected downstream stages. Fixes to clustering and sparse-data sampling belong to the `r-package` branch; the Python pipeline enforces completeness independently of the installed package version.

### Comparing several table generators

Repeat `--table_reads_generator` to make several candidate sets. `shannon_ks` is the default table scorer:

```bash
samovar prepare --output_dir RUN \
  --table_reads_generator direct \
  --table_reads_generator bootstrap \
  --table_reads_generator glm \
  --table-score shannon_ks
```

Candidates are kept under `.table_candidates/`. The winning tables and `table_selection.json` are written to `regenerated/.regenerated_abundance/`. Failed generators emit a warning and are recorded under `generate_errors` in `table_selection.json`; their partial CSV files are not eligible for selection. When another generator succeeds, its complete result can still be used. If all generators fail, regeneration fails.

Flags can target the generator group or one named generator:

```bash
samovar prepare --output_dir RUN \
  --table_reads_generator camisim-table \
  --flags table_reads_generator "--log-mu 1" \
  --flags camisim-table "--log-sigma 0.5"
```

Custom generators are imported as `--type table`:

```bash
samovar tools import \
  -n my_generator \
  --exec-path ./my_generator.py \
  --type table \
  --flags "--foo 1"

samovar prepare --output_dir RUN \
  --table_reads_generator my_generator \
  --flags table_reads_generator "--bar 2"
```

The custom Python entry point is `regenerate(annotation, metadata, config)`. See [Custom-tools-import](Custom-tools-import) for the table contract.

### SparseDOSSA2

SparseDOSSA2 is an optional R-backed table generator and scorer:

```bash
./install.sh SparseDOSSA2

samovar prepare --output_dir RUN \
  --table_reads_generator sparsedossa2-fit \
  --table_reads_generator bootstrap \
  --table-score sparsedossa2-cv \
  --N 10 \
  --flags sparsedossa2 "--workers 4 --cv-folds 5"
```

Available preset generators include `sparsedossa2-stool`, `sparsedossa2-vaginal`, and `sparsedossa2-ibd`. R and required binary R dependencies come from `environment.yml`; update older environments before installing the package (see [Installation](How-to-install#r-package-samovar)). Import details are in [Custom-tools-import](Custom-tools-import).

`sparsedossa2-fit` requires at least four taxa each observed in at least two input samples, and at least two nonempty samples after that filtering. The fit estimates a three-parameter density; a smaller table is reported as `unsupported` before EM instead of attempting a numerically fragile fit. This minimum does not guarantee convergence on every larger dataset. The `sparsedossa2-stool`, `-vaginal` and `-ibd` preset generators remain available for small input communities; the separate CV scorer needs at least four nonempty samples.

With multiple generators, an unsupported fit candidate is excluded and its annotator/reason is saved in `table_selection.json` under `unsupported`, separately from technical `generate_errors` / `failed`. The MultiQC table description shows this reason. The fit candidate produces all its annotator tables as one operation: an unsupported annotator excludes that candidate for the run. If it is the only requested generator, regeneration fails clearly without writing a substitute table. Numerical failures on otherwise supported data, missing R dependencies and damaged output remain errors, not `unsupported`. Resume/scoring does not reuse stale CSVs from an excluded candidate.

Update an installed copy of the R driver with `./install.sh SparseDOSSA2` before rerunning affected `regenerate_tables` and `score_regenerated_tables` checkpoints. Old completed selections are not relabeled automatically.

## Generating reads from tables

The table path has two implementations:

1. A `table_reads_generator` writes abundance tables, then a `reads_generator` such as ISS, ART, wgsim, or NanoSim converts each table to FASTQ.
2. A `metagenome_generator` consumes abundance tables and produces the community and reads itself.

Both routes must leave FASTQ under `regenerated/` with names that downstream sorting and annotation can discover.

To generate initial reads from an abundance table, pass `-i abundance.csv` to `samovar generate`. `--reads-generator` selects the reads contract: `iss` (the default), `art`, `wgsim`, `nanosim`, `hybrid`, `camisim`, or a tool imported with `samovar tools import --type reads`.

With `-i` and a generator other than ISS, `generate.sh` calls that contract instead of the InSilicoSeq Snakefile. `art`, `wgsim`, `nanosim`, `hybrid`, and `camisim` run through CAMISIM. Install the checkout and Nextflow with `./install.sh CAMISIM` and `./install.sh nextflow`; Illumina ART is `./install.sh ART`. If the checkout or Nextflow is missing, generation stops and names what is missing.

`--table-reads-generator` (also `--regeneration-mode`) rewrites the abundance table before reads are simulated. It accepts `direct`, `concat_weighted`, `bootstrap`, `vae`, `glm`, `samovar`, or a tool imported with `samovar tools import --type table`, and it requires `-i`. Without `-i`, generate exits with an error.

To run only the regenerated-read stage on an existing run directory, slice `exec` with `--startpoint regenerate_reads --endpoint regenerate_reads`.

## Genome lookup

`--reannotation-level` controls how broadly SAMOVAR searches for genomes when an exact taxid is unavailable.

| Value | Alias | Search after exact taxid |
|---|---|---|
| `taxid` | `t` | Exact taxid only. This is the default. |
| `species` | `s` | Species. |
| `genus` | `g` | Species, then genus. |
| `family` | `f` | Species, genus, then family. |
| `any` | `a` | Species through phylum. |

The local run directory and genome catalog are checked before NCBI. Taxonomic matching uses `nodes.dmp` and `merged.dmp`. If no indexed genome matches, SAMOVAR queries NCBI for a complete RefSeq assembly and updates `genomes.data`.

```bash
samovar prepare --output_dir RUN \
  --reannotation-level genus \
  --kraken2-test "kraken2 phage_test"
```

### Interrupted and concurrent downloads

Genome fetches are serialized per identifier in the shared processed cache. Downloads, FASTA processing, compression and catalog staging publish a closed temporary file with an atomic rename; other processes never consume a partially written final file. File locks remain reusable synchronization files, not completion checkpoints.

An interrupted write leaves only a hidden `.pending` staging file. The next attempt warns and starts that transfer/write again; successful publication removes staging without retaining a per-genome completion checkpoint. Downloads check Content-Length when provided and read gzip through EOF/CRC before publication. Cached FASTA lookup, including `genomes.data`, rejects empty, malformed or damaged gzip files with a warning and allows another local source or a fresh download. A failed replacement does not publish a partial result.

Validation results are cached in memory by path, inode, size and nanosecond modification/change times. Unchanged files are not scanned repeatedly within a process; the first validation still reads the file. Historical plain FASTA truncated at a valid sequence boundary cannot be distinguished from an intentionally shorter genome without external length/checksum metadata. New atomic publication prevents this interruption case.

## Generate versus regenerate

Use `samovar generate` to create initial reads from a genome directory or `--accessions`. Its output goes to `initial/`.

Use `samovar exec` with the `regenerate_reads` checkpoint to create training and evaluation reads from annotation-derived abundance tables. Its output goes to `regenerated/`.

Using `--simulator camisim --camisim-mode table` during `generate` affects the initial generation stage. Choose `--reads_generator` or `--metagenome_generator` explicitly on `samovar prepare` for the later regeneration checkpoint; the initial generate settings do not select that backend.

The genome catalog and `--reindex` behaviour are described in [Samovar-database](Samovar-database).
