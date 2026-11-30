# Assembly-based annotation

The assembly pipeline is exposed as a normal annotator. It reads FASTQ with `-i` and `-I` and writes a headered table containing:

| Column | Meaning |
|---|---|
| `seq` | Read identifier. |
| `taxID` | NCBI taxid assigned through the selected MAG. |
| `MAG_ID` | MAG assigned to the read. |

The combiner stores taxonomy as `taxID_<tool>_<n>` and MAG identity as `feat_<tool>_<n>_MAG_ID`. Annotation scoring uses the taxonomic column. Reprofilers factorize `MAG_ID` and can use it as a feature. `--keep-candidate-vector` adds `MAG_vector`, the share of alignment score across classified MAG candidates; combine keeps it as `feat_<tool>_<n>_MAG_vector`. MultiQC bars for Raw, Regenerated, and Reprofiled show mapping-loss percents (unmapped, multi-hit, unresolved, unclassified) and the percent of reads in each `MAG_ID`. Tables larger than a few megabytes are subsampled. Empty MAG directories are skipped.

Bin filenames are not stable across a new assembly. Two modes fix that (`samovar prepare --mag-mode`):

| Mode | What the feature is |
|------|---------------------|
| `homology` (default) | Tetranucleotide (k=4) profiles. A normal model treats each frequency as binomial noise, floored at about 20 kb. Clusters within that error share one id (`M0001`, …), saved in `MAG/catalog.tsv`. Regenerated bins reuse those ids. Column: `feat_*_MAG_ID`. |
| `map-initial` | All initial samples build one frozen, GTDB-classified MAG reference per assembly annotator. Initial and regenerated reads map to it with minimap2. Both use `feat_*_MAG_ID`; regenerated samples do not assemble or extend the catalog. |

```bash
samovar prepare --output_dir RUN --assembly-test "assembly ." --mag-mode homology
samovar prepare --output_dir RUN --assembly-test "assembly ." --mag-mode map-initial
```

See `examples/mag_identity/`.

## Linked samples and pooled assembly

Select pools in prepare YAML using the same input manifest and routing as
per-read binning:

```yaml
pool_groups:
  pool_a: ['1', '2']
  pool_b: ['3', '4']
routing:
  initial:
    assembly: {pool: pool}
```

Each pool is assembled and binned once. The resulting MAG reference is mapped
separately for every original sample/library, preserving PE and ONT inputs
rather than mapping the concatenated pool. CAT retains biological sample IDs,
original read/library provenance and unique scoped fragment IDs. Read IDs may
collide between libraries; mates still count as one fragment. Per-library
mapping artifacts live in the assembly work directory's `mapping/` subfolder.
Compatible short/long roles are kept separate; incompatible pooled library
layouts fail explicitly.

The selection applies to both MAG modes. `homology` shares stable identities
through `MAG/<assembly-run-name>/catalog.tsv`. `map-initial` builds each selected
pool once before freezing the initial catalog, then maps every library to that
completed reference. A missing or modified frozen reference remains an error.
Other selected tools retain their own routing; adding assembly pooling does
not turn biological samples into pool-level profiles.

## Frozen initial MAG mapping

`--mag-mode map-initial` adds an initial-cohort dependency before read assignment. Initial samples are processed in sorted order through the existing assembler/binning/stable-ID contracts. The catalog is completed only after every initial sample has contributed. An empty assembly contributes no MAG; an unavailable or failed external tool is an error, rather than an identity fallback.

The reference is stored under `MAG/<assembly-run-name>/`: `catalog.tsv`, `fastas/`, `contigs.tsv`, `taxonomy.tsv`, `markers.tsv`, and `mapping.manifest.json`. The manifest records schema version, initial sample names, and SHA-256 checksums. Mapping refuses incomplete or modified references. `samovar apply` copies and reuses the trained run's reference; `branch` preserves the MAG artifacts.

GTDB-Tk classifies the stored initial MAGs once. Marker identification is requested even for genomes classified by ANI screening, and its intermediates are retained under `taxonomy.gtdbtk/`. `markers.tsv` joins GTDB marker HMM hits to GTDB-Tk's own Prodigal gene identifiers and coordinates (zero-based, half-open). An arbitrary predicted gene or generic Pfam hit does not count as GTDB marker evidence. The full GTDB lineage stays in `taxonomy.tsv`; `taxID` uses the same existing GTDB→NCBI conversion for initial and regenerated samples.

Minimap2 maps short paired/single-end and ONT libraries using their existing presets, retaining secondary alignments. Candidates are compared by alignment score, matching bases, covered query bases, GTDB marker overlap, then MAPQ. Only the best alignment per mate/MAG contributes, preventing duplicated secondary or supplementary records from inflating evidence. Equally ranked different MAGs leave `MAG_ID` empty; their shared taxID is retained if identical, otherwise taxID is `0`. Absent matches and unclassified references yield `0` and an empty MAG feature. No MAG is assigned merely because a reference exists.

The main output is always `seq, taxID, MAG_ID`, including genuine zero rows for unassigned input reads. Alongside each `.assembly.out`, `.candidates.sqlite` stores read/mate, MAG/contig, alignment coordinates/flags, metrics, marker support and selection; `.mapping.json` reports unmapped, multi-hit and unresolved counts/fractions. These candidates are all hits **reported by the aligner**, subject to its recorded settings and candidate limits, not every possible alignment. They are not additional ML columns. This store does not use embeddings or nearest-neighbour search.

Built-in reprofilers save the `MAG_ID` category dictionary with the model and reuse it for prediction, including CSV chunks containing only a subset of MAGs. Missing or unseen MAGs receive code `-1`. Initial bins matching the same stable catalog entry share its ID regardless of local bin filename; regenerated reads reuse that frozen entry. Separate independently built catalogs do not establish a shared identity merely by using the same `M0001` label. See [Reprofiling](Reprofiling) for schema and legacy-model compatibility.

Legacy `MAP_MAG_ID` annotations cannot be safely renamed: create a fresh run and regenerate initial annotation and dependent results. Existing `homology` runs keep their behavior. The standalone `mag_mapping` contract baseline uses real exact sequence matches (including reverse complements); `--aligner minimap2` selects the native mapper. Production `map-initial` always uses minimap2.

The pipeline is:

```text
FASTQ
  -> assembler
  -> gene_caller
  -> one or more binners
  -> binner_qc
  -> binner_combine
  -> mag_taxonomy
  -> aligner
  -> mag_quantifier
  -> taxon_quantifier
  -> read_assigner
  -> seq, taxID, MAG_ID
```

## Hybrid Illumina + ONT assembly

Install SPAdes through the existing optional installer:

```bash
./install.sh SPAdes minimap2
```

Select `--assembler spades` with `--assembly-test "assembly DB"` for the MAG pipeline. MegaHIT remains the default for that pipeline. The lightweight `--custom-test "assembly_hybrid KRAKEN2_DB"` wrapper uses SPAdes, minimap2/samtools, and Kraken2 directly.

Generated hybrids retain their original Illumina R1/R2 and ONT files beside the merged classifier R1. Prepare copies these libraries, regeneration retains them (including gzip output), and QC processes them in the corresponding trimmed directory. They are not discovered as extra samples. Keep these companion files when moving a run.

SPAdes receives Illumina pairs as `-1/-2` (or unpaired short reads as `-s`) and ONT as `--nanopore`, with `--only-assembler`. This is plain hybrid SPAdes; it does not automatically enable metaSPAdes. See the [SPAdes hybrid documentation](https://ablab.github.io/spades/hybrid.html) and [input options](https://ablab.github.io/spades/running.html).

For older flattened FASTQ files without companion libraries, adapters split by `read_type` tags and pass the short reads as SE. Lost pairing cannot be reconstructed reliably; regenerate reads to restore the original pairs. Mixed tagged/untagged inputs and unsupported read types fail explicitly. Untagged external FASTQ retain their selected assembler's interpretation; supply technology tags or matching library files for mixed input.

MegaHIT receives only the short-read portion of a typed hybrid, and Flye receives only ONT. They do not perform a joint hybrid assembly. A typed sample with no suitable reads fails before launching the assembler. Minimap2 maps short reads with `sr` and ONT with `map-ont`, then merges and indexes the BAM for downstream stages.

## Importable inner stages

Each inner stage can be replaced with a tool imported through [Custom-tools-import](Custom-tools-import).

| `--type` | Main arguments | Required output |
|---|---|---|
| `assembler` | `-i`, `-I`, `-o`, `-t` | Contig FASTA. |
| `gene_caller` | `-c` FASTA or directory, `-o`, `-t` | `*.faa` and `*.gff`. |
| `binner` | `-c` contigs, optional `-i` and `-I`, `-o` | MAG files as `*.fa` or `*.fna`. |
| `binner_qc` | `-c` MAG directory, optional `-d`, `-o` | TSV with `mag_id,completeness,contamination,score`. |
| `binner_combine` | `-c dir1,dir2`, optional `-q`, `-o` | One selected MAG directory. |
| `mag_taxonomy` | `-c` MAG directory, `-d`, `-o` | TSV with `mag_id,taxid,lineage`. |
| `aligner` | `-i`, `-I`, `-r` MAG reference, `-o` | BAM and index. |
| `mag_quantifier` | `-b` BAM, `-r` MAG directory, `-o` | MAG abundance table. |
| `taxon_quantifier` | `-a` MAG abundance, `-x` taxonomy, `-o` | `taxid` + `N_*` abundance table. |
| `read_assigner` | `-b` BAM, `-x` taxonomy, `-o` | Headered `seq`, `taxID`, `MAG_ID` table. |
| `mag_homology` | `-c` MAG dir, optional `-r` catalog, `-o` | TSV `query`, `mag_id`, `reference`, `rms_z`, `match`. |
| `mag_mapping` | `-i`/`-I`, `-r` initial MAG dir, optional `-x`, `-o` | Headered `seq`, `taxID`, `MAG_ID`. |

## Multi-binner runs

`--binner` is repeatable. Each binner writes its own directory under `bins/<name>/`.

The QC stage runs CheckM2, or another imported `binner_qc`, on each bin set. The combine stage then selects a non-redundant MAG set. The built-in DAS Tool wrapper combines contig-to-bin assignments and writes the selected bins; MAGScoT can be imported as an alternative. Optional post-combine filters can require at least 50% completeness and less than 10% contamination.

With one binner, QC still runs and the combine stage copies that binner's MAG directory.

## Setup example

Install the programs and their databases yourself, or register database locations with `samovar tools import --type database`.

```bash
samovar tools import -n megahit \
  --type assembler \
  --exec-path "$(command -v megahit)"

samovar tools import -n prodigal \
  --type gene_caller \
  --exec-path "$(command -v prodigal)"

samovar tools import -n anvio \
  --type binner \
  --exec-path /path/to/anvi-bin

samovar tools import -n checkm2 \
  --type binner_qc \
  --exec-path "$(command -v checkm2)"

samovar tools import -n dastool \
  --type binner_combine \
  --exec-path "$(command -v DAS_Tool)"

samovar tools import -n gtdbtk \
  --type mag_taxonomy \
  --exec-path "$(command -v gtdbtk)"

samovar tools import -n minimap2 \
  --type aligner \
  --exec-path "$(command -v minimap2)"

samovar tools import -n coverm \
  --type mag_quantifier \
  --exec-path "$(command -v coverm)"
```

Prepare an assembly annotator with generic database paths:

```bash
samovar prepare --output_dir RUN \
  --assembly-test "assembly /path/to/db/gtdbtk" \
  --assembler megahit \
  --gene-caller prodigal \
  --binner anvio \
  --binner-qc checkm2 \
  --binner-combine dastool \
  --mag-taxonomy gtdbtk \
  --aligner minimap2 \
  --mag-quantifier coverm
```

Large GTDB-Tk and CheckM2 databases can be registered separately:

```bash
samovar tools import \
  --type database \
  --tool gtdbtk \
  --exec-path /path/to/db/gtdbtk

samovar tools import \
  --type database \
  --tool checkm2 \
  --exec-path /path/to/db/checkm2
```

The optional installer targets are:

```bash
./install.sh MegaHIT SPAdes metaFlye minimap2 anvio CheckM2 DAS_Tool CoverM GTDB-Tk
```

These are not required by the core installation.

## Built-in wrappers

| Slot | Built-in implementation |
|---|---|
| `assembler` | MegaHIT (short reads), metaFlye (ONT), SPAdes (short / hybrid) |
| `gene_caller` | Prodigal |
| `binner` | anvi'o |
| `binner_qc` | CheckM2 |
| `binner_combine` | DAS Tool |
| `mag_taxonomy` | GTDB-Tk, with lineage mapped to NCBI taxids |
| `aligner` | minimap2 plus `samtools sort` |
| `mag_quantifier` | CoverM |
| `taxon_quantifier` | Python join of MAG counts and taxonomy |
| `read_assigner` | Python primary-BAM-hit assignment |

### Contig names and anvi'o

The built-in anvi'o adapter accepts assembler FASTA headers, including MEGAHIT descriptions. It uses simple temporary identifiers (`c1`, `c2`, …) for both the contigs database and read mapping under `.anvio/`. Exported MAGs restore the original assembly identifiers; partial contigs retain anvi'o's `_partial_START_END` suffix. When clustering is skipped, `mag1.fa` preserves the original assembly. No manual FASTA renaming or BAM rewriting is needed.

### metaFlye read mode and empty assemblies

metaFlye uses `flye --meta --nano-raw` by default for noisy ONT reads, including NanoSim output. For high-quality ONT reads, register Flye with `--flags='--nano-hq'` (or `--flags='--nano-hq --read-error 0.03'` when appropriate) through `samovar tools import -n flye --type assembler --exec-path /path/to/flye`. An explicit `SAMOVAR_CONFIG` selects the install config for the generated pipeline and remains selected after sourcing its environment file. Imported flags are honored by the built-in adapter; Python callers can override the read mode through `extra`. Read files are passed immediately after the selected read-mode option, as required by Flye's native CLI.

A successful assembler run without contigs produces an empty FASTA, as with MegaHIT. Flye also exits with code 1 when its fresh `flye.log` explicitly reports “No contigs were assembled”, “No disjointigs were assembled”, or “No reads above minimum length threshold”; these outcomes likewise produce an empty FASTA. An input with no reads meeting Flye's minimum length therefore yields an empty assembly instead of aborting the assembly annotator. Other failures still propagate. When assembly is empty, the composite annotator skips downstream stages and writes only the `seq`, `taxID`, and `MAG_ID` header. Mapping against an empty frozen catalog emits every input read with `taxID=0` and an empty `MAG_ID`.

CoverM and CheckM2 do not produce per-read taxIDs, and GTDB-Tk classifies MAGs rather than reads. The final two Python stages roll MAG counts up to taxa and assign reads through their primary MAG hit.

The nested slots also have identity implementations. They let the outer assembly annotator run without the full toolchain. Treat them as stand-ins, not biological methods.
