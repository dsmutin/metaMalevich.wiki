# Benchmark

Community generators and their colourings are MetaMetro benches. `metametro benchbuild --list` prints the names. The ones that used to be example directories here are `3domain_genus_75` (low75), `4domain_family_100` (high100), `bacteria_species_20_heldout`, `bacteria_strain_10`, and the `_half` and `_x10` variants. `examples/*/run_example.py` forwards to that generator. MetaMetro's `full-tests` workflow runs `metametro benchbuild --all` for the in-process graphs. Strong100 and the samovar10 bundles are prebuilt. They are not generators in that registry.

Scored resolver dataset in this repository: `samovar10`. 399 contigs, 10 genomes, whole-contig Kraken2. Contig-level truth is read from `ground_truth/ground_truth.csv`. Abundance truth is built from per-read taxon ids in `reads/simulation_manifest.tsv` when present (`bench.load_truth_abundance`), falling back to `ground_truth/genome_to_taxonomy.csv` when the read manifest is absent; the active source and kind are recorded in `metrics.yaml` (`truth_abundance_source`, `truth_abundance_kind`). On this bundle `genome_abundance` matches each genome's share of contig bases, so L1 compares two base-fraction profiles. Coverage is not in the score.

`samovar10_ont1b` repeats those inputs and is not run as a second dataset. `strong100` is not scored: Flye segment ids and the ground-truth contig ids are different sequences. Illumina directories have read-level Kraken2 only.

## Rule for a better reprofile

`compare_to_initial` sets `beats_initial` only when L1 is lower and macro F1 is higher than `initial_colouring`. A lower L1 alone is not enough.

Species-rank scores from `benchmark/summary/metrics.tsv`. Lower L1 is better. Macro F1 counts truth species that the profile never predicts as F1 0.

| Hypothesis | L1 | Macro F1 | Accuracy | Neighbour agreement | Unclassified fraction | Beats initial |
|------------|---:|---------:|---------:|--------------------:|----------------------:|:--------------|
| `initial_colouring` | 0.1586 | 0.913 | 0.915 | 0.884 | 0.0154 | — |
| `probability_sum` | 0.1441 | 0.918 | 0.925 | 0.893 | 0.0102 | yes |
| `gated_neighbour` | 0.1378 | 0.878 | 0.917 | 0.975 | 0.0017 | no |
| `bayesian_edge` | 0.1594 | 0.886 | 0.912 | 0.934 | 0.0053 | no |
| `lca` | 1.608 | 0.237 | 0.193 | 0.148 | 0.804 | no |

In the full committed `benchmark/summary/metrics.tsv` and `benchmark/summary/versus_initial.yaml` (17 hypotheses, recorded at `v0.4.1`), **six** hypotheses satisfy `beats_initial: true` (both L1 down and macro F1 up vs `initial_colouring`):

| Hypothesis | L1 | Macro F1 | Accuracy | Neighbour agreement | Unclassified fraction | Beats initial |
|------------|---:|---------:|---------:|--------------------:|----------------------:|:--------------|
| `genus_plurality` | 0.1237 | 0.923 | 0.935 | 0.911 | ~0.0 | yes (best) |
| `label_drop` | 0.1434 | 0.918 | 0.925 | 0.893 | 0.0102 | yes |
| `margin_mixture` | 0.1439 | 0.918 | 0.925 | 0.893 | 0.0102 | yes |
| `probability_sum` | 0.1441 | 0.918 | 0.925 | 0.893 | 0.0102 | yes |
| `logistic_drop` | 0.1441 | 0.918 | 0.925 | 0.893 | 0.0102 | yes |
| `unanimous_rescue` | 0.1441 | 0.918 | 0.925 | 0.893 | 0.0102 | yes |

Among the earlier five hypotheses, `gated_neighbour` lowers L1 (`0.1378`) and raises neighbour agreement (`0.975`), but macro F1 falls (`0.878`) — neighbour agreement is the quantity smoothing directly increases, not an independent check. Enterococcus sp. DIV2432 (taxid 2774762) has truth relative abundance 0.081: the hard call gives 0.031, `probability_sum` gives 0.038, and `gated_neighbour` gives 0.020 because composition neighbours are other Enterococcus contigs already labelled *E. faecalis* (1351).

`lca` and `bayesian_edge` stay in the bench as negative controls. All 17 hypotheses are scored in `benchmark/summary/metrics.tsv` (note: that committed snapshot is from `v0.4.1` and has not been recomputed on later releases).

## Example communities

Each example writes its own table to `examples/<name>/RESULTS.md`. The score rank is the coarsest rank the design can still match. A species table is not the result when the database species is a different species by construction.

| Examples | Score rank |
|----------|------------|
| `samovar10`, `examples/heldout_genera`, `examples/half_strains` | species |
| `examples/low75`, `examples/low75half`, `examples/low75_enriched`, `examples/low75half_enriched` | genus |
| `examples/high100`, `examples/half100half`, and the other `examples/high*` communities | family |

Enriched examples repeat the same genera or families at 10× read depth. The assembly graph in those runs is the MEGAHIT FASTG, not the 4-mer kNN used for `samovar10`.

## Plots

Altair files in `benchmark/summary/`:

| File | Content |
|------|---------|
| `l1.html` | L1 by hypothesis |
| `f1.html` | Macro F1 by hypothesis |
| `abundance.html` | Estimated vs truth relative abundance |

## Manifest

Each `metrics.yaml` records the section 36 fields that this run actually has: input graph, 4-mer cosine method, k = 4, assembler note, TCA method, taxonomy report path, classifier `kraken2`, resolver name and parameters, profiling method, and software version. There is no random seed: the resolvers are deterministic. The manifest does not invent a NCBI taxonomy release or a read-mapper version.
