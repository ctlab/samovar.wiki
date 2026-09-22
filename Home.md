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
| [How to install](How-to-install) | Core `./install.sh`, optional extras (OPAL, MultiQC, CAMISIM, NanoSim, ART, R), sidecar conda envs, config cheat sheet. |
| [Generate, prepare, exec](Pipeline) | Checkpoints, `--startpoint` / `--endpoint`, QC and sample-QC windows, what `checkup` actually checks. |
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
| [Reprofiling](Reprofiling) | Ensemble / forest / AdaBoost / linear; custom `--type ml`; export of `taxid_SAMOVAR`. |
| [Oversampling for ML](Overampling-for-ML) | Python reprofiler vs samovaR table boiling. |
| [Assembly-based annotation](Assembly-based-annotation) | MAG pipeline as an annotator: MegaHIT → bins → GTDB-Tk → per-read `taxID` + `MAG_ID`. |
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

---

## Typical path

1. [How to install](How-to-install) → `./install.sh`
2. [examples/README.md](https://github.com/ctlab/samovar/blob/main/examples/README.md) → `bash examples/toy/pipeline.sh`
3. Point classifiers at indexes: [Custom tools import](Custom-tools-import#databases---type-database) (`--type database`) and [Configs & data](Configs-&-data)
4. Genome cache / reindex: [SAMOVAR database](Samovar-database)
5. Scores and regeneration: [How we score](How-we-score), [Metagenome (re-)generation](Metagenome-(re‐)generation)

Source tree: [github.com/ctlab/samovar](https://github.com/ctlab/samovar). Cite SAMOVAR **and** every annotator you ran in the ensemble.
