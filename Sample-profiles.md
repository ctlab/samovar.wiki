# Independent sample profiles

Introduced in SAMOVAR 0.14.1 (development branch `0.14+`).

The `profiler` stage contract accepts FASTQ (`-i`, optional `-I`), registered database (`-d`), threads (`-t`) and output (`-o`). It writes a `taxid` × `N_<sample>` CSV plus `<output>.profile.json`. It never fabricates read assignments. The native MetaPhlAn and Sylph adapters translate this contract to the installed MetaPhlAn CLI. Existing per-read MetaPhlAn registrations stay unchanged.

Register and validate a profiler through the existing import path:

```bash
samovar tools import --name mpa_profile --exec-path /path/to/metaphlan --type profiler --db-path /path/to/marker-db --pytest
samovar prepare --input_dir reads --output_dir RUN --custom-test 'mpa_profile /path/to/marker-db'
samovar exec --directory RUN
```

Alternatively declare the selection explicitly in `--input_config` YAML:

```yaml
annotators:
  - run_name: mpa_ref
    type: metaphlan
    cmd: metaphlan
    db_path: /path/to/marker-db
    output_level: profile
profile_corrector: profile_ratio
```

`Annotation` can contain both its existing per-read DataFrame and independent `abundance_tables` with `profile_metadata`. The common abundance input merges both channels while preserving profile/tool/database/sample identity. Profile-only runs skip per-read combining and ML classification. Stages still use the normal prepare/exec checkpoints.

## Small MetaPhlAn databases

Build test indexes using the public builder, just as for Kraken2, Centrifuge and Kaiju:

```yaml
# markers.yaml
marker_fasta: /path/to/official-marker-subset.fna.bz2
marker_metadata: /path/to/matching-native-metadata.pkl
```

```bash
samovar build --type metaphlan --config_path markers.yaml --db_path marker-db --index toy --threads 2
```

The marker FASTA and compressed native `.pkl` must be a trusted, matched pair from MetaPhlAn. The builder verifies marker IDs, lengths and completeness, resolves `bowtie2-build` through the install config, builds a large-format index (`.bt2l`, required by MetaPhlAn's completeness check), and records source checksums in `metaphlan.manifest.json`. `--index toy` registers the DB in the usual database catalog. The native index prefix comes from the metadata filename; when several prefixes coexist, pin `--index` in native flags. The adapter pins a sole prefix automatically instead of selecting/downloading `latest`.

Whole-genome FASTA or arbitrary Prodigal genes are not a valid replacement for MetaPhlAn marker metadata. A full public DB is unnecessary for small tests when a valid marker subset is available.

## Imported profiles and gold standard

One loader reads canonical abundance CSV/TSV, CAMI `.profile`, and native MetaPhlAn output. Native MetaPhlAn selects one rank (species by default), keeps the original raw output, and preserves unresolved SGB identifiers as `unmapped:<native lineage>` rather than inventing NCBI taxids. Quantitative operations requiring an unresolved taxonomy/reference fail explicitly.

```yaml
profile_inputs:
  external_profile:
    path: /absolute/path/abundance.csv
    kind: abundance
    unit: percent
    basis: organisms
    taxonomy: ncbi
    rank: species
    normalization: classified
profile_truth:
  path: /absolute/path/presence.csv
  kind: presence
  unit: binary
  basis: presence
  taxonomy: ncbi
  rank: species
  normalization: classified
profile_corrector: none
```

Use `--endpoint viz_initial` for a benchmark-only imported-profile run. Full regeneration requires a profiler that can annotate regenerated reads under the same identity. Supplying profiles does not supply reads to configured per-read tools.

Metadata distinguishes `counts`, `fraction`, `percent`, and `binary`; abundance basis is `reads` or `organisms`. Fractions and percentages are converted to a common scale. `normalization: all` retains unassigned mass; `classified` describes the classified composition. Quantitative comparison requires compatible taxonomy, rank, basis and normalization. Presence input is not a quantitative regeneration community.

The canonical CSV has `taxid,N_sample` columns even when empty. `.profiles.json` stores identities and metadata beside exported profile directories. A single CSV/TSV export has a `.profile.json` sidecar; typed CAMI exports preserve identity, basis and other metadata in the same sidecar convention. `samovar convert --from metaphlan --to abundance` reads native profiles; native MetaPhlAn is input-only.

Three ground-truth inputs are equal. Genome-based per-read taxids in FASTQ or FASTA headers (`taxid:` or `kraken:taxid|`) are the default and preferred source. They fill the per-read `true` column and are counted into a sample profile (`ground_truth` = `reads`).

`--initial-ground-truth-table` is an explicit seq→taxid table. When it is set, initial combine takes `true` from that table. A row matches the read id exactly, after removing a trailing `/1` or `/2`, or as a prefix of at least four characters. With FASTQ, the same table is also scored as a sample profile (`ground_truth` = `per-read-table`). Header taxids stay a separate profile source. They do not fill unmatched reads, and the table does not replace them. A sample whose reads do not match the table has an all-zero abundance column, so its L1 and Bray–Curtis stay undefined (`empty abundance has no quantitative composition`). If no read id matches, scoring stops and names the table and the read folder. Without FASTQ and without a per-read combine, prepare rejects the table and names its path. A missing file is an error in every run.

`profile_truth` is the sample-level abundance or presence gold. It scores profiles of read annotators and supplied profilers. It does not create per-read labels and does not replace `reads` or `per-read-table`. `kind: presence` reports presence metrics only; L1 and Bray–Curtis stay undefined. Several sources produce separate rows in `profile_quality_scores.csv` and the MultiQC table, named by `ground_truth` (`reads`, `per-read-table`, or `profile_truth`). Removing one source does not substitute another. Missing GT is not interpreted as an empty community.

Benchmark-only imported profiles do not need reads, annotators, or databases. `input_dir` belongs inside the YAML when it is used; `--input_config` and `--input_dir` cannot be combined. Use `--endpoint viz_initial`.

```bash
printf 'taxid,N_A,N_B\n562,60,40\n4932,40,60\n' > pred.csv
printf 'taxid,N_A,N_B\n562,1,1\n4932,1,0\n' > truth.csv
cat > cfg.yaml <<EOF
profile_inputs:
  external_profile:
    path: $PWD/pred.csv
    kind: abundance
    unit: percent
    basis: organisms
    taxonomy: ncbi
    rank: species
    normalization: classified
profile_truth:
  path: $PWD/truth.csv
  kind: presence
  unit: binary
  basis: presence
  taxonomy: ncbi
  rank: species
  normalization: classified
profile_corrector: none
EOF
samovar prepare --input_config cfg.yaml --output_dir "$PWD/out" --endpoint viz_initial --cores 1
samovar exec --output_dir "$PWD/out"
```

`prepare` and `exec` exit 0. Scores are `out/initial_annotations_plots/profile_quality_scores.csv`, with `ground_truth` `profile_truth`. Sample A has F1 1.0 (both taxa present in the prediction and the gold). Sample B has F1 0.667 (taxid 562 present, 4932 predicted but absent from the gold). `l1_norm` and `bray_curtis` are empty; the reason is `presence gold standard; quantitative metrics not defined`. Profiles are under `out/initial_profiles/`. `viz_initial` is the finished checkpoint.



## Kraken2 + Bracken sample profiles (0.14.13)

`./install.sh Bracken` installs or reuses native Bracken, records it as `profiler` and discovers its helper programs from the same installation. `full` includes Bracken, and `full ask` offers it. Kraken2 remains a separately configured dependency. Runtime uses the configured Kraken2 and SAMOVAR Python to execute the native Bracken estimator, avoiding the shell wrapper's PATH Python and unquoted paths.

Build a combined index from source genomes:

```yaml
# bracken.yaml
input_dir:
  - /path/to/nucleotide-genomes
read_lengths: [126, 150]
kmer_len: 35
```

```bash
samovar build --type bracken --config_path bracken.yaml \
  --db_path /path/to/databases/bracken/local --index local --threads 2
samovar tools import --name bracken --type profiler --exec-path /path/to/bracken \
  --db-path /path/to/databases/bracken/local --pytest
samovar prepare --input_dir reads --output_dir RUN \
  --bracken-test 'bracken local -r 126 -t 10'
samovar exec --directory RUN
```

The builder reuses Kraken2 genome discovery and indexing, retaining `library/`, `taxonomy/` and `seqid2taxid.map` for Bracken. Ordinary Kraken2 builds retain their previous cleanup behavior. A new combined index uses Kraken2 k=35; another k requires a matching existing index. Omitting `input_dir` prepares distributions on an existing index at `--db_path`; its original library/maps must still exist. A cleaned index cannot recreate the source library by itself. Existing indexes with valid `database<L>mers.kmer_distrib` files can be used directly, without rebuilding or requiring library files during profiling.

Read lengths default to `[100]`; each must be at least k. Native classification, `kmer2read_distr` and `generate_kmer_distribution.py` produce the distributions. Temporary joined FASTA/native intermediates stay in the DB's `.tmp/` and are removed after building; distributions are published only after successful generation. `bracken.manifest.json` records k and the requested lengths. Register an existing combined DB under `bracken` with the ordinary database import; no large public DB download is required.

An explicit prepare selection is equivalent:

```yaml
annotators:
  - run_name: kb_ref
    type: bracken
    cmd: bracken
    db_path: /path/to/databases/bracken/local
    output_level: profile
    extra: '-r 126 -t 10 -l S'
profile_corrector: profile_ratio
```

`-r` selects a prebuilt read-length distribution. A sole distribution is selected automatically; with multiple files the default is 100, otherwise explicitly supply `-r`. Missing distributions fail clearly. This version supports species (`-l S`). Native `-t` is the minimum Kraken-assigned count threshold (default 10), **not threads**; SAMOVAR threads are passed to Kraken2 separately. `-t 0` is useful for small fixtures, not an accuracy recommendation.

Kraken2 report/read output and `<profile>.bracken.tsv` are retained. The shared loader reads `taxonomy_id` and `new_est_reads`, preserving canonical sample/tool/database identity and declaring NCBI species **read counts**, classified normalization. It does not use rounded `fraction_total_reads` as organism abundance. Per-read assignments are not inferred from the Bracken profile. Unknown/unclassified mass is not asserted to be zero; raw Kraken2 counts remain available for inspection.

Genuinely empty or unmapped samples and samples with no species meeting the threshold produce an explicit empty profile. Native estimator failures, malformed reports and missing DB files remain errors. Existing regeneration, `profile_ratio`/`profile_joint`, quantitative/presence benchmarking and MultiQC consume this same typed contract. Mixed runs may also retain a separately named per-read Kraken2 annotator.

Native semantics and database requirements follow the [Bracken manual](https://ccb.jhu.edu/software/bracken/index.shtml?t=manual). Cite [Lu et al., 2017](https://doi.org/10.7717/peerj-cs.104) and Kraken2; both are included in SAMOVAR's citation registry.

## Sylph profiling and genome sketch databases (0.14.12)

Install the native profiler/sketch builder with `./install.sh Sylph`. It uses a managed conda sidecar and records `tools.sylph` in the main config. `./install.sh full` includes it; `./install.sh full ask` offers import or installation. No reference database is downloaded by installation.

Build a database from nucleotide genomes through the same genome discovery/taxid resolver used by other builders:

```yaml
# sylph-genomes.yaml
input_dir:
  - /path/to/genomes
compression: 100
```

```bash
samovar build --type sylph --config_path sylph-genomes.yaml \
  --db_path /path/to/databases/sylph/local --index local --threads 2
samovar tools import --name sylph --type profiler --exec-path /path/to/sylph \
  --db-path /path/to/databases/sylph/local --pytest
samovar prepare --input_dir reads --output_dir RUN --sylph-test 'sylph local'
samovar exec --directory RUN
```

`--index` registers the database in `databases.sylph`. Genome filenames/catalog entries must resolve to positive NCBI taxids; unresolved assemblies fail clearly. Proteomes are not sketched. The builder writes `genomes.syldb`, `genomes.syldb.taxonomy.tsv` (`Genome_file`, `taxid`), and `sylph.manifest.json` with source paths, taxids and compression. It sketches whole genome FASTAs, not individual contigs. The adapter inherits the recorded compression for read sketching unless native `-c` is explicitly supplied. The default builder compression is 200.

An equivalent explicit prepare selection is:

```yaml
annotators:
  - run_name: sylph_ref
    type: sylph
    cmd: sylph
    db_path: /path/to/databases/sylph/local
    output_level: profile
profile_corrector: profile_ratio
```

Native `sylph profile` accepts SE and PE FASTQ; configured threads are forwarded with `-t`. It retains the original TSV as `<output>.raw`. The common profile loader aggregates genomes by their explicit taxid and preserves the canonical sample identity. `Taxonomic_abundance` becomes percent, organism basis, original taxid rank and classified normalization; it is not a read-count table. Quantitative stages project these genome IDs (which may be strain IDs) to species through the existing taxonomy code. Regeneration applies the existing reference-length conversion, and correction, benchmark and MultiQC consume the existing typed profile contract. An empty/no-hit profile remains an explicit empty sample. Native execution failures and missing taxonomy mappings remain errors.

Sylph output does not contain NCBI taxids. A database supplied outside this builder needs an exact `<index>.taxonomy.tsv` mapping of its native `Genome_file` values to NCBI taxids. A directory must contain exactly one `.syldb`/`.syl2db`, or supply the selected index file. Official GTDB databases and sylph-tax lineage labels alone do not establish that NCBI mapping: SAMOVAR never invents IDs or silently treats GTDB names as NCBI taxonomy. Provide a verified mapping for quantitative NCBI regeneration/benchmarking.

See the [Sylph cookbook](https://sylph-docs.github.io/sylph-cookbook/), [output semantics](https://sylph-docs.github.io/Output-format/) and [sylph-tax reference](https://sylph-docs.github.io/sylph-tax-commands/). The bundled citation is Shaw & Yu, DOI [10.1038/s41587-024-02412-y](https://doi.org/10.1038/s41587-024-02412-y).

## Regeneration and correction

Organism abundance becomes read abundance using weights proportional to abundance × selected reference length. The inverse divides by length. This is an approximation tied to selected references, recorded in `initial_abundance/.profile_conversion.json`; selected reference paths, lengths and file identity are recorded in `genomes/.profile_references.json` and reused during regeneration. Changed selected reference files require rebuilding dependent profiles. Unknown unassigned genome lengths prevent basis conversion instead of silently redistributing that mass.

If you do not set `profile_references`, prepare fills it from the FASTA files `generate` already selected, including `host_genome`. The file name is the taxid (`9606.fna`). A map you pass in `--input_config` is kept. The run `genomes/` directory can stay empty; lengths are read from those original files. Two FASTA files for one taxid are not chosen for you.

The existing table and read generation stages consume compiled read counts. At the native CAMISIM boundary these are converted back to organism weights because CAMISIM already applies genome length; its ISS/table mode keeps read weights.

`profile_ratio` uses the existing `export(annotation, dest, config)` interface. On regenerated samples it estimates, for each tool and taxon, sum(true fraction) / sum(predicted fraction). It applies the saved independent factors to initial profiles, preserves observed assigned mass, and saves `reprofiled_profiles/profile_ratio.json`. Confirmed false positives receive zero; unseen taxa retain factor one; a missing predicted taxon is not invented. Model application checks profile/database/units semantics. Initial truth is used only for independent evaluation. `profile_corrector: none` copies original profiles.

### Joint correction (0.14.2)

Set `profile_corrector: profile_joint` in prepare YAML to combine at least two independent profiles through the same `export(annotation, dest, config)` interface. The default remains `profile_ratio`. This is a linear baseline: for each taxon, nonnegative least squares jointly fits weights across profilers against regenerated quantitative GT. There is no intercept or per-read classifier, and a taxon absent from all input profiles cannot be invented. At least two regenerated samples are required; a held-out benchmark is needed to assess generalization. Correlated/identical profilers can have nonunique weights; these coefficients are not confidence estimates.

```yaml
profile_corrector: profile_joint
```

It writes one `profile_joint` table into `reprofiled_profiles/`, with source-profile metadata, plus `profile_joint.json`. The versioned JSON records the profiler identities and database paths, taxonomy/rank/abundance semantics, ordered `(profiler, taxon)` features, nonnegative coefficients, regenerated training sample IDs, taxa with truth but no training prediction, and application policies. The input may also carry per-read annotation; only the explicitly typed independent profiles enter this model.

- All sources must use compatible taxonomy, rank, abundance basis and normalization. Counts, fractions and percentages use the common fraction helper. Existing GT/reference-length conversions are reused before fitting.
- Input profiles must share sample identities; training GT must match those samples. Train and prediction sample IDs may differ. Row, profiler and sample-column ordering cannot change feature meaning.
- Missing taxon rows mean zero. Taxa with no training signal use the mean observed fraction across profilers before final normalization. Confirmed false positives get zero weights. When corrected mass is nonzero, the result retains the mean observed assigned mass across sources, preserving unknown mass in all-normalized inputs. Empty or entirely rejected predictions stay empty.
- Missing/extra profiler identities or changed database paths, taxonomy, abundance basis or incompatible rank/normalization fail explicitly and require retraining. Equivalent fraction/percent/count units are accepted. `profile_ratio` models and unknown joint-model versions/schemas/policies cannot be loaded as joint models.
- Fitting uses only regenerated `reference_truth`; initial `profile_truth` affects the independent benchmark, never training. Saved application needs only the initial typed profiles and `config["profile_model"]`, without regenerated GT or refitting. Normal pipeline resume skips completed correction checkpoints and preserves the model.

This correction does not turn a profile back into per-read bins.

## Benchmark and resume

Each visualization stage writes `profile_quality_scores.csv` and a MultiQC table under `<stage>_annotations_plots/`. Quantitative GT provides L1 and Bray–Curtis plus presence metrics. Presence GT is a complete taxon list: omitted taxa are absent and predicted abundance > 0 means present. Only TP/FP/FN, precision, recall, F1 and Jaccard are defined; no TN-dependent or abundance metrics are inferred. Empty presence GT is valid. Undefined ratios remain NaN with a reason and explicit counts.

`viz.opal` additionally routes quantitative profiles through the existing CAMI/OPAL path when the optional program is available. Presence GT does not enter quantitative OPAL. Per-read scores require real read assignments. Resume loads profile manifests and model metadata through the normal checkpoints.

## MultiQC profile input contract (0.14.4)

`samovar multiqc --output_dir RUN` now publishes full report inputs in `RUN/multiqc_samovar/profiles/{initial,regenerated,reprofiled}/`. Each folder uses the existing version-1 `.profiles.json` and `taxid` × `N_<sample>` CSV representation. Read it with `samovar.profiles.read_profiles`; the numeric tables retain their declared units, abundance basis, taxonomy, rank, normalization and unresolved/unclassified values. No gold standard, reference download, top-N filtering, rank conversion or pooling is needed to publish these inputs. Different semantics remain separate profiles.

The consumer is `samovar.profiles.report_profiles(annotation, dest, stage, config=None, *, annotators="all")`, called by the existing MultiQC stage bundler. It accepts a mixed `Annotation`: independent profiles and abundance aggregated from final per-read annotations. Binner report identities retain the complete taxID source-column name, avoiding collisions between different outputs/runs. Their metadata describes read counts at original taxid rank with all-read normalization. Profiler metadata, including correction method/source identities and joint-model source profiles, is retained. Tool/run/database metadata is enriched from the saved stage config where identifiable; absent metadata remains unspecified rather than inferred from a filename.

MultiQC displays **Raw / Regenerated / Reprofiled → Profile inventory**: one row per profile and sample, with declared units/basis/rank, total numeric mass, unassigned/unresolved fractions where known, and an available/empty/all-unclassified status. Metadata `unassigned_by_sample` is a fraction regardless of table units; a taxid=0 row supplies the same quantity and conflicting values are errors. An absent unassigned value is unknown, not zero. Native `unmapped:<lineage>` values remain unresolved taxa, never fabricated NCBI IDs.

Only final `{stage}_profiles` and `{stage}_annotations` artifacts are required, including combined annotation tables after ingestion. Report rebuilding recreates the staged profile copy from those sources; it does not annotate reads, simulate communities or retrain models. The existing profiler import `--pytest` validates this report boundary for both the shipped constant-profile baseline and native MetaPhlAn. No separate report-tool type or tool-specific HTML generator is required.

The inventory describes report inputs. The following sections describe compositions, diversity and report controls.

## Rebuilding and selecting MultiQC sections

`samovar multiqc --output_dir RUN` rebuilds the maximum available report from final artifacts, without annotation, regeneration, model fitting or database downloads. Staging is recreated so disabled sections cannot leave an old graph. A technical MultiQC failure returns a nonzero status; unavailable data is described separately in Report status.

A `samovar prepare --input_config` YAML may contain this block; it is validated and saved in `RUN/.hydra/config.yaml` for automatic and later report builds:

```yaml
multiqc:
  sections: all
  include: []
  exclude: []
  stages: all
  annotators: all
concordance: mantel
```

Sections: `qc`, `benchmark`, `correction`, `mag`, `profiles`, `composition`, `alpha`, `beta`, `feature_importance`, `table_scores`. Stages: `initial`, `regenerated`, `reprofiled`. Annotator tokens select matching profile/run/tool/database labels. Selection is applied before profile comparisons; grouped PCoA is recomputed from selected profiles, rather than hiding points from a previously computed space. QC sources, correction artifacts and conclusions also follow stage selection.

```bash
samovar multiqc --output_dir RUN --sections composition,alpha,beta --stages initial,reprofiled
samovar multiqc --output_dir RUN --sections beta --annotators mpa_ref
samovar multiqc --output_dir RUN --exclude beta -- --export
```

For each settings field, precedence is CLI, then `--config FILE`, then the saved run block, then defaults. `--config` accepts a report block or a YAML containing `multiqc`. `include` adds sections and `exclude` removes them after resolving those fields; exclusions win over inclusions. Native MultiQC arguments must follow `--`. Run options records the effective selection.

## Composition and diversity

Raw, Regenerated and Reprofiled report sections show compositions per profiler and sample, including corrected profile_ratio/profile_joint outputs and read-derived binning abundance. Bars use percent; full fraction CSVs and tables are in `multiqc_samovar/composition/<stage>/`. The top-10 display adds Other and keeps unclassified and unresolved mass separate. Taxon colours stay stable across stages. Full typed inputs remain available separately with their original units and metadata.

Alpha tables/CSVs in `multiqc_samovar/alpha/<stage>/` give observed richness and Shannon entropy (natural log, nats) on positive biological taxa; taxid 0 and unresolved taxa are excluded from those two calculations and displayed as separate shares. Missing unclassified-mass metadata remains undefined (an empty cell), not an asserted zero. No rarefaction, pseudocounts or automatic group hypothesis tests are applied.

Beta outputs in `multiqc_samovar/beta/<stage>/` include full-profile Bray–Curtis matrices, classical PCoA coordinates, eigenvalues and provenance. Distances include unclassified/unresolved mass; zero-mass samples are omitted, never assigned artificial zero distance. Negative eigenvalues are retained in metadata and excluded from plotted axes; explained variance is relative to positive eigenvalues. Insufficient or degenerate data gets an explicit status.

Ordinary PCoA is computed separately per profile. Grouped PCoA uses one common matrix and one displayed dataset for sample × profile points, with colour/group indicating the annotator identity. Only matching taxonomy/rank/basis/normalization can share a space. Samples missing or zero-mass in one profile are omitted from the common space, with omissions recorded; absent taxa are aligned with zero values. No independent PCoA maps are overlaid.

Pairwise concordance uses the same compatible full-profile distance matrices and explicitly aligns sample IDs. The default scorer is Mantel (Pearson upper-triangle correlation, two-sided label permutations, seed 42, 999 permutations). Matrices with duplicate IDs, negative/non-finite distances or nonzero diagonals are invalid; too few samples and constant distances have no defined statistic. P-values are raw per-pair values, not adjusted across pairs. See [the scorer contract](How-we-score#beta-diversity-concordance).

## mOTUs3 independent profiles (0.14.15)

`./install.sh mOTUs3` installs native mOTUs 3.1.0, BWA and samtools in a managed sidecar, and registers `motus` as a `profiler`. It is included in `full` and offered by `full ask`. Version 3 is pinned deliberately: mOTUs4 has a different interface and is not this adapter.

The official marker database is a separate download, not an index built from arbitrary genomes by `samovar build`. Obtain the [3.1.0 database](https://zenodo.org/records/7778108) (archive MD5 `f841c36150025af837f7a9a358c9a3c3`). Register either its extracted `db_mOTU` directory or the containing directory:

```bash
samovar tools import --type database --tool motus --name db_mOTU \
  --tool-version 3.1.0 --exec-path /absolute/path/to/motus-db \
  --url https://zenodo.org/records/7778108/files/db_mOTU_v3.1.0.tar.gz
samovar prepare --input_dir /absolute/path/to/reads --output_dir RUN \
  --motus-test 'motus db_mOTU:3.1.0' --cores 2
samovar exec --directory RUN
```

`motus-db` should be the containing directory when retaining the archive-based lazy-download recipe: that recipe unpacks the native `db_mOTU/` folder inside its destination. The native folder contains `db_mOTU_versions`, the NR marker BWA index and taxonomy/mapping files. Missing components or incompatible database versions fail explicitly. The catalogue also knows the official archive URL for `motus`, `db_mOTU:3.1.0`.

Native execution uses `motus profile -p -k mOTU`: SE inputs use `-s`, PE inputs use `-f/-r`, sample identity is passed with `-n`, and threads with `-t`. Accuracy flags supported in the prepare token are `-g` (minimum marker count), `-l` (minimum alignment length) and `-v` (verbosity). Output/rank/count/alternative-input flags are reserved to preserve the contract. Example `--motus-test 'motus db_mOTU:3.1.0 -g 1'` is useful for small fixtures; normal profiling retains the native three-marker default.

The adapter resolves mOTUs, BWA and samtools from the main install config. Because native mOTUs3 hardcodes companion executable names and splits paths internally, it uses private launchers for the config-resolved companions and safe relative read/database links inside `.tmp/motus/`. This workspace is removed after success or failure. Native errors and missing/malformed output do not become successful empty profiles. Real empty input produces a typed empty profile after validating the configured program/database.

The common loader accepts native `format: motus` / `motus3`, or auto-detects the `#consensus_taxonomy`, `NCBI_tax_id`, sample header emitted by `-p`. Output remains `taxid` × `N_<sample>` with metadata: `unit=fraction`, `basis=organisms`, `taxonomy=ncbi`, `rank=species`, `normalization=all`. Reference mOTUs with unambiguous positive NCBI IDs are combined by species. Unknown reference mOTUs and meta/ext-mOTUs retain `unmapped:<native-mOTU-id>`; an ancestral NCBI ID on a meta-mOTU is not promoted to a species assignment. Native `unassigned` is taxid `0`, and its mass is retained. No synthetic numeric taxids or per-read assignments are generated. Native count output (`-c`), other taxonomic ranks and malformed values are rejected. The native `.raw` result and original headers preserve tool/database parameters.

Profiles use the existing `Annotation`, regeneration, `profile_ratio`/`profile_joint` correction, benchmark and initial/reprofiled MultiQC paths. Unresolved mOTUs remain visible in reports; quantitative operations requiring an NCBI species/reference must resolve them explicitly, following the shared profile contract. Independent profiles do not require Combined Annotation Table or a per-read classifier.

For an existing native installation, use `samovar tools import --type profiler --name motus --exec-path /absolute/path/to/motus --db-path /absolute/path/to/motus-db --pytest`. The same profiler contract checks execution, typed output and report round-trip through this production adapter. BWA and samtools can be independently registered; companion discovery also recognises binaries beside imported mOTUs.

See the [official mOTUs3 profiling documentation](https://github.com/motu-tool/mOTUs/wiki/Profile-one-sample) and [mOTUs3 paper](https://doi.org/10.1186/s40168-022-01410-z), registered in SAMOVAR's citation catalogue.


## Phanta species profiles

`./install.sh Phanta` installs the pinned [native Phanta workflow](https://github.com/bhattlab/phanta) as a `profiler`. Its final species abundance includes minimizer/coverage filtering, Bracken estimation and genome-length correction. The intermediate Kraken2 read assignments are not final Phanta assignments, so this integration does not expose Phanta as a per-read annotator.

```yaml
annotators:
  - type: phanta
    cmd: phanta
    run_name: phanta_reference
    db_path: /path/to/phanta-db
    extra: "--read-length 150"
profile_corrector: profile_ratio
```

Alternatively select the registered tool with `--phanta-test 'phanta /path/to/phanta-db'`. The existing profiler contract handles SE and PE libraries, including separate SE and PE samples in one SAMOVAR run. Initial and regenerated profiles retain the same tool/database identity and feed the existing correction, benchmark and MultiQC paths.

The adapter executes the native per-sample Snakemake target `classification/sample.krak.report.filtered.bracken.scaled`; its `rel_taxon_abundance` is the native final relative organism abundance. SAMOVAR imports it as `fraction`, `organisms`, `species`, `classified`, retaining the complete native table and settings. The native intermediate reads/counts are not treated as organism abundance. Unassigned organism mass cannot be inferred from unclassified read counts.

A database must contain Kraken2 `hash.k2d`, `opts.k2d`, `taxo.k2d`, `inspect.out`, `taxonomy/nodes.dmp`, `taxonomy/names.dmp`, `library/species_genome_size.txt` and a matching Bracken `database<N>mers.kmer_distrib`. A unique distribution selects its read length automatically; otherwise choose `--read-length` (default 150). Use an official [Phanta database bundle](https://github.com/bhattlab/phanta/blob/main/databases.md) or a complete native custom database. An ordinary Kraken2 index alone is insufficient. The catalog provides the optional `phanta/default/1.01` download recipe; installation does not download this large reference bundle. There is no separate SAMOVAR Phanta database builder in this integration.

Native IDs can belong to Phanta's extended taxonomy. A taxid is accepted as NCBI only when its native species name also matches the configured NCBI scientific name. Unresolved or colliding IDs remain `unmapped:phanta:<native-id>` with original names/IDs in metadata. Quantitative regeneration requiring unresolved references fails explicitly instead of inventing NCBI IDs.

Scientific options in `extra` are `--confidence-threshold`, `--filter-thresh`, `--read-length`, and `--cov-thresh-{bacterial,viral,arc,euk}` / `--minimizer-thresh-{bacterial,viral,arc,euk}`. They populate the native Phanta config; resource counts come from SAMOVAR. All executables, including Python and Snakemake, resolve from the main install config. A configured Phanta-specific Kraken2 helper is preferred when the general Kraken2 lacks minimizer-report support.

Native sources remain unchanged. A temporary copy of `pipeline_scripts/scale_bracken.py` fixes the native pandas join by reading genome-size species IDs as strings; this compatibility adjustment is recorded in profile metadata. A native minimizer report with no assigned species yields a typed empty species profile before the upstream empty-species pandas failure. Malformed reports, missing database files/programs and failed native commands remain errors. Temporary workflow data stays in `.tmp/phanta/` beside the profile and is cleaned on success or failure.

Local validation on 2026-11-08 used a small existing NCBI Bracken index augmented with native Phanta inspect/genome-size metadata. Real SE and PE samples completed import pytest, initial profiling, ISS regeneration, native profiling, profile-ratio correction, benchmark, MultiQC and resume. Both expected species were recovered. The test used a lowered bacterial coverage threshold for its small library; the full official Phanta reference database and its accuracy were not tested.
