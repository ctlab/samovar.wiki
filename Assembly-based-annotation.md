# Assembly-based annotation

The assembly pipeline is exposed as a normal annotator. It reads FASTQ with `-i` and `-I` and writes a headered table containing:

| Column | Meaning |
|---|---|
| `seq` | Read identifier. |
| `taxID` | NCBI taxid assigned through the selected MAG. |
| `MAG_ID` | MAG assigned to the read. |

The combiner stores taxonomy as `taxID_<tool>_<n>` and MAG identity as `feat_<tool>_<n>_MAG_ID`. Annotation scoring uses the taxonomic column. Reprofilers may also use `MAG_ID` as a categorical feature.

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
./install.sh MegaHIT minimap2 anvio CheckM2 DAS_Tool CoverM GTDB-Tk
```

These are not required by the core installation.

## Built-in wrappers

| Slot | Built-in implementation |
|---|---|
| `assembler` | MegaHIT |
| `gene_caller` | Prodigal |
| `binner` | anvi'o |
| `binner_qc` | CheckM2 |
| `binner_combine` | DAS Tool |
| `mag_taxonomy` | GTDB-Tk, with lineage mapped to NCBI taxids |
| `aligner` | minimap2 plus `samtools sort` |
| `mag_quantifier` | CoverM |
| `taxon_quantifier` | Python join of MAG counts and taxonomy |
| `read_assigner` | Python primary-BAM-hit assignment |

CoverM and CheckM2 do not produce per-read taxIDs, and GTDB-Tk classifies MAGs rather than reads. The final two Python stages roll MAG counts up to taxa and assign reads through their primary MAG hit.

For local contract tests, the nested slots also have identity implementations. They let the outer assembly annotator run without the full toolchain and should be treated as debugging helpers, not biological methods.
