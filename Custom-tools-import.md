# `samovar tools import`

Register an executable in the install config (`tools.<name>`) so `prepare` / `exec` / `resolve_executable` find it without a full `./install.sh`. Annotator indexes use the same CLI with `--type database` (writes `databases.*`, not `tools.*`).

For an assistant-guided import, install the portable SAMOVAR harness and use
the [`samovar-tools-import` skill](https://github.com/ctlab/samovar/blob/0.16%2B/Agents/skills/samovar-tools-import/SKILL.md).
It guides contract selection, tool-specific tests, the existing `--pytest`
contract check, and a smoke test in the consuming stage.

```bash
samovar tools import \
  --name kaiju \
  --env "" \
  --exec kaiju \
  --exec-path /usr/bin/kaiju \
  --type annotator
```

| Flag | Alias | Meaning |
|------|--------|---------|
| `--name` | `-n` | Config key. Also the prepare token (`--kaiju-test "kaiju /db"`). |
| `--env` | | `""` (host) or `conda` (path is a sidecar prefix). Default `""`. |
| `--exec` | | Binary name (default: `--name`). Used as `prefix/bin/<exec>` when `--exec-path` is a conda env directory. |
| `--exec-path` | | File, conda prefix, or a name on `PATH`. If omitted, `PATH` is searched for `--exec` then `--name`. |
| `--type` | `-t` | Stage / `tool_group`, or `database` / `db` to write `databases.*`. |
| `--tool` | | Annotator that uses this DB (`--type database`). Also accepted as `-n kraken2:dbname`. |
| `--flags` | | Native CLI flags. For a tool: stored on `tools.*`. For a database: merged into that annotator's extra at prepare. |
| `--lazy-install` | | Rebuild recipe for a **binary** (`@file` or `-` for stdin). |
| `--lazy-download` | | Rebuild recipe for a **database** (`@file` / `--lazy-download-file`). |
| `--url` | | Official archive URL for a database (feeds `lazy-download`). |
| `--tool-version` | | Version stored in the key (`name:version`). |
| `--inputs` | `--glob` | Input glob under the run output dir (6th `tools.*` slot). Scoring/viz default: `*annotations`. |
| `--pytest` | | Run the matching stage-contract test for an importable stage type on dest. Import is written only if the test passes. Path-only groups (`runtime`, `compiler`, `workflow`) and database catalog entries do not have a stage contract. |
| `--bibtex` | `--citation` | Inline BibTeX (repeatable). Several `@entry` blocks in one string become several files. `@FILE` is the same as `--bibtex-file`; `-` reads stdin. |
| `--bibtex-file` | `--citation-file` | Path to a `.bib` / `.txt` file to link into the citation registry (repeatable). |

`--type` values: `annotator` (`a`, **`feature`** / `seq2feature`), `profiler`, `reads_generator` (`reads`), `metagenome_generator` (`meta`), `table_reads_generator` (`table`), `table_scoring` (`table-scoring`), `concordance`, `sample_scoring` (`sample-score`), `sample_filtering` (`sample-filter`), `scoring` (`score`, `viz`), `reprofiler` (`ml`), **`feature_importance`** (`fi`), `export` (`corrector`, `abundance_corrector`), `annotation_converter` (`converter`), `qc` (`QC`, `trim`), `assembler`, `gene_caller`, `binner`, `binner_qc`, `binner_combine`, `mag_taxonomy`, `aligner`, `mag_quantifier`, `taxon_quantifier`, `read_assigner`, `workflow`, `runtime`, `compiler`, **`database`** (`db`). The `runtime`, `compiler`, and `workflow` groups register executable paths used by SAMOVAR; they are not stage plugin contracts and do not support `--pytest`. `database` writes a catalog entry, not a `tools.*` plugin, and also does not support `--pytest`.

Contract tests (run with `--pytest` or `pytest tests/test_tool_contracts.py --tool PATH --tool-type GROUP`):

| `--type` | in | out |
|----------|----|-----|
| annotator / feature | FASTQ `-i/-I` | `seq` + `taxID_*` and/or `feat_*` TSV |
| profiler | FASTQ `-i/-I`, DB `-d` | `taxid` + `N_*` CSV and metadata; includes the [MultiQC profile boundary](Sample-profiles#multiqc-profile-input-contract-0144) |
| table | abundance / annotation | `dict` of `taxid`+`N_*` from `regenerate()` |
| table-scoring | observed + generated tables | ranking dict (`rank_value`) |
| sample-scoring | generated + reference tables | per-sample quality scores |
| concordance | aligned sample-indexed distance matrices + config | statistic/pvalue/status and provenance; see [scorer contract](How-we-score#beta-diversity-concordance) |
| sample-filtering | table + sample scores | subset of sample columns |
| scoring | paths + dest | files from `score()` |
| reads / meta | job spec | FASTQ paths from `generate()` |
| qc | FASTQ `-i/-I` | trimmed FASTQ |
| ml | regenerated + GT + initial | reprofile tables |
| feature-importance | model + regenerated Annotation + abundances | MultiQC `*_mqc.json` |
| export | Annotation + dest + optional reference (`true`) | abundance / kraken2 / CAMI files |
| assembler … read_assigner | nested MAG stages | see [Assembly-based-annotation](Assembly-based-annotation) |

The MAG pipeline is an outer **annotator**. Inner stages (`assembler`, `binner`, …) are documented on [Assembly-based-annotation](Assembly-based-annotation).

## Reuse or prepare a catalog database

```bash
samovar import --ensure --type database --tool kraken2 --name standard_8GB
samovar import --ensure --no-download --type database --tool kraken2 --name standard_8GB
samovar build --type kraken2 --config_path genomes.yaml --db_path indexes/toy --index toy --if-missing
```

`--ensure` selects the exact tool/name from the install catalog. A ready index is
reused; otherwise its stored download recipe or official URL is run with `PREFIX`
set to the destination. Use `--url` for an archive and `--exec-path` to choose its
destination. Without a recorded path, downloads go under `databases/TOOL/NAME`
next to the install config. Failed downloads and missing index files are errors;
`--no-download` checks without fetching. A usable existing index supplied with
`--exec-path` can be registered without downloading. Another
installed database is never silently substituted for the requested name.

`build --if-missing` requires `--index`. It checks that catalog index before
preprocessing or building; an absent index follows the usual build and registration
path. Kaiju build YAML accepts `fetch_missing: false` to use local proteins/GFF or
translate the supplied nucleotide FASTA without downloading extra annotations.

### Optional confidence for each annotator output

A headered annotator TSV can attach confidence to each taxonomic or feature
output by appending `_confidence` to that output's exact name:

```text
seq  taxID_A  taxID_B  feat_gc  taxID_A_confidence  taxID_B_confidence  feat_gc_confidence
r1   562      4932     0.4      0.9                 0.6                  1.0
```

Use tabs between fields. Each confidence column requires its corresponding
output in the same table. The combined name appends `_confidence` to the
renamed output, for example `taxID_myclf_0_A_confidence` belongs to
`taxID_myclf_0_A`. Tool, database/run, and output identities stay together
through incremental ingestion, CAT export, and resume.

Confidence is optional. Empty cells remain missing; an absent estimate is not
zero. It is never an additional taxonomic vote or a separate abundance table.
The transport preserves annotator values without calibrating them: numerical
comparison requires a consumer to declare compatible scales and calibration
contexts. Unbound legacy fields named `confidence` or `feat_confidence` do not
identify an output and are not automatically used to resolve consensus ties.

Existing annotators that emit only taxonomic or feature values keep the same
contract. Validate a custom executable with `samovar tools import --type
annotator --pytest` before selecting it in `prepare`.

---

## Databases (`--type database`)

Writes `databases.<annotator>.<name:version>` (`path`, `flags`, `lazy-download`, `url`, `version`). Does **not** go under `tools.*`.

```bash
samovar tools import --type database \
  -n standard_8GB --tool kraken2 \
  --exec-path /path/to/kraken2_db \
  --tool-version 2025oct \
  --flags "--memory-mapping" \
  --url https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08gb_20251015.tar.gz
```

`-n kraken2:standard_8GB` is the same as `-n standard_8GB --tool kraken2`. `--exec-path` may be a directory, a file (`.qza`, `.fa.gz`), or a centrifuge prefix (`p_compressed+h+v` when `.1.cf` exists). `--lazy-download @fetch.sh` stores a custom rebuild script; if omitted, known official URLs get a curl/tar recipe.

Then prepare uses the indexed **name**, not the filesystem path:

```bash
samovar prepare --output_dir RUN --kraken2-test "kraken2 standard_8GB"
```

`flags` on the DB record are native tokens for that classifier and are appended to its command. CLI leftovers after the name (`--kraken2-test "kraken2 standard_8GB --threads 8"`) still apply. `samovar build --type kaiju --index NAME --flags "…"` also registers this object.

`samovar export` (full) packs the tree plus `db-meta/.../lazy-download.sh`; unfold `install.sh` re-imports with `--type database`.

Stored row:

```text
"name": ["env", "workflow", "path", "tool_group"]
"name": ["env", "workflow", "path", "tool_group", "flags"]            # --flags set
"name": ["env", "workflow", "path", "tool_group", "flags", "inputs"]  # scoring, or --inputs set
```

`workflow` is `conda` when `--env conda`, otherwise `bash`. `path` is the resolved file, or the conda prefix. The 5th slot is extra CLI flags from `samovar tools import --flags "…"`. Empty flags are omitted unless a 6th `inputs` slot is present (scoring/viz).

Those flags are merged at **prepare / run** with `samovar prepare --flags TOOL "…"`. `TOOL` can be the imported `--name`, or the group (`annotator` / `a`, `table_reads_generator` / `table`). Import flags first, then flags from the prepare token (`--myclf-test "myclf /db leftover…"`), then `--flags`.

```bash
samovar tools import -n myclf --exec-path /scratch/myclf.py --type annotator \
  --flags "--confidence 0.1"
samovar tools import -n myboil --exec-path /scratch/myboil.py --type table \
  --flags "--log-mu 1 --log-sigma 2"

samovar prepare --output_dir RUN \
  --myclf-test "myclf /path/to/db --threads 8" \
  --flags myclf "--keep-tmp" \
  --table_reads_generator myboil \
  --flags table_reads_generator "--distribution replicates"
```

`--flags annotator "…"` applies to every annotator in that prepare. `--flags myclf "…"` applies only to the run whose `type` / `run_name` / command basename is `myclf`. Same for `--flags table_reads_generator` vs `--flags myboil` / `--flags camisim-table`, `--flags reads_generator` vs `--flags iss` / `--flags myreads`, `--flags metagenome_generator` vs `--flags constant_iss` / `--flags camisim`, `--flags qc` / `--flags trim` vs `--flags gc_filter`, `--flags scoring` / `--flags viz` vs `--flags counts`, `--flags ml` / `--flags reprofiler` vs `--flags linear` / `--flags random_forest`, `--flags feature-importance` / `--flags fi` vs `--flags builtin`, `--flags export` / `--flags corrector` vs `--flags logistic` / `--flags logistic_correction`.

```bash
# Native classifier already on PATH
samovar tools import -n kaiju --exec kaiju --type annotator

# Conda sidecar (prefix, not the file)
samovar tools import -n nanosim --env conda --exec simulator.py \
  --exec-path "$SAMOVAR_ROOT/.cache/samovar/envs/nanosim" --type meta

# Your own annotator script. It is executed as a program, so it must be executable.
chmod +x /scratch/myclf.py
samovar tools import -n myclf --exec-path /scratch/myclf.py --type annotator
```

Import of an annotator that is not executable prints a warning naming the file. Exec then stops with `Permission denied` and that path, instead of an empty log.

Then:

```bash
samovar prepare --output_dir RUN --myclf-test "myclf /path/to/db"
```

`./install.sh` rediscovers PATH tools and keeps existing `tools.*` values.

## Citations

Import can attach one or more BibTeX records. They are merged into the user citation registry next to the install config (`$SAMOVAR_CONFIG` directory `/cite/citations.json`, or `$SAMOVAR_CITE`) as `{tool: ["file.bib", …]}` without dropping other tools. Bundled papers stay in the checkout `cite/` map. The same filenames are stored on the `tools.*` object as `"citation": ["…"]`.

At the end of `samovar prepare`, selected tools are gathered into `used_citations.bib` in the run directory (and `.log/configs/used_citations.bib`). Tools without a record warn and do not fail prepare. The same prepare also fills `methods.md` / `samovar-method.md`, `methods.tex`, and `methods.tsv` from `cite/methods/*.txt` templates. Re-run with `samovar methods --output_dir RUN` (alias `samovar-method`).

```bash
samovar tools import -n myclf --exec-path /scratch/myclf.py --type annotator \
  --bibtex '@article{myclf2024, title={My clf}, year={2024}, author={A}}'

samovar tools import -n myclf --exec-path /scratch/myclf.py --type annotator \
  --bibtex-file /scratch/myclf.bib --bibtex-file extra.txt
```

Re-importing the same BibTeX is idempotent. A later `--bibtex` / `--bibtex-file` **adds** records. Omit the flags to leave existing citations in place.

---

## How a tool must look (by `--type`)

### `annotator`

**Input** (SAMOVAR always passes these flags):

| Flag | Value |
|------|--------|
| `-i` | R1 FASTQ (`.fastq` or `.fastq.gz`) |
| `-I` | R2 FASTQ (may be empty; still passed) |
| `-d` | Database path from prepare (`--name-test "name DB"`) |
| `-o` | Output file path (create/overwrite) |
| `-t` | Thread count |
| extra | Tokens from import `--flags`, leftover after `db` in `--name-test "name DB …"`, and prepare `--flags annotator|NAME "…"` |

Do **not** require `-p` unless you are a `custom.sh` router tool (`centrifuge`, `metauto`, `assembly_hybrid`). Imported annotators are invoked **directly**. Extra flags are appended at the end of that command (after `-t`).

**Output file** (`-o`): tab-separated table with a `seq` (read ID) column plus **taxonomic annotations and/or numeric features**. One tool may emit many of each, or only one kind.

Legacy two-column form (no header) is still valid:

```text
<read_id>	<ncbi_taxid>
```

Headered form (required when the tool emits features, or more than one taxID):

```text
seq	taxID	taxID_species	AA	AT	GC
read0	562	562	4	1	0.5
```

- `read_id` / `seq` is the FASTQ header token without `@`, without `/1` `/2`.
- Tax columns: `taxID` / `taxid` / `tax_*` (several allowed). Combined tables name them `taxID_<tool>_<n>[_id]`.
- Feature columns: everything else except `classified` / `taxa` / Kraken `k-mer` maps (those maps are dropped and never loaded). Combined tables name them `feat_<tool>_<n>[_id]`. The extra `id` postfix is the column name (`AA`, `length`, …) and may be empty when a tool emits a single unnamed feature.
- A Feature extractor (`--type feature`, alias of `annotator`; multi-agent name `seq2feature`) is the same CLI: filtered FASTQ in, table of read IDs + features out. Built-in `kmer2` (`samovar prepare --kmer2-test "kmer2 ."`) writes 16 ACGT dinucleotide counts (`AA`…`TT`) without a separate import step.
- Native Kraken length becomes `feat_<tool>_<n>_length` (the legacy combined `length` column is still filled from the first such value).
- Empty `-o` is allowed (zero reads).
- Snakemake names native files `{sample}_{run}.{tool}.out` and imported scripts `{sample}_{run}.custom_{name}.out`.

`--type feature` / `features` / `seq2feature` store group `annotator`. Annotator scoring (`--type scoring`) uses **only** `taxID_` / `tax_` columns, never `feat_`, regardless of the scoring function. ML / GLM reprofilers train on `taxid_*` votes plus `feat_*` (and `length`).

**Processing:** classify and/or extract features → write that TSV. Do not write logs into `-o`. Put temp files next to `-o` or under `$TMPDIR` and delete them.

Exit `0` on success even if every read is unclassified (empty file) or the extractor wrote only features. Non-zero abort the annotators Snakemake rule.

Native names (`kraken2`, `kaiju`, `metaphlan`, …) keep their own CLIs; import only records the binary path. Do not import those under a new `--name` if you still pass `--kaiju-test "kaiju …"` — the type is taken from the command basename.

```bash
samovar prepare --output_dir RUN --kmer2-test "kmer2 ." --kraken2-test "kraken2 toy"
```

### `reads_generator`

Same import pattern as annotators and table regenerators: register a binary, then pass its name to **generate** and **prepare**. Extra CLI flags from `samovar tools import --flags` (5th `tools.*` slot) are merged with `samovar generate --flags` / `samovar prepare --flags`. A **reads** tool only turns an abundance table (or equal mix from `--genome_dir`) into FASTQ. Combined community+reads tools use `--type meta` / `--metagenome_generator` below.

```bash
samovar tools import -n myreads --exec-path /scratch/myreads.py --type reads \
  --flags "--profile hiseq"
chmod +x /scratch/myreads.py

samovar generate --output_dir RUN --genome_dir genomes --host_genome host.fna \
  --reads_generator myreads \
  --flags myreads "--keep-tmp"

samovar prepare --output_dir RUN --reads_generator myreads \
  --flags reads_generator "--threads 4" \
  --kraken2-test "kraken2 /db"
```

`--type reads` stores group `reads_generator`. NanoSim may be `--type meta` (`metagenome_generator`); both groups are accepted. `--flags reads_generator "…"` applies to every reads tool in that run; `--flags iss` / `--flags art` / `--flags myreads` apply only to that name.

**Built-ins** (no import required):

| Name | Generate | Prepare (from abundance tables) |
|------|----------|----------------------------------|
| `iss` | InSilicoSeq; FASTQ `{sample}_full_R1/R2.fastq` | Same mixer; `{sample}_{annotator}_R*` |
| `art` / `illumina` | CAMISIM ART; also `{sample}_illumina_R*` then `{sample}_full_R*` | ISS mix + `read_type:illumina` in headers and `{sample}_{annotator}_illumina_R*` copies |
| `wgsim` | CAMISIM wgsim | Same, `read_type:wgsim` |
| `nanosim` / `ont` | CAMISIM NanoSim3 | Same, `read_type:ont` |
| `hybrid` | CAMISIM one run per tech; headers `read_type:<tech>` | ISS mix (no fake per-tech split) |
| `camisim` | CAMISIM community design (`--camisim-mode table` by default) | — |

`--simulator camisim` is still valid; `--reads_generator art` is the same as `--simulator camisim --camisim-mode illumina`. Import flags on `iss` / `art` / `wgsim` / `nanosim` are appended to ISS or Nextflow as extra tokens.

**Input** (custom tools always get these; omit `-i` when generate uses dirs only):

| Flag | Value |
|------|--------|
| `-i` | Abundance CSV (`taxid`, `N_<sample>`…). Optional if `--genome-dir` is set. |
| `-o` | Output directory (create FASTQ here) |
| `-m` | Samples metadata CSV (omitted when unset) |
| `--genome-dir` | Community genomes (generate-style) |
| `--host-genome` / `--host-fraction` | Host spike-in; fraction or `RANDOM` |
| `--n-samples` / `--total-reads` / `--seed` / `--model` | Same as `samovar generate` |
| `--stage` | `generate` or `regenerate` |
| `--annotator` | Annotator token on prepare (`{sample}_{annotator}_R*`) |
| `--read-type` | Extra filename id (repeatable: `illumina`, `sequence_type`, …) |
| `--gzip-reads` | Write `.fastq.gz` |
| extra | Import `--flags` then prepare/generate `--flags reads_generator\|NAME` |

Generate without a table uses `--genome_dir`, `--host_genome`, `--host_fraction`, `--n_samples`, `--total_reads` like stock ISS. Generate `-i abundance.csv` feeds that table instead of a uniform community (ISS and custom tools).

**Output FASTQ** (`.fastq` or `.fastq.gz`):

- Headers must keep a recoverable true taxid: `taxid:<digits>` (ISS combined genomes already do this; CAMISIM harvest adds `\|taxid:`). If you have a true label under another token, keep `taxid:` as well so `extract_true_taxid` works.
- Hybrid / multi-tech: add `read_type:<token>` on the same header. Extra ids may appear in the **filename** as well as the header: generate `{sample}_{sequence_type}_R1.fastq` plus the canonical `{sample}_full_R1.fastq`; prepare `{sample}_{annotator}_{sequence_type}_R1.fastq` plus `{sample}_{annotator}_R1.fastq`. Annotators and scoring use the canonical (`_full` / `_{annotator}`) stem; tech copies are not classified twice.
- Paired outputs: `{prefix}_R1.fastq` and `{prefix}_R2.fastq` (R2 may be empty for ONT).

**Preferred contract — Python module** (`--exec-path` ends in `.py`):

```python
from typing import Dict, List, Optional
import pandas as pd

def generate(spec: dict, metadata: Optional[pd.DataFrame], config: dict) -> List[str]:
    # spec has abundance_table, genome_dir, host_genome, host_fraction,
    # n_samples, total_reads, output_dir, stage, annotator, extra_ids, gzip_reads
    # config["extra_argv"] is import + CLI flags
    _ = metadata
    out = []
    # write FASTQ under spec["output_dir"] with taxid: in headers
    return out
```

Alternatively `class ReadsGenerator` with `generate(self, spec, metadata, config)` or `run(...)`. Use `if __name__ == "__main__"` so import does not run the CLI.

If the name is not in the install config (`tools.NAME` with group `reads_generator` or `metagenome_generator`), interactive generate and prepare offer an import path. Without a successful import, validation still fails. Unknown custom names do not get an automatic package installer.

ISS/ART/wgsim/NanoSim **native** CLIs stay unchanged when you only import them for PATH / conda prefix. Their SAMOVAR wrappers still tag `taxid:` / `read_type:` and extra filename ids as above.

### `metagenome_generator`

Combined **community design + read simulation** in one tool (CAMISIM is the built-in example). Import with `--type meta` (not `--type reads`). Used in both `samovar generate` and `samovar prepare`.

```bash
samovar tools import -n constant_iss \
  --exec-path examples/metagenome_generator/constant_iss.py --type meta \
  --flags "--model hiseq"

samovar generate --output_dir RUN --genome_dir genomes --host_genome host.fna \
  --metagenome_generator constant_iss \
  --flags constant_iss "--n-reads 400"

samovar prepare --output_dir RUN --metagenome_generator constant_iss \
  --flags metagenome_generator "--model hiseq" \
  --test-genomes \
  --kraken2-test "kraken2 /db"
```

`--flags metagenome_generator "…"` applies to the combined tool in that run; `--flags constant_iss` / `--flags camisim` apply only to that name. Import `--flags` (5th slot) are merged first.

**Built-ins** (no import required): `camisim` (community design + ISS/ART depending on `--camisim-mode`), `hybrid`, `nanosim`. Same as `--simulator camisim` / `--reads_generator hybrid`.

**Custom contract** is the same FASTQ layout as `reads_generator` (`taxid:` / `read_type:`, `{sample}_full_R*` on generate, `{sample}_{annotator}_R*` on prepare), but the tool **owns abundances**: generate may ignore a table and draw a constant/equal community from `--genome-dir` + host fractions; prepare may flatten observed counts to a constant profile then simulate. Python `generate(spec, metadata, config) -> list[str]` or the same CLI as reads (`-i/-o/--genome-dir/--host-fraction/--stage/--annotator` + extra flags).

If `NAME` is not in the install config with group `metagenome_generator`, generate and prepare **error**.

Shipped example: `examples/metagenome_generator/constant_iss.py` (equal taxid counts + ISS).

### `qc`

FASTQ metagenome → trimmed metagenome. **Default is absent**: `setup_reads` / ISS output is treated as already trimmed (the `qc_initial` / `qc_generated` checkpoints are identity copies into `initial_trimmed/` and `regenerated_trimmed/`). Annotators always read the trimmed dirs.

Import with `--type QC` (aliases `qc`, `trim`, `quality`). Native short-read trimmers: **fastp**, **Trimmomatic**, **Cutadapt**. ONT: **Chopper**, **NanoFilt**. A GC-content filter is the Python contract example (`tests/tools/gc_filter.py`).

```bash
samovar tools import -n fastp --type QC \
  --exec-path fastp \
  --lazy-install 'conda install -y bioconda::fastp' \
  --pytest

samovar tools import -n chopper --type QC \
  --exec-path chopper \
  --lazy-install 'conda install -y bioconda::chopper' \
  --pytest

samovar prepare --output_dir RUN --qc fastp \
  --flags qc "--thread 8" \
  --kraken2-test "kraken2 /db"

# hybrid: short-read QC on Illumina, Chopper on ONT
samovar prepare --output_dir RUN --qc fastp \
  --qc-postfix ont:chopper \
  --kraken2-test "kraken2 /db"
```

`--qc-initial` / `--qc-generated` override one side (`none` / `identity` / omit = identity). `--flags qc "…"` applies to every QC tool; `--flags chopper "…"` only to that name.

Native CLIs (plus import/prepare extra flags; `--threads` is translated):

- **fastp**: `fastp -i R1 -I R2 -o dest_R1 -O dest_R2 --thread N`
- **Trimmomatic**: `trimmomatic PE -threads N R1 R2 dest_R1 unpaired1 dest_R2 unpaired2 MINLEN:1`
- **Cutadapt**: `cutadapt --cores N -a … -A … -o dest_R1 -p dest_R2 R1 R2`
- **Chopper** / **NanoFilt**: stdin FASTQ → stdout (SE). Defaults `-q 0 -l 1`. Chopper gets `--threads N`.

Checkpoints: `qc_initial` (after `setup_reads`), `qc_generated` (after `sort_reads`). YAML keys: `qc`, `qc_initial`, `qc_generated`, `qc_postfix: {illumina: fastp, ont: chopper}`.

**Preferred contract — Python module** (`--exec-path` ends in `.py`):

```python
from typing import List, Optional

def trim(r1: str, r2: Optional[str], dest_r1: str, dest_r2: Optional[str], config: dict) -> List[str]:
    # write dest_r1 / dest_r2 (empty files are allowed); keep mates in lockstep
    return [dest_r1] + ([dest_r2] if dest_r2 else [])
```

Alternatively `class QC` with `trim` / `run`. `samovar tools import --pytest` runs `tests/test_tool_contracts.py::test_qc_contract`.

### `table_reads_generator`


Same idea as a custom annotator: you implement a named tool, import it, then pass that name as the table-regeneration mode.

Built-in modes stay in Python (`direct`, `bootstrap`, `vae`, `glm`, `camisim-table`) or optional R (`samovaR`, prepare name `samovar`). They all take an `Annotation` object (the concatenated `taxID_*` / `sample` table) and emit per-annotator abundance CSVs (`taxid`, `N_<sample>`…). Optional **samples metadata** is a second table (`sample` plus any covariates). Built-ins ignore it (`null` is fine). Your method may use it.

```bash
samovar tools import -n myboil --exec-path /scratch/myboil.py --type table
chmod +x /scratch/myboil.py

samovar prepare --output_dir RUN --table_reads_generator myboil \
  --kraken2-test "kraken2 /db"
```

`--regeneration_mode myboil` is the same flag. YAML:

```yaml
regeneration_mode: myboil   # or table_reads_generator: myboil
samples_metadata: /path/to/samples.csv   # optional
```

If `myboil` is not in the install config (`tools.myboil` with group `table_reads_generator`), interactive prepare offers an import path. Without a successful import, prepare/regenerate validation still fails.

**Several generators, pick the best.** Repeat `--table_reads_generator` (or pass a YAML list). Exec regenerates each candidate, scores it, and keeps the winner for ISS.

Built-in scorer `shannon_ks` (default `--table-score`): two-sample Kolmogorov–Smirnov test on Shannon alpha-diversity. Observed values come from the initial annotation (one Shannon per annotator×sample). Generated values come from that method's abundance table (`N_*` columns). The method with the **smallest KS statistic** (diversity distribution closest to the annotation) is selected. Report: `regenerated/table_selection.json`.

```bash
samovar prepare --output_dir RUN \
  --table_reads_generator direct \
  --table_reads_generator bootstrap \
  --table_reads_generator glm \
  --table-score shannon_ks \
  --kraken2-test "kraken2 /db"
```

```yaml
table_reads_generator: [direct, bootstrap, glm]
table_score: shannon_ks
```

**SparseDOSSA2** (optional R package: `./install.sh SparseDOSSA2`). Wiki: [SparseDOSSA2](https://github.com/biobakery/biobakery/wiki/SparseDOSSA2). Install records table generators and a CV scorer in the install config:

| Prepare name | SparseDOSSA2 call |
|--------------|-------------------|
| `sparsedossa2-fit` | `fit_SparseDOSSA2` on the annotation table, then `SparseDOSSA2(template=fitted, new_features=FALSE)` |
| `sparsedossa2-stool` / `-vaginal` / `-ibd` | `SparseDOSSA2(template="Stool"\|"Vaginal"\|"IBD")`; Feature* rows are mapped onto observed taxids by abundance rank |
| `--table-score sparsedossa2-cv` | `fitCV_SparseDOSSA2` on each generated table; higher `cv_goodness_of_fit` wins |

Flags (`--flags sparsedossa2 "…"` or `--flags sparsedossa2-fit`): `--template`, `--fit`, `--workers` / `--parallel` (R `future::multisession`; CV uses the wiki sample-level plan), `--cv-folds` / `--K`, `--lambdas`, `--lambda`, `--n-feature`, `--new-features`, `--verbose`, `--seed`.

```bash
./install.sh SparseDOSSA2
samovar prepare --output_dir RUN \
  --table_reads_generator sparsedossa2-fit \
  --table_reads_generator sparsedossa2-stool \
  --table_reads_generator bootstrap \
  --table-score sparsedossa2-cv \
  --N 10 \
  --flags sparsedossa2 "--workers 4 --cv-folds 5 --verbose"
```

Example: `examples/multiple_tables/pipeline.sh`.

**Preferred contract — Python module** (`--exec-path` ends in `.py`):

Example run: `examples/multiple_tables/pipeline.sh` (writes `samovar/multiple_tables`).

**Preferred contract — Python module** (`--exec-path` ends in `.py`):

```python
from typing import Dict, Optional
import pandas as pd
from samovar.parse_annotators import Annotation
from samovar.regenerate import regenerate_preserve

def regenerate(
    annotation: Annotation,
    metadata: Optional[pd.DataFrame],
    config: dict,
) -> Dict[str, pd.DataFrame]:
    # metadata is None unless samples_metadata was set
    _ = metadata
    return regenerate_preserve(
        annotation.DataFrame,
        n_reads=config.get("N_reads"),
    )
```

`config` includes `N`, `N_reads`, `seed`, `annotation_dir`, `output_dir`, `extra_flags` / `extra_argv` (imported `--flags` plus prepare `--flags table_reads_generator "…"`), and the rest of the regenerate YAML. Return `{annotator: DataFrame}` with columns `taxid` and `N_<sample>`.

Alternatively define `class TableRegenerator` with `run(self, annotation, metadata, config)` (same types).

**CLI fallback** if there is no `regenerate()` / `TableRegenerator.run`:

| Flag | Value |
|------|--------|
| `-i` | Annotation directory (`*.annotation.csv`) |
| `-o` | Output directory (write `{annotator}.csv`) |
| `-m` | Samples metadata CSV (omitted when unset) |
| `--seed` / `--N` / `--N_reads` | Same as pipeline config |
| extra | Tokens from import `--flags` and prepare `--flags table_reads_generator "…"` |

Exit `0` after writing abundance CSVs. Use `if __name__ == "__main__"` so importing the module does not run the CLI.

See also [Metagenome (re-)generation](Metagenome-(re‐)generation).

### `scoring`

OPAL and MultiQC stay native: import only records their path. Custom scoring **and** visualization wrappers use the same `--type scoring` (`score`, `viz`). They run after each viz checkpoint (`viz_initial`, `viz_regenerated`, `viz_reprofiled`) on files already written under the run output directory.

The **6th** `tools.*` slot is the input glob (relative to `$out_dir`). Built-in viz/OPAL-style tools consume annotation directories `samovar_out/*annotations` (`initial_annotations`, `regenerated_annotations`, `reprofiled_annotations`). Future methods can point at a combined table, plot dirs, or anything else; store that glob here.

```bash
samovar tools import -n counts \
  --exec-path examples/scoring/count_annotations.py --type scoring \
  --inputs '*annotations' \
  --flags "--min-files 0"

samovar tools import -n table_score \
  --exec-path /scratch/table_score.py --type viz \
  --inputs '*annotations/combined_annotation_table.csv'

samovar prepare --output_dir RUN \
  --kraken2-test "kraken2 /db" \
  --flags scoring "--tag extra" \
  --flags counts "--min-files 1"
```

`--scoring NAME` (repeatable) runs only those imported tools; omit it to run every custom scoring tool. `--scoring none` disables them.

| `--inputs` value | Matches under `$out_dir` |
|------------------|--------------------------|
| `*annotations` (default) | `initial_annotations`, `regenerated_annotations`, `reprofiled_annotations` |
| `annotation_table` / `combined_annotation_table.csv` | `*annotations/combined_annotation_table.csv` |
| `*_plots` / `plots` | `*_annotations_plots` |
| comma-separated | union of each pattern |

Empty 5th slot is kept when the 6th is set: `["", "bash", "/path/script.py", "scoring", "", "*annotations"]`. Dict form: `inputs` / `glob`.

**Preferred contract — Python module** (`--exec-path` ends in `.py`):

```python
from pathlib import Path
from typing import List, Optional

def score(inputs: List[Path], output_dir: Path, config: dict) -> None:
    # inputs: resolved paths for this tool's glob
    # output_dir: $out_dir/{name}_scores
    # config["extra_argv"] is import + prepare --flags scoring|NAME
    # config["stage"] is viz_initial / viz_regenerated / viz_reprofiled
    output_dir.mkdir(parents=True, exist_ok=True)
    (output_dir / "ok.txt").write_text("\n".join(str(p) for p in inputs))
```

A repeat package copies numeric rows from `$out_dir/{name}_scores/scores.csv` into `summary/results_long.csv` and `summary/statistics.csv`. Columns are `metric`, `value`, and optional `sample_id` (or `sample`), `run_name`, `phase`, `truth_source`. Other files in that directory stay in the child run. A failed repeat is omitted.

Alternatively `visualize(...)` or `class Scorer` with `score` / `run`. Use `if __name__ == "__main__"` so import does not run a CLI.

**CLI fallback** if there is no `score()`:

| Flag | Value |
|------|--------|
| `-i` | Each matched path (repeatable) |
| `-o` | Output directory (`$out_dir/{name}_scores`) |
| extra | Import `--flags` then prepare `--flags scoring\|NAME` |

Native `opal` / `opal.py` / `multiqc` are **not** re-invoked as custom wrappers (the pipeline already runs `samovar score annotators`, `samovar score profiles`, and MultiQC).

Shipped example: `examples/scoring/count_annotations.py`.

### `table_scoring` / `sample_scoring` / `sample_filtering`

These are not the same as `--type scoring` (annotation plots).

- **`--type table-scoring`**: ranks candidate regenerated **abundance tables**. Prepare: `--table-score shannon_ks` (or `bray_ks`, `sparsedossa2-cv`, or an imported name). Python: `score_table(observed, generated, config)` / `score_annotator(...)` returning a dict with `rank_value`.
- **`--type sample-scoring`**: one quality number per generated sample. Prepare: `--sample-score`. Python: `score_samples(generated, reference, config)`.
- **`--type sample-filtering`**: drop weak samples using those scores. Prepare: `--sample-filter`. Python: `filter_samples(table, scores, config)` — keep at least one sample.

See [How we score](How-we-score) and [Metagenome (re-)generation](Metagenome-(re‐)generation).

### `reprofiler`

Supervised ML on annotation tables with known ground truth (regenerated metagenomes). Built-ins need no import: `rfc2` / `random_forest_2` (default; 80-tree forest, abstains to `taxid 0` below confidence 2/3, GPU when cuML is available or `--no-gpu`), `ensemble` (RandomForest + AdaBoost, keep the better test score), `random_forest` / `rf`, `adaboost` / `ada`, `linear` / `logistic` (sklearn logistic regression). Custom methods: `--type ml` (aliases `reprofiler`, `reprofiling`).

The model trains on the **regenerated annotation table** (`true` taxid from FASTQ `taxid:` labels) and may also read **ground-truth abundance tables** (`$out/regenerated/.regenerated_abundance/`, the counts used to simulate those reads). It then **profiles** the initial annotation tables into `$out/reprofiled_annotations/` (`taxid_SAMOVAR`) and writes `trained_model.joblib`.

```bash
samovar prepare --output_dir RUN --reprofiler linear \
  --flags ml "--C 1 --max-iter 500" \
  --kraken2-test "kraken2 /db"

# Optional: overlay a custom name/flags using the shipped example
samovar tools import -n mylinear \
  --exec-path examples/reprofiling/linear_classifier.py --type ml \
  --flags "--max-iter 500"
samovar prepare --output_dir RUN --reprofiler mylinear
```

`--reprofiler` / `--ml` selects the method. `--flags ml "…"` applies to whichever reprofiler is selected; `--flags linear` / `--flags random_forest` apply only to that name.

**Preferred contract — Python module:**

```python
from typing import Dict
import pandas as pd
from samovar.reprofilers import ReprofileResult, profile_tables_with_model

def reprofile(
    regenerated: pd.DataFrame,
    ground_truth: Dict[str, pd.DataFrame],
    initial: Dict[str, pd.DataFrame],
    config: dict,
) -> ReprofileResult:
    # regenerated: combined regenerated annotation table (column ``true``)
    # ground_truth: {name: abundance CSV} used to generate those metagenomes
    # initial: {sample: annotation table} to profile
    # config["extra_argv"] is import + prepare --flags ml|NAME
    # return tables with taxid_SAMOVAR / taxid_SAMOVAR_confidence, plus model
    ...
```

**CLI fallback:** `--regenerated`, `--ground-truth DIR`, `--initial DIR`, `-o DIR`, plus extra flags. Write `{sample}_reprofiled.csv` and `trained_model.joblib`.

See [Reprofiling](Reprofiling).

### `feature_importance`

Runs at **reprofiler training**, not as a separate exec checkpoint. Built-in `builtin` needs no import. Default: **best model only**. MultiQC section **Feature importance** is ordered **before Reprofiled**.

```bash
samovar prepare --output_dir RUN --feature-importance builtin \
  --kraken2-test "kraken2 /db"

samovar tools import -n myfi --exec-path /scratch/fi.py --type feature-importance
samovar prepare --output_dir RUN --feature-importance myfi \
  --flags feature-importance "--n-repeats 10"
```

`--feature-importance none` / `--no-feature-importance` skips the hook. `--feature-importance-all` scores every model in `ReprofileResult.models`.

**Preferred contract — Python module:**

```python
def score_feature_importance(model, annotation, initial_abundance, regenerated_abundance, config):
    # write MultiQC JSON under config["plot_dir"] (default $out/feature_importance_plots)
    return {"features": [...]}
```

See [How we score](How-we-score).

### `export`

Annotation → abundance-like tables (`abundance` CSV, kraken2 kreport, CAMI `.profile`). Built-in `logistic` is the **prepare default**: per-taxon recall from a reference Annotation that has `true` / `taxID_true` (usually `regenerated_annotations`), then predicted counts / efficiency (98% recovery → divide by 0.98). `none` / `identity` writes raw counts. `--no-export` / `--export off` skips the stage.

Internal ISS tables (`initial_abundance/`) stay raw. Correction is only this Annotation → export path, for each annotator column and for `taxID_SAMOVAR` when a trained reprofiler is present. Combined tables land under `$out/exports/{initial,regenerated,reprofiled}/`.

```bash
samovar tools import -n logistic_correction \
  --exec-path examples/logistic-correction/logistic_corrector.py --type export \
  --pytest --flags "--min-efficiency 0.05"

samovar prepare --output_dir RUN --export logistic \
  --flags export "--min-efficiency 0.05" \
  --kraken2-test "kraken2 /db"

samovar prepare --output_dir RUN --export none
samovar prepare --output_dir RUN --no-export
samovar prepare --output_dir RUN --to kraken2 --to cami --taxdump /path/taxdump
```

`--export` / `--abundance-corrector` / `--corrector` selects the method (`logistic` by default). `--flags export "…"` applies to whichever exporter is selected; `--flags logistic` / `--flags logistic_correction` only to that name.

Built-ins (no import): `logistic` (default), `none` / `identity` / `raw`. Custom: `--type export` (aliases `corrector`, `abundance_corrector`, `abundance_correction`, `annotation_export`).

**Preferred contract — Python module** (`--exec-path` ends in `.py`):

```python
from pathlib import Path
from samovar.parse_annotators import Annotation

def export(annotation: Annotation, dest, config) -> Path:
    # annotation.DataFrame: seq/read, taxID_<annotator>
    # config["reference"]: Annotation with true / taxID_true (regenerated)
    # config["to"]: abundance (default), kraken2, cami, …
    # config["extra_argv"]: import --flags plus prepare --flags export|NAME
    ...
```

Alternatively `class Exporter` / `AbundanceCorrector` with `export` / `run`. Use `if __name__ == "__main__"` so import does not run a CLI.

**CLI fallback:** `-i` annotation dir, `-o` dest, `-r` reference Annotation, plus extra flags. Write abundance CSVs (`taxid`, `N_<sample>`) or kraken2/cami reports.

`samovar tools import --pytest` runs `tests/test_tool_contracts.py::test_export_contract`.

Shipped example: `examples/logistic-correction/`. See also [Annotation-export](Annotation-export).

### `workflow` / `runtime` / `compiler`

Snakemake, Nextflow, python, g++: path only.

---

## Built-in annotation tools

`centrifuge`, `metauto`, `assembly_hybrid`, and the dummy constant-taxID classifier still go through `src/annotators/custom.sh` (`-p <name>`). Importing `centrifuge` only updates the binary location used *inside* that router, not the SAMOVAR `-i/-I/-d/-o` contract.


### Native flags through custom.sh

Router tools `metax`, `centrifuge`, and `metauto` receive native extras after their adapter-generated arguments. For example, `--metax-test "metax DB --min-read-len 80 --sequencer Nanopore"` passes both native options to `metax profile`. The `--` separator is optional for direct wrapper calls; argument order and quoted values are preserved without evaluating the native tail.

Inputs, database, output paths, pairing, and the job's thread count belong to SAMOVAR. Duplicate adapter-owned options in extras are ignored (with warnings in the native tail), including MetaX `--db`, `--dmp-dir`, `--in-seq`, `--is-paired`, `--outprefix`, `--threads` and Centrifuge `-x`, `-1/-2/-U`, `-p`, `-S`, `--report-file`. MetaX `--sequencer` is a native default, so an explicit value replaces Illumina rather than adding a duplicate.

Post-processing still writes the SAMOVAR annotation table to `-o`. MetaX fractional indexes without `classify.txt` keep the existing empty-output behavior. `assembly_hybrid` rejects a nonempty shared native tail explicitly because assembler and classifier options cannot be routed unambiguously; extras are never inserted into its Python code.

## Independent profilers

`--type profiler` (`profiling`) registers the sample-level contract: FASTQ and DB in, `taxid` × `N_<sample>` plus metadata out, without per-read assignments. It has a shipped constant-profile baseline and an import `--pytest` contract test. The native MetaPhlAn adapter, profile inputs/GT, and correction are described in [Sample profiles](Sample-profiles). Existing annotator registrations retain their behavior.

### External wrappers without changing the native program

A wrapper can implement `-i R1 [-I R2] -d DB -o PROFILE -t THREADS`
around an unchanged program. It writes a one-sample `taxid,N_sample` CSV and
`PROFILE.profile.json`; SAMOVAR validates both, supplies the actual sample/run
identity, and uses the existing profile stages and MultiQC. No new native
adapter or tool name in SAMOVAR source is required. A `.py` wrapper is resolved
from the install config and launched with the configured SAMOVAR Python in
both `import --pytest` and the pipeline, even without executable permission or
a shebang. Other executable wrappers run directly.

The reference script `tests/data/kraken2_profile_wrapper.py` in the checkout
wraps the installed Kraken2. It resolves Kraken2 from the active install config,
uses its unchanged `--report` CLI, and parses the third (direct-count) report
column. It does not use the per-read `--output` as a profile or sum nested clade
counts. Unclassified counts retain taxid `0`; metadata declares `counts`,
`reads`, `ncbi`, `rank=taxid`, `normalization=all`. Temporary native reports live
in `.tmp` beside the output and are removed after success or failure.

```bash
samovar tools import --name kraken_profile --type profiler \
  --exec-path /absolute/path/to/kraken2_profile_wrapper.py \
  --db-path /path/to/kraken2-db --pytest
samovar prepare --input_dir reads --output_dir RUN \
  --custom-test 'kraken_profile /path/to/kraken2-db'
samovar exec --output_dir RUN
samovar multiqc --output_dir RUN
```

The same selection can use a named `annotators` YAML entry with
`type: kraken_profile`, `cmd: kraken_profile`, `run_name` and `db_path`;
the registered `profiler` type selects profile output automatically.
An empty FASTQ produces a typed empty profile. Nonempty reads with no hits
retain their unclassified counts. A missing/malformed native report or failed
Kraken2 process is an error, rather than a successful empty profile. This is a
direct-count wrapper, not a Bracken estimator or reverse-binning implementation.

## Native KMCP import

Import a native KMCP executable as `annotator` (its basename must be `kmcp`). SAMOVAR applies the built-in search/profile-binning adapter, including during the existing annotator contract pytest:

```bash
samovar tools import --type annotator --name kmcp \
  --exec-path /absolute/path/to/bin/kmcp \
  --db-path /absolute/path/to/kmcp-db --pytest \
  --bibtex-file cite/kmcp_shen2023.bib
samovar tools import --type database --tool kmcp --name toy_ncbi \
  --exec-path /absolute/path/to/kmcp-db --tool-version 20261108 \
  --lazy-download-file rebuild-kmcp.sh
```

The database argument is the complete bundle, including taxid.map and NCBI taxdump, not just the index subdirectory. A reproducible lazy-download recipe uses the ordinary build CLI and a retained genome configuration:

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${PREFIX:?Set PREFIX to a fresh database directory}"
samovar build --type kmcp --config_path /absolute/path/to/kmcp-genomes.yaml \
  --db_path "$PREFIX" --threads "${THREADS:-2}"
```

Retain the genome config and its source files when sharing this recipe, or embed the YAML in the recipe itself. Record the bundle version with `--tool-version`; the build manifest records the resolved genome sources and taxonomy checksums. The installer and importer use the main install config for executable and database lookup. See [native behavior and build parameters](Built-in-annotators#kmcp-per-read-annotation).

## Native mOTUs3 profiler

Import native mOTUs 3.1.0 with `--type profiler --name motus --exec-path /absolute/path/to/motus --tool-version 3.1.0 --db-path /absolute/path/to/motus-db --pytest`. The existing profiler contract runs through the production mOTUs adapter and checks typed profile/report round-trip. BWA and samtools are config-resolved companions; independently configured programs are preserved during installation. See [mOTUs3 profiles and the official database bundle](Sample-profiles#motus3-independent-profiles).


## Native Phanta profiler

Install with `./install.sh Phanta`, or import an existing complete native checkout (including `Snakefile`, `config.yaml` and `pipeline_scripts`):

```bash
samovar tools import --name phanta --type profiler \
  --exec-path /absolute/path/to/phanta/run_phanta.py \
  --db-path /absolute/path/to/phanta-db --pytest
samovar prepare --input_dir reads --output_dir RUN \
  --phanta-test 'phanta /absolute/path/to/phanta-db'
samovar exec --output_dir RUN
```

The import pytest uses the production adapter and configured native companions. Its short unmapped contract library validates the typed empty case; an independent real integration is needed to verify positive assignments and correction. See [Phanta species profiles](Sample-profiles#phanta-species-profiles) for database requirements, native flags and unresolved taxonomy handling.
