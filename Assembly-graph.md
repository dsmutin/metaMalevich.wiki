# Assembly graph

`samovar10/graph/graph_meta.txt` records `n_nodes=399`, `n_edges=6384`, `top_k=8`, `min_sim=0.15`. The edge list was not stored, and `mean_weight` is not a Jaccard (2.69 on `samovar10`). New edge ids are not the `strategy_b` ids.

## What is built

`cpp/kmer_knn` builds a canonical 4-mer frequency vector per contig and links each node to its top 8 neighbours with cosine similarity at least 0.15. Edges are symmetrized: both directions are kept, and the stored weight is the max of the two. The recorded graph has 399 nodes and 4450 directed edges (`benchmark/*/samovar10/metrics.yaml`).

A 21-mer minimizer Jaccard at the same `min_sim` kept 82 edges. Disjoint 100 kb contigs from one genome share few exact 21-mers, so that graph does not connect the contigs the composition graph connects.

Similarity is still all-pairs inside that top-k. `--max-nodes` defaults to `2000` in `cpp/kmer_knn`, `native.kmer_graph(..., max_nodes=2000)`, `bench.run_benchmark(..., max_nodes=2000)`, and CLI `metamalevich bench --max-nodes N`. Above the limit `kmer_knn` exits non-zero and `native.kmer_graph` raises a `ValueError` stating the limit and how to raise `--max-nodes` or split/filter the FASTA.

## Cache

`intermediate/{dataset}/knn_edges.tsv` (and its sibling `knn_edges.tsv.lengths.tsv`) is reused while its `.meta` signature (`kmer_knn.cpp` mtime, FASTA size/mtime/SHA-256, `top_k`, `min_sim`, and `max_nodes`) matches. `intermediate/{dataset}/kraken_counts.tsv` has its own `.meta` signature (`kraken_count.cpp` mtime, the Kraken input file's size/mtime/SHA-256, and the FASTA size/SHA-256); changing the FASTA content invalidates both `knn_edges.tsv` and `kraken_counts.tsv`, while changing only k-mer parameters rebuilds `knn_edges.tsv`. Delete the intermediate directory to force a full rebuild.

## What this graph is not

It is not the Flye repeat graph, not a compacted de Bruijn graph, and not the missing kNN whose weights were stored only as a mean. Contig sequences are still the nodes. MetaMetro then compacts that coloured graph with `cfa_to_cdbg` without changing which contigs exist when there is no overlap to merge. GC and entropy are written as CFA floats. Coverage is not an input.

## Example communities

`examples/heldout_genera`, `examples/half_strains`, `examples/low75*`, and `examples/high*` colour the MEGAHIT assembly graph: `megahit_toolkit contig2fastg` on the kept `k<int>.contigs.fa`, stored as `work/megahit/assembly.fastg`. Reverse-complement FASTG records are dropped. A missing or sparse FASTG is not replaced by this 4-mer kNN. A method may add a second graph only by computing it from those contig sequences, and the write-up says it is not the assembler edge list.
