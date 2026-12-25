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

### Nodes changed on `samovar10` relative to `probability_sum`

Counts compare `benchmark/<hypothesis>/samovar10/node_assignments.tsv` against `probability_sum` across all 399 contigs (`changed_nodes` counts any change in `taxon_id` or `probability`):

| hypothesis | changed_nodes | changed_argmax | changed_probability |
| --- | ---: | ---: | ---: |
| `bayesian_edge` | 65 | 11 | 65 |
| `confident_lock` | 25 | 7 | 25 |
| `cut_then_leak` | 255 | 9 | 255 |
| `edge_union` | 206 | 9 | 206 |
| `gated_neighbour` | 44 | 22 | 44 |
| `genus_plurality` | 4 | 4 | 0 |
| `initial_colouring` | 62 | 4 | 60 |
| `label_drop` | 9 | 0 | 9 |
| `label_drop_flipped` | 180 | 9 | 180 |
| `lca` | 318 | 318 | 60 |
| `leakage` | 291 | 9 | 291 |
| `leakage_flipped` | 283 | 19 | 283 |
| `logistic_drop` | 0 | 0 | 0 |
| `logistic_drop_flipped` | 206 | 9 | 206 |
| `margin_mixture` | 1 | 0 | 1 |
| `probability_sum` | 0 | 0 | 0 |
| `unanimous_rescue` | 0 | 0 | 0 |

Why `logistic_drop` and `unanimous_rescue` are exact no-ops on `samovar10` (and therefore inherit `probability_sum`'s `beats_initial: true` without moving any node):
- `unanimous_rescue` only modifies nodes with `argmax probability < 0.55` whose outgoing neighbours all share one non-zero argmax taxon in a compatible genus. On `samovar10`, only 4 of 399 contigs fall below `0.55` (`contig_103` `0.5357`, `contig_134` `0.5472`, `contig_146` `0.5276`, `contig_264` `0.5000`), and on the dense `top_k=8` 4-mer kNN graph none of those 4 has unanimous outgoing neighbours in a compatible genus. On sparser MEGAHIT FASTG graphs (`examples/heldout_genera`, `examples/half_strains`) it does rescue nodes.
- `logistic_drop` always preserves each node's argmax (`changed_argmax = 0` by construction) and fits an L2-regularized (`l2=1.0`) logistic filter with an unpenalized bias on graph pseudo-labels. Because almost all 399 `samovar10` contigs are high-confidence positives (`agreement >= 0.5`), class imbalance pushes the bias up so every non-argmax pair still scores `>= 0.5` (`threshold=0.5`) and 0 tails are dropped. On larger, noisier graphs (`examples/heldout_genera`, `examples/half_strains`) it actively drops unsupported tails and lowers L1 (`0.6173` and `0.3795`).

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

## Synthetic MetaMetro benches vs raw Kraken 2 baseline (#1369)

`metamalevich.compare` compares metaMalevich resolvers against the **raw Kraken 2 column-3 baseline** (`raw_kraken2`, parsed directly from `nodes.kraken` and scored with `solve._gold_metrics`) on MetaMetro synthetic benches (`bubble_strain_2`, `synthetic_reads_2`, `phage_10`) without requiring an external Kraken 2 database in CI (`tests/test_compare.py`, full write-up and reproduction snippet in `docs/kraken2-baseline-comparison.md`).

On canonical `phage_10` (`phage_species_5_x10`, 903 labelled unitigs, unweighted `kraken2` hit-list layer; identical across `kraken2` and `kraken2+composition_kmeans+decaying` by construction because `solve` reads only the `kraken2` namespace):

| Resolver | Species hits | Species F1 | Genus hits | Genus F1 | Δ Genus F1 | Family hits | Deepest recall | Unresolved | Genus L1 | Δ Genus L1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `raw_kraken2` (col 3 baseline) | 475 | 0.686 | 779 | 0.925 | — | 867 | 0.951 | 121 | 0.066 | — |
| `hard` (unweighted hit list) | 113 | 0.222 | 718 | 0.883 | -0.041 | 863 | 0.949 | 180 | 0.753 | +0.687 |
| `probability_sum` | 113 | 0.222 | 718 | 0.883 | -0.041 | 863 | 0.949 | 180 | 0.753 | +0.687 |
| `genus_plurality` | 45 | 0.095 | 718 | 0.883 | -0.041 | 863 | 0.950 | 180 | 0.192 | +0.127 |
| `gated_neighbour` | 54 | 0.113 | 642 | 0.825 | -0.100 | 858 | 0.939 | 249 | 0.729 | +0.663 |
| `path_consensus` | 99 | 0.197 | 707 | 0.875 | -0.050 | 880 | 0.967 | 190 | 0.673 | +0.607 |

Takeaway: on an unweighted `kraken2` hit-list layer, raw Kraken 2 column 3 outperforms all current resolvers on species hits (`475`), genus F1 (`0.925`), and genus L1 (`0.066`), because uniform weights over the full hit list lose Kraken 2's dominant k-mer signal (motivating MetaMetro `0.35.0` weighted Kraken 2 colouring, `#1368`). `path_consensus` already beats raw Kraken 2 on family hits (`867 -> 880`) and deepest recall (`0.951 -> 0.967`), while `genus_plurality` recovers most of the L1 loss relative to unweighted `hard` (`0.753 -> 0.192`).

### Library metadata and read-level Kraken 2 baseline (`#1372`)

`metamalevich.compare.compare_bench_against_kraken2` propagates declared sequencing libraries from `manifest.yaml` into `report["libraries"]` via `metametro.bench.bench_libraries` (`MetaMetro 0.37.0+`). When read-level Kraken 2 output (explicit `read_kraken_output`, or auto-discovered `reads/kraken2.output` → `kraken2/reads.kraken`) and read-to-genome truth (explicit `read_to_genome`, or auto-discovered `ground_truth/read_to_genome.tsv` → `reads/ground_truth/read_to_genome.tsv` → `reads/metadata.tsv`) plus numeric genome-to-taxid metadata (`ground_truth/taxon_values.tsv` → `ground_truth/metadata.tsv` → `metadata.tsv`) are present, `score_read_level_kraken2` also reports read-binning metrics (`TP`, `FP`, `FN`, `VP`, sensitivity, PPV, F1, coverage) via `metametro.bench.scoring.read_binning` (`#1372`, `#1374`). Profiling abundance scores (`l1`, `bray_curtis`, `pearson`, `spearman`, `r2`, `presence_f1`, `presence_precision`, `presence_recall`, `jaccard`) delegate to `metametro.bench.scoring.abundance_scores` (`MetaMetro 0.38.0`, `#1375`), with `jaccard` propagated into bench `summary/metrics.tsv`, `solve` exact/genus profiles, and `compare` (`genus_profile_jaccard`, `exact_profile_jaccard`, and the `Genus Jaccard` column). Starting with `MetaMetro 0.39.0` (`#1377`), `evaluate.abundance_scores` supports `ProfilingTruth` and explicit `truth_source` (`requested` vs `realized`) via `score_profiling`, `bench.py` records `truth_source` in `metrics.yaml` and `summary/metrics.tsv`, and `compare.realized_truth_for_bench` / `compare_bench_against_kraken2` score profiles against realized read metadata (`work/metadata.tsv` → `reads/metadata.tsv` → `ground_truth/read_to_genome.tsv` → `reads/ground_truth/read_to_genome.tsv`; `report["truth_sources"]["realized"]`, `row["realized_profile_scores"]`). Starting with `MetaMetro 0.41.0` (`#1382`), `solve` and CLI accept the `metax` taxonomic colouring (`--colouring metax`, `--metax-output`/`--metax-db`/`--metax-dmp-dir`, weighted `color_weights` and 2-column TSV), and degenerate profiling metrics return `None` with `unavailable_reasons` (`MetaMetro 0.40.0`).
