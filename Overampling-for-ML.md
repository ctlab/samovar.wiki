# Oversampling for ML

Two different tools, two different jobs.

**SAMOVAR** (Python pipeline) regenerates metagenomes from annotator abundance tables so the reprofiler has labeled reads. That workflow is [Reprofiling](Reprofiling).

**samovaR** (R package) boils extra abundance samples from a real table (CSV, phyloseq, or GMrepo). How to load data, preprocess, and call `samovar_boil` is on [Sample regeneration with samovaR](Sample-regeneration-with-samovaR).

If you are augmenting a classifier in R, generate a few times as many samples as you already have, bind a label column, and check a hold-out set. The package does not train the model for you.
