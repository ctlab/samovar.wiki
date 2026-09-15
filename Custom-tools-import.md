# `samovar tools import`

Register an executable in the install config (`tools.<name>`) so `prepare` / `exec` / `resolve_executable` find it without a full `./install.sh`.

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
| `--type` | `-t` | Stage / `tool_group`. |
| `--flags` | | Optional extra CLI flags (5th `tools.*` slot; omitted from JSON when empty). |
| `--inputs` | `--glob` | Input glob under the run output dir (6th `tools.*` slot). Scoring/viz default: `*annotations`. |
| `--pytest` | | Run `tests/test_tool_contracts.py` for this `--type` on dest. Import is written only if the test passes; on failure pytest output and the in→out format are printed. |

`--type` values: `annotator` (`a`, **`feature`** / `seq2feature`), `reads_generator` (`reads`), `metagenome_generator` (`meta`), `table_reads_generator` (`table`), `table_scoring` (`table-scoring`), `scoring` (`score`, `viz`), `reprofiler` (`ml`), `export` (`corrector`, `abundance_corrector`), `annotation_converter` (`converter`), `qc` (`QC`, `trim`), `assembler`, `gene_caller` (`gene-caller`, `prodigal`), `binner`, `binner_qc`, `binner_combine`, `mag_taxonomy`, `aligner`, `mag_quantifier`, `taxon_quantifier`, `read_assigner`, `workflow`, `runtime`, `compiler`.

Contract tests (run with `--pytest` or `pytest tests/test_tool_contracts.py --tool PATH --tool-type GROUP`):

| `--type` | in | out |
|----------|----|-----|
| annotator / feature | FASTQ `-i/-I` | `seq` + `taxID_*` and/or `feat_*` TSV |
| table | abundance / annotation | `dict` of `taxid`+`N_*` from `regenerate()` |
| table-scoring | observed + generated tables | ranking dict (`rank_value`) |
| scoring | paths + dest | files from `score()` |
| reads / meta | job spec | FASTQ paths from `generate()` |
| ml | regenerated + GT + initial | reprofile tables |
| export | Annotation + dest + optional reference (`true`) | abundance / kraken2 / CAMI files |
| assembler | FASTQ `-i/-I` | contig FASTA |
| gene_caller | contig/MAG FASTA `-c` | amino-acid FASTA `*.faa` and GFF `*.gff` |
| binner | contigs `-c`, optional reads | MAG FASTA directory |
| binner_qc | MAG dir `-c` | `mag_id,completeness,contamination,score` |
| binner_combine | MAG dirs `-c d1,d2` | one MAG FASTA directory |
| mag_taxonomy | MAG dir `-c`, DB `-d` | `mag_id,taxid,lineage` |
| aligner | FASTQ + MAG `-r` | BAM |
| mag_quantifier | BAM `-b`, MAG dir `-r` | MAG abundance |
| taxon_quantifier | MAG abundance + taxonomy | `taxid` + `N_*` |
| read_assigner | BAM + MAG taxonomy | `seq`, `taxID` TSV |

Assembly-based annotation (nested contracts, outer type still `annotator`) is documented in `wiki/assembly-profiling.md`.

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

`--flags annotator "…"` applies to every annotator in that prepare. `--flags myclf "…"` applies only to the run whose `type` / `run_name` / command basename is `myclf`. Same for `--flags table_reads_generator` vs `--flags myboil` / `--flags camisim-table`, `--flags reads_generator` vs `--flags iss` / `--flags myreads`, `--flags metagenome_generator` vs `--flags constant_iss` / `--flags camisim`, `--flags scoring` / `--flags viz` vs `--flags counts`, and `--flags ml` / `--flags reprofiler` vs `--flags linear` / `--flags random_forest`, `--flags export` / `--flags corrector` vs `--flags logistic` / `--flags logistic_correction`.

```bash
# Native classifier already on PATH
samovar tools import -n kaiju --exec kaiju --type annotator

# Conda sidecar (prefix, not the file)
samovar tools import -n nanosim --env conda --exec simulator.py \
  --exec-path "$SAMOVAR_ROOT/.cache/samovar/envs/nanosim" --type meta

# Your own annotator script
samovar tools import -n myclf --exec-path /scratch/myclf.py --type annotator
chmod +x /scratch/myclf.py
```

Then:

```bash
samovar prepare --output_dir RUN --myclf-test "myclf /path/to/db"
```

`./install.sh` rediscovers PATH tools and keeps existing `tools.*` values.

---

## How a tool must look (by `--type`)

### `annotator`

**Input** (SamovaR always passes these flags):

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
- A Feature extractor (`--type feature`, alias of `annotator`; multi-agent name `seq2feature`) is the same CLI: filtered FASTQ in, table of read IDs + features out. Builtin `kmer2` (`python -m samovar.kmer2`) writes 16 ACGT dinucleotide counts (`AA`…`TT`).
- Native Kraken length becomes `feat_<tool>_<n>_length` (the legacy combined `length` column is still filled from the first such value).
- Empty `-o` is allowed (zero reads).
- Snakemake names native files `{sample}_{run}.{tool}.out` and imported scripts `{sample}_{run}.custom_{name}.out`.

`--type feature` / `features` / `seq2feature` store group `annotator`. Annotator scoring (`--type scoring`) uses **only** `taxID_` / `tax_` columns, never `feat_`, regardless of the scoring function. ML / GLM reprofilers train on `taxid_*` votes plus `feat_*` (and `length`).

**Processing:** classify and/or extract features → write that TSV. Do not write logs into `-o`. Put temp files next to `-o` or under `$TMPDIR` and delete them.

Exit `0` on success even if every read is unclassified (empty file) or the extractor wrote only features. Non-zero abort the annotators Snakemake rule.

Native names (`kraken2`, `kaiju`, `metaphlan`, …) keep their own CLIs; import only records the binary path. Do not import those under a new `--name` if you still pass `--kaiju-test "kaiju …"` — the type is taken from the command basename.

```bash
samovar tools import -n kmer2 --exec-path "$(python -c 'import samovar.kmer2,inspect; print(inspect.getfile(samovar.kmer2))')" --type feature
samovar prepare --output_dir RUN --kmer2 kmer2 --kraken2-test "kraken2 toy"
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

If the name is not in the install config (`tools.NAME` with group `reads_generator` or `metagenome_generator`), generate and prepare **error**. Import first.

ISS/ART/wgsim/NanoSim **native** CLIs stay unchanged when you only import them for PATH / conda prefix. Their SamovaR wrappers still tag `taxid:` / `read_type:` and extra filename ids as above.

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

### `table_reads_generator`


Same idea as a custom annotator: you implement a named tool, import it, then pass that name as the table-regeneration mode.

Built-in modes stay in Python (`direct`, `bootstrap`, `vae`, `glm`, `camisim-table`) or optional R (`samovar`). They all take an `Annotation` object (the concatenated `taxID_*` / `sample` table) and emit per-annotator abundance CSVs (`taxid`, `N_<sample>`…). Optional **samples metadata** is a second table (`sample` plus any covariates). Built-ins ignore it (`null` is fine). Your method may use it.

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

If `myboil` is not in the install config (`tools.myboil` with group `table_reads_generator`), prepare and regenerate **error**. Import first.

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

See also [samovar_regenerate.md](samovar_regenerate.md).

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

Alternatively `visualize(...)` or `class Scorer` with `score` / `run`. Use `if __name__ == "__main__"` so import does not run a CLI.

**CLI fallback** if there is no `score()`:

| Flag | Value |
|------|--------|
| `-i` | Each matched path (repeatable) |
| `-o` | Output directory (`$out_dir/{name}_scores`) |
| extra | Import `--flags` then prepare `--flags scoring\|NAME` |

Native `opal` / `opal.py` / `multiqc` are **not** re-invoked as custom wrappers (the pipeline already runs compare_annotations, OPAL-adjacent viz, and MultiQC).

Shipped example: `examples/scoring/count_annotations.py`.

### `reprofiler`

Supervised ML on annotation tables with known ground truth (regenerated metagenomes). Built-ins need no import: `ensemble` (default; RandomForest + AdaBoost, keep the better test score), `random_forest` / `rf`, `adaboost` / `ada`, `linear` / `logistic` (sklearn logistic regression). Custom methods: `--type ml` (aliases `reprofiler`, `reprofiling`).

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

See [samovar_reprofiling.md](samovar_reprofiling.md).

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

Shipped example: `examples/logistic-correction/`. See also [export.md](export.md).

### `workflow` / `runtime` / `compiler`

Snakemake, Nextflow, python, g++: path only.

---

## Built-in annotation tools

`centrifuge`, `metauto`, `assembly_hybrid`, and the dummy constant-taxID classifier still go through `src/annotators/custom.sh` (`-p <name>`). Importing `centrifuge` only updates the binary location used *inside* that router, not the SamovaR `-i/-I/-d/-o` contract.
