# Sample regeneration with samovaR

This is the R package on the [`r-package`](https://github.com/ctlab/samovar/tree/r-package) branch. It builds synthetic abundance tables with `samovar_boil`. It is not the Python SAMOVAR pipeline.

```r
if (!require("devtools")) install.packages("devtools")
devtools::install_github("ctlab/samovar", ref = "r-package")
library(samovaR)
```

From a SAMOVAR checkout you can also run `./install.sh R-package`. There is a [Shiny app](https://dsmutin.shinyapps.io/samovaR/).

## Data in

Your own table or phyloseq object:

```r
data <- read_samovar("path/to/abundance_table.csv")
data <- table2samovar(abundance_table)
data <- phyloseq2samovar(phyloseq_data)
```

Or pull a GMrepo cohort:

```r
data <- GMrepo_type2data(
  mesh_ids = "D006262",
  number_to_process = 1500
)
# or a list of run accessions:
data <- GMrepo_run2data(runs)
```

## Preprocess and boil

`samovar_preprocess()` filters, normalizes, and builds the cluster database. The same steps, spelled out, are `teatree_trim` → `tealeaves_pack` → `teabag_brew` → `concotion_pour`.

```r
build <- data %>%
  samovar_preprocess(
    min_cluster_size = 30,
    treshhold_amount = 1e-4,
    treshhold_species = 5,
    treshhold_samples = 5
  )

new_data <- build %>% samovar_boil(N = 500)
```

`N` is the number of synthetic samples. The result is a samovaR object; the abundance matrix is `new_data$data`.

Composition plot, if you want one:

```r
viz_composition(new_data, type = "tile", top = 20)
```

`type` is `"tile"`, `"bar"`, or `"heatmap"`.

## Using the tables

The package stops at abundance tables. Label conditions yourself and train whatever model you want. A longer GMrepo comparison (real vs generated, PCoA) is on [Manual: abundance table generation with R](Manual:-abundance-table-generation-with-R).

The Python pipeline can call the same generator as `--table_reads_generator samovar` after `./install.sh R-package`. That path is in [Metagenome (re-)generation](Metagenome-(re‐)generation).
