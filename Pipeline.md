# Pipeline

The specification separates four contracts. A new resolver does not change colouring, and the profiler does not change the resolver.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '16px', 'fontFamily': 'arial', 'primaryColor': '#fff', 'primaryTextColor': '#000', 'primaryBorderColor': '#000', 'lineColor': '#000', 'secondaryColor': '#fff', 'tertiaryColor': '#fff'}}}%%
graph TD
    K[Kraken2 whole-contig output] --> C[Species k-mer colours]
    G[Assembly graph] --> E[Edge colours]
    C --> E
    E --> M[MetaMetro CFA / CDBG]
    M --> R[Named resolver]
    R --> P[Length-weighted profile]
```

Complex TCA→ToCUMG conversions from the specification are not implemented. The built-in MetaMetro path above is the one that runs.

## Implementation order

From section 40 of the specification. A row is filled only when that stage is in this tree.

| Step | Spec | In this tree |
|------|------|----------------|
| 1 | Taxonomy model | `taxonomy.parse_kraken_report`: id, parent, rank, name, source, version |
| 2 | TCA contract | `evidence.EvidenceGraph.apply` with explicit `replace` / `merge` / `intersect` / `subtract` |
| 3 | Node and edge colours | In `solve` and `--metametro-bench`, MetaMetro colourings on the ToCUMG (this tree selects namespaces). In `bench` on `samovar10`, `bench.py` still counts Kraken2 output directly (`cpp/kraken_count`), builds its own `taxon` node/edge evidence tables, exports a ToCUMG, and ignores `--colouring` (open in `todo.md`, #325 / CAM1-83) |
| 4 | ToCUMG | MetaMetro CFA, then CDBG. Posterior weights stay outside the uint8 mask |
| 5 | TCA → ToCUMG | `bridge.export_tocumg`. Topology is checked unchanged |
| 6 | Deterministic resolvers | Hard call, `probability_sum`, LCA, gated neighbour, plus leakage, label drop, lock, rescue, and mixture rules in [Resolution](Resolution) |
| 7 | Bayesian resolver | `bayesian_edge` |
| 8 | Read-to-graph reassignment | Not implemented. `assigned_reads` is 0 |
| 9 | Graph-aware profiler | `reprofile.profile_nodes`, weighted by node length |
| 10 | GCN | Draft plan in `docs/gnn-plan.md`; implementation not started. The specification says not to start here |
| 11 | Path-aware resolver | Not implemented. The score that is recorded is neighbour agreement |
| 12 | Benchmark | Resolver scores for `samovar10` stay under `benchmark/{hypothesis}/`. Community graphs are MetaMetro `benchbuild` outputs. Example `RESULTS.md` files record the runs that already finished |

## What a bench writes

Under `intermediate/{dataset}/` (gitignored, reused when the input signature matches):

| File | Contents |
|------|----------|
| `kraken_counts.tsv` | Per-contig `taxid` counts from the k-mer column |
| `kraken_calls.tsv` | Classifier call (not the k-mer argmax) |
| `knn_edges.tsv` | `edge_id`, `source`, `target`, `orientation`, `weight` |
| `node_evidence.tsv` | Species weight and the raw species count |
| `edge_evidence.tsv` | Renormalized minimum of the two endpoint distributions |
| `colour_layer.yaml` | Layer id, source, method, taxonomy version |
| `tocumg/` | CFA and CDBG |

Under `benchmark/{hypothesis}/{dataset}/`:

| File | Contents |
|------|----------|
| `profile.tsv` | Columns in section 29 of the specification |
| `node_assignments.tsv` | Argmax taxon, probability, truth taxon, length |
| `metrics.yaml` | Scores plus the reproducibility manifest (section 36) |
| `summary.tsv` | Two-column `metric` / `value` key-value rows |

`intermediate/{dataset}/` also writes `.meta` cache signature sidecars (`kraken_counts.tsv.meta`, `knn_edges.tsv.meta`) and `knn_edges.tsv.lengths.tsv`.

`benchmark/summary/` holds `metrics.tsv`, `abundance_compare.tsv`, `versus_initial.yaml`, and Altair `l1`, `f1`, and `abundance` HTML/JSON.

## Not in this version

Specified, and not built:

| Spec | Why it is absent |
|------|------------------|
| Read reassignment and Bracken-style read profiles | No read-to-contig map in the scored bundle |
| Path-aware Bayesian resolution, local subgraphs, hybrid ML | Stopped at the deterministic milestone |
| GCN, GraphSAGE, GAT | Section 40: do not start with the GCN (draft plan in `docs/gnn-plan.md`) |
| Tier 1 besides contig Kraken2 (Bracken, MetaPhlAn) | Not in the `samovar10` bench. Example communities also score Kaiju on the reads |
| Tier 2 (GraphBin2, MetaCoAG, Bifrost, GGCAT) | Not run |
| Bootstrap, graph perturbation | Analytical 95% posterior intervals are stored in `profile.tsv` (`reprofile.profile_nodes`); bootstrap and graph perturbation are not implemented |
| One rank for every community | `samovar10`, `heldout_genera`, and `half_strains` score species. `low75*` scores genus. `high*` scores family. A finer rollup is not substituted when that rank is disjoint by construction |
| `strong100` | Flye `edge_*` ids are not the `contig_*` ground truth |
| Illumina Kraken bundles | Read-level output, no whole-contig file |

`samovar10_ont1b` is not a second dataset: its FASTA, whole-contig Kraken2 output, and ground truth match `samovar10`.
