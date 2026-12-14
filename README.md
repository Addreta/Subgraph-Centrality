# Subgraph Centrality with QSVT

Quantum singular value transformation (QSVT) circuits, simulated in PennyLane, for subgraph centrality, SC(v) = [e^(βA)]_vv.

## Notebooks
- `bipartite.ipynb`: one bipartite graph (circuit, shots, noise, β)
- `non_bipartite.ipynb`: the same for a non-bipartite graph (cosh and sinh circuits)
- `qsvt_sc_benchmark_graphs.ipynb`: 10 benchmark graphs from Akrobotu et al.
- `qsvt_sc_protein_RINs.ipynb`: 12 protein residue interaction networks

## Results (22 graphs, ideal circuits, β = 1)
- 5–9 qubits
- Maximum relative error against classical SC: 2.2×10⁻⁵
- Rank correlation with classical SC is 1.000 (undefined for K5, where all scores are equal)

## Requirements
```
pip install pennylane numpy scipy networkx pandas matplotlib biopython
```
