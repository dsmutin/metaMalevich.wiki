# Reprofiling

The profile is the length-weighted posterior. It does not replace a soft distribution with a hard label. Coverage is not used. Relative abundance is the share of contig bases, so unclassified bases stay in the denominator.

When read-to-node alignments (`node_reads`, `unmapped_reads`) are passed to `reprofile.profile_nodes`, `assigned_reads` distributes each node's mapped reads by its posterior and `unclassified_reads` collects unmapped and unclassified read mass. Without a read-to-graph map (as in the scored `samovar10` bundle), both remain `0`.

## Node partition

| Class | Rule |
|-------|------|
| ambiguous | maximum probability below 0.5 |
| shared | maximum at least 0.5 and the second taxon at least 0.1 |
| unique | maximum at least 0.5 and the second taxon below 0.1 |
| unclassified | empty distribution (`_partition`); taxon 0 mass in a non-empty distribution is skipped from per-taxon sums and counted in `unclassified_bases`, while the node itself is partitioned by its `argmax` / second-highest probability (`reprofile.py:14-69`) |

Shared nodes contribute to each taxon in proportion to the posterior. Unclassified mass is counted once: the taxon-0 portion and the residual `(1 - assigned) * length` are the same bases.

## Profile columns

`taxon_id`, `rank`, `name`, `estimated_abundance`, `relative_abundance`, `assigned_bases`, `assigned_reads`, `unique_bases`, `shared_bases`, `ambiguous_bases`, `confidence`, `abundance_ci_low`, `abundance_ci_high`, `relative_abundance_ci_low`, `relative_abundance_ci_high`.

`estimated_abundance` is assigned bases. `confidence` for a taxon is its length-weighted mean posterior probability across all nodes where it has positive weight (`sum(prob * length) / sum(length)` over nodes with `prob > 0`, `reprofile.py:70-71, 102`). The summary also reports `unclassified_bases` and `unclassified_fraction`.

## Uncertainty that is stored

The node distribution, the unique/shared/ambiguous/unclassified base counts, and an analytical 95% posterior interval per taxon (`abundance_ci_low`, `abundance_ci_high`, `relative_abundance_ci_low`, `relative_abundance_ci_high`) from the independent-node Bernoulli variance `sum(length^2 * prob * (1 - prob))` with `z = 1.96`, clamped to `[0, total_length]` and `[0, 1]`. Bootstrap intervals and graph-perturbation intervals from the specification are not computed.
