# Data

The key concept behind SAMOVAR is the use of a variety of programs, databases, and raw genomes. It’s easy to get lost in this diversity, which is why SAMOVAR includes a configuration system that automatically specifies and stores data about runs.

The main types of large-scale genomic data you’ll inevitably encounter during your runs:

1. Your metagenomes (real or simulated)

2. Metagenome databases (e.g., for Kraken2, Kaiju, MetaPhlAn 4, etc.)

3. Raw genomic data required for regenerating metagenomes

4. Regenerated metagenomes

While (1) and (4) will be unique to a specific run, the data for (2) and (3) is stored in configuration files so that it can be easily retrieved in future runs, eliminating the need to specify hard-coded paths or download them again each time.

# Configs 

SAMOVAR has various configuration files. 

* The base configuration defines the relationship with the compilers and programs it will need to work with in the future. By default, it is generated in ~/.config/samovar/config.json

* During the `samovar generate` stage, a configuration for the pipeline is generated, as well as configurations for running individual annotators. 

The main configuration file specifies the paths to programs and data. This information is then reused during the `samovar prepare` process, so you don't have to set up the correct environment or upload new data every time.

Run visualization settings use a `viz` mapping in the prepare YAML, or `--viz-full`, `--viz-opal`, `--viz-metrics-sample` and `--viz-metrics`. Prepare writes the resolved settings into `.log/configs/config_scoring.yaml` and the Hydra snapshot. See [Pipeline visualization modes](How-we-score#pipeline-visualization-modes) for defaults, metric selection and sampling.

## Random seeds

`samovar generate --seed 0` sets the generation base seed. In prepare YAML,
`seed: 0` sets the shared downstream seed; `samovar prepare --seed 0` overrides
that YAML value. The default is 42. A shared downstream seed across repeat
runs is valid; prepare does not automatically replace it with independent seeds.

Use the existing stage/tool flags for overrides, for example:

```bash
samovar prepare --output_dir run --seed 0 \
  --flags table "--seed 7" \
  --flags reads "--seed 11" \
  --flags ml "--seed 19"
```

Overrides follow the existing flag order: imported tool flags, then run flags;
for ML and scoring, named tool flags override group flags. The last explicit
`--seed` in the merged flags wins over the shared config seed. Both `--seed 0`
and `--seed=0` preserve zero. Python contract tools receive this resolved value
in `config["seed"]`; native programs receive their adapter's supported options.
This does not add a seed interface to programs that lack one, or guarantee
bitwise reproducibility across program versions, hardware and thread counts.

For generation repeats, a generator seed override defines the base seed.
Each repeat still derives its own reproducible community/read seed. Ready-read
bootstrap likewise derives a seed per repeat and preserves complete fragments.
A fixed abundance input stays fixed while the read simulation is repeated.

The Hydra snapshot retains `effective_seeds` for the shared, table-generator,
read-generator and ML settings, together with `stage_configs`. These are stage
seeds; individual library jobs can derive further seeds. Their actual seeds are
stored in the regeneration plan and read manifest. Generated read-manifest settings name the base value `base_seed`; repeat
manifests retain the base and derived seeds. ISS writes the actual argv and
resolved seed for each native invocation in `.log/iss_commands.jsonl` under the simulation output directory. A shared simulation may produce reads for several samples
and use different host/community seeds. Reproduce retains an explicit zero seed in
its replayed command line; resume still rejects incompatible generation settings.

## Main config

This file stores information about the program’s installation:

* its root directory
* paths to compilers and workflows
* paths to databases and genomes
* program launch indices

Important: The tool does not currently version its environment, so if you overwrite or delete anything, you may encounter difficulties reproducing the results. Genome downloads and preparation share `genomes.samovar_database` from this config. On a first install that directory is `<config dir>/genomes`. See [Samovar-database](Samovar-database).


### How to obtain / refresh it

```bash
./install.sh
```

Install discovers compilers and tools on `PATH`, migrates any previous flat config, and **rewrites** the nested schema (no duplicated `python_path` / `tools.python` / `iss_path` triples). Optional extras:

```bash
./install.sh OPAL      # scoring
./install.sh MultiQC
./install.sh CAMISIM
./install.sh NanoSim   # sidecar conda env
./install.sh ART
./install.sh R-package
```

You can also edit the JSON by hand. Unknown extra keys are ignored; keep the nested shape below.

### Separate hybrid libraries

For external hybrid inputs, use a shared sample prefix: `s1_illumina_R1.fastq`, `s1_illumina_R2.fastq`, and `s1_ont.fastq` (compressed FASTQ is also supported). During `setup_reads`, SAMOVAR retains these libraries and creates `s1_full.fastq` containing all sequences for single-end classification. Downstream stages see one sample, `s1_full`; hybrid assembly receives the original short-read pair and ONT library. The same applies to other supported short-read technology suffixes and `nanosim3`. Multiple short-read or long-read libraries for the same prefix require explicit disambiguation and are rejected during `prepare`.

### Pooling per-read taxonomic binning

Use the versioned `reads_manifest.tsv` to identify biological samples and their
libraries. `generate` writes it automatically. An external manifest has one
file per row, with columns `sample_id`, `path`, `library_id`, `technology`,
`layout`, `mate`, `generation_id`, `repeat_id`, followed by optional `pool`,
`hybrid`, `settings`. Paired files are separate rows with `R1` and `R2`.

Prepare YAML can assign generated samples to pools and select the tool that
consumes those pools:

```yaml
pool_groups:
  pool_a: ['1', '2']
  pool_b: ['3', '4']
routing:
  initial:
    kraken2: {pool: pool}
```

```bash
samovar prepare --input_config pooling.yaml --output_dir RUN \
  --kraken2-test 'kraken2 MY_INDEX'
samovar exec --output_dir RUN
```

Keys under `routing.initial` are annotator run names or tool types; a run name
overrides its tool type. `annotator` selects per-read annotators as a group.
The first version selects the manifest's `pool` column. `pool_groups` is a
convenience for assigning all libraries of each listed sample to that column;
it is optional when the input manifest already records the pools. All samples
must be assigned when pooling is selected. Mixed pooled/unpooled inputs fail.

Snakemake groups compatible technologies/layouts separately and retains
synchronized R1/R2 inputs. Assignments are separated back into biological
samples before the normal incremental combiner. Every taxonomic and feature
field supported by the annotator contract is preserved, including unclassified
assignments. Missing, duplicate or conflicting membership is an error. Native
sample-level profiler results cannot be depooled; in this first version, run
native profiles separately from a routed per-read stage.

CAT stores a scoped, unique fragment key in `seq`, with original `read_id` and
`library_id` columns. Two libraries may share an original read name without
merging their fragments. Both mates contribute one fragment. Durable provenance
lives under `initial_annotations/.membership/`; temporary pooled FASTQ stays
under `.tmp`, while native pool reports remain under `initial_reports/pools/`.
Profile scoring uses biological sample IDs and actual working libraries,
counting each paired fragment once.

If a per-read adapter emits the same assignment for both mates, identical rows
are collapsed to one fragment. Different assignments for one pair are an error:
the adapter must return an explicit fragment-level result rather than relying
on row order. Empty assembly results still declare their output columns, so
other annotator columns retain the same identities across samples.

Only the selected initial tools pool across samples. Other per-read tools in
that routed stage retain per-sample execution and compatible fragment keys.
Select `assembly: {pool: pool}` to assemble and bin each pool once. The
resulting reference is mapped separately for every original sample/library;
`sample` in CAT remains the biological sample. Short paired inputs and long
inputs retain their native roles. Both `homology` and `map-initial` use this
selection, and stable MAG IDs share the assembly run's catalog. Regeneration writes
its own library manifest and inherits the selected routing unless
`routing.regenerated` overrides it; see the template rules below.
Changing routing or pool groups after annotation requires a fresh run
directory; repeating the same configuration can resume completed work.

See the repository's `examples/pooling/` for four samples, a locally built
Kraken2 index, assembly features, regeneration, reprofiling and MultiQC.

### Regeneration library templates

With manifest inputs, regenerated communities retain separate sequencing
libraries. Paired libraries write synchronized R1/R2 files; single-end libraries
write one FASTQ without a mate suffix. Interleaved input becomes PE output.
The generated manifest is authoritative for downstream sample identity,
library identity, technology and routing. Every selected analysis tool sees
these inputs, independently of which initial tool supplied the community.
Regenerated sample IDs combine the community and source profile as `<community>_<source>`
(e.g. `community_concat_weighted`) for both generated and supplied reads. Library
filenames encode that ID separately. Ambiguous combinations are rejected; choose
source names that produce distinct sample IDs. Existing completed runs keep their
recorded identifiers until regenerated again.

`--N_reads` during prepare sets total fragments **per regenerated community**,
not per library or mate. Libraries divide this depth in proportion to realized
initial fragment counts after QC. Empty source profiles produce valid empty
libraries. A generator's realized depth may differ from the requested depth;
both are recorded, and a positive-depth library cannot silently be empty.

| Table mode | Communities and provenance | Library template |
| --- | --- | --- |
| `direct` | One community per source sample/profile; source tool/database remains distinct. | Inherit that sample's libraries and pool, namespaced by source profile. |
| `concat`, `concat_weighted` | One synthetic community combining all selected samples/tools. | Inherit a common compatible template; create a new synthetic pool. Original pools are provenance only. |
| `bootstrap`, VAE, GLM, CAMISIM table, R and imported table generators | Use the communities emitted by the chosen table generator; record all contributing initial samples without inventing a biological parent. | Inherit a common compatible template or require explicit selection. |

Different pool names alone do not make templates incompatible. Conflicting
technologies, library layouts, models or flags require an explicit template.
A global community may contain several libraries. Choose an initial sample's
sequencing template and optionally override its library weights in prepare YAML:

```yaml
regeneration_mode: concat_weighted
regeneration:
  template: sample_a
  library_weights:
    short: 0.8
    long: 0.2
```

Weights must cover every library in the selected template, be finite and
nonnegative, and have a positive sum. Alternatively define the libraries
explicitly using registered read generators:

```yaml
regeneration:
  template:
    libraries:
      - library_id: short
        technology: illumina
        layout: pe
        reads_generator: iss
        model: hiseq
        weight: 4
      - library_id: long
        technology: ont
        layout: se
        reads_generator: nanosim
        weight: 1
```

Explicit libraries also accept `extra_flags`, `read_length` and `hybrid`.
When source simulation settings cannot establish a compatible generator,
select one explicitly rather than silently simulating another technology.
Hybrid simulator flags require an explicit per-library template.

The library planner reuses the selected table generator's output and ordinary
read-generator adapters. Unsupported generator inputs remain explicit errors;
no table mode is substituted. With manifest/template inputs, selecting several
competing table-generation modes in one prepare is currently unsupported:
select one mode explicitly. Native sample profilers currently require one
library per regenerated community; select a single-library template when
using them. This limitation does not flatten libraries for per-read tools or
invent depooling for native profiles.

`regenerated/.regeneration.json` records community lineage, source tool/database
configurations and source profile paths, requested abundance, selected reference
and actual taxid, library settings, requested/realized depths and effective
seeds. FASTQ IDs preserve requested taxid separately from actual reference
truth. `regenerated/reads_manifest.tsv` feeds the same routing interface as
initial input. Resume preserves completed artifacts; changing the regeneration
mode, depth, seed, template or selected reference after simulation requires a
fresh run or branch.

### Runtime selection and paths

The public launcher and generated scripts select Python from `compilers.python` in the install config. An ambient `PYTHON_PATH` or a different `python` / `python3` first in `PATH` does not override it. Snakemake and external tools are resolved through the same main config (`tools.<name>.exec.path`, with `tool_envs` compatibility); classifier environments are not added to the shared pipeline `PATH`.

Provenance in `.hydra/config.yaml` records the configured Python executable and its actual version, including when legacy `tools.python` / `tools.python3` entries or stale versioned tool keys are present. Runtime version checks use the same configured interpreter; they do not execute a Python alias from `PATH` or `PYTHON_PATH`.

Output, input, config, and executable paths may contain spaces and Unicode. Quote paths in CLI arguments, for example `samovar generate --genome_dir "/data/my genomes" --output_dir "/data/my run"`. For an annotator option containing both an executable and a database, quote each path inside the option string: `--kraken2-test '"/tools/my env/bin/kraken2" "/data/my index"'`.

### Schema

```json
{
  "version": "0.10.19",
  "root": "/path/to/samovar",
  "compilers": {
    "bash": "/bin/bash",
    "python": "/path/to/python",
    "python_libs": [],
    "R": "/path/to/R",
    "R_libs": [],
    "cpp": "/usr/bin/g++",
    "cpp_libs": []
  },
  "API": {
    "ncbi_email": "you@example.com"
  },
  "genomes": {
    "test": ["/path/to/samovar/data/test_genomes"],
    "taxdump": "path/to/NCBI/taxdump",
    "raw": {"default": "/scratch/samovar/genomes"},
    "processed": {"default": "/scratch/samovar/genomes"},
    "data": {
       "10847": ["10847", "GCF_000819615.1", "samovar_database", "GCF_000819615.1.fa.gz"]
       # format
       "taxID": ["species_taxid", "NCBI ID", "database ID", "file name"]
    }
  },
  "databases": {
    "kraken2": {
      "standard_8GB:2025oct": {
        "path": "/path/to/kraken2_db",
        "flags": "--memory-mapping",
        "lazy-download": "#!/bin/bash\ncurl -L … && tar -xzf …",
        "url": "https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08gb_20251015.tar.gz",
        "type": "database",
        "version": "2025oct"
      }
    }
  },
  "workflows": {
    "snakemake": ["annotators", "annotation2iss", "read_processing", "database_prep", "iss_test"],
    "nextflow": ["camisim"],
    "conda": ["nanosim"]
  },
  "tools": {
    "kraken2:2.0.7": {
      "exec": {"env": "", "parser": "bash", "path": "/path/to/kraken2"},
      "type": "annotator",
      "lazy-install": "conda install -y bioconda::kraken2",
      "flags": "",
      "flags-translate": {"--threads": "--threads", "--cores": "--threads"}
    },
    "nanosim": {
      "exec": {"env": "conda", "parser": "nanosim", "path": "/path/to/envs/nanosim"},
      "type": "metagenome_generator"
    }
  }
}
```

#### `compilers`

Interpreters and compilers used to *run* SAMOVAR. `*_libs` lists are extra prefixes (empty = system/default). Do not repeat these paths under `tools` except as the runnable binaries (`python`, `R`, `g++`).

#### `API`

External service credentials. `ncbi_email` is the Entrez contact. Environment `NCBI_EMAIL` / `ENTREZ_EMAIL` / `SAMOVAR_EMAIL` still wins at runtime and is **not** overwritten by `env` if already set.

#### `genomes`

- **`test`**: truncated ISS/CI stubs shipped with the package. Never used as an NCBI library.
- **`raw` / `processed`**: maps **folder_id → directory**. NCBI downloads belong here (or under `$out_dir/.cache` at exec time). Do not put multi-GB caches under `$HOME`.
- **`data`**: optional catalog `taxID → [accession, folder_id, file_name]`.

#### `databases`

Annotator indexes, nested like `tools`: `databases.<annotator>.<name:version>` objects.

| Field | Meaning |
|-------|---------|
| `path` | Directory, file (`.qza`, `.fa.gz`), or centrifuge prefix (`stem` when `stem.1.cf` exists) |
| `flags` | Native CLI tokens for **that annotator**. At `prepare` they are merged into `AnnotatorConfig.extra` (appended to the classifier command). MetaPhlAn also gets `--bowtie2db <path>` if it is missing. |
| `lazy-download` | Rebuild recipe (curl/tar) used by `samovar export` / unfold `install.sh` |
| `url` | Official archive; fills `lazy-download` when the recipe is empty |
| `version` | Stored in the key as `name:version` (several versions of the same name can coexist) |

Register with `samovar tools import --type database` (see [Custom tools import](Custom-tools-import)). `prepare` accepts the indexed name instead of a filesystem path:

```bash
samovar prepare --kraken2-test "kraken2 standard_8GB"
samovar prepare --kaiju-test "kaiju fungi"
samovar prepare --metaphlan-test "metaphlan jan25"
```

Legacy `[name, path, flags]` triples still parse. NCBI `nodes.dmp` / `names.dmp` stay in `genomes.taxdump` (env `SAMOVAR_TAXDUMP`); if that is empty, SAMOVAR also looks at `databases.taxdump.ncbi`.

#### `workflows`

Named workflow engines available on this install (`snakemake` Snakefiles, `nextflow` pipelines, `conda` sidecar env names).

#### `tools`

Every runnable tool, including annotators and generators. Preferred on-disk form is an object keyed `name:version` (`exec`, `type`, `flags`, `lazy-install`, `flags-translate`). Legacy list rows (`["env", "workflow", "path", "group", "flags", "inputs"]`) still parse.

If you want to add any tool as the permanent possibility (mainly may be usefull for the custom annotators) you may edit this file with such info, or use `samovar tools import`.

