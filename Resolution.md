# Resolution

Every resolver returns a distribution per node. Hard labels are produced only by the method that says so. Resolvers do not edit the evidence maps they read.

Parameters below are `resolve.RESOLVER_PARAMETERS`, which the bench writes into each `metrics.yaml`.

| Hypothesis | Graph | Parameters |
|------------|-------|------------|
| `initial_colouring` | no | One-hot of the Kraken call rolled to species |
| `probability_sum` | no | Species k-mer fractions. Genus and unclassified mass is dropped, not pushed onto children |
| `lca` | no | Taxa at or above 5% of the k-mer mass, then one node at their LCA, rolled to species. Coarser calls become taxon 0 |
| `gated_neighbour` | yes | 3 iterations. Confident 0.8, consensus 0.75, uncertain mix 0.7, conflict mix 0.5 |
| `bayesian_edge` | yes | 3 iterations. Neighbour weight 1, edge weight 1, floor `1e-6`. A taxon absent from the node is added only when the neighbour vote or the edge argmax is at least 0.75 |

## Gated neighbour

A node whose maximum probability is at least 0.8 keeps its distribution, unless the neighbour vote reaches 0.75 on a different taxon. Then it takes a 0.5 mix toward that vote. A node below 0.8 takes a 0.7 mix toward the neighbour vote.

## Edge Bayesian

The node score for a taxon already in its own support is the product of its own weight, the neighbour vote, and the incident edge colour, with a floor so one zero does not erase the others. New taxa are not imported through that floor.

## What was not run

The specification also lists majority, weighted majority, path-aware search, local subgraphs, a GCN, and a hybrid with that GCN. Majority is implemented as an aggregation, not as a scored hypothesis. The others are not in the bench (a draft plan for GCN, GraphSAGE, and GAT lives in `docs/gnn-plan.md`). See [Pipeline](Pipeline).

## Further hypotheses

These are scored with the five above. Parameters are `bench.HYPOTHESIS_PARAMETERS`.

| Hypothesis | Graph | Parameters |
|------------|-------|------------|
| `edge_union` | line graph of the edges | Edge taxon is the sum of the two endpoint distributions |
| `leakage` | contig | Decay 0.5, 4 iterations |
| `leakage_flipped` | line graph | Decay 0.5, 4 iterations |
| `label_drop` | contig | Drop a label below 0.05 on the node and below 0.05 on the neighbours |
| `label_drop_flipped` | line graph | Same floors as `label_drop` |
| `logistic_drop` | contig | Logistic fit on pseudo-label neighbour agreement: `iterations=200`, `step=0.5`, `l2=1.0`, `threshold=0.5` (`label_drop.py`) |
| `logistic_drop_flipped` | line graph | Same fit and threshold |
| `confident_lock` | contig | Confident 0.8, vote minimum 0.75, same genus |
| `unanimous_rescue` | contig | Uncertain below `0.55`, mix `0.5`, only when every positive-weight outgoing neighbour shares one non-zero argmax taxon in the same non-null genus (or any non-null genus if own argmax is 0) (`unanimous_rescue.py`) |
| `cut_then_leak` | contig | Confident 0.8, then leakage with decay 0.5 for 4 iterations |
| `genus_plurality` | no | Confident 0.9, uncertain 0.5, prior is genus plurality |
| `margin_mixture` | no | Margin 0.4. The argmax taxon is kept |

On the toy graph (three nodes; the middle node is 0.6/0.4 toward the wrong species and both neighbours are the true species), neighbour resolution lowers L1; `examples/toy/run.py` and the tests assert `beats_initial` (the CLI itself prints the JSON without enforcing it). That toy is not `samovar10`. The `samovar10` table and the example communities are on [Benchmark](Benchmark).
