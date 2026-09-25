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

`environment.yml` sets `PYTHONPATH=src:external/MetaMetro/src`, so commands are run from the repository root. The env pins Python, pytest, numpy, pyyaml, pandas, Altair, and `gxx_linux-64`. The compiler builds `cpp/kraken_count` and `cpp/kmer_knn` on first use. Binaries are gitignored.

Check

```bash
python -c "import metamalevich; print(metamalevich.__version__)"
pytest -m mandatory
```

### What the env does

| Piece | Role |
|-------|------|
| `PYTHONPATH=src:external/MetaMetro/src` | Import `metamalevich` and the pinned MetaMetro checkout |
| `python -m metamalevich` | CLI (`--version`, toy JSON, `bench` / `pipeline`) |
| `gxx_linux-64` | Compile the Kraken counter and the 4-mer graph |
| Altair | `benchmark/summary/*.html` |

## MetaMetro

[dsmutin/MetaMetro](https://github.com/dsmutin/MetaMetro) is a git submodule at `external/MetaMetro`. The recorded commit is the pin. Colouring methods (`kraken2`, `kaiju`, `composition_kmeans`, `read_depth`, `decaying`, and the rest of `metametro benchbuild --list-colourings`) and the community generators live in that repository. Its `full-tests` workflow runs `metametro benchbuild --all`.

```bash
git submodule update --init --recursive
```

`METAMETRO_SRC` overrides the submodule when it points at a directory that contains `metametro/__init__.py`. This package selects namespaces from a ToCUMG. It does not add a second colouring implementation.

```bash
python -m metamalevich --metametro-bench path/to/bench --colouring kraken2 --colouring decaying
```

Example scripts that walk NCBI stop unless `TAXDUMP` (a `nodes.dmp` file or its directory) and `SAMOVAR_SRC` (the Samovar checkout) are set. They do not embed a machine path.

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

## Not installed by this recipe

Kraken2, Kaiju, Bracken, Flye, and MEGAHIT are not conda dependencies of this package. The `samovar10` bench reads Kraken2 output that is already on disk. Example runners that simulate, classify, or assemble document those extra tools in the example README. Coverage tools are not used: relative abundance is the share of contig bases.
