# SAMOVAR database

The SAMOVAR database is the install-level processed genome library plus its catalog in the [Configs-&-data](Configs-&-data) main configuration. Annotator indexes such as Kaiju and Kraken2 live under `databases` and are separate from this library.

`./install.sh` writes `genomes.samovar_database` into the shared install config (`build/config_path`; by default `~/.config/samovar/config.json`). On a first install the directory is `<config dir>/genomes`, next to that config. `./install.sh ask` prompts for another path; Enter keeps the current one. `./install.sh full`, `samovar update`, and `samovar update --auto` keep the path already stored. `SAMOVAR_DATABASE` overrides it for that install only.

`samovar generate` (default `--reindex 1`), `samovar genome download`, and genome fetch during regeneration all read this config path. New genomes are indexed under `processed/`; the NCBI gzip is cached in `raw/`. `SAMOVAR_GENOMES` and `SAMOVAR_PROCESSED_GENOMES` move only those caches. `--reindex 0` leaves a one-shot copy in the run folder and does not index it.

```bash
SAMOVAR_DATABASE=/path/to/samovar/genomes ./install.sh
```

## Layout

```text
$SAMOVAR_DATABASE/
  processed/   # genomes used by SAMOVAR: {accession}.fa.gz
  raw/         # retained only with --raw-genomes 1
  proteomes/   # shared protein/GFF cache
  taxdump/     # default NCBI taxdump
```

The NCBI taxdump defaults to `$SAMOVAR_DATABASE/taxdump`. Override it independently when several installations share one taxonomy:

```bash
SAMOVAR_DATABASE=/path/to/samovar/genomes \
SAMOVAR_TAXDUMP=/path/to/ncbi/taxdump \
./install.sh
```

The taxdump directory contains files such as `nodes.dmp`, `names.dmp`, and `merged.dmp`. SAMOVAR reuses these for taxonomy lookup and links the relevant files into annotator databases instead of downloading another copy.

Processed NCBI assemblies are named `{GCF_... or GCA_...}.fa.gz`. Initial generation, table-to-read generation, and metagenome generation use that name, while still accepting the older `*-processed.fasta.gz` layout.

## Genome catalog

`genomes.data` maps a taxid to:

```text
"taxID": ["species_level_taxID", "genome_ID", "database", "file_name"]
```

`database` is a folder identifier such as `samovar_database` or `test`, resolved through `genomes.processed` in the main config.

Bundled ISS test genomes are catalogued under synthetic keys such as `562_test` and `2886930_test`. These stubs never match the real NCBI taxids `562` and `2886930`. They remain in the bundled test-data tree and are skipped by `samovar reindex`.

## Download and reuse

Before downloading from NCBI, SAMOVAR checks:

1. the genome catalog;
2. `{accession}.fa.gz` in the shared store;
3. the run's `.genomes/processed/` directory.

An existing file is hardlinked or copied into the run directory. Already indexed accessions are not fetched again.

`--raw-genomes` defaults to `0`, so the downloaded genomic `.fna.gz` is removed after processing.

| `samovar generate --reindex` | New files | Catalog behaviour |
|---|---|---|
| `0` | `$out/.genomes/processed/` | No new catalog entry; incomplete existing entries may be repaired. |
| `1` (default) | Shared `processed/`, also staged under `$out/.genomes/` | Catalog is updated. |
| `2` | `$out/.genomes/processed/` | Catalog is updated in place. |

## Taxonomy lookup and incomplete cache entries

Assembly downloads require a positive numeric NCBI taxid. Taxonomy resolution tries the assembly report and Entrez, retries up to three times with warnings, and stops materialization if the taxid remains unresolved. A temporary lookup failure no longer creates a processed download or a catalog entry with an accession in place of a taxid.

When an existing accession entry has no numeric taxid, SAMOVAR recovers it from a numeric FASTA header or retries NCBI before reusing the file. On success it repairs the catalog entry and replaces invalid or missing `taxid:` header tags. Header repair uses an atomic replacement, preserving hardlinks already staged into older runs. A valid cached taxid needs no new NCBI lookup. With `--reindex 0`, new files stay unindexed; ISS and CAMISIM recover their numeric taxid from the processed FASTA header. `SAMOVAR_INJECT_TAXID=0` still disables header injection.

Retry the same accession command after NCBI recovers; deleting the genome cache is unnecessary. Previously generated reads, annotations, scores, and models are not rewritten. Repeat affected runs in a new output directory so their ground truth and trained model are rebuilt.

## Index and reindex

The active config is the file in `build/config_path`. Reindexing moves only `processed/` trees; raw downloads, reports, and annotator databases are left alone. An empty `processed/` directory is an error.

```bash
# Move indexed files that are not yet in the default store
samovar reindex

# Harvest processed genomes from one or more run directories
samovar reindex RUN_DIR [RUN_DIR ...]

# Use another destination
samovar reindex --dest /path/to/other/processed

# Record FASTA files in place without moving them
samovar prepare --index DIR [DIR ...]

# Build an annotator database; this does not index genomes
samovar build --type kaiju --index NAME --flags "..."
```

`samovar prepare --index` records FASTA files under the supplied directories. `samovar build --index` and `samovar tools import --type database` write `databases.<tool>.<name>` objects for annotator indexes. The current object fields include `path`, `flags`, `lazy-download`, `url`, and `version`; older `[name, path, flags]` records are still accepted.

Those records can then be referenced by name:

```bash
samovar prepare --output_dir RUN \
  --kaiju-test "kaiju NAME"
```

See [Custom-tools-import](Custom-tools-import) for database imports and [Configs-&-data](Configs-&-data) for the main config structure.

## Conflicts

| Case | Result |
|---|---|
| The same `genome_ID` is indexed again | The destination file and catalog row are replaced. If the source and destination are already the same inode, the operation is skipped. |
| Two assemblies have one taxid | Both accession files remain on disk, but the catalog has one row per taxid, so the last indexed assembly wins. |
| The accession is already catalogued | Download is skipped and the indexed path is reused. |
| `--reindex 0` follows an earlier `--reindex 1` | Existing indexes are left alone; only missing accessions are downloaded into the run's `.genomes/` directory. |

## MetaPhlAn marker indexes

`samovar build --type metaphlan` builds a small or full local marker index from `marker_fasta` and its matching trusted native `marker_metadata` (`.pkl`). It validates the pair and builds `.bt2l` through configured Bowtie2, with source checksums. Use this route for test DBs too; arbitrary whole-genome FASTA cannot replace marker metadata. See [Sample profiles](Sample-profiles).

## A selected local reference view

```bash
samovar genome download --link --output-dir index-inputs GCF_000819615.1 562
```

`--link` downloads or reuses the selected genomes in the shared store, then links
them into the explicitly supplied `--output-dir`. It prints the local paths and
does not stage the whole catalog. Without `--link`, the usual download/output
behaviour is unchanged. This is useful when building an index from selected
references. Normal run `.genomes/` views also use links; existing run-local files
remain readable, and a filesystem that rejects links produces an explicit warning
before the compatibility copy fallback.
