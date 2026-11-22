# Built-in annotators

Each annotator is attached to `samovar prepare` with a token of this form:

```text
--<name>-test "CMD DB [extra flags]"
```

`CMD` is the executable or built-in alias. `DB` is an imported database name, a path, or `.` when the tool does not need a database. Any remaining arguments are passed to the tool.

```bash
samovar prepare --output_dir RUN \
  --kaiju-test "kaiju phage_test" \
  --kraken2-test "kraken2 phage_test" \
  --kmer2-test "kmer2 ." \
  --kmer-encoder-test "kmer_encoder ."
```

An annotator may return taxonomic calls, features, or both. Combined tables name them `taxID_<tool>_<n>[_id]` and `feat_<tool>_<n>[_id]`. Read length is added as its own feature column. Annotation scoring uses only `taxID_*` columns. Reprofiling can use taxonomic votes, length, and `feat_*` columns.

## Taxonomic annotators

| Tool | Prepare token | Output and database notes |
|---|---|---|
| Kraken2 | `--kraken2-test "kraken2 NAME"` | Produces `taxID_*` and a read-length feature from the k-mer LCA field. Build an index with `samovar build --type kraken2`, or import a public index. |
| KMCP | `--kmcp-test "kmcp NAME"` | Native `search → profile -B` produces per-read taxIDs from CAMI binning. Build the required index/map/taxdump bundle with `samovar build --type kmcp`; see below. |
| Kaiju | `--kaiju-test "kaiju NAME"` | Produces `taxID_*`. Build the protein index with `samovar build --type kaiju`. |
| Kraken / KrakenUniq | `--kraken-test "kraken NAME"` or `--krakenuniq-test "krakenuniq NAME"` | Produces `taxID_*`. KrakenUniq databases can be built with `samovar build --type krakenunique`. |
| MetaPhlAn | `--metaphlan-test "metaphlan DB"` | Produces clade taxIDs. Supply a MetaPhlAn Bowtie2 index; `samovar build` does not build it. |
| Dummy | `--dummy-test "dummy ."` | Returns the constant NCBI taxid `9606`. Aliases are `constant` and `constant9606`. This is mainly useful for tests. |
| Assembly | `--assembly-test "assembly DB"` | Produces `taxID_*` plus `MAG_ID` or `MAP_MAG_ID`. Ids are stable across reassembly. See [Assembly-based-annotation](Assembly-based-annotation). |
| Metax | `--metax-test "metax DB"` | Custom-contract annotator (`seq`, taxID). Import with `./install.sh full ask` or `samovar tools import`. |

`assembly_hybrid` is a custom wrapper using hybrid SPAdes, technology-specific minimap2 mapping, and Kraken2 contig classification. Use `--custom-test "assembly_hybrid KRAKEN2_DB"`; install `SPAdes` and `minimap2` through `install.sh` and register Kraken2 and its database. See [hybrid assembly](Assembly-based-annotation#hybrid-illumina--ont-assembly).

Centrifuge is available through the custom `centrifuge.sh` wrapper rather than as a native parser. Its database argument is an index prefix with files such as `*.1.cf`.

Custom annotators can be registered with `samovar tools import --type annotator`. Their parsed output is a headered table with `seq` and `taxID`.

## Building Kraken / KrakenUniq databases

`samovar build --type krakenunique` uses KrakenUniq; `--type kraken` is a compatibility alias for the same builder. Register `krakenuniq-build` and Jellyfish **1.x** in the main install config, alongside the annotator.

```bash
samovar build --type krakenunique \
  --config_path genomes.yaml --db_path RUN/krakenuniq_db --threads 2
```

The minimizer length is chosen from the uncompressed library size: 12 below 512 MiB, 13 from 512 MiB, 14 from 2 GiB, and 15 from 8 GiB. This avoids allocating an 8 GiB minimizer index for a tiny reference library. Length 12 uses about 128 MiB for that index; the complete build needs additional RAM for k-mers and taxonomy.

Use `--minimizer-len N` (1–30, with the builder's fixed k=31) to override this choice. This option applies to `kraken` / `krakenunique`. `--flags` retains its existing meaning: annotation flags recorded with `--index`, not database-build flags.

SAMOVAR does not request synthetic genome/sequence taxids. The built database preserves the NCBI taxids in the library maps. Every build invokes KrakenUniq's `--rebuild`, regenerating indexes and root-level maps from `library/`, so an old cached map cannot preserve synthetic IDs or an earlier minimizer length. Re-run `samovar build` with the source-genome config to repair a database produced by older SAMOVAR versions. Existing annotation outputs must then be rerun as well.

During namespace checking, a numeric taxid absent from the local NCBI dump is `unknown`, not evidence of GTDB. Known NCBI IDs still establish an NCBI column when some IDs are missing. Explicit GTDB lineage/name tokens retain the namespace mismatch check. This check does not translate old synthetic IDs back to their parents; rebuild the database for correct annotations.

## Feature generators

| Tool | Prepare token | Columns |
|---|---|---|
| `kmer2` | `--kmer2-test "kmer2 ."` | Ten canonical dinucleotide counts, combining each k-mer with its reverse complement. |
| `kmer-cluster` | `--kmer-cluster-test "kmer-cluster ."` | A categorical cluster ID from normalized k-mer frequencies, using one model for the initial cohort and regenerated reads. |
| `kmer_encoder`, frequency mode | `--kmer-encoder-test "kmer_encoder ."` | L1-normalized k-mer frequencies. The default is k=4, so there are 136 canonical columns. |
| `kmer_encoder`, latent mode | `--kmer-encoder-test "kmer_encoder MODEL.pt"` | Autoencoder latent columns `z0` through `z{L-1}`; the default latent size is 64. |

Pass encoder options as extra flags:

```bash
samovar prepare --output_dir RUN \
  --kmer-encoder-test "kmer_encoder . --k 3"
```

Both `kmer2` and `kmer_encoder` use canonical k-mers by default; pass `--no-reverse-complement` for strand-specific frequencies. Existing trained encoder models retain the strand mode used for training. Existing reprofilers trained with strand-specific k-mer columns require the same `--no-reverse-complement` setting or retraining.

With `DB=.` the encoder stops at the frequency vector. Supplying a trained `.pt` file switches it to latent features.

## k-mer cluster feature

Register the built-in feature extractor from a SAMOVAR checkout and check its
annotator contract:

```bash
samovar tools import --name kmer-cluster --type feature \
  --exec-path /path/to/samovar/src/samovar/kmer_cluster.py --pytest
samovar prepare --output_dir RUN \
  --kmer-cluster-test "kmer-cluster . -k 4 --min-clusters 1 --max-clusters 20 --max-reads 50000 --sampling proportional --seed 0"
```

The model is fitted on initial reads once and stored under
`RUN/kmer_cluster_models/<run-name>/model.joblib`. Initial and regenerated
reads use the same model. Resume checks model settings and initial input files;
keep the model when moving or applying a run. To use a previously fitted model,
provide its path instead of `.` and the same options used when training it.

`-k` accepts 1–8. `--sampling proportional` samples reads uniformly over the
cohort; `--sampling balanced` gives each initial sample the same maximum number
of training reads. `--memory-mb` bounds the training matrix and batches
(default 256). The extractor chooses a candidate number of clusters using the
maximum distance from the line connecting the ends of the normalized inertia
curve. This is an elbow heuristic, not a guarantee of an optimal cluster count.
Reads without an A/C/G/T k-mer have a missing cluster feature. By default, reverse-complement k-mers share one canonical column; palindromes have one column of their own. Add `--no-reverse-complement` to use strand-specific columns. The selected mode is saved with the model.

## Training kmer_encoder and metauto

Train the shared encoder/classifier weights from reference FASTA with `samovar build`:

```bash
samovar build \
  --type kmer_encoder \
  --config_path genomes.yaml \
  --db_path RUN/kmer_encoder_db
```

This writes `RUN/kmer_encoder_db/kmer_encoder.pt`.

`metauto train DIR model.pt` also trains the same weights. The resulting file can be shared:

- `kmer_encoder -d model.pt` emits encoder latent features.
- `metauto work` uses the classifier head to predict taxIDs.

Attach the classifier as:

```bash
samovar prepare --output_dir RUN \
  --custom-test "metauto model.pt"
```

The confidence value from metauto is not retained by the annotation combiner.

Database and custom-tool imports are described in [Custom-tools-import](Custom-tools-import).

## MetaPhlAn sample-level profiling

The `profiler` contract offers native MetaPhlAn profiles alongside the legacy per-read route. Registrations are not migrated automatically. See [Sample profiles](Sample-profiles) for import, local test DB building, mixed/profile-only runs, regeneration and profile correction.

## Sylph sample-level profiling

`./install.sh Sylph` installs the native profiler and sketch builder. Its `profiler` registration enables `--sylph-test "sylph DB"`; output is a sample-level organism-abundance profile, without per-read assignments. Build a local NCBI-mapped sketch with `samovar build --type sylph`, or supply an explicitly mapped index. See [Sample profiles](Sample-profiles#sylph-profiling-and-genome-sketch-databases) for configuration, database layout, regeneration and reporting.

## Kraken2 + Bracken sample-level profiling

`--bracken-test "bracken DB -r 126"` selects the existing sample-level profiler contract. Install with `./install.sh Bracken`; use `samovar build --type bracken` to build or extend a Kraken2 DB with read-length distributions. This produces a species read-abundance table and uses existing regeneration, correction and MultiQC. It does not implement reverse profile-to-read assignments. See [Sample profiles](Sample-profiles#kraken2--bracken-sample-profiles).

## KMCP per-read annotation

Install the native executable with `./install.sh KMCP`. SAMOVAR runs `kmcp search`, then `kmcp profile -T taxid.map -X taxdump -B reads.binning`. The `seq, taxID` table comes exclusively from native CAMI binning after profile correction; search reference names are never interpreted as taxIDs. This integration uses the existing **annotator** contract, rather than the independent sample-profile contract.

Both SE and PE inputs are supported. Native paired mode (`search -1 R1 -2 R2`) preserves SAMOVAR's single fragment ID per pair. FASTQ headers are reduced to their first token and a trailing `/1` or `/2` is removed; `/10` is preserved. Native assignments are checked against these IDs. Reads absent from binning receive `taxID=0`, the existing unclassified representation. Empty input is a valid header-only result. Missing or malformed database components, invalid FASTQ, and native nonzero exits fail explicitly. Native profile's successful explicit no-target result produces unclassified reads.

Use this build configuration, reusing SAMOVAR's existing genome discovery and NCBI taxid resolution:

```yaml
# kmcp-genomes.yaml
input_dir:
  - data/test_genomes/meta
kmer_len: 21
chunks: 10
overlap: 150
false_positive_rate: 0.3
num_hashes: 1
# Optional: an existing NCBI dump; otherwise reuse/download through SAMOVAR.
# taxdump: /absolute/path/to/taxdump
```

```bash
samovar build --type kmcp --config_path kmcp-genomes.yaml \
  --db_path /absolute/path/to/kmcp-db --threads 2
samovar tools import --type database --tool kmcp --name toy_ncbi \
  --tool-version 20261108 --exec-path /absolute/path/to/kmcp-db
samovar prepare --input_dir /absolute/path/to/reads --output_dir RUN \
  --kmcp-test 'kmcp toy_ncbi:20261108' --cores 2
samovar exec --directory RUN
```

The database path is a bundle containing `index/` (native KMCP index including `R001/__db.yml` and `.uniki` blocks), `taxid.map` (unique reference ID → positive NCBI taxid), and `taxdump/{nodes.dmp,names.dmp}`. Multiple genomes from one taxon remain distinct references. Existing indexes are not overwritten: rebuild into a fresh directory. `kmcp.manifest.json` records source genomes/taxids, compute/index arguments and parameters, and SHA256 checksums of the taxonomy files. Keep this bundle together.

The native binary is resolved from the install config. SAMOVAR threads (`-t`) are translated to native `-j` for both subcommands. Native flags can be passed as `--search-flags=-w --profile-flags='-m 1'`; these are permissive settings for small fixtures, not general accuracy defaults. Adapter-owned I/O, database, identifier and resource flags cannot be overridden. Commands and native output go to the stage log; `<output>.kmcp.json` retains the actual native version, commands and record counts after ingestion. Intermediate search/profile files are cleaned from the adjacent `.tmp/kmcp/` workspace. Combined annotation uses the ordinary custom-annotator ingestion route and preserves explicit sample identity even for run names containing underscores.

The legacy `--no-incremental-annotations` batch combiner still infers sample names from filenames; run names containing underscores can corrupt sample identity in that mode. The default incremental path passes sample IDs explicitly.

See [KMCP documentation](https://bioinf.shenwei.me/kmcp/) and the [KMCP paper](https://doi.org/10.1093/bioinformatics/btac845). The citation is included in SAMOVAR's citation registry.
