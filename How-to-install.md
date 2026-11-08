# Installation

Python **3.10–3.13**; **conda is recommended**. R is not required for the Python pipeline.

## Core install (required)

```bash
git clone https://github.com/ctlab/samovar
cd samovar
conda env create -f environment.yml
conda activate samovar
chmod +x install.sh
./install.sh
```

`environment.yml` includes **pigz**, required by CAMISIM stages that concatenate and compress single-end and paired-end FASTQ files. For an existing SAMOVAR conda environment created before this dependency was added, activate it and run:

```bash
conda install -c conda-forge pigz
```

For installations outside conda, install `pigz` with the system package manager (for example, `apt install pigz`) and make it available on the CAMISIM execution `PATH`. The optional pigz acceleration in the C++ k-mer reader already falls back to zlib when pigz is unavailable.

Without conda:

```bash
python3 -m pip install -e .
./install.sh
```

`install.sh` writes `~/.config/samovar/config.json` (and a copy at `build/config.json`) with the repo root, Python path, NCBI email, and tools found on `$PATH`. After that, `samovar` can be run from any directory.

`SAMOVAR_CONFIG=/path/to/config.json` selects an exclusive install configuration.
If the explicit file is missing, application commands fail before sourcing an
environment or launching a tool; they never fall back to the shared install
config. To create a new configuration, use
`SAMOVAR_CONFIG=/path/to/config.json ./install.sh` first. Top-level `help` and
`--version` remain available without a configuration.

It prompts for an NCBI Entrez email (genome downloads). In CI the default is `test@samovar.com`. Override with `NCBI_EMAIL=you@institution.edu`.

After a successful install you get a **required vs optional** tool table. Re-print it any time:

```bash
samovar tools --status
```

### Core flags and environment

| Option | What it does |
|--------|----------------|
| `./install.sh` | Editable Python package, ISS, snakemake, C++ combiner, plots |
| `SAMOVAR_INSTALL_DEV=1 ./install.sh` | Also pytest / flake8 extras (CI default) |
| `SAMOVAR_UPDATE_SHELL=0 ./install.sh` | Shared/HPC: no `PATH` / `~/.bashrc` edits; `source ~/.config/samovar/env` |
| `SAMOVAR_OFFLINE=1 SAMOVAR_WHEELHOUSE=/wheels ./install.sh` | Air-gapped pip |
| `NCBI_EMAIL=you@institution.edu` | Entrez email for genome fetch |
| `SAMOVAR_CONDA=/path/to/mamba` | Conda/mamba used for sidecar envs (NanoSim, ART) |

### Ask mode

```bash
./install.sh ask          # core install, then Kraken2 and Kaiju
./install.sh full ask     # core install, then every supported program
./install.sh full ask --no-check   # same, without launching each import
```

`SAMOVAR_INSTALL_ASK=1` is the same as `ask`. Each prompt is one short line: `conda ENV EXEC`, `base EXEC`, or `no`. The default is whatever that tool already has in `config.json`. A failed import is asked again and does not skip ahead. Helper binaries next to the tool (for example `kraken2-build`) are offered from the same directory. `full ask` then runs the program (`--help`, `-h`, `--version`, or with no arguments) and keeps it when there is output.

At the end, ask mode can run [examples/smoketest](https://github.com/ctlab/samovar/blob/main/examples/smoketest/pipeline.sh) and asks how many threads to use (default: three quarters of the CPUs).

`samovar prepare` and `samovar generate` use this dialogue during configuration checks. It covers selected programs, generator dependencies and, for prepare, tools selected in YAML or inherited from generate. Existing valid config entries are reused; a missing file at a recorded path is offered again.

Supply an existing executable path (including spaces), a `conda ENV EXEC` / `base EXEC` answer, or `no`. After `no`, a program with a supported installer offers installation. Consent invokes the existing `install.sh` optional action or the registry’s conda action, then checks the result and registers it through the same import API as `samovar tools import`. A failed installation, missing executable or failed launch offers retry or decline. Unknown custom programs and import-only rows ask for a path but have no invented package installer. CAMISIM checkouts are validated by their pipeline entry point.

Both commands accept `--autoimport 1` to record unambiguous available paths without a prompt and ask about unresolved tools in a terminal. `--autoimport 0` imports or installs nothing. Noninteractive commands never request installation consent or install automatically; unresolved tools retain the normal validation/runtime errors. No database is downloaded merely because a tool was installed.

### Portable IDE skills (0.13+ development branch)

The new analysis-skill bundle is maintained in `Agents/`, separately from the
checkout's local `.agents/` maintenance skills. From the project where you want
SAMOVAR guidance, run:

```bash
bash /path/to/samovar/skills_install.sh --ide auto
```

If the terminal does not identify its active agent, choose `--ide codex`,
`--ide cursor`, or `--ide claude`; `--project /path/to/analysis` overrides the
current destination. `--ide generic` creates a portable bundle for another IDE
that can read `SKILL.md`; configure discovery using that IDE's documentation.
Python 3.10+ and Bash suffice; the script does not install bioinformatics tools.

`install.sh full` attempts the harness install only in a detected IDE session
and skips CI. `install.sh ask` (also `full ask`) offers a target in a terminal;
noninteractive ask skips it. The target defaults to the directory from which
`install.sh` was called, even when the script itself is elsewhere. Override it
with `SAMOVAR_HARNESS_PROJECT`, select the IDE with `SAMOVAR_IDE`, or opt out with
`SAMOVAR_INSTALL_HARNESS=0`. Plain and tool-only installs do not install skills.

Rules are bundled inside each installed skill and apply only to the relevant
SAMOVAR task. No unconditional global agent policy or lifecycle hooks are
installed. Reinstallation updates unchanged managed copies; user edits and
same-name foreign skills stop the harness update with an error. Other skills
and IDE settings are preserved.

The bundle includes `samovar` plus `samovar-generate`, `samovar-build-database`,
`samovar-prepare` and `samovar-exec`. The umbrella audits inputs/intent and routes
through those procedures; they use the installation's actual CLI/help and main
tool config. No IDE-specific subagent API is required. Each skill bundles its
conditional rules. Clear, ambiguous and reuse/resume scenarios and validation
records are kept locally or as CI artifacts, not committed to Git or shipped
with the skills. A fresh checkout and its tests do not require those local files;
report the actual validation evidence for review.

For a human-only phage example in the source checkout, open
`example/agentic-phage/agents.md` as context (or work in that directory), then
invoke `/samovar`. The profile supplies accessions, reference memberships,
resources, explicit `random_forest` and mass-preserving regeneration; installed
defaults are approved for remaining settings. The agent derives commands from
the installed stage skills and actual CLI, without copying `pipeline.sh`.
Bundled skills and rules are English. Reuse the existing SAMOVAR stage skills,
registered tools, public bins and applicable installed hooks rather than writing
a private runner or replacement pipeline. No lifecycle hook is enabled by this
bundle. Keep discovery/help commands in an owned run working directory: even
`samovar multiqc --help` can stage files there.

`N_reads` alone is not a hard cap with `rescale_abundance=false`: pooled tables
retain their mass. Current `concat_weighted` also ignores
`rescale_abundance=true`, so do not promise fixed depth with that combination.
Other methods may support rescaling through prepare's public `--input_config`
YAML; verify their actual regenerated FASTQs. Default generation can distribute
the supplied genome pool across samples; it does not promise every taxon in
every sample.

Validation includes independent subagents receiving human Toy/phage requests
and an installed bundle without the existing example scripts. Toy and both
phage-community smoke runs completed real ISS generation, Kraken2/Kaiju
annotation, model training, scoring and MultiQC; ordinary resume preserved
biological/model outputs. Missing phage references were built through SAMOVAR.
The trial exposed unsupported exact regeneration depth with concat_weighted,
which is now disclosed rather than counted as a scientific pass. A stopped
profile trial also caught ambiguous wording about an ensemble; the profile now
names random_forest explicitly. These are real agent-driven CLI checks, not
proof for every model, simulator or native IDE UI. Installer tests remain
separate evidence. See `Agents/README.md` for scope and limitations.
`Agents/skill-and-hook-testing/` is Git-ignored local working data.

SAMOVAR 0.14.3 fixes the ISS abundance sample-label mismatch (#886): literal
`N_<sample>` identities now agree with Snakemake targets. The generate skill
explains validation and retains a warning for older installations. Do not
silently rename samples; see [generation](Metagenome-(re‐)generation).

Since SAMOVAR **0.13.2**, `sort_reads` publishes a closed sorted FASTQ atomically
inside the run, replacing its symlink or hardlink directory entry without
rewriting the external source (#887 fixed). This covers paired/single-end and
plain/gzip reads, including read-only source files and shared inputs. Staging
uses the run directory's `.tmp` and is cleaned after success or failure; writable
space is required inside the run. Validation errors leave the previous files
intact. Publication is per file, not a transaction spanning both mates.
Older installations can write through input symlinks: arrange an owned working
copy there if originals must remain unchanged. First sorting changes the owned
run files' order/mtime; completed checkpoint resume skips that stage.

### Update an existing checkout

```bash
samovar update                 # git pull of the installed branch, then ./install.sh full ask
samovar update --auto          # pull, then refresh tools already in the config; no prompts
samovar update --branch main
```

The conda env from `environment.yml` is created only when it is missing.

Required programs (must be present after `./install.sh`):

| Program | Role in SAMOVAR |
|---------|-----------------|
| **python** | Pipeline runtime (`python_path`) |
| **iss** | Default `samovar generate` (InSilicoSeq) |
| **snakemake** | Annotator Snakefiles |
| **C++ combiner** | Merge annotator reports (`make -C src/cpp`) |
| **cnsplots / altair** | Pipeline plots |

The plain core install does not require external annotators. `./install.sh full` installs Kraken2 and Kaiju, including their database-building helpers, in separate conda environments and registers absolute executable paths in the main config. Installation failure for either annotator stops `full` with an error.

`./install.sh ask` prompts for these two tools: import an existing binary/conda environment or choose installation into a managed sidecar. The installation choice uses the same mechanism as `full` and the individual commands `./install.sh Kraken2` / `./install.sh Kaiju`. `full ask` includes these prompts along with the optional tools. No classifier environment is added to the shared runtime PATH. Reference databases remain a separate setup step.

---

## Optional extras

Install extras **after** the core package (they import `samovar`). You can stack names:

```bash
./install.sh OPAL MultiQC CAMISIM NanoSim ART
# or with the core install:
SAMOVAR_INSTALL_CAMISIM=1 SAMOVAR_INSTALL_NANOSIM=1 ./install.sh
```

Fragile simulators (**NanoSim**, **ART**) go into **separate conda prefixes** under `~/.cache/samovar/envs/` so they never pin scikit-learn 0.23 into the SAMOVAR env. Point SAMOVAR at them with `tool_envs` / `*_path` in `config.json` (see below).

---

### OPAL (CAMI HTML profiles)

**In SAMOVAR:** pipeline plots always include OPAL-*style* metrics in Python. If `opal.py` is installed, `exec` also writes CAMI `.profile` files and the official OPAL HTML under `<plots>/opal/`. Disable a run with `SAMOVAR_OPAL=0`.

**Install**

```bash
./install.sh OPAL
# or SAMOVAR_INSTALL_OPAL=1 ./install.sh
```

Uses `pip install cami-opal --no-deps` so OPAL’s old numpy pins do not fight the SAMOVAR env.

**Check**

```bash
samovar tools --status    # line OPAL
python -c "from samovar.opal import opal_executable; print(opal_executable())"
```

**Config** (`~/.config/samovar/config.json`):

```json
"opal_path": "/path/to/opal.py",
"tools": { "opal.py": "/path/to/opal.py" }
```

---

### MultiQC (HTML report)

**In SAMOVAR:** `samovar prepare` turns the end-of-run MultiQC report **on by default when MultiQC is installed**. Native heatmaps/scatters/bars use MultiQC’s plot picker and `--export`. Disable with `--no-multiqc` or `SAMOVAR_MULTIQC=0`.

**Install**

```bash
./install.sh MultiQC
```

**Check**

```bash
samovar tools --status
multiqc --version
```

**Config**

```json
"multiqc_path": "/path/to/multiqc",
"tools": { "multiqc": "/path/to/multiqc" }
```

---

### CAMISIM (optional generate backend)

**In SAMOVAR:** `samovar generate --simulator camisim` writes `.generate/configs/camisim.yaml`. Modes:

| Mode | What happens |
|------|----------------|
| `table` | Community design, then ISS (no Nextflow) |
| `illumina` | CAMISIM + ART |
| `ont` | CAMISIM + NanoSim |
| `wgsim` | CAMISIM + wgsim |
| `hybrid` | Same community, mixed technologies; annotation tables get `read_type` |

**Install**

```bash
./install.sh CAMISIM
```

Clones https://github.com/CAMI-challenge/CAMISIM into `~/.cache/samovar/CAMISIM` and sets `camisim_path`. Needs **Nextflow** for read modes (not for `table`).

**Check**

```bash
samovar tools --status
ls "$(python -c 'from samovar.camisim import discover_camisim; print(discover_camisim())')/main.nf"
nextflow -version
```

**Config**

```json
"camisim_path": "/home/you/.cache/samovar/CAMISIM",
"nextflow_path": "/usr/bin/nextflow",
"tools": { "camisim": "/home/you/.cache/samovar/CAMISIM", "nextflow": "/usr/bin/nextflow" }
```

CAMISIM read modes require **Nextflow >=25.04.2**. Older releases use `conda create --mkdir`, which conda removed in 25.3 (including conda 26). [Nextflow 25.04.2 removed that option](https://github.com/nextflow-io/nextflow/releases/tag/v25.04.2).

```bash
./install.sh nextflow
```

This installs or upgrades Nextflow with the constraint `nextflow>=25.04.2`, checks the resulting version, and records its executable in the main SAMOVAR config (`tools.nextflow`). `full` and the installation choice in `full ask` use the same installer. A compatible version is reused. If `NXF_VER` pins an old release or an older launcher still precedes the installed binary on `PATH`, installation reports failure; correct that override and rerun the command. In offline mode, a compatible installation must already be available.

---

### NanoSim (ONT; sidecar env)

**In SAMOVAR:** CAMISIM `--camisim-mode ont` and `hybrid`. NanoSim 3.x wants **Python 3.10** and **scikit-learn 0.23**. Installing it into the SAMOVAR env will break plots/ML.

**Install (recommended)**

```bash
./install.sh NanoSim
# prefix: ~/.cache/samovar/envs/nanosim
```

Requires conda/mamba (`SAMOVAR_CONDA` if it is not on `PATH`).

**Install yourself**

```bash
conda create -p ~/.cache/samovar/envs/nanosim -c conda-forge -c bioconda \
  python=3.10 nanosim=3.2
```

**Check**

```bash
samovar tools --status
~/.cache/samovar/envs/nanosim/bin/simulator.py -h
```

**Config** (written by `./install.sh NanoSim`)

```json
"nanosim_path": "/home/you/.cache/samovar/envs/nanosim/bin/simulator.py",
"tools": { "simulator.py": "/home/you/.cache/samovar/envs/nanosim/bin/simulator.py" },
"tool_envs": { "nanosim": "/home/you/.cache/samovar/envs/nanosim" }
```

CAMISIM Nextflow then uses that prefix instead of building a second conda env for NanoSim processes.

---

### ART (Illumina; sidecar env)

**In SAMOVAR:** CAMISIM `--camisim-mode illumina` and `hybrid`. Nextflow can also create ART on first run (`bioconda::art`). A sidecar env is faster and survives a clean Nextflow work dir.

**Install**

```bash
./install.sh ART
```

**Install yourself**

```bash
conda create -p ~/.cache/samovar/envs/art -c bioconda -c conda-forge art samtools
```

**Check**

```bash
samovar tools --status
art_illumina -h    # after the env bin dir is on PATH, or call the absolute path
```

**Config**

```json
"art_path": "/home/you/.cache/samovar/envs/art/bin/art_illumina",
"tool_envs": { "art": "/home/you/.cache/samovar/envs/art" }
```

---

### wgsim

**In SAMOVAR:** CAMISIM `--camisim-mode wgsim`. Often already on PATH with samtools. CAMISIM Nextflow can install it via conda.

**Install yourself:** `conda install -c bioconda wgsim`

**Config:** `"wgsim_path": "/usr/bin/wgsim"` and/or `"tool_envs": { "wgsim": "/opt/conda/envs/wgsim" }`

---

### R package (`samovaR`)

**In SAMOVAR:** optional annotation regenerator from GitHub branch [`r-package`](https://github.com/ctlab/samovar/tree/r-package). Not needed for the Python ensemble.

**Install**

```bash
./install.sh R-package
```

The conda environment in `environment.yml` includes R and the required binary dependencies of samovaR and SparseDOSSA2, including XML and MPFR support. `install.sh` installs the two packages from their upstream sources; suggested testing and vignette packages are not required. The annotation regenerator does not require the `tidyverse` metapackage.

For an existing conda environment created before these dependencies were added:

```bash
conda activate samovar
conda env update -f environment.yml
./install.sh R-package SparseDOSSA2
```

`./install.sh full` runs these same R installation steps and stops if either package cannot be loaded. Re-running `./install.sh R-package` also refreshes the installed annotation-regeneration script. Outside conda, provide R and the packages' required dependencies yourself, including native development libraries when building those dependencies from source.

**Config:** `"r_path"`, `"annotation_regenerate_r"` (script copied to `~/.config/samovar/annotation_regenerate.R`).

---

### Annotators (Kraken2, Kaiju, MetaPhlAn, Centrifuge, …)

**In SAMOVAR:** ensemble members at `samovar prepare`. Each can live in **its own conda env**.

```json
{
  "tools": { "kaiju": "/opt/conda/envs/kaiju/bin/kaiju" },
  "tool_envs": { "kaiju": "/opt/conda/envs/kaiju", "kraken2": "/opt/conda/envs/kraken2" }
}
```

SAMOVAR resolves each executable from the main install config (`tools.<name>.exec.path` or `tool_envs.<name>`). Generated scripts do not prepend classifier environments to the shared `PATH`. In particular, putting a Kraken2/Kaiju environment first in `PATH` does not replace the SAMOVAR interpreter: the launcher and generated pipelines use `compilers.python`, and Snakemake uses the configured tool entry. A missing configured Python is an installation error; run `./install.sh` to repair it.

Register extra executables with `samovar tools import --name NAME --exec-path "/path with spaces/bin/NAME"` or `./install.sh ask`, rather than relying on `SAMOVAR_PATH`. Existing env files can still be sourced, but generated scripts restore the caller’s `PATH` before choosing the configured runtime. Regenerate old `generate.sh` / `.log/samovar.sh` scripts with `samovar generate` / `prepare` to obtain this behavior.

Example (Kaiju only):

```bash
conda create -n kaiju -c bioconda kaiju
# then set tool_envs.kaiju to that env prefix
```

`./install.sh` **keeps** existing `path` / `tools` / `tool_envs`.

---

## Config cheat sheet

File: `~/.config/samovar/config.json` (copied to `build/config.json` on install).

| Key | Meaning |
|-----|---------|
| `compilers.python` | Interpreter for the launcher and generated scripts (`python_path` is accepted in legacy configs) |
| `iss_path` | InSilicoSeq CLI |
| `opal_path` / `multiqc_path` | Optional report tools |
| `camisim_path` / `nextflow_path` | CAMISIM checkout and Nextflow |
| `nanosim_path` / `art_path` / `wgsim_path` | Simulator binaries |
| `tools.<name>` | Absolute executable for an annotator or helper (`name:version` objects) |
| `databases.<tool>.<name>` | Annotator index (`path`, `flags`, `lazy-download`, `url`, `version`); import with `samovar tools import --type database` |
| `tool_envs.<name>` | Conda/module **prefix**; `<prefix>/bin` is used |
| `path` | Legacy install metadata; register executable paths under `tools` instead of depending on runtime PATH injection |
| `genomes` / `genome_dirs` | NCBI cache and extra assembly libraries |
| `genomes.taxdump` | NCBI `nodes.dmp` / `names.dmp` (env `SAMOVAR_TAXDUMP`; fallback `databases.taxdump.ncbi`) |

After editing config, re-run `samovar generate` / `prepare` / `exec` so scripts pick up new paths.

---

## Co-installed vs optional (summary)

| Tool | With core `./install.sh` | Optional command |
|------|--------------------------|------------------|
| Python, ISS, snakemake, C++ combiner, cnsplots | yes | — |
| OPAL | no | `./install.sh OPAL` |
| MultiQC | no | `./install.sh MultiQC` |
| CAMISIM (git clone) | no | `./install.sh CAMISIM` |
| Nextflow | no | conda / nextflow.io; set `nextflow_path` |
| NanoSim | no | `./install.sh NanoSim` (sidecar env) |
| ART | no | `./install.sh ART` (sidecar env) |
| wgsim / samtools | no | bioconda, or ART sidecar |
| R / samovaR | no | `./install.sh R-package` |
| Kraken2, Kaiju | with `full`; import/install via `ask` | `./install.sh Kraken2` / `./install.sh Kaiju` |
| Phanta | with `full`; import/install via `full ask` | `./install.sh Phanta` (native source, reference DB separate) |
| Bracken | with `full`; import/install via `full ask` | `./install.sh Bracken` (uses configured Kraken2) |
| mOTUs3 | with `full`; import/install via `full ask` | `./install.sh mOTUs3` (version 3.1.0, marker DB separate) |
| KMCP | with `full`; import/install via `full ask` | `./install.sh KMCP` (native annotator and index builder) |
| Sylph | with `full`; import/install via `full ask` | `./install.sh Sylph` (profiler/sketch sidecar) |
| MetaPhlAn, other annotators | no | import through `full ask` |

### Sylph (sample-level profiler)

`./install.sh Sylph` installs the native executable in a managed sidecar and registers it as `profiler`; `full` includes it and `full ask` offers it. Build a genome sketch with `samovar build --type sylph`; reference data is a separate step. See [Sample profiles](Sample-profiles#sylph-profiling-and-genome-sketch-databases-01412).

### Bracken (Kraken2 sample-level profiler)

`./install.sh Bracken` installs or reuses Bracken as a `profiler`, with a distribution builder and helper discovery; `full` includes it, `full ask` offers it. Kraken2 is a separate dependency checked during prepare. Build a combined index with `samovar build --type bracken`, or import an existing Kraken2 index with matching Bracken distributions. See [Sample profiles](Sample-profiles#kraken2--bracken-sample-profiles-01413).

### KMCP (native read annotator)

`./install.sh KMCP` installs KMCP >=0.9.5 in a managed conda sidecar and registers its configured executable as an `annotator`. `full` includes it; `full ask` supports importing or installing it through the existing selector. The reference bundle is a separate build: `samovar build --type kmcp`. See [KMCP annotation and database layout](Built-in-annotators#kmcp-per-read-annotation-01414).

### mOTUs3 (sample-level profiler)

`./install.sh mOTUs3` installs pinned mOTUs 3.1.0 with BWA/samtools and registers its executable as `profiler`; `full` includes it and `full ask` offers it. Download/register the official marker database separately. See [mOTUs3 profiles, database layout and import contract](Sample-profiles#motus3-independent-profiles-01415).


### Phanta (sample-level profiler)

`./install.sh Phanta` installs native source revision `ecbfcf9fbf874072ec6069913291991cbec6bab3`, verified by SHA256, and registers `run_phanta.py` as a `profiler`. `full` includes it and `full ask` offers it. Kraken2 and Bracken dependencies use the existing installer. If the configured Kraken2 cannot generate `--report-minimizer-data`, a compatible helper is installed in the managed Phanta sidecar and registered as `phanta-kraken2`; the general Kraken2 registration is preserved. Python and Snakemake remain the configured SAMOVAR runtime.

The reference database is separate and is not downloaded automatically by this option. See [Phanta profiles and required database files](Sample-profiles#phanta-species-profiles). Source archives are checksum-verified before publication; unavailable offline sources produce an explicit error.
