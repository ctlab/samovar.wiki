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
| Kaiju | `--kaiju-test "kaiju NAME"` | Produces `taxID_*`. Build the protein index with `samovar build --type kaiju`. |
| Kraken / KrakenUniq | `--kraken-test "kraken NAME"` or `--krakenuniq-test "krakenuniq NAME"` | Produces `taxID_*`. KrakenUniq databases can be built with `samovar build --type krakenunique`. |
| MetaPhlAn | `--metaphlan-test "metaphlan DB"` | Produces clade taxIDs. Supply a MetaPhlAn Bowtie2 index; `samovar build` does not build it. |
| Dummy | `--dummy-test "dummy ."` | Returns the constant NCBI taxid `9606`. Aliases are `constant` and `constant9606`. This is mainly useful for tests. |
| Assembly | `--assembly-test "assembly DB"` | Produces `taxID_*` plus `MAG_ID` or `MAP_MAG_ID`. Ids are stable across reassembly. See [Assembly-based-annotation](Assembly-based-annotation). |
| Metax | `--metax-test "metax DB"` | Custom-contract annotator (`seq`, taxID). Import with `./install.sh full ask` or `samovar tools import`. |

`assembly_hybrid` is a custom wrapper using hybrid SPAdes, technology-specific minimap2 mapping, and Kraken2 contig classification. Use `--custom-test "assembly_hybrid KRAKEN2_DB"`; install `SPAdes` and `minimap2` through `install.sh` and register Kraken2 and its database. See [hybrid assembly](Assembly-based-annotation#hybrid-illumina--ont-assembly).

Centrifuge is available through the custom `centrifuge.sh` wrapper rather than as a native parser. Its database argument is an index prefix with files such as `*.1.cf`.

Custom annotators can be registered with `samovar tools import --type annotator`. Their parsed output is a headered table with `seq` and `taxID`.

## Feature generators

| Tool | Prepare token | Columns |
|---|---|---|
| `kmer2` | `--kmer2-test "kmer2 ."` | The 16 dinucleotide count columns `AA` through `TT`. |
| `kmer_encoder`, frequency mode | `--kmer-encoder-test "kmer_encoder ."` | L1-normalized k-mer frequencies. The default is k=4, so columns are the 256 names from `AAAA` through `TTTT`. |
| `kmer_encoder`, latent mode | `--kmer-encoder-test "kmer_encoder MODEL.pt"` | Autoencoder latent columns `z0` through `z{L-1}`; the default latent size is 64. |

Pass encoder options as extra flags:

```bash
samovar prepare --output_dir RUN \
  --kmer-encoder-test "kmer_encoder . --k 3"
```

With `DB=.` the encoder stops at the frequency vector. Supplying a trained `.pt` file switches it to latent features.

## Training kmer_encoder and metauto

Train the shared encoder/classifier weights from reference FASTA:

```bash
python -m samovar.kmer_encoder train \
  -c GENOMES_DIR \
  -o model.pt \
  --k 4 \
  --epochs 10 \
  --latent 64
```

The database builder wraps the same training code:

```bash
samovar build \
  --type kmer_encoder \
  --config_path genomes.yaml \
  --db_path RUN/kmer_encoder_db
```

This writes `RUN/kmer_encoder_db/kmer_encoder.pt`.

`metauto train DIR model.pt` also calls the same trainer. The resulting weights can therefore be shared:

- `kmer_encoder -d model.pt` emits encoder latent features.
- `metauto work` uses the classifier head to predict taxIDs.

Attach the classifier as:

```bash
samovar prepare --output_dir RUN \
  --custom-test "metauto model.pt"
```

The confidence value from metauto is not retained by the annotation combiner.

Database and custom-tool imports are described in [Custom-tools-import](Custom-tools-import).
