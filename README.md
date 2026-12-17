# Discrete Flow Matching

Notebooks exploring **Discrete Flow Matching (DFM)**.

## Notebooks

<<<<<<< HEAD
- [`DFM_illustr.ipynb`](DFM_graphs/DFM_illustr.ipynb) — synthetic planar graph generation with variable sizes (5–10 nodes) and a size-proportional dataset (40n graphs for size n, 1,800 total). Adjacency matrices use a padded strict upper-triangle representation with `N_max = 10`; padded coordinates are excluded from the training loss. Interpolation pairs graphs of the same size, and inference samples graph sizes from the empirical dataset distribution.
- [`DFM_graphes_DFM.ipynb`](DFM_graphs/DFM_graphes_DFM.ipynb) — self-contained generation of undirected graphs with variable sizes (4–9 nodes), using a masking bridge, model training, and visualizations.
=======
- [`DFM_illustr.ipynb`](DFM_graphs/DFM_illustr.ipynb) — synthetic planar graph generation with variable sizes (5–10 nodes). Adjacency matrices use a padded strict upper-triangle representation with `N_max = 10`; padded coordinates are excluded from the training loss. Interpolation pairs graphs of the same size, and inference samples graph sizes from the empirical dataset distribution.
>>>>>>> 07441b87fdc85fc2ea2f210bed41e8397c95fa45
- [`DFM_gen_mem.ipynb`](DFM_generalization/DFM_gen_mem.ipynb) — comparison of factorized and joint posteriors for discrete words.

## Getting started

Open a notebook with Jupyter or VS Code and run its cells in order. Both graph-generation notebooks create synthetic data and require no external dataset files.
