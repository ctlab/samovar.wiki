# **SAMOVAR**

*Metagenomic ensemble taxonomic annotation, cross-validation, and ML re-profiling*

SAMOVAR is a **workflow** for ensemble taxonomic annotation: several classifiers on the same reads, cross-validation, in-silico community regeneration, scoring, and a supervised re-profiler. The optional R package (`samovaR` / `samovar_boil`) is a separate abundance-table generator on the [`r-package`](https://github.com/ctlab/samovar/tree/r-package) branch — not this tree.

Start with install and a toy run, then come back here when you need a specific piece (config, databases, custom tools, scores).

```bash
./install.sh
bash examples/toy/pipeline.sh
```

Worked examples (toy, scoring, reprofiling, logistic export, phage DBs, realistic NCBI): **[examples/README.md](https://github.com/ctlab/samovar/blob/main/examples/README.md)** in the repo.

---

## Where to look

### Setup and data

| Page | What is there |
|------|----------------|
| [How to install](How-to-install) | Core `./install.sh`, **ask** mode, `samovar update`, optional extras, sidecar conda envs, config cheat sheet. |
| [Generate, prepare, exec](Pipeline) | Checkpoints, `--startpoint` / `--endpoint`, `--mode benchmark`, `--repeat`, `branch`, `apply`, `merge`, `export` / `reproduce`. |
| [Configs & data](Configs-&-data) | `~/.config/samovar/config.json`: compilers, `genomes`, **`databases.<tool>.<name:version>`**, `tools` objects, lazy-install / lazy-download. |
| [SAMOVAR database](Samovar-database) | Genome **library** (`SAMOVAR_DATABASE`, `genomes.data`, `reindex`). Different from annotator indexes. |
| [Custom tools import](Custom-tools-import) | `samovar tools import`: annotators, generators, **QC**, scoring, ML, **export**; **`--type database`** for Kraken2/Kaiju/… indexes. Citations. |
| [Built-in annotators](Built-in-annotators) | Kraken2, Kaiju, MetaPhlAn, `kmer2`, `kmer_encoder`, metauto, dummy. Tax vs feature columns. |
| [Annotation export](Annotation-export) | Default logistic Annotation → abundance (kraken2/CAMI too). `--export` / `--no-export`. |

### Pipeline

| Page | What is there |
|------|----------------|
| [Metagenome (re-)generation](Metagenome-(re‐)generation) | Table regeneration (`direct` / bootstrap / VAE / CAMISIM table / …) vs simulating FASTQ; QC trimmed dirs; `--reannotation-level`. |
| [How we score](How-we-score) | Per-read vs profile (OPAL-style) metrics, table/sample scores, feature importance, plot files. |
| [Benchmark](Benchmark) | `--mode benchmark` stops at `viz_initial`. Repeats, summary, and the phage index example. |
| [Reprofiling](Reprofiling) | Ensemble / forest / AdaBoost / linear; custom `--type ml`; export of `taxid_SAMOVAR`. |
| [Oversampling for ML](Overampling-for-ML) | Python reprofiler vs samovaR table boiling. |
| [Assembly-based annotation](Assembly-based-annotation) | MAG pipeline as an annotator. Stable `MAG_ID` (tetranucleotide homology) or `MAP_MAG_ID` (map onto the initial MAGs). |
| [Sample regeneration with samovaR](Sample-regeneration-with-samovaR) | R package: GMrepo / phyloseq → preprocess → `samovar_boil`. |
| [Manual: abundance table generation with R](Manual:-abundance-table-generation-with-R) | Longer GMrepo comparison (PCoA of real vs generated). |

### Examples (repo, not wiki pages)

| Example | What it shows |
|--------|----------------|
| Full list | [examples/README.md](https://github.com/ctlab/samovar/blob/main/examples/README.md) |
| `examples/toy/` | generate → prepare → exec |
| `examples/scoring/` | Choosing and comparing annotators |
| `examples/reprofiling/` | Custom ML reprofiler |
| `examples/logistic-correction/` | Logistic abundance correction (Annotation → export) |
| `examples/phage/` | Named databases and `reindex` |
| `examples/databases_comparison/` | Same community, several Kraken2 indexes |
| `examples/realistic/` | NCBI genomes with public Kraken2/Kaiju indexes |
| `examples/smoketest/` | Shortest generate → Kraken2/Kaiju → reprofile check (offered at the end of `./install.sh ask`) |
| `examples/mag_identity/` | Stable MAG ids, or mapping reads onto the initial MAGs |
| `examples/benchmark/` | Four de novo phage indexes and a three-repeat benchmark package |

---

## Key capabilities

| Topic | In short |
|-------|----------|
| Install ask | `./install.sh ask` prompts for Kraken2 and Kaiju. `./install.sh full ask` prompts for every supported program (`conda ENV EXEC`, `base EXEC`, or `no`). A previous config is the default. `full ask` then launches the binary unless `--no-check`. Ends with an optional smoketest. |
| Update | `samovar update` pulls the installed checkout and runs `./install.sh full ask`. `samovar update --auto` refreshes tools already in the config and does not ask. |
| Prepare / generate import | Both commands offer import or supported installation for selected tools. `--autoimport 1` records available tools and asks about unresolved ones in a terminal; `--autoimport 0` imports or installs nothing. |
| Benchmark and repeats | `samovar prepare --mode benchmark` stops at `viz_initial`. `--repeat N` runs independent generated communities or resampled FASTQs and writes `summary/statistics.csv` with 95% bootstrap intervals. |
| MAG id | Bin filenames are not ids. Homology (`--mag-mode homology`, default) assigns `M0001`, … from a k=4 profile and reuses them after reassembly. `map-initial` maps reads onto the initial MAGs (`MAP_MAG_ID`). |
| Other features | Read `length` is a combined-table feature. Spearman heatmaps use 10 000 reads per sample (`--spearman-full` uses the full table). `--gpu` trains RandomForest / logistic regression with cuML. Illumina single-end reads are accepted (Centrifuge included). Metax and metaFlye are importable annotator / assembler slots. Empty MAG sets are skipped instead of failing the annotator. |

## Typical path

1. [How to install](How-to-install) → `./install.sh`
2. [examples/README.md](https://github.com/ctlab/samovar/blob/main/examples/README.md) → `bash examples/toy/pipeline.sh`
3. Point classifiers at indexes: [Custom tools import](Custom-tools-import#databases---type-database) (`--type database`) and [Configs & data](Configs-&-data)
4. Genome cache / reindex: [SAMOVAR database](Samovar-database)
5. Scores and regeneration: [How we score](How-we-score), [Metagenome (re-)generation](Metagenome-(re‐)generation)

Source tree: [github.com/ctlab/samovar](https://github.com/ctlab/samovar). Cite SAMOVAR **and** every annotator you ran in the ensemble.
