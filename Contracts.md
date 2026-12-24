# Contracts

Change a row only together with tests. The specification's invariants are I1–I8.

## Implementation table

| Contract | Implementation |
|----------|----------------|
| Single version source (`VERSION`) | `metamalevich.__version__` reads `VERSION` |
| CLI `--version` and JSON run | `metamalevich.cli.main` |
| Pipeline result keys `status`, `ok`, `input_path` | `metamalevich.baseline.run_pipeline` |
| Conda-only install (`environment.yml`) | env file + `PYTHONPATH=src` |
| Mandatory pytest on every commit | `pytest -m mandatory` |
| Optional pytest on release / manual | `pytest -m optional` |
| Toy example runs the tool | `examples/toy/run.py` |
| English docs on public APIs | module docstrings |
| No `git push` unless asked | rule `no-push` (the wiki remote is separate) |
| I1 topology unchanged by TCA | `bridge.export_tocumg` checks the graph after `colour_cfa` |
| I2 multi-label evidence kept until resolution | `evidence.EvidenceGraph.apply`; empty `layer_id` cannot `replace` |
| I3 node and edge colours are separate | `node_colours` / `edge_colours`; edge colour is min of endpoints |
| I4 resolvers return distributions | `resolve.resolve` (`hard`, `probability_sum`, `gated_neighbour`, `bayesian_edge`) plus standalone resolvers (`genus_plurality`, `unanimous_rescue`, `confident_lock`, `label_drop`, `logistic_drop`, `cut_then_leak`, `margin_mixture`, `leakage`, `edge_union`) |
| I5 no forced linearization | Contigs stay nodes. No path is required to emit a profile |
| I6 provenance | `colour_layer.yaml` and the `metrics.yaml` manifest |
| I7 taxonomy version | Kraken report path stored as the taxonomy version |
| I8 unique, shared, ambiguous, unclassified | `reprofile.profile_nodes` |
| Named aggregations | `aggregate.aggregate`: `count`, `weighted_count`, `majority`, `lca`, `probability_sum` |
| Better than the initial colouring | L1 down and macro F1 up (`bench.compare_to_initial`) |
| Toy graph beats the hard colouring on L1 | `toy.run_toy` |

## Still open relative to the specification

| Contract | Status |
|----------|--------|
| Read reassignment (`assigned_reads`) | Column exists and is 0 |
| Path consistency | Replaced by neighbour agreement. Not a path score |
| Uncertainty intervals | Analytical 95% posterior interval per taxon in `reprofile.profile_nodes`; bootstrap and graph-perturbation intervals not computed |
| One rank for every community | `samovar10` bench is species. Example communities use the rank named in [Benchmark](Benchmark) |
| Baselines B1–B8 beyond contig Kraken2 | Not run |
| GCN and path-aware resolvers | Not implemented |
| `samovar10` bench colouring via MetaMetro ToCUMG | Open (#325 / CAM1-83): `bench`/`pipeline` still reads `whole_contig.output` with `cpp/kraken_count`, builds its own `taxon` palette, and ignores `--colouring`; `samovar10` metrics are still from `0.4.1` |

Posterior weights are not stored in the MetaMetro uint8 colour mask. The mask is the set of taxa with positive weight. Weights stay in `intermediate/{dataset}/node_evidence.tsv` and in each hypothesis profile.

## colourings_used

`colourings_used` is a list of records, one per colouring (#199): `name` (the MetaMetro colouring name, or `taxon` for the palette metaMalevich writes), `namespace` (the colour-dictionary namespace; null for `as_built`), `variant` (the registered name; a variant of a colouring is registered under its own name), `method`, `parameters` (copied from MetaMetro's `manifest.yaml`, filled with MetaMetro's defaults in `solve`, or null in `--metametro-bench` when tunable parameters are not recorded in `manifest.yaml`), `source` (`tool: metametro` with `version` and `commit` from `manifest.yaml`, or `tool: metamalevich` with `module: metamalevich.bridge.export_tocumg`), `status` (`applied`, or `skipped` for a requested colouring the default build did not apply), and `n_colour_ids` (colour ids of that namespace in the colour dictionary; for `as_built`, all colour ids on the graph; null when the graph was not loaded). Two runs that select different variants of one colouring differ in `colourings_used`, and identical runs match. The block is written to each built solve bench row, the solve summary, `solve/<bench>/metrics.json`, `solve/<bench>/manifest.json`, the `solve --community-work` summary, the `--metametro-bench` JSON, and hypothesis `metrics.yaml` (the single `taxon` palette). ParaGVAE does not define a `colourings_used` block, so this format is metaMalevich's own.
