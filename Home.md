# metaMalevich <img src="metaMalevich.png" align="right" width="150" alt="metaMalevich logo">

*Taxonomic re-profiling on a coloured assembly graph*

metaMalevich re-profiles a metagenome after assembly. Kraken2 k-mer evidence stays a multi-label colour on each contig until a named resolver writes one distribution per node. The profile is the length-weighted sum of those distributions. Relative abundance is the share of contig bases. MetaMetro stores the coloured graph (CFA, then CDBG). The Python package is `metamalevich`.

The graph is the MEGAHIT FASTG on the example communities (`megahit_toolkit contig2fastg` on the kept `k<int>.contigs.fa`). The `samovar10` bench rebuilds a canonical 4-mer cosine k-nearest-neighbour graph from the contig sequences. On that bench a hypothesis beats the hard colouring only when L1 falls and macro F1 rises. Example communities are scored at species when the simulated species is in the reference, at genus when the database holds a different species of the same genus, and at family when genomes are paired inside a family.

Version is the file `VERSION` in the code repository (currently read by the package; do not copy the number into other files).

```bash
git clone --recurse-submodules https://github.com/dsmutin/metaMalevich
cd metaMalevich
conda env create -f environment.yml
conda activate metamalevich
python -m metamalevich --version
python examples/toy/run.py
```

Source tree: [github.com/dsmutin/metaMalevich](https://github.com/dsmutin/metaMalevich). Cite Kraken 2 for the classifier (Wood, Lu, and Langmead, Genome Biology, 2019, doi:10.1186/s13059-019-1891-0) and [MetaMetro](https://github.com/dsmutin/MetaMetro) for the graph containers.

---

## Where to look

### Setup

| Page | What is there |
|------|----------------|
| [How to install](How-to-install) | Conda env, the pinned MetaMetro submodule, C++ compiler, CLI, `solve`. |
| [Testing](Testing) | Mandatory pytest, toy, `samovar10` bench, what is not a scored dataset. |

### Pipeline

| Page | What is there |
|------|----------------|
| [Pipeline](Pipeline) | Spec stages 1–12: which are in this tree, which are not. |
| [Colouring](Colouring) | TCA: Kraken2 counts, species rollup, colour layers, node vs edge colours. |
| [Assembly graph](Assembly-graph) | 4-mer cosine kNN for `samovar10`. MEGAHIT FASTG for the example communities. |
| [Resolution](Resolution) | Hard call, `probability_sum`, LCA, gated neighbour, edge Bayesian, leakage, label drop, lock, rescue, mixture. |
| [Reprofiling](Reprofiling) | Length-weighted profile and the unique / shared / ambiguous / unclassified split. |

### Results

| Page | What is there |
|------|----------------|
| [Benchmark](Benchmark) | `samovar10` scores and the rank each example community is scored at. |
| [Contracts](Contracts) | Invariants and the code that implements each contract. |

---

## Typical path

1. [How to install](How-to-install)
2. `python examples/toy/run.py` — three nodes; the neighbour mix must beat the hard colouring on L1
3. `python -m metamalevich bench --data-root . --benchmark benchmark` when `samovar10/` is present
4. [Benchmark](Benchmark) for the recorded scores
5. [Pipeline](Pipeline) for stages that are still absent (read reassignment, path resolver, GCN)
