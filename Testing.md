# Testing

## Test data

| Path | Role |
|------|------|
| `examples/toy/data/` | Toy CLI JSON. Three nodes; neighbours correct a bad hard call |
| `examples/*/RESULTS.md` | Scored communities. Rank is genus for `low75*`, family for `high*`, species for `heldout_genera` and `half_strains` |
| `tests/test_colouring.py` | Taxonomy, explicit colour operations, toy L1 |
| `tests/test_reprofile.py` | Unclassified bases counted once; partition rules |
| `tests/test_kmer.py` | 4-mer graph builder limits |
| `tests/test_bridge.py` | ToCUMG export keeps topology (`optional` marker: runs in full suite, deselected by `-m mandatory` / `required-tests.yml`) |
| `tests/test_evaluate.py` | L1 / F1 and the "both must improve" rule |
| `samovar10/` | Closed community, 10 genomes, whole-contig Kraken2, 399 contigs (contig truth in `ground_truth/ground_truth.csv`; abundance truth from `reads/simulation_manifest.tsv` when present, falling back to `ground_truth/genome_to_taxonomy.csv`). Not in git |
| `intermediate/{dataset}/` | Kraken counts, kNN edges, CFA, CDBG. Not in git |
| `benchmark/{hypothesis}/samovar10/` | Profile, node assignments, metrics |

`strong100` has a Flye GFA. Segment ids (`edge_*`) are not the ground-truth contig ids. It is not a scored dataset. Illumina directories have read-level Kraken2 only. `samovar10_ont1b` matches `samovar10` byte for byte on the FASTA, the whole-contig Kraken2 output, and the ground truth.

## Integrative testing

1. Mandatory tests: `pytest -m mandatory`
2. CLI write path: `tests/test_integration.py`
3. Toy: `python examples/toy/run.py`
4. Benchmark, when `samovar10/` is on disk: `python -m metamalevich bench --data-root . --benchmark benchmark`
5. Full suite: GitHub Action `full-tests.yml` on release, `workflow_dispatch`, or a push that edits that file. It then runs `metametro benchfetch phage_10` and `python -m metamalevich solve` on `bubble_strain_2`, `synthetic_reads_2`, and `phage_10`. The two in-process benches have no Kraken2 pin, so they are skipped with a reason. The job installs MEGAHIT 1.2.9 (`megahit=1.2.9=haf24da9_8`, from `environment-ci-tools.yml`) and creates the SAMOVAR env from `environment-samovar-ci.yml` (exact versions of the `ctlab/samovar` `d6bb824` `environment.yml`); both env files use `conda-forge` and `bioconda` only, and the job removes `defaults` from conda config. So `phage_10` is assembled from MetaMetro's Kraken2 and TAXDUMP pins and solved; the job finds the row by `canonical_name` and asserts `build_status: built`, `solved: true`, no `colourings_skipped`, `identity_match: true` (the built graph is MetaMetro's canonical one), species hits > 0, genus value >= species value, `ok: true`, and that `solve` exited 0. It prints the row even when solve fails and uploads the solve JSON as the `solve-summary` artifact. Without those programs `phage_10` records its contract and the run exits 1. `tests/test_solve.py` covers the solved path with a tiny Kraken2 file and TAXDUMP that exist only in the test.

Required CI on every push or pull request to `master` or `main`: `required-tests.yml` (mandatory marker only), conda from `environment.yml`, with the MetaMetro submodule checked out and installed into that env. The default branch of the code repository is `master`. `phage_10` is `phage_species_5_x10`. The required job does not assemble it. Assembling it needs samovar, MEGAHIT, and the pinned genomes from `metametro benchfetch phage_10`; MetaMetro checks them before it writes anything. MetaMetro's own `full-tests` workflow builds the in-process benches (`metametro benchbuild --all`).

## What the mandatory suite does not do

It does not download Kraken indexes, does not assemble reads, and does not require the `samovar10` bundle. The community scores on [Benchmark](Benchmark) are a separate run.

## Stability and multi-member unitig weighting (#1370)

- `tests/test_tocumg.py` (mandatory) covers multi-member unitig aggregation over `cdbg.color_weights`: `mapping.length` scaling, summation across members, fallback to `unitig.members` when `mapping` is empty, `cfa_to_unitig` priority over `unitig_id` collisions, filtering of zero/negative/NaN/inf/other-namespace weights, and omission of zero-weight taxa.
- `tests/test_stability.py` (mandatory) stress-tests all five resolvers (`hard`, `probability_sum`, `genus_plurality`, `gated_neighbour`, `path_consensus`) on empty graphs, isolated components, self-loops and parallel edges, unknown taxids outside the loaded TAXDUMP, 5-run determinism, and input-order invariance. See `docs/stability-coverage.md` for details.

## MetaMetro 0.37.0 compatibility, read-level compare, and `colourings_used` (#1372)

- `tests/test_compare.py` (mandatory) verifies propagation of `bench_libraries` from `manifest.yaml` into comparison reports and read-level Kraken 2 baseline evaluation via `metametro.bench.scoring.read_binning` (both `nodes.dmp` and `Taxonomy` paths, plus explicit-error handling when truth tables are absent).
- `tests/test_colourings_used.py` (mandatory) closes the two remaining `#199` gaps: `source` version/commit are read from `manifest.yaml` rather than the installed `metametro` version, and `edge_average` parameters are read from the manifest `edge_colouring` block.
