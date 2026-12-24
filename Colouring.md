# Colouring

TCA stores evidence. It does not pick a winning taxon.

In `solve` mode, colouring methods come from MetaMetro (`metametro benchbuild --list-colourings`). Without `--colouring`, a benchbuild applies MetaMetro's default colouring set. With `--colouring`, MetaMetro builds exactly the requested set (#199), so a registered colouring outside the default set, such as `coverage` or `entropy`, is built; an unknown name, a selected colouring that cannot run, or a selected colouring that writes no colours makes that bench an error row. In `--metametro-bench` mode, metaMalevich loads the ToCUMG and keeps the requested colourings or namespaces; an unknown name or a layer with no colours stops with a message and exit 1. In `solve` and `--metametro-bench` modes, metaMalevich does not add a second palette; when a ToCUMG carries `cdbg.color_weights` (from MetaMetro `0.35.0` `colour_from_kraken2_file_weighted`, #1368), `tocumg.node_colour_distributions` and `solve._colour_distributions` normalize those weights per unitig (mapped through `cdbg.mapping`) and fall back to uniform mass when unweighted. By contrast, `bench` and `pipeline` on `samovar10` (`bench.py`) still read `samovar10/kraken2/whole_contig.output` directly with `cpp/kraken_count`, build their own `taxon` node/edge evidence tables, export a ToCUMG afterwards, and ignore `--colouring` (open in `todo.md`, #325 / CAM1-83; `samovar10` metrics have not been regenerated). Decaying leakage used by the resolvers is the MetaMetro update.

The scored colouring reads Kraken2 whole-contig output: the classified taxid in column 3, and the `taxid:count` k-mer pairs. `cpp/kraken_count` sums those pairs. Pairs that are not numeric are skipped.

## Species rollup

K-mers at species or below (finer than `S`, including strains) roll to rank `S`. Genus-or-coarser k-mers and taxid 0 are not spread onto child species. After that drop, the remaining counts are normalized. That distribution is `probability_sum`.

A node with no species-level k-mers keeps the Kraken call when that call itself rolls to species. Otherwise the node is taxon 0.

The hard initial colouring is a one-hot of the same rolled call. It matches the shipped `strategy_a` table (probability fixed at 1), not the raw k-mer argmax. On `samovar10` the k-mer column is mostly unclassified and genus, so rolling those counts onto species would mark almost every base unclassified.

## Colour record

Each colour has `taxon_id`, `evidence_type`, `evidence_count`, `weight`, `score`, `confidence`, and `source`. A layer records `layer_id`, `source`, `method`, `database`, `database_version`, `parameters`, `taxonomy_version`, and `timestamp`.

Writing a layer names the operation: `replace`, `merge`, `intersect`, or `subtract`. `replace` on a non-empty table with an empty `layer_id` is refused. Aggregations that are named in code: `count`, `weighted_count`, `majority`, `lca`, `probability_sum`.

## Nodes and edges are separate

Node colours come from the species k-mer distribution above.

Edge colours are the renormalized minimum of the two endpoint distributions, so an edge can carry fewer taxa than either node. They are not a copy of a node colour. The original `strategy_b` table cannot be joined: its ids are `edge_*` and it has no source or target.

## Taxonomy

`taxonomy.parse_kraken_report` reads the Kraken report indentation as the parent stack. Each taxon keeps id, parent, rank, name, source, and version. The version stored for a bench is the report path inside the dataset bundle, not a NCBI release tag (the bundle does not ship one).

LCA of a set of taxa is the finest shared ancestor. Rank order treats `S1` as finer than `S`.

## colourings_used

`colourings_used` is a list of records, one per colouring (#199): `name` (the MetaMetro colouring name, or `taxon` for the palette metaMalevich writes), `namespace` (the colour-dictionary namespace; null for `as_built`), `variant` (the registered name; a variant of a colouring is registered under its own name), `method`, `parameters` (copied from MetaMetro's `manifest.yaml`, filled with MetaMetro's defaults in `solve`, or null in `--metametro-bench` when tunable parameters are not recorded in `manifest.yaml`), `source` (`tool: metametro` with `version` and `commit` from `manifest.yaml`, or `tool: metamalevich` with `module: metamalevich.bridge.export_tocumg`), `status` (`applied`, or `skipped` for a requested colouring the default build did not apply), and `n_colour_ids` (colour ids of that namespace in the colour dictionary; for `as_built`, all colour ids on the graph; null when the graph was not loaded). Two runs that select different variants of one colouring differ in `colourings_used`, and identical runs match. The block is written to each built solve bench row, the solve summary, `solve/<bench>/metrics.json`, `solve/<bench>/manifest.json`, the `solve --community-work` summary, the `--metametro-bench` JSON, and hypothesis `metrics.yaml` (the single `taxon` palette). ParaGVAE does not define a `colourings_used` block, so this format is metaMalevich's own.
