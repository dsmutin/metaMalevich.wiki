# How to install

Python 3.12. Conda is the only supported install. There is no pip-first path.

## Core install

```bash
git clone --recurse-submodules https://github.com/dsmutin/metaMalevich
cd metaMalevich
conda env create -f environment.yml
conda activate metamalevich
python -m metamalevich --version
python examples/toy/run.py
```

Clone with `--recurse-submodules`: `environment.yml` installs MetaMetro from `external/MetaMetro`, so the submodule must be checked out before `conda env create`. Its pip section runs `pip install -e ./external/MetaMetro`, then `pip install -e .`. Nothing is added to `PYTHONPATH` or `sys.path`. The env pins Python, pytest, numpy, pyyaml, pandas, Altair, and `gxx_linux-64`. The compiler builds `cpp/kraken_count` and `cpp/kmer_knn` on first use. Binaries are gitignored.

Check

```bash
python -c "import metamalevich; print(metamalevich.__version__)"
pytest -m mandatory
```

### What the env does

| Piece | Role |
|-------|------|
| `pip install -e ./external/MetaMetro` | Installs `metametro` from the submodule |
| `pip install -e .` | Installs `metamalevich` |
| `python -m metamalevich` | CLI (`--version`, toy JSON, `bench` / `pipeline`, `solve`) |
| `gxx_linux-64` | Compile the Kraken counter and the 4-mer graph |
| Altair | `benchmark/summary/*.html` |

## MetaMetro

[dsmutin/MetaMetro](https://github.com/dsmutin/MetaMetro) is a required dependency with an exact version in `pyproject.toml` (`metametro==0.25.20`). It is installed editable from the git submodule at `external/MetaMetro`, whose commit is the matching tag (`v0.25.20`, commit `d880e87`). Change the pin and the submodule commit together: `tests/test_paths.py` fails when the installed `metametro` version differs from the pin. MetaMetro is not installed from a git URL, because its version is read from the `VERSION` file at its repository root. Colouring methods (`kraken2`, `kaiju`, `composition_kmeans`, `read_depth`, `decaying`, and the rest of `metametro benchbuild --list-colourings`) and the community generators live in that repository. Its `full-tests` workflow runs `metametro benchbuild --all`.

If the repository was cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
pip install -e ./external/MetaMetro --no-deps
pip install -e . --no-deps
```

After moving the submodule to a new tag, reinstall both packages the same way so the installed versions match the pin. There is no `METAMETRO_SRC` override and no `sys.path` lookup. This package selects namespaces from a ToCUMG. It does not add a second colouring implementation.

```bash
python -m metamalevich --metametro-bench path/to/bench --colouring kraken2 --colouring decaying
```

Example scripts that walk NCBI stop unless `TAXDUMP` (a `nodes.dmp` file or its directory; `solve` needs the directory) and `SAMOVAR_SRC` (the Samovar checkout) are set. They do not embed a machine path.

## Bench command

Needs a dataset bundle next to the repo (not part of the git tree):

```bash
python -m metamalevich bench --data-root . --benchmark benchmark
python -m metamalevich bench --data-root . --dataset samovar10 --intermediate intermediate
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--data-root` | `.` | Directory that contains `samovar10/` |
| `--dataset` | every name in `DATASETS` | Repeat to select one bundle |
| `--benchmark` | `benchmark` | Hypothesis profiles and the summary |
| `--intermediate` | `intermediate` | Reused Kraken counts, edges, CFA, CDBG |
| `-o` | stdout | JSON summary path |

`pipeline` is the same entry as `bench`. With no command, the CLI runs the toy and prints JSON.

## Solve command

`solve` builds MetaMetro benches with MetaMetro's default colouring set (`build(colourings=None)`) and resolves their `kraken2` taxa:

```bash
python -m metamalevich solve --bench bubble_strain_2 \
  --kraken-output kraken.tsv --taxdump "$TAXDUMP" --workdir solve_out
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--bench` | required | MetaMetro bench name; repeat. `phage_10` is `phage_species_5_x10` |
| `--colouring` | `kraken2`, `composition_kmeans`, `decaying` | Layers loaded for the resolver (the build always uses MetaMetro's default set); `kraken2` is required |
| `--resolver` | `genus_plurality` | Also `gated_neighbour`, `probability_sum`, `hard` |
| `--kraken-output` | none | Kraken2 per-sequence output; its sequence ids are CFA node ids |
| `--kraken-db` | none | Kraken2 database for MetaMetro to classify with |
| `--kaiju-output`, `--kaiju-db` | none | Kaiju inputs, passed to MetaMetro `build()` |
| `--taxdump` | `$TAXDUMP`, else MetaMetro's pinned TAXDUMP for a pinned bench | NCBI TAXDUMP directory with `nodes.dmp` and `names.dmp` |
| `--workdir` | temporary directory | Bench builds and `solve/<bench>/` outputs |
| `--execute` | off | Assemble an external bench |
| `-o` | stdout | JSON summary path |

The classifier paths go to MetaMetro `build()` for every bench in the call, so one Kraken2 output fits one bench. Every `kraken2` colour value is an NCBI taxon id and must be in the TAXDUMP; `--taxdump` or `TAXDUMP` is required once a Kraken2 path is given. A bench painted from a MetaMetro Kraken2 pin uses the trimmed TAXDUMP pinned beside it when neither is set; `--taxdump` wins over `$TAXDUMP`, which wins over the pin. An explicit `--kraken-output` or `--kraken-db` replaces the pin, so for a pinned bench without a TAXDUMP `solve` stops with `explicit --kraken-output/--kraken-db disables the MetaMetro pin for <bench>; pass --taxdump for your own index`. Without `kraken2` in the colourings, `solve` stops.

A bench has a Kraken2 input when `--kraken-output` or `--kraken-db` is given, or when MetaMetro pins a Kraken2 output for it (`metametro.bench.kraken_pin.kraken_pin`); MetaMetro then paints the `kraken2` layer from the pin. Only `phage_10` has a pin: Kraken2 2.17.2 on `k2_viral_20261022`, with an 80-taxon TAXDUMP slice. Each row records `kraken2_input` (`given` or `metametro_pin`), `kraken_pin_index`, `taxdump`, and `taxdump_source` (`cli`, `env`, or `pin`). When MetaMetro's pin or pinned TAXDUMP fails for a bench, that row gets `build_status: error` with the message in `error`, and the other benches still run. A bench with no Kraken2 input is skipped with a reason (`build_status: skipped`). `bubble_strain_2` and `synthetic_reads_2` have toy sequences, so they have no pin and stay skipped unless a Kraken2 output is given. A summary where nothing failed but every built bench was skipped has `status: skipped` and exits 0. A requested bench that ends as a contract or an error, or is built with a requested colouring missing (`colourings_skipped`), makes the summary not ok and the exit 1, even when other benches were skipped or solved. A contract row carries `taxdump` and `taxdump_source`, both null when no TAXDUMP was resolved. `phage_10` needs MetaMetro's pinned genomes; fetch them once with `metametro benchfetch phage_10` (it writes `T1.fna` … `T7.fna` to `data/raw/genomes` in the MetaMetro checkout, and a rerun downloads nothing). It is assembled with `--execute`, or when MetaMetro's own checks find the pinned genomes, samovar, and MEGAHIT. Otherwise it records its MetaMetro contract, and `missing` lists the errors MetaMetro raised: missing or changed genomes with the `metametro benchfetch` command, and programs absent from PATH.

Each solved bench writes, under `--workdir`:

| File | Content |
|------|---------|
| `solve/<bench>/assignments.tsv` | `unitig_id`, `length`, argmax `taxon_id`, `name`, `rank`, `probability`, full `distribution` |
| `solve/<bench>/profile.tsv` | Length-weighted profile: `taxon_id`, `name`, `rank`, `fraction`. Unresolved length is taxon 0 |

The JSON summary repeats the profile as `profile_fractions`. `metrics` is computed after the resolver has run, from the bench gold `taxon` labels in `ground_truth/` (MetaMetro `load_bench_gold`); gold is never a colour layer. A unitig's gold is the union over its CFA nodes. Both the argmax and the gold are rolled up the TAXDUMP (#1173). Each metric has `hits`, `n` (labelled unitigs) and `value`:

| Metric | Hit when |
|---|---|
| `genus` (primary) | The argmax and a gold taxon roll up to the same genus |
| `species` | The argmax rolls up to a gold species; a strain or other node below species rolls up to its species, a genus call never matches |
| `lineage` | The argmax is a gold taxon, one of its ancestors, or one of its descendants |
| `lineage_descendant` | The lineage hits where the argmax is a descendant of gold (for example a strain call on species gold) |
| `lineage_above_genus` | The lineage hits where the argmax is an ancestor of gold with no genus at or above it (subfamily, class, unranked, or root); they are also `unresolved` |
| `unresolved` | No call, a call outside the TAXDUMP, or a call with no genus at or above it |

Genus as the primary rank and the lineage rule (gold, an ancestor, or a descendant) are proposed by MetaMetro and pending Daniil's decision, like the #1173 threshold.

`genus` and `species` also carry `resolved` (calls at or below that rank), `precision` (hits / resolved), `recall` (hits / n, the same as `value`), and `f1` (0 when resolved calls have no hit; null only when precision or recall is undefined, that is no resolved call or no labelled unitig).

`exact` keeps the exact-taxid scores: `accuracy_any` counts a unitig as correct when its argmax is in its gold set; `accuracy`, `precision`, `recall`, and `f1` use unitigs with one gold taxon. On `phage_10` (903 labelled unitigs): genus 718 (recall 79.5%, precision 718/723 = 99.3%, F1 0.883), species 45 (recall 5.0%, precision 45/45, F1 0.095), lineage 870 (96.3%; 45 descendant hits, 152 above genus), unresolved 180 (19.9%), exact 0. `profile_genus` and `exact` also include length-weighted gold profile L1 (`l1` and `bray_curtis`). Each built bench writes `<workdir>/solve/<bench>/metrics.json` (`metrics_path`), and `solved` is `false` whenever `metrics` is null (#1194). `summary` and bench rows record `taxdump_path` and `taxdump_sha256` (#1207). CI tool environments are pinned in `environment-ci-tools.yml` and `environment-samovar-ci.yml` without `defaults` (#1207). Each built row records `build_options`, `identity_as_built` (MetaMetro's identity of the built graph) and `identity_canonical` (`metametro.bench.canonical_identity`, null when MetaMetro pins none), and `identity_match` (null without a canonical identity); a default `phage_10` build gives `78121c1b…` for both, while an explicit Kraken2 output legitimately differs. Every row records `metametro_version` and `metametro_commit` (the installed MetaMetro's git commit, from pip's `direct_url.json` or the editable checkout's `HEAD`; null when unknown). A `--colouring` outside MetaMetro's default set, or one that cannot run on the bench, is listed in `colourings_skipped` with `colourings_skipped_reason`; the run is then not ok (exit 1). When a bench has no gold, or the gold labels on its graph nodes are bench names such as `taxon_1` instead of NCBI taxon ids (a stale entry in `taxon_values.tsv` does not count), `metrics` is null and `metrics_reason` says why. That is the case for every current in-process bench.

## Not installed by this recipe

Kraken2, Kaiju, Bracken, Flye, and MEGAHIT are not conda dependencies of this package. The `samovar10` bench reads Kraken2 output that is already on disk. Example runners that simulate, classify, or assemble document those extra tools in the example README. Coverage tools are not used: relative abundance is the share of contig bases.
